---
title: "Chương 10: Khi RAM không đủ"
pubDate: "2026-11-26"
published: true
description: "Đối chiếu các kỹ thuật của lab với hnswlib, Redis vector sets, Faiss, Qdrant và Weaviate."
useKatex: false
---
# Chương 10: Khi RAM không đủ

Chín chương trước ngầm giả định cả chỉ mục nằm trong RAM. Với một triệu vector SIFT (622 MB), giả định đó rẻ. Chương này hỏi: khi chỉ mục lớn hơn RAM thì làm gì?

Câu trả lời đi qua năm nấc, mỗi nấc sửa chỗ gãy của nấc trước:

| Nấc | Ý tưởng | Còn gãy ở đâu |
|---|---|---|
| 1. Tìm hai giai đoạn | mã nén và cạnh trong RAM, vector gốc trên đĩa | cạnh vẫn chiếm RAM |
| 2. `mmap` lên NVMe | để hệ điều hành lo | mỗi truy vấn chờ đĩa hàng nghìn lượt |
| 3. DiskANN | thiết kế đồ thị cho đĩa | một máy vẫn có trần |
| 4. Chia mảnh | nhiều máy, mỗi máy một phần | thêm máy là phải chuyển dữ liệu |
| 5. Tách tính toán và lưu trữ | dữ liệu không thuộc về máy nào | nhiều thành phần phải vận hành |

Phần lớn chương này là lập luận trên giấy. Mỗi con số thuộc một trong ba loại, và được ghi rõ: **đo** (từ các chương trước, hoặc từ lab nhỏ của chương này mô tả ngay dưới), **ước tính** (nhân chia từ số đo và thông số phần cứng phổ biến; lab không đo ổ NVMe), **theo hiểu biết** (mô tả DiskANN và Milvus theo hiểu biết của tôi, chưa đối chiếu nguồn trong lúc viết).

Chương có một lab nhỏ, chỉ chạy trên Linux vì dùng `O_DIRECT`, `posix_fadvise` và `madvise`, đo hai thứ mà mô hình của chương dựa vào: một lượt chờ đĩa tốn bao lâu khi gửi 1 hay nhiều lệnh đọc cùng lúc, và bước chấm lại 80 ứng viên của nấc 1 tốn bao lâu khi vector gốc nằm trên đĩa, đọc bằng `O_DIRECT` hay qua `mmap`. File đọc là `sift_base.fvecs` của SIFT1M (516 MB, mỗi bản ghi 516 byte). Lệnh đọc `O_DIRECT` đi thẳng xuống đĩa, không qua bộ đệm của hệ điều hành; các bản `mmap` bỏ file khỏi bộ đệm trước mỗi truy vấn; và id ứng viên được rút ngẫu nhiên mới cho mỗi truy vấn, nên không bộ đệm nào trả lời thay đĩa. Một test kiểm tra mọi bản tính ra đúng cùng các khoảng cách.

Code: `lab/10-disk/go`.
Chạy lại: `go run ./bench/runner run --chapter 10`.

| Mục | Giá trị |
|---|---|
| CPU | 11th Gen Intel(R) Core(TM) i7-11700 @ 2.50GHz |
| OS | Linux 7.0.0-43-generic x86_64 |
| go | go version go1.26.10 linux/amd64 |
| ngày đo | 2026-12-03 |

Cần nói rõ ngay: dữ liệu của lab không nằm trên NVMe. Hệ thống file của máy đo nằm trên một **ổ đĩa cứng quay 7200 vòng/phút** (Seagate ST1000DM010, SATA). Mọi số "đo" về đĩa trong chương là số của ổ đĩa cứng, nơi một lần đọc ngẫu nhiên tốn khoảng 6 ms, gần 75 lần độ trễ 80 µs mà chương giả định cho NVMe. Các số đó kiểm được hình dạng của mô hình (thứ gì tốn một lượt chờ, thứ gì tốn nhiều lượt), không kiểm được hằng số NVMe.

## Bài toán: một tỷ vector nặng bao nhiêu

Theo bố cục của chương 8, mỗi nút tốn `dim × 4` byte vector và 132 byte cạnh tầng 0 (33 số `uint32`); phần còn lại không đáng kể. Với SIFT là khoảng 650 byte, nhân một triệu ra 622 MB, khớp số đo của chương 4. Nhân tiếp (ước tính):

| Quy mô | Vector `float32` | Cạnh | Tổng | Nén 8 bit (chương 5) |
|---|---:|---:|---:|---:|
| 1 triệu × 128 chiều | 0,5 GB | 0,13 GB | 0,62 GB | 0,26 GB |
| 100 triệu × 768 chiều | 307 GB | 13 GB | 320 GB | 90 GB |
| 1 tỷ × 128 chiều | 512 GB | 132 GB | 644 GB | 260 GB |
| 1 tỷ × 768 chiều | 3.072 GB | 132 GB | 3,2 TB | 900 GB |

Một máy chủ phổ thông có 256 đến 512 GB RAM. Hai hàng cuối không vừa, kể cả sau khi nén. Trong khi đó 3,2 TB trên NVMe chỉ là một ổ, và mỗi GB rẻ hơn RAM vài chục lần (ước tính).

Vậy phải đưa một phần chỉ mục xuống đĩa. Câu hỏi là phần nào, và mỗi truy vấn trả giá bao nhiêu. ((Một tỷ vector 768 chiều cần 3,2 TB, nén 8 bit vẫn 900 GB, vượt RAM một máy; trong khi đó chỉ là một ổ NVMe.))

## Thước đo: đếm số lượt chờ

Đĩa chậm hơn RAM bao nhiêu?

| Tầng | Một lần đọc ngẫu nhiên | Nguồn |
|---|---:|---|
| RAM | khoảng 130 ns | đo, chương 0 |
| NVMe, khối 4 KB | khoảng 80 µs | ước tính |
| Ổ đĩa cứng 7200 vòng/phút, khối 4 KB | khoảng 5,9 ms | đo, máy x86, dưới đây |
| Kho đối tượng (S3) | 10 đến 100 ms | ước tính |

NVMe chậm hơn RAM khoảng 600 lần **mỗi lần chờ**. Nhưng ổ NVMe xử lý được hàng trăm nghìn lần đọc mỗi giây khi các lệnh đọc được gửi song song. Gửi 1 lệnh hay 50 lệnh cùng lúc thì thời gian chờ gần như nhau.

Chương 2 đã gặp đúng tính chất này ở RAM: đọc nối đuôi (phải có kết quả lần trước mới biết địa chỉ lần sau) chậm hơn đọc biết trước địa chỉ hơn 30 lần. Trên đĩa, quy luật giữ nguyên, hằng số lớn hơn 600 lần. Từ đó có thước đo cho cả chương:

```
thời gian chờ của một truy vấn  ≈  số lượt chờ  ×  độ trễ một lượt
```

Một **lượt chờ** là một lần phải đợi dữ liệu về rồi mới biết đọc gì tiếp. Trong một lượt, gửi bao nhiêu lệnh đọc cũng được. ((Ý giá trị nhất chương: thời gian chờ bằng số lượt chờ nhân độ trễ một lượt; gửi 1 hay 50 lệnh đọc trong một lượt tốn gần như nhau.))

Câu "trong một lượt, gửi bao nhiêu lệnh đọc cũng được" là điều cả chương dựa vào, nên lab đo nó trực tiếp. Một op là: gửi cùng lúc `W` lệnh đọc 4 KB ở vị trí ngẫu nhiên trong file (mỗi lệnh một goroutine, để nhân hệ điều hành thấy cả `W` lệnh đang chờ), rồi đợi cho tới khi lệnh cuối cùng về. Thời gian một lượt chờ, micrô giây, theo `W`:

**Trên x86 (i7-11700, Linux, ổ đĩa cứng).**

| Bản | Variant | 1 | 4 | 16 | 64 | Dao động |
|---|---|---:|---:|---:|---:|---:|
| go | direct | 5881 | 17946 | 62100 | 183761 | 43.1% |

Một lần đọc ngẫu nhiên mất 5,9 ms, khoảng 45.000 lần một lần đọc RAM. Ở 7200 vòng/phút, đĩa quay một vòng trong 8,3 ms, nên riêng chờ đĩa quay tới đúng chỗ đã trung bình 4,2 ms; phần còn lại là dịch đầu đọc, vốn ngắn vì file 516 MB chỉ chiếm một dải hẹp của ổ 1 TB.

Với ổ đĩa cứng, câu "gửi 1 hay 50 lệnh tốn gần như nhau" chỉ đúng một phần. Chi phí cho mỗi lần đọc có giảm: 5,9 ms khi `W = 1`, 4,5 ms khi `W = 4`, 3,9 ms khi `W = 16`, 2,9 ms khi `W = 64`. Nhưng bản thân lượt chờ dài ra gần theo `W`: 64 lệnh mất 184 ms, 31 lần một lệnh. Lý do nằm ở cơ khí. Ổ đĩa cứng có một cụm đầu đọc duy nhất, nên tại mỗi thời điểm nó chỉ đọc được một chỗ; nhận nhiều lệnh cùng lúc chỉ cho phép nó (và bộ lập lịch của nhân) sắp lại thứ tự để quãng dịch đầu đọc và quãng chờ quay ngắn hơn, tiết kiệm được khoảng một nửa ở `W = 64`. Một ổ NVMe thì khác về bản chất: bên trong có nhiều kênh và nhiều chip nhớ phục vụ các lệnh đọc thật sự song song, nên ở đó lượt chờ gần như không dài ra theo `W` cho tới khi chạm giới hạn băng thông. Lab chưa đo điều này trên NVMe, và tôi không đưa con số NVMe nào thay cho số đo; các phép tính dưới đây vẫn dùng 80 µs ước tính. ((Trên ổ đĩa cứng gửi 64 lệnh đọc cùng lúc chỉ rẻ hơn mỗi lệnh khoảng một nửa, lượt chờ vẫn dài gấp 31 lần; mô hình một lượt chờ cho nhiều lệnh đọc là tính chất của NVMe, không phải của mọi loại đĩa.))

Áp vào HNSW của chương 4: một truy vấn là khoảng 100 vòng mở rộng nối đuôi, chạm khoảng 1.500 vector.

```
trong RAM:   100 lượt × 0,13 µs ≈ 13 µs    (cả truy vấn đo được 80 µs)
trên đĩa:    100 lượt × 80 µs   ≈ 8 ms     nếu mỗi vòng đọc song song được
```

Độ trễ một lượt là của phần cứng, không sửa được. Mọi lời giải trong chương chỉ kéo ba cần gạt:

1. **Giữ đúng thứ trong RAM**, để phần lớn các bước không phải xuống đĩa.
2. **Giảm số lượt chờ đĩa.**
3. **Mỗi lượt mang về nhiều nhất có thể**: gửi nhiều lệnh đọc cùng lúc, và mỗi khối đọc lên chứa đúng thứ cần. Đĩa chỉ đọc theo khối 4 KB; cần 512 byte vẫn phải đọc cả khối.

## Nấc 1: tìm hai giai đoạn

Chương 5 đã làm xong nấc này. Mã nén đủ tốt để tìm đúng vùng, không đủ tốt để xếp hạng; vậy dùng mã để tìm, dùng vector gốc để xếp hạng.

```
            RAM                                   NVMe
  ┌──────────────────────┐            ┌──────────────────────────┐
  │ cạnh của đồ thị      │            │ vector gốc float32       │
  │ mã nén của mọi vector│            │                          │
  └──────────┬───────────┘            └────────────▲─────────────┘
             │                                     │
   1. duyệt đồ thị trên mã nén                     │
      → 80 ứng viên                                │
             │                                     │
   2. đọc vector gốc của 80 ứng viên ──────────────┘
      tính khoảng cách chính xác → top 10
```

Chấm theo thước đo: giai đoạn 1 không chạm đĩa. Giai đoạn 2 cần 80 lần đọc, nhưng cả 80 địa chỉ biết trước nên gửi cùng lúc: **một lượt chờ, khoảng 0,1 ms**. Đây là bài `gather` của chương 2 ở tầng đĩa. ((80 địa chỉ ứng viên biết trước nên gửi cùng lúc: chấm lại trên đĩa chỉ tốn một lượt chờ, khoảng 0,1 ms.))

Lab đo đúng giai đoạn 2 này với vector gốc trên đĩa: mỗi truy vấn rút 80 id ngẫu nhiên, đọc vector `float32` đầy đủ của chúng, tính khoảng cách chính xác. Bản `ram` có sẵn vector trong RAM. Bản `direct-serial` đọc 80 lần bằng `O_DIRECT`, lần sau chờ lần trước xong, tức 80 lượt chờ. Bản `direct-parallel` gửi cả 80 lệnh cùng lúc, tức một lượt chờ theo đúng sơ đồ trên. Mỗi lần đọc lấy 8 KB, hai khối, vì một bản ghi 516 byte có thể nằm vắt qua ranh giới khối. Thời gian một truy vấn, micrô giây, và hệ số so với `direct-serial`:

**Trên x86 (i7-11700, Linux, ổ đĩa cứng).**

| Bản | Variant | 80 | Dao động |
|---|---|---:|---:|
| go | ram | 15.2 | 6.5% |
| go | direct-serial | 512391 | 5.5% |
| go | direct-parallel | 243247 | 13.6% |

| Bản | Variant | 80 |
|---|---|---:|
| go | ram | 33645.90× |
| go | direct-serial | 1.00× |
| go | direct-parallel | 2.11× |

Phần tính toán gần như không có giá: 80 khoảng cách trong RAM mất 15 µs. Đọc nối đuôi từ ổ đĩa cứng mất 512 ms, 6,4 ms mỗi lần đọc, khớp với một lượt chờ đo ở trên. Gửi cùng lúc thì còn 243 ms, nhanh hơn 2,1 lần, khớp với chi phí khoảng 2,9 ms mỗi lần đọc khi có 64 lệnh đang chờ. Hướng của kết luận giữ nguyên: biết trước 80 địa chỉ thì gửi cùng lúc, và chỉ riêng việc đó đã cắt nửa thời gian. Nhưng độ lớn thì không: trên ổ đĩa cứng, "một lượt chờ" cho 80 lệnh đọc là 243 ms chứ không phải 0,1 ms, chậm hơn cả truy vấn nấc 2 xấu nhất mà chương ước tính cho NVMe. Hệ số 2,1 lần đo được ở đây đánh giá thấp cái NVMe mang lại: ổ đĩa cứng chỉ có một cụm đầu đọc nên chỉ lợi được nhờ sắp lại thứ tự, còn NVMe phục vụ song song thật nên khoảng cách giữa đọc nối đuôi và đọc cùng lúc trên NVMe sẽ lớn hơn nhiều. Tôi chưa đo được con số đó.

Nén mạnh hơn thì RAM nhẹ hơn, và bước chấm lại gánh nhiều hơn:

| Cách nén | Byte mỗi vector 768 chiều | Nén |
|---|---:|---:|
| `float32` | 3.072 | 1× |
| 8 bit (chương 5) | 768 | 4× |
| Lượng tử hóa tích (PQ), 96 đoạn | 96 | 32× |
| Nhị phân, 1 bit mỗi chiều | 96 | 32× |

**Chỗ gãy:** cạnh không nén được. Một tỷ nút là 132 GB cạnh, cộng 96 GB mã PQ, vẫn hơn 200 GB RAM. Muốn đi tiếp thì chính đồ thị phải xuống đĩa. ((Nén chỉ thu nhỏ vector; cạnh không nén được, một tỷ nút vẫn 132 GB cạnh, nên đồ thị cũng phải xuống đĩa.))

## Nấc 2: `mmap` cả chỉ mục lên NVMe

Cách ít công nhất: chương 8 đã `mmap` được file chỉ mục, vậy cứ đặt file lên NVMe và để hệ điều hành giữ trang nào hay dùng trong RAM. Không đổi dòng code nào.

Cách này chạy tốt khi phần đồ thị mà truy vấn hay chạm tới vừa RAM. Khi không vừa, hiệu năng không giảm dần mà sụp, vì một lý do chính:

**Lỗi trang là một lượt chờ, và nó không song song được.** Ở chương 4, mỗi vòng mở rộng gọi prefetch cho khoảng 15 vector láng giềng để chúng về cùng lúc. Nhưng prefetch của CPU chỉ kéo dữ liệu từ RAM vào cache. Gặp trang chưa có trong RAM, luồng dừng hẳn cho tới khi đĩa trả trang đó về, rồi mới chạm tới vector kế tiếp và dừng lần nữa. 15 lần đọc lẽ ra chung một lượt thành 15 lượt: ((Lỗi trang chặn luồng và prefetch của CPU không với tới đĩa, nên mmap biến mỗi lần đọc thành một lượt chờ, xấu nhất 120 ms.))

```
kỳ vọng:   100 lượt × 80 µs   ≈ 8 ms
thực tế:   1.500 lượt × 80 µs ≈ 120 ms    (trường hợp xấu nhất: không trang nào có sẵn)
```

Hai lý do phụ làm tình hình tệ thêm. Vector và cạnh của một nút nằm ở hai phần khác nhau của file, nên một nút tốn hai trang, mỗi trang 4 KB để lấy vài trăm byte. Và hệ điều hành không biết trang nào quan trọng: nó đọc trước các trang kế bên (vô ích với đồ thị), và có thể bỏ cả trang chứa điểm vào mà mọi truy vấn đều cần.

Mỗi lý do có một cách vá:

| Vấn đề | Cách vá |
|---|---|
| Lỗi trang nối đuôi | báo trước cả 15 trang bằng `madvise(MADV_WILLNEED)`, hoặc tự đọc không đồng bộ |
| Một nút hai trang | đặt vector và cạnh của nút cạnh nhau (bước 7 chương 4) |
| Trang toàn nút không liên quan | đánh số lại để các nút láng giềng nằm cùng trang |
| Đọc trước vô ích | `madvise(MADV_RANDOM)` |
| Nút nóng bị bỏ | ghim tầng trên và vùng quanh điểm vào trong RAM |

Hai dòng của bảng này, dòng đầu và dòng đọc trước, đo được bằng chính bài chấm lại 80 ứng viên ở nấc 1, chỉ đổi cách lấy vector: ánh xạ file bằng `mmap`, bỏ file khỏi bộ đệm của hệ điều hành trước mỗi truy vấn, rồi chạm vào 80 bản ghi. Bản `mmap-cold` để mọi thứ mặc định. Bản `mmap-random` thêm `madvise(MADV_RANDOM)` để tắt đọc trước. Bản `mmap-willneed` giữ `MADV_RANDOM` và trước khi chạm gọi `madvise(MADV_WILLNEED)` cho trang của cả 80 bản ghi, tức báo trước như dòng đầu của bảng. Thời gian một truy vấn, micrô giây, đặt cạnh hai bản `O_DIRECT` để so:

**Trên x86 (i7-11700, Linux, ổ đĩa cứng).**

| Bản | Variant | 80 | Dao động |
|---|---|---:|---:|
| go | direct-serial | 512391 | 5.5% |
| go | direct-parallel | 243247 | 13.6% |
| go | mmap-cold | 2748723 | 4.8% |
| go | mmap-random | 526820 | 13.2% |
| go | mmap-willneed | 252494 | 10.5% |

| Bản | Variant | 80 |
|---|---|---:|
| go | direct-serial | 1.00× |
| go | direct-parallel | 2.11× |
| go | mmap-cold | 0.19× |
| go | mmap-random | 0.97× |
| go | mmap-willneed | 2.03× |

Ba bản `mmap` đọc theo đúng thứ tự của lập luận trên. Để mặc định, `mmap` chậm nhất: 2,75 giây cho 80 vector, chậm hơn 5,4 lần so với tự đọc nối đuôi, khoảng 34 ms mỗi lần chạm. Thứ làm nó chậm là đọc trước: mỗi lỗi trang kéo về cả một vùng quanh trang cần, vô ích với truy cập ngẫu nhiên. Trên máy này ổ đĩa đặt cửa sổ đọc trước 8 MB (`read_ahead_kb = 8192`), nên đó là lời giải thích hợp lý nhất cho 34 ms, dù tôi không đo lượng byte thực sự được đọc. Tắt đọc trước bằng `MADV_RANDOM` đưa nó về 527 ms, ngang bản đọc nối đuôi (0,97 lần): mỗi lỗi trang thành đúng một lần đọc, và vì lỗi trang chặn luồng, 80 lần đọc thành 80 lượt chờ, đúng như câu "lỗi trang là một lượt chờ, và nó không song song được". Báo trước cả 80 trang bằng `MADV_WILLNEED` cho nhân gửi hết các lệnh đọc trước lỗi trang đầu tiên, và thời gian xuống 252 ms, ngang bản gửi cùng lúc bằng `O_DIRECT` (2,03 so với 2,11 lần). Nói cách khác, hai dòng vá đó đưa `mmap` về đúng hai mốc của việc tự đọc: tắt đọc trước thì bằng đọc nối đuôi, báo trước thì bằng đọc cùng lúc. Trên NVMe khoảng cách giữa hai mốc đó sẽ lớn hơn nhiều, như đã nói ở nấc 1; ổ đĩa cứng chỉ cho thấy chiều của nó. ((Đo trên ổ đĩa cứng: mmap mặc định chậm hơn tự đọc nối đuôi hơn 5 lần vì đọc trước; MADV_RANDOM đưa về ngang đọc nối đuôi, MADV_WILLNEED đưa về ngang đọc cùng lúc.))

**Chỗ gãy:** vá hết bảng này thì thứ thu được không còn là HNSW chạy trên `mmap`. Nó là một chỉ mục thiết kế riêng cho đĩa. Nấc 3 làm việc đó từ đầu. ((mmap chỉ tốt khi phần hay dùng vừa RAM; vá hết các lỗi của nó thì thu được một chỉ mục thiết kế riêng cho đĩa.))

## Nấc 3: DiskANN

DiskANN (Microsoft Research, 2019) nhắm tới một tỷ vector trên một máy 64 GB RAM và một ổ SSD, với độ trễ vài mili giây ở recall trên 95% (theo bài báo như tôi nhớ; hãy đối chiếu bản gốc).

Nó là bốn quyết định, mỗi quyết định kéo một cần gạt.

### 1. Một nút, một khối (cần gạt 3)

```
một khối 4 KB trên đĩa
┌──────────────────────────┬─────────────────────────────┬─────────┐
│ vector float32 đầy đủ    │ danh sách id láng giềng     │ (trống) │
└──────────────────────────┴─────────────────────────────┴─────────┘
```

Một lần đọc mang về cả vector để chấm điểm lẫn cạnh để đi tiếp. ((Vector và cạnh chung một khối 4 KB: một lần đọc đủ để vừa chấm điểm vừa đi tiếp.)) Nút `i` nằm ở vị trí `i × kích thước bản ghi`, không cần bảng tra (chỉ số thay con trỏ, chương 8).

### 2. Mã nén trong RAM để chọn đường (cần gạt 1)

Mở rộng một nút cho ra vài chục láng giềng. Muốn biết nên đi tiếp láng giềng nào thì cần khoảng cách tới từng láng giềng. Đọc đĩa cho từng láng giềng là quay lại nấc 2.

DiskANN giữ mã PQ của **mọi** vector trong RAM (một tỷ vector × 32 byte = 32 GB). Khoảng cách tới láng giềng tính trên mã, không chạm đĩa. Chỉ nút nào **được chọn để mở rộng** mới tốn một lần đọc. ((Mã PQ của mọi vector nằm trong RAM, 32 GB cho một tỷ, để chọn đường không chạm đĩa; chỉ nút được mở rộng mới tốn một lần đọc.))

So với nấc 1, vai trò đảo lại:

| | Nấc 1 | DiskANN |
|---|---|---|
| Trong RAM | cạnh + mã nén | chỉ mã nén |
| Trên đĩa | vector gốc | cạnh + vector gốc, chung một khối |
| RAM cho 1 tỷ × 128 chiều | 132 + 32 = 164 GB | 32 GB |

### 3. Mở rộng nhiều nút mỗi lượt (cần gạt 3)

HNSW mỗi vòng mở rộng một nút tốt nhất. DiskANN mỗi vòng lấy `W` ứng viên tốt nhất (thường 4 đến 8) và gửi `W` lệnh đọc cùng lúc. Một lượt chờ, `W` nút. ((Tìm theo chùm gửi W lệnh đọc cùng lúc, mở rộng W nút trong một lượt chờ thay vì một nút.)) Gọi là tìm theo chùm (beam search).

```
ứng viên ← {điểm vào}
lặp cho tới khi không còn ứng viên chưa đọc:
    gửi cùng lúc W lệnh đọc cho W ứng viên tốt nhất chưa đọc    ← một lượt chờ
    với mỗi nút đọc được:
        ghi lại khoảng cách chính xác (vector đầy đủ nằm ngay trong khối)
        chấm các láng giềng của nó bằng mã PQ trong RAM, thêm vào ứng viên
    giữ L ứng viên tốt nhất                                     ← L đóng vai efSearch
trả về top-k theo khoảng cách chính xác
```

Chú ý dòng "ghi lại khoảng cách chính xác": bước chấm lại của nấc 1 ở đây không tốn thêm lần đọc nào.

### 4. Đồ thị ít bước hơn: Vamana (cần gạt 2)

Chương 4 chọn láng giềng bằng quy tắc: bỏ ứng viên `c` nếu đã có láng giềng `s` gần `c` hơn. Quy tắc này cắt mạnh, cạnh còn lại đều ngắn, nên HNSW cần các tầng trên để đi xa.

Đồ thị Vamana của DiskANN chỉ có một tầng, và nới quy tắc bằng một hệ số `α` (thường 1,2):

```
HNSW:     bỏ c nếu      d(s, c) < d(p, c)
Vamana:   bỏ c nếu  α · d(s, c) ≤ d(p, c)
```

Với `α > 1`, `s` phải gần `c` hơn hẳn mới đủ lý do bỏ `c`. Nhiều cạnh dài được giữ lại, mỗi bước đi xa hơn, tới đích trong ít bước hơn. Cái giá là mỗi nút nhiều cạnh hơn (64 đến 128, so với 32 của lab). Trong RAM đó là lãng phí. Trên đĩa thì cạnh nằm trong khối 4 KB vốn còn trống, còn mỗi bước tiết kiệm được là 80 µs. ((Hệ số α giữ cạnh dài để tới đích ít bước hơn; thêm cạnh lãng phí trong RAM nhưng trên đĩa nằm gọn trong khối vốn còn trống.))

Phần đồ thị quanh điểm vào, nơi mọi truy vấn đều đi qua, được nạp sẵn vào RAM. Nó đóng vai các tầng trên của HNSW.

### Kết quả và cái giá

Ước tính với `L = 100`, `W = 4`: khoảng 100 nút được mở rộng, một phần đã có trong RAM, còn lại khoảng 20 lượt chờ, tức **khoảng 2 ms** mỗi truy vấn.

Cái giá: chậm hơn HNSW trong RAM vài chục lần (mili giây thay vì micrô giây), và khó cập nhật vì đồ thị trên đĩa không sửa tại chỗ được dễ dàng. Bản mở rộng FreshDiskANN giải quyết bằng cách giữ dữ liệu mới trong một chỉ mục nhỏ trong RAM và định kỳ gộp xuống đĩa (theo hiểu biết của tôi). Ý tưởng đó sẽ gặp lại ở nấc 5.

### Bốn cách trên một bảng

Ước tính cho một tỷ vector 128 chiều:

| | RAM cần | Lượt chờ đĩa mỗi truy vấn | Độ trễ cỡ |
|---|---:|---:|---:|
| HNSW trong RAM | 644 GB | 0 | 0,1 ms |
| Nấc 1: hai giai đoạn (PQ 32 byte) | 164 GB | 1 | 0,2 ms |
| Nấc 2: `mmap`, trường hợp xấu nhất | tùy ý | tới 1.500 | tới 120 ms |
| Nấc 3: DiskANN | 32 GB | khoảng 20 | 2 ms |

Còn một họ chỉ mục khác cho đĩa: phân cụm (IVF trên đĩa, SPANN). Tâm cụm nằm trong RAM, mỗi cụm là một khối liền trên đĩa; truy vấn chọn vài cụm gần nhất rồi đọc cả cụm. Một lượt chờ, nhưng đọc nhiều byte hơn DiskANN cho cùng recall.

## Nấc 4: chia ra nhiều máy

Một máy có trần về dung lượng đĩa và số truy vấn mỗi giây. Vượt trần đó thì chia dữ liệu thành các mảnh, mỗi máy giữ một mảnh:

```
                  truy vấn, cần top 10
                          │
                    ┌─────▼─────┐
                    │ điều phối │        gửi cho mọi mảnh cùng lúc
                    └─┬───┬───┬─┘
              ┌───────┘   │   └───────┐
         ┌────▼───┐   ┌───▼────┐  ┌───▼────┐
         │ mảnh 1 │   │ mảnh 2 │  │ mảnh 3 │    mỗi mảnh tự tìm top 10 của nó
         └────┬───┘   └───┬────┘  └───┬────┘
              └───────┐   │   ┌───────┘
                    gộp 30 kết quả, lấy 10
```

Kết quả đúng vì mỗi phần tử của top 10 toàn cục chắc chắn nằm trong top 10 của mảnh chứa nó.

Truy vấn phải chờ mảnh chậm nhất. Với 100 mảnh, nếu mỗi mảnh có 1% khả năng trả lời chậm thì 63% truy vấn gặp ít nhất một mảnh chậm (`1 − 0,99¹⁰⁰`). Trường hợp hiếm của từng máy thành trường hợp thường của cả hệ thống. ((Truy vấn chờ mảnh chậm nhất: 100 mảnh, mỗi mảnh 1% chậm, thì 63% truy vấn gặp ít nhất một mảnh chậm.))

**Chỗ gãy:** trong kiến trúc này, mỗi máy vừa giữ dữ liệu trên đĩa của nó, vừa tính toán trên dữ liệu đó. Hai việc dính vào nhau gây ra ba vấn đề:

1. **Thêm máy là phải chuyển dữ liệu.** Hàng trăm GB chép qua mạng trong lúc vẫn phục vụ.
2. **Tính toán và lưu trữ phải tăng cùng nhau.** Cần gấp đôi số truy vấn mỗi giây thì phải nhân đôi cả dữ liệu, dù dung lượng đã đủ.
3. **Ghi và đọc tranh nhau.** Dựng chỉ mục (185 giây cho một triệu vector ở chương 4) ăn CPU của truy vấn trên cùng máy.

## Nấc 5: tách tính toán khỏi lưu trữ

Lời giải gói trong một câu: **dữ liệu nằm ở một kho chung, không thuộc về máy nào; các máy tính toán chỉ giữ bản sao tạm.**

Phần này lấy Milvus 2.x làm ví dụ, theo hiểu biết của tôi. Tên thành phần thay đổi giữa các phiên bản; ý tưởng thì ổn định.

### Hình dung: một thư viện

| Trong thư viện | Trong Milvus | Trong lab |
|---|---|---|
| Kho sách dưới hầm: rẻ, rộng vô hạn, lấy chậm. Mọi sách đều có ở đây. | kho đối tượng (S3, MinIO) | file snapshot của chương 8 |
| Sổ nhập kho: mọi thay đổi ghi một dòng, theo thứ tự, trước khi làm gì khác | nhật ký (Kafka, Pulsar) | nhật ký ghi nối, chương 8 để dành |
| Thủ thư đóng thùng: gom sách mới thành thùng, đưa xuống kho | node dữ liệu | `SaveSnapshot` |
| Thủ thư làm mục lục cho từng thùng | node dựng chỉ mục | dựng HNSW, chương 4 |
| Bàn đọc: mượn vài thùng kèm mục lục lên bàn, trả lời bạn đọc | node truy vấn | `OpenSnapshot` rồi tìm |
| Quầy lễ tân: nhận câu hỏi, chia cho các bàn, gộp trả lời | proxy | server RESP, chương 7 |
| Ban quản lý: biết thùng nào đang ở bàn nào | bộ điều phối + etcd | không có |

Điểm mấu chốt nằm ở bàn đọc. Bàn đọc không sở hữu sách. Thêm bàn thì mượn thêm bản sao từ kho. Bàn đổ thì bàn khác mượn lại đúng những thùng đó. Kho không cần biết có bao nhiêu bàn. ((Node truy vấn không sở hữu dữ liệu, chỉ giữ bản sao tạm từ kho chung: thêm máy hay thay máy chết chỉ là tải lại segment.))

### Đơn vị: segment

"Thùng sách" là **segment**: một lô vector cỡ vài trăm MB đến 1 GB. Segment có hai trạng thái:

- **Đang lớn**: nhận dữ liệu mới, nằm trong RAM, tìm bằng brute-force. Nhỏ nên vẫn nhanh.
- **Đã đóng**: đủ lớn thì đóng lại và **không bao giờ đổi nữa**. Được dựng chỉ mục, rồi cả hai nằm trong kho.

Bất biến là tính chất làm cả kiến trúc chạy được. File không đổi thì sao chép và cache thoải mái, không lo lệch nhau. Chỉ mục dựng một lần là xong, khi tìm không cần khóa (toàn bộ độ khó của chương 6 biến mất). Và nó hợp với DiskANN, vốn khó cập nhật. ((Segment đã đóng là bất biến: sao chép và cache thoải mái, chỉ mục dựng một lần, tìm không cần khóa.))

Xóa một vector trong segment đã đóng: ghi một dòng "id này đã xóa" vào nhật ký; node truy vấn lọc id đó khỏi kết quả (chính là byte cờ mà chương 8 để dành). Định kỳ, hệ thống gộp vài segment thành segment mới không còn các dòng đã xóa.

### Đường đi của dữ liệu

```
  GHI                                              ĐỌC

  client                                           client
    │                                                │
    ▼                                                ▼
  proxy ──1──► nhật ký ──────3──────┐              proxy   ◄── gộp top-k
                 │                  │                │
                 2                  ▼                ▼
                 ▼            ┌──────────────────────────────┐
           node dữ liệu       │ node truy vấn × N            │
                 │            │  · segment đang lớn (RAM)    │
                 4            │  · segment đã đóng + chỉ mục │
                 ▼            └──────────────▲───────────────┘
  ┌────────────────────────────┐             │
  │ kho đối tượng (S3)         │──────6──────┘
  │ segment + chỉ mục          │
  └────────▲───────────────────┘
           5   (lấy segment, trả chỉ mục)
  node dựng chỉ mục
```

1. Proxy ghi lệnh vào nhật ký. Từ lúc này dữ liệu đã bền; client nhận trả lời.
2. Node dữ liệu đọc nhật ký, gom thành segment.
3. Node truy vấn cũng đọc nhật ký, thêm vào segment đang lớn của nó. Vector tìm được sau chưa tới một giây, không cần chờ các bước sau.
4. Segment đủ lớn thì đóng, ghi xuống kho.
5. Node dựng chỉ mục lấy segment từ kho, dựng chỉ mục, ghi chỉ mục xuống kho.
6. Node truy vấn tải segment đã đóng kèm chỉ mục, thay cho bản đang lớn tương ứng.

Đường đọc là nấc 4, với segment đóng vai mảnh: proxy gửi truy vấn cho các node truy vấn, mỗi node tìm trên các segment nó giữ, proxy gộp kết quả.

### Ba vấn đề của nấc 4, giải thế nào

| Vấn đề | Lời giải |
|---|---|
| Thêm máy phải chuyển dữ liệu | Node truy vấn mới tự tải segment từ kho. Không máy nào chép cho máy nào. |
| Tính toán và lưu trữ tăng cùng nhau | Nhiều truy vấn hơn: thêm node truy vấn. Nhiều dữ liệu hơn: kho tự lớn. Hai trục độc lập. |
| Ghi và đọc tranh nhau | Dựng chỉ mục chạy trên node riêng, bật lên khi cần rồi tắt. |

Thêm một lợi ích: node truy vấn chết không mất gì, vì nó chưa từng giữ bản duy nhất của thứ gì.

### Các nấc trước nằm ở đâu

Chúng không bị thay thế. Chúng nằm bên trong node truy vấn: mỗi segment đã đóng là một chỉ mục trên một máy, và chọn được một trong các cách đã học (theo hiểu biết của tôi, Milvus hỗ trợ cả bốn): HNSW trong RAM, chỉ mục nén có chấm lại (nấc 1), `mmap` (nấc 2), DiskANN trên NVMe của node (nấc 3).

Kho đối tượng chỉ là thêm một tầng dưới đáy của cùng một tháp:

```
  nhanh, đắt, nhỏ
  ┌──────────────────────────┐
  │ cache CPU    ~1-10 ns    │  chương 0, 1, 2
  ├──────────────────────────┤
  │ RAM          ~130 ns     │  HNSW, mã nén, nút nóng
  ├──────────────────────────┤
  │ NVMe         ~80 µs      │  DiskANN, vector gốc để chấm lại
  ├──────────────────────────┤
  │ S3           ~10-100 ms  │  bản gốc của mọi segment và chỉ mục
  └──────────────────────────┘
  chậm, rẻ, lớn
```

Ở ranh giới nào câu hỏi cũng là một: thứ gì đủ nóng để đáng giữ ở tầng trên, và làm sao để mỗi lượt chờ tầng dưới mang về nhiều thứ hữu ích nhất. Chương 2 trả lời cho cache và RAM. DiskANN trả lời cho RAM và NVMe. Milvus trả lời cho NVMe và S3.

### Cái giá

- **Dữ liệu mới tới chậm một nhịp.** Lệnh ghi phải đi qua nhật ký mới tới node truy vấn. Milvus cho mỗi truy vấn chọn: chờ node truy vấn theo kịp mọi lệnh ghi trước đó (chậm hơn, luôn thấy dữ liệu mới nhất), hoặc không chờ (nhanh hơn, có thể thiếu vài giây gần nhất).
- **Khởi động lạnh.** Node truy vấn mới phải tải hàng chục GB từ kho trước khi phục vụ được.
- **Nhiều thành phần.** Kho đối tượng, nhật ký, etcd, và bốn loại node, mỗi thứ phải vận hành và giám sát. Kiến trúc này mua khả năng co giãn và chịu lỗi; nó không làm một truy vấn nhanh hơn. Với vài chục triệu vector, một tiến trình trên một máy rẻ hơn và nhanh hơn. ((Tách tính toán và lưu trữ mua co giãn và chịu lỗi, không làm truy vấn nhanh hơn; vài chục triệu vector thì một máy vẫn tốt hơn.))

## Chọn nấc nào

Ước tính thô cho vector 768 chiều, máy 256 GB RAM:

| Số vector | Lời giải đầu tiên nên thử | Độ trễ cỡ |
|---|---|---|
| tới 50 triệu | HNSW trong RAM, nén 8 bit nếu cần | dưới 1 ms |
| tới vài trăm triệu | nấc 1: mã PQ và cạnh trong RAM, vector gốc trên NVMe | khoảng 1 ms |
| tới vài tỷ | nấc 3: DiskANN | vài ms |
| nhiều hơn, hoặc cần co giãn và chịu lỗi | nấc 4, 5: nhiều máy, mỗi máy dùng một trong các cách trên | vài ms đến vài chục ms |

Nấc 2 không có hàng riêng. `mmap` là lựa chọn tốt khi phần hay dùng vừa RAM dù cả chỉ mục không vừa, và là lựa chọn tệ trong trường hợp ngược lại.

## Tóm tắt: kỹ thuật và tác động

Ra khỏi RAM thì thứ cần đếm là số lượt chờ, không phải số byte. Mỗi nấc giảm số lượt hoặc làm mỗi lượt mang về nhiều hơn. Khi một máy không đủ thì chia ra nhiều máy, và chịu thêm chuyện độ trễ đuôi.

| Kỹ thuật | Tác động |
|---|---|
| Tìm hai giai đoạn, chấm lại trên đĩa | 80 lệnh đọc trong một lượt chờ, khoảng 0,1 ms |
| mmap cả chỉ mục lên NVMe | Mỗi lần đọc là một lượt chờ, xấu nhất 120 ms; chỉ tốt khi phần hay dùng vừa RAM |
| Một nút một khối 4 KB | Một lần đọc vừa chấm điểm vừa đi tiếp |
| Mã PQ trong RAM để chọn đường | 32 GB cho một tỷ vector; chỉ nút được mở rộng mới chạm đĩa |
| Tìm theo chùm W nút | W nút cho một lượt chờ |
| Vamana với hệ số α | Ít bước hơn; cạnh thừa nằm gọn trong khối còn trống |
| Chia mảnh | 100 mảnh mỗi mảnh 1% chậm thì 63% truy vấn bị chậm |
| Tách tính toán khỏi lưu trữ, segment bất biến | Co giãn và chịu lỗi, không làm truy vấn nhanh hơn |

Các con số NVMe trong bảng vẫn là ước tính. Phần đo được, trên ổ đĩa cứng của máy x86, xác nhận hình dạng của mô hình nhưng không xác nhận hằng số: một lần đọc ngẫu nhiên mất 5,9 ms; chấm lại 80 ứng viên mất 512 ms khi đọc nối đuôi và 243 ms khi gửi cùng lúc (2,1 lần, nhỏ hơn nhiều so với điều NVMe hứa vì ổ đĩa cứng chỉ có một cụm đầu đọc); `mmap` mặc định mất 2,75 giây, `MADV_RANDOM` đưa về ngang đọc nối đuôi, `MADV_WILLNEED` đưa về ngang đọc cùng lúc.

## Kiến thức đã dùng

| Kiến thức | Ở đâu trong chương |
|---|---|
| Ước tính bộ nhớ từ bố cục | bài toán |
| Thời gian chờ = số lượt × độ trễ một lượt | thước đo |
| Độ trễ khác băng thông song song | thước đo |
| Tìm hai giai đoạn | nấc 1 |
| Lỗi trang chặn luồng; prefetch của CPU không với tới đĩa | nấc 2 |
| `madvise`, đánh số lại nút, ghim trang | nấc 2 |
| Một nút một khối | nấc 3 |
| Chọn đường bằng mã nén trong RAM | nấc 3 |
| Tìm theo chùm | nấc 3 |
| Hệ số `α` của Vamana | nấc 3 |
| Chia mảnh, gộp kết quả, độ trễ đuôi | nấc 4 |
| Segment bất biến, xóa bằng đánh dấu, gộp segment | nấc 5 |
| Nhật ký là nơi dữ liệu trở nên bền | nấc 5 |
| Tách tính toán khỏi lưu trữ | nấc 5 |

## Tự kiểm tra

1. Tính lại bảng bộ nhớ cho 1 tỷ vector 1.536 chiều với `M = 32`. Sau khi lượng tử hóa nhị phân, phần nào lớn nhất?
2. Nấc 2 ước tính 120 ms cho trường hợp xấu nhất. Nêu hai lý do con số thật thường thấp hơn nhiều, và một tình huống nó gần đúng.
3. Vì sao DiskANN chấm láng giềng bằng mã PQ mà kết quả cuối vẫn chính xác như chấm bằng `float32`?
4. Với `L = 100`, ước tính số lượt chờ và số lần đọc của một truy vấn DiskANN khi `W = 1` và khi `W = 16`. Tăng `W` mãi thì cái gì thành giới hạn?
5. Trong quy tắc của Vamana, `α` rất lớn (chẳng hạn 10) thì đồ thị trông thế nào? Vì sao vẫn phải giới hạn số cạnh mỗi nút?
6. Hệ thống có 50 mảnh, mỗi mảnh có độ trễ trung vị 3 ms và p99 là 20 ms. Bao nhiêu phần trăm truy vấn mất ít nhất 20 ms? Nêu một cách giảm mà không làm mảnh nào nhanh hơn.
7. Segment đã đóng là bất biến. Viết các bước xử lý lệnh "cập nhật vector của id 42". Có lúc nào truy vấn thấy cả bản cũ lẫn bản mới không?
8. Thêm `madvise(MADV_WILLNEED)` cho các láng giềng vào vòng mở rộng của chương 4 khi nạp bằng `LoadMmap`, rồi đo sau khi xóa bộ đệm trang (câu 5 chương 8).

## Đọc gì tiếp

- Subramanya và cộng sự, "DiskANN: Fast Accurate Billion-point Nearest Neighbor Search on a Single Node", NeurIPS 2019. Phần Vamana đọc như phần chọn láng giềng của chương 4 thêm một hệ số.
- FreshDiskANN, cùng nhóm tác giả, cho việc cập nhật.
- SPANN (NeurIPS 2021) cho hướng phân cụm trên đĩa.
- Tài liệu kiến trúc của Milvus, và bài báo "Manu" (VLDB 2022) giải thích lý do của từng quyết định tách.
