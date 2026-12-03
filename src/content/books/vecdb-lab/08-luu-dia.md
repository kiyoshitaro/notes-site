---
title: "Chương 8: Lưu đĩa"
pubDate: "2026-11-26"
published: true
description: "Định dạng file trùng bố cục RAM, mmap, ghi an toàn và kiểm tra file khi đưa chỉ mục xuống đĩa."
useKatex: false
---

Mọi thứ đến giờ sống trong RAM. Tắt tiến trình là mất hết, và dựng lại chỉ mục một triệu vector mất 185 giây trên một nhân (chương 4).
Chương này đưa chỉ mục xuống đĩa và đưa nó trở lại, với hai yêu cầu: khởi động phải nhanh, và một sự cố giữa chừng không được làm hỏng dữ liệu đã có.

Kết quả cuối chương, cho chỉ mục một triệu vector SIFT (624 MB trên đĩa):

| Cách đưa chỉ mục trở lại bộ nhớ | Thời gian | Bộ nhớ trên heap của Go |
|---|---:|---:|
| Dựng lại từ vector | 185 giây | 622 MB |
| Giải mã từng giá trị từ file | 395 ms | hơn 1 GB lúc nạp |
| Đọc thẳng byte vào mảng | 109 ms | 623 MB |
| Ánh xạ file vào bộ nhớ | 0,66 ms | gần bằng 0 |

Code: `lab/04-hnsw/go/hnsw/snapshot.go`, `lab/08-persist/`.
Chạy lại: `go run ./bench/runner run --chapter 08 --runs 5`.

| Mục | Giá trị |
|---|---|
| CPU | Apple M3 Ultra |
| OS | Darwin 25.5.0 arm64 |
| clang | Apple clang version 21.0.0 (clang-2100.1.1.101) |
| go | go version go1.26.5 darwin/arm64 |
| rustc | rustc 1.96.0 (ac68faa20 2026-05-25) (Homebrew) |
| ngày đo | 2026-11-25 |

Chương này còn được đo lại trên một máy x86 chạy Linux, build với `-march=native` và `GOAMD64=v3`:

| Mục | Giá trị |
|---|---|
| CPU | 11th Gen Intel(R) Core(TM) i7-11700 @ 2.50GHz |
| OS | Linux 7.0.0-43-generic x86_64 |
| clang | clang version 23.1.7 |
| go | go version go1.26.10 linux/amd64 |
| rustc | rustc 1.100.1 (20ddd0171 2026-11-25) |
| ngày đo | 2026-12-03 |

Điểm khác quan trọng nhất của máy này với chương này không nằm ở CPU mà ở ổ lưu trữ: hệ thống file nằm trên một **ổ đĩa cứng quay 7200 vòng/phút** (Seagate ST1000DM010, SATA), không phải SSD như máy M3. Mọi con số x86 dưới đây chạm tới đĩa thật đều là số của ổ đĩa cứng. Máy là máy bàn có giao diện đồ họa đang chạy và bộ điều tốc CPU ở chế độ tiết kiệm điện, nên cột dao động có thể lớn hơn.

## Định dạng file

Quyết định quan trọng nhất của chương nằm ở đây, trước khi viết dòng code nào: **file trên đĩa có đúng bố cục của chỉ mục trong RAM.**

```
tiêu đề                      một khối
vector     n × dim float32   bắt đầu ở bội của 64 KB
cạnh tầng 0   n × 33 uint32
cạnh tầng trên        uint32
vị trí cạnh tầng trên n uint32
tầng của mỗi nút      n uint8
cờ của mỗi nút        n uint8   để dành
```

Mỗi phần là đúng một mảng của `Graph` ở chương 4, ghi ra nguyên trạng. ((Ý giá trị nhất chương: file trên đĩa trùng bố cục RAM nên nạp không cần giải mã, chỉ cần đọc thẳng hoặc ánh xạ; mở 624 MB còn 0,66 ms.))

Điều này khả thi nhờ các quyết định của những chương trước, vốn được đưa ra vì lý do khác:

- **Mảng phẳng** (chương 2, chương 4 bước 1): mỗi thành phần của chỉ mục là một khối byte liền nhau.
- **Chỉ số thay con trỏ** (chương 2 bước 5, chương 4 bước 1): một con trỏ là một địa chỉ bộ nhớ, vô nghĩa sau khi tiến trình khởi động lại. Một số thứ tự thì luôn đúng. Bản sách giáo khoa của chương 4, với các nút trỏ vào nhau, không thể ghi ra đĩa mà không qua một bước chuyển đổi. ((Chỉ số thay con trỏ là điều kiện để ghi thẳng ra đĩa: số thứ tự vẫn đúng sau khi khởi động lại, địa chỉ thì không.))

Ba chi tiết của định dạng:

**Tiêu đề có số hiệu nhận dạng, số phiên bản và mã kiểm tra.** Tám byte đầu là chuỗi `VECDBSN1`, để không nhầm với file khác. Số phiên bản để bản code sau này nhận ra file cũ. Mã CRC32 phủ toàn bộ tiêu đề, để một tiêu đề hỏng bị phát hiện trước khi các con số trong nó được dùng làm kích thước và vị trí. ((Kiểm CRC tiêu đề trước khi tin các con số trong đó, vì chúng sẽ thành kích thước và vị trí trong bộ nhớ.))

**Mỗi phần bắt đầu ở bội của 64 KB.** Bộ nhớ ảo làm việc theo trang (16 KB trên máy này, 4 KB trên đa số máy x86). 64 KB là bội của mọi kích thước trang thông dụng, nên mỗi phần có thể được ánh xạ nguyên vẹn. Bước 3 cần điều này. ((Căn mỗi phần theo 64 KB, bội của mọi cỡ trang thông dụng, để mmap được từng phần nguyên vẹn.))

**Mỗi nút có sẵn một byte cờ.** Hiện tất cả bằng 0. Bit đầu tiên được dành cho đánh dấu đã xóa, để khi thêm tính năng xóa thì không phải đổi định dạng. ((Dành sẵn một byte cờ mỗi nút: thêm tính năng xóa sau này mà không phải đổi định dạng file.))

File không lưu những gì dựng lại được ngay: ngữ cảnh tìm kiếm, khóa của từng nút.

## Nạp lại

Một op là: mở file cho tới lúc sẵn sàng trả lời truy vấn, rồi đóng. Thời gian tính bằng mili giây.

| Bản | Variant | 1000000 | Dao động |
|---|---|---:|---:|
| go | decode | 395 | 96.3% |
| go | read | 109 | 14.9% |
| go | mmap | 0.66 | 1.6% |

| Bản | Variant | 1000000 |
|---|---|---:|
| go | decode | 1.00× |
| go | read | 3.64× |
| go | mmap | 596.26× |

Bộ nhớ heap của Go tăng thêm sau khi nạp, MB:

| Bản | Variant | 1000000 |
|---|---|---:|
| go | decode | 1247 |
| go | read | 623 |
| go | mmap | 0 |

Thời gian của 1.000 truy vấn đầu tiên ngay sau khi mở, mili giây:

| Bản | Variant | 1000000 |
|---|---|---:|
| go | decode | 83 |
| go | read | 81.6 |
| go | mmap | 125 |

Thời gian của 1.000 truy vấn kế tiếp:

| Bản | Variant | 1000000 |
|---|---|---:|
| go | decode | 83.5 |
| go | read | 80.5 |
| go | mmap | 82.2 |

Cả ba cách cho recall 0,973, bằng đúng chỉ mục gốc. Bộ test đòi hỏi mạnh hơn: chỉ mục nạp lại phải trả về đúng cùng danh sách id với chỉ mục trước khi lưu.

**Trên x86 (i7-11700, Linux).** Thời gian mở, mili giây, và hệ số so với bản giải mã:

| Bản | Variant | 1000000 | Dao động |
|---|---|---:|---:|
| go | decode | 382 | 39.9% |
| go | read | 79.5 | 2.3% |
| go | mmap | 0.66 | 2.6% |

| Bản | Variant | 1000000 |
|---|---|---:|
| go | decode | 1.00× |
| go | read | 4.80× |
| go | mmap | 578.07× |

Thời gian của 1.000 truy vấn đầu tiên ngay sau khi mở, và của 1.000 truy vấn kế tiếp, mili giây:

| Bản | Variant | đầu tiên | kế tiếp |
|---|---|---:|---:|
| go | decode | 136 | 129 |
| go | read | 134 | 131 |
| go | mmap | 125 | 120 |

Bộ nhớ heap tăng thêm giống hệt máy M3 (1247, 623 và 0 MB), recall vẫn 0,973 cho cả ba cách. Thứ tự và cỡ của ba cách nạp giữ nguyên: mmap vẫn mở 624 MB trong 0,66 ms, đúng bằng số của M3, vì việc của nó chỉ là kiểm tra tiêu đề và ghi bảng trang. Dù file nằm trên ổ đĩa cứng, bản `read` lại nhanh hơn M3 (79,5 so với 109 ms, khoảng 7,8 GB mỗi giây): file vừa được ghi nên nằm trọn trong bộ đệm của hệ điều hành, và đây vẫn là tốc độ chép bộ nhớ chứ không phải tốc độ đĩa; đọc thật từ ổ đĩa cứng với tốc độ tuần tự cỡ 100 đến 200 MB mỗi giây sẽ mất vài giây.

Chỗ khác với M3 là 1.000 truy vấn đầu tiên. Bản mmap không còn chậm hơn hai bản kia: 125 ms so với 120 ms lúc nóng, chênh 5 ms thay vì 43 ms. Truy vấn trên máy này chậm hơn M3 nói chung (khoảng 130 ms cho 1.000 truy vấn so với 82 ms), nên lỗi trang chiếm phần nhỏ hơn. Một lý do có thể khác là Linux, khi xử lý một lỗi trang của file đã có trong bộ đệm, nối luôn một nhóm trang láng giềng cũng đã có sẵn (fault-around, mặc định 64 KB), nên số lần lỗi trang ít hơn số trang được chạm; tôi không đo riêng điều này. Chênh lệch giữa mmap và hai bản kia ở 1.000 truy vấn kế tiếp (120 so với 129 và 131 ms) nhỏ cỡ độ nhiễu của một máy bàn, tôi không coi nó là kết luận.

### Bước 0: không lưu gì

Giữ file vector, dựng lại chỉ mục mỗi lần khởi động: 185 giây. Đây là điều mà một DB không có cơ chế lưu chỉ mục phải làm.

### Bước 1: giải mã từng giá trị (395 ms)

```go
binary.Read(r, binary.LittleEndian, g.vecs)
```

Cách tự nhiên với thư viện chuẩn: đọc file, chuyển từng nhóm 4 byte thành một số. 395 ms cho 624 MB, nhanh hơn dựng lại gần 500 lần.

Số đo của bản này dao động rất mạnh giữa các lần chạy. `binary.Read` đọc file vào một bộ đệm tạm rồi mới giải mã sang mảng đích, nên trong lúc nạp có hai bản của dữ liệu trên heap (hơn 1 GB), và thời gian phụ thuộc vào lúc GC chen vào.

### Bước 2: đọc thẳng vào mảng (109 ms)

Vì file có đúng bố cục của mảng trong RAM, không có gì để giải mã. Cấp phát mảng, rồi bảo hệ điều hành đọc file thẳng vào vùng nhớ của mảng đó:

```go
g.vecs = make([]float32, size/4)
io.ReadFull(file, bytesOf(g.vecs))     // bytesOf: nhìn mảng float32 như mảng byte
```

**109 ms, nhanh hơn 3,6 lần**, và chỉ còn một bản dữ liệu trên heap. 624 MB trong 109 ms là khoảng 5,7 GB mỗi giây: đây là tốc độ chép bộ nhớ, vì file vừa được ghi nên còn nằm trong bộ đệm của hệ điều hành. ((Bố cục trùng RAM nên không có gì để giải mã: đọc thẳng byte vào mảng, nhanh 3,6 lần và chỉ còn một bản trên heap.))

### Bước 3: ánh xạ file (0,66 ms)

Bước 2 vẫn chép 624 MB, từ bộ đệm của hệ điều hành sang heap của Go. Bước cuối bỏ luôn việc chép:

```go
data, _ := syscall.Mmap(fd, 0, size, syscall.PROT_READ, syscall.MAP_SHARED)
g.vecs = viewOf[float32](data[off : off+size])
```

`mmap` không đọc gì cả. Nó chỉ ghi vào bảng trang của tiến trình rằng dải địa chỉ này ứng với file kia. Các mảng của `Graph` trỏ vào dải địa chỉ đó. Lần đầu code chạm vào một trang, CPU báo lỗi trang, hệ điều hành nối trang đó với dữ liệu tương ứng của file, rồi code chạy tiếp như không có gì xảy ra.

**0,66 ms để mở một chỉ mục 624 MB.** Nhanh hơn bước 2 hơn 160 lần, và nhanh hơn dựng lại khoảng 280.000 lần. Phần lớn 0,66 ms đó là bước kiểm tra tính hợp lệ, mô tả ở dưới. ((mmap không chép gì, chỉ ghi bảng trang: mở 624 MB trong 0,66 ms, nhanh hơn đọc thẳng hơn 160 lần.))

Ba hệ quả, hai tốt một xấu:

**Chi phí được trả dần.** 1.000 truy vấn đầu tiên sau khi mở mất 125 ms, so với 82 ms khi đã nóng. Phần chênh 43 ms là lỗi trang: mỗi trang được chạm lần đầu tốn thêm một chút. Các cách nạp khác trả toàn bộ chi phí trước; cách này chỉ trả cho những trang thật sự được dùng. ((mmap trả chi phí dần qua lỗi trang và chỉ trả cho trang thật sự dùng: 1.000 truy vấn đầu chậm thêm 43 ms.))

**Heap của Go gần như trống.** Bộ nhớ ánh xạ thuộc về hệ điều hành. GC không biết đến nó, không quét nó, không tính nó vào ngưỡng kích hoạt (chương 2 bước 5). Khi máy thiếu RAM, hệ điều hành tự bỏ bớt những trang ít dùng mà không cần tiến trình làm gì, vì nó luôn đọc lại được từ file. Đây là cơ chế cho phép vector gốc "nằm trên đĩa" như chương 5 đã hứa: chúng được ánh xạ, và chỉ những trang được chấm lại mới chiếm RAM. Nhiều tiến trình ánh xạ cùng một file thì dùng chung một bản trong RAM. ((Bộ nhớ ánh xạ nằm ngoài heap: GC không quét, hệ điều hành tự bỏ trang ít dùng, nhiều tiến trình dùng chung một bản.))

**Độ trễ khó đoán hơn.** Một truy vấn chạm vào trang chưa có trong RAM phải chờ đĩa. Phép đo ở đây không cho thấy điều đó, vì file vừa được ghi nên toàn bộ còn trong bộ đệm của hệ điều hành; lỗi trang chỉ tốn việc nối trang, không tốn việc đọc đĩa. Sau khi khởi động lại máy, các truy vấn đầu tiên sẽ chậm hơn nhiều. Tôi không đo được trường hợp đó vì xóa bộ đệm của hệ điều hành cần quyền quản trị. ((Cái giá của mmap: truy vấn chạm trang chưa có trong RAM phải chờ đĩa, nên độ trễ khó đoán khi khởi động lạnh.))

Trên Linux thì bỏ một file khỏi bộ đệm không cần quyền quản trị (`posix_fadvise` với `POSIX_FADV_DONTNEED`), và chương 10 dùng đúng cách đó để đo một phần của trường hợp này trên máy x86: chạm 80 vector ngẫu nhiên của một file ánh xạ vừa bị bỏ khỏi bộ đệm. Trên ổ đĩa cứng của máy đó, mỗi lỗi trang lạnh tốn khoảng 6,6 ms khi đã tắt đọc trước, và khoảng 34 ms với chế độ đọc trước mặc định. Đó là chi phí của một lần chạm lạnh, không phải phép đo 1.000 truy vấn đầu tiên sau khởi động mà câu 5 cuối chương đề nghị; phép đo đó vẫn chưa làm.

Chỉ mục nạp theo cách này chỉ đọc. Bản ánh xạ dùng `PROT_READ`, nên một lệnh ghi vào đó sẽ làm sập tiến trình; hàm chèn kiểm tra trước và từ chối bằng một thông báo rõ ràng. Cho phép ghi tiếp sau khi nạp là việc của `vecdb`.

## Ghi an toàn

Thời gian lưu chỉ mục một triệu vector, mili giây:

| Bản | Variant | 1000000 | Dao động |
|---|---|---:|---:|
| go | plain | 125 | 231.1% |
| go | durable | 155 | 16.6% |

Cách tự nhiên để lưu là mở file đích và ghi vào đó. Nếu tiến trình chết giữa chừng, file đích chứa một nửa dữ liệu mới: bản cũ đã mất, bản mới chưa xong. Một lần lưu thất bại phá luôn bản lưu thành công trước đó.

`SaveSnapshot` làm bốn bước:

```go
f, _ := os.Create(path + ".tmp")     // 1. ghi mọi thứ vào file tạm bên cạnh file đích
...
f.Sync()                             // 2. ép dữ liệu xuống đĩa
os.Rename(path+".tmp", path)         // 3. đổi tên đè lên file đích
dir.Sync()                           // 4. ép thư mục xuống đĩa
```

**Bước 1 và 3: file đích không bao giờ ở trạng thái dở dang.** Hệ thống file bảo đảm thao tác đổi tên là nguyên tử: tại mọi thời điểm, tên file đích trỏ tới hoặc toàn bộ bản cũ, hoặc toàn bộ bản mới. Tiến trình chết ở bất cứ đâu trong bước 1 thì file đích vẫn là bản cũ nguyên vẹn. Bộ test dựng tình huống lưu thất bại và kiểm tra rằng file cũ không đổi một byte. ((Ghi vào file tạm rồi đổi tên nguyên tử: file đích luôn là trọn bản cũ hoặc trọn bản mới, không bao giờ dở dang.))

**Bước 2: dữ liệu thật sự nằm trên đĩa.** Lệnh ghi file chỉ đưa dữ liệu vào bộ đệm của hệ điều hành; nó được đẩy xuống đĩa sau, lúc hệ điều hành thấy tiện. Nếu mất điện trước lúc đó, bước 3 đã đổi tên một file mà nội dung chưa tới đĩa. `Sync` chờ cho tới khi dữ liệu nằm trên thiết bị lưu trữ.

**Bước 4: chính việc đổi tên cũng phải tới đĩa.** Đổi tên là một thay đổi trong thư mục, và thay đổi đó cũng nằm trong bộ đệm. ((Phải Sync cả file lẫn thư mục: thiếu một trong hai thì mất điện có thể mất dữ liệu hoặc mất chính lần đổi tên.))

Bản `plain` bỏ bước 2 và 4, bản `durable` làm đủ. Trên máy này chênh lệch nhỏ (125 so với 155 ms) vì ổ SSD đủ nhanh để ghi 624 MB trong chừng ấy thời gian, và số đo của bản `plain` dao động rất mạnh giữa các lần chạy. Trên ổ chậm hơn, bước 2 có thể tốn hàng giây.

**Trên x86 (i7-11700, Linux, ổ đĩa cứng).** Máy x86 là đúng trường hợp "ổ chậm hơn" đó:

| Bản | Variant | 1000000 | Dao động |
|---|---|---:|---:|
| go | plain | 4870 | 25.8% |
| go | durable | 4767 | 12.4% |

Lưu 624 MB mất gần 5 giây, khoảng 130 MB mỗi giây, đúng cỡ tốc độ ghi tuần tự của một ổ đĩa cứng 7200 vòng/phút, và chậm hơn máy M3 khoảng 30 đến 40 lần. Điều bất ngờ là bản `plain`, vốn không gọi `Sync`, cũng chậm như bản `durable` (hệ số 1,02 lần nghiêng về `durable`, nằm trong độ dao động), trong khi trên lý thuyết nó chỉ phải chép dữ liệu vào bộ đệm của hệ điều hành rồi trả về. Tôi không tách riêng nguyên nhân. Hai cơ chế đã biết của Linux đủ để giải thích: khi dữ liệu chưa ghi xuống đĩa vượt một ngưỡng, Linux bắt chính tiến trình đang ghi phải chờ đĩa xả bớt, và phép đo lưu liên tiếp nhiều lần, mỗi lần 624 MB, nhanh hơn ổ đĩa cứng xả được; thêm vào đó ext4 tự bắt đầu ghi xuống đĩa khi một file được đổi tên đè lên file cũ, đúng bước 3. Hệ quả thực tế: trên ổ chậm, bỏ `Sync` không mua được tốc độ cho những lần lưu dồn dập, nên cái giá của bản an toàn gần như bằng không. ((Trên ổ đĩa cứng, lưu 624 MB mất gần 5 giây dù có Sync hay không, vì đĩa không xả kịp và tiến trình ghi bị bắt chờ; bỏ Sync không còn rẻ hơn.))

Bản `plain` vẫn an toàn nếu tiến trình chết; nó chỉ không an toàn nếu cả máy mất điện. Chọn bản nào tùy vào việc dữ liệu có dựng lại được từ nguồn khác không. Với semantic cache, mất bản lưu cuối chỉ là mất cache. ((Bỏ Sync vẫn an toàn khi tiến trình chết, chỉ hở khi mất điện; chọn theo việc dữ liệu có dựng lại được từ nguồn khác không.))

Trong lúc lưu, chỉ mục không được thay đổi. Chương này lưu một chỉ mục đang đứng yên; lưu trong lúc vẫn nhận lệnh ghi là việc của `vecdb`.

## Không tin file

File trên đĩa là đầu vào từ bên ngoài, giống dữ liệu mạng ở chương 7: nó có thể bị cắt cụt, bị ghi đè, hoặc không phải file của mình. Và với `mmap`, các con số trong file trở thành kích thước mảng và vị trí trong bộ nhớ mà không qua bước chuyển đổi nào. ((Coi file như đầu vào bên ngoài: kiểm kích thước và biên từng phần trước khi ánh xạ, vì số trong file thành địa chỉ bộ nhớ.))

`OpenSnapshot` kiểm tra trước khi dùng:

- Số hiệu nhận dạng, số phiên bản, mã CRC của tiêu đề.
- Các tham số nằm trong khoảng hợp lý.
- Mỗi phần có đúng kích thước mà số nút và số chiều quy định, nằm trọn trong file, và không chồng lên phần trước.
- Vị trí cạnh tầng trên của mỗi nút nằm trong mảng cạnh.

Bộ test nạp bảy loại file hỏng (rỗng, sai số hiệu, sai phiên bản, lật một bit trong tiêu đề, cắt cụt, ...) bằng cả ba cách nạp, và đòi mỗi trường hợp trả về lỗi chứ không sập.

**Thứ không được kiểm tra: nội dung của các mảng.** Một id láng giềng bị hỏng thành số lớn hơn số nút vẫn lọt qua. Kiểm tra điều đó đòi đọc toàn bộ file, tức là bỏ mất lợi thế mở trong chưa tới một mili giây. Thay vào đó, hậu quả được chặn ở chỗ dùng: các kernel assembly của chương 2 kiểm tra mọi id trước khi tính địa chỉ, và code Go kiểm tra biên của mảng. Một id hỏng gây ra lỗi có thông báo, không gây đọc bậy bộ nhớ. Đây là lý do các bước kiểm tra đó được giữ lại dù chúng tốn vài nanô giây. ((Không kiểm nội dung mảng để giữ mở dưới 1 ms; id hỏng bị chặn tại chỗ dùng bằng kiểm biên trong kernel và Go.))

Một hệ thống cần chắc hơn có thể thêm mã kiểm tra cho từng phần và một lệnh kiểm tra chạy theo yêu cầu.

## Hệ thống thật làm thế nào

- **Redis** lưu snapshot (RDB) bằng cách tách ra một tiến trình con. Tiến trình con thấy bộ nhớ đúng như tại thời điểm tách, nhờ cơ chế chép khi ghi của hệ điều hành, và ghi nó ra file tạm rồi đổi tên, đúng trình tự của mục ghi an toàn. Trong lúc đó tiến trình chính vẫn nhận lệnh. Redis còn có nhật ký ghi nối (AOF) cho những ai không chấp nhận mất dữ liệu giữa hai snapshot.
- **hnswlib** lưu bằng cách ghi nguyên các khối nhớ của nó ra file và nạp bằng cách đọc lại vào bộ nhớ đã cấp phát, tương ứng với bước 2.
- **Faiss** có tùy chọn nạp chỉ mục bằng ánh xạ file cho một số loại chỉ mục.
- **Qdrant** cho chọn lưu vector và chỉ mục trong RAM hoặc trong file ánh xạ, theo từng collection, để đánh đổi giữa tốc độ và RAM.

Các mô tả trên là theo hiểu biết của tôi; hãy đối chiếu tài liệu của từng hệ thống.

## Chưa làm

- **Ghi tiếp sau khi nạp.** Cần ánh xạ cho phép ghi, và chỗ trống cho các nút mới.
- **Lưu trong lúc đang ghi.** Cần một bản nhìn nhất quán của chỉ mục, bằng cách tách tiến trình như Redis hoặc bằng cách khóa.
- **Lưu từng thay đổi.** Snapshot mất mọi thay đổi kể từ lần lưu cuối. Nhật ký ghi nối sửa điều đó, đổi lại mỗi lệnh ghi phải chờ đĩa.
- **Đo khởi động lạnh thật sự**, khi file chưa nằm trong bộ đệm của hệ điều hành. Chương 10 đã đo chi phí một lần chạm lạnh trên ổ đĩa cứng của máy x86, nhưng chưa đo 1.000 truy vấn đầu tiên của một chỉ mục mở lạnh.

## Tóm tắt: kỹ thuật và tác động

Vì các chương trước đã dùng id thay con trỏ và khối phẳng, file trên đĩa có thể giữ nguyên bố cục trong RAM. Nạp lại vì thế không còn là giải mã mà chỉ là đọc thẳng hoặc ánh xạ. Phần còn lại của chương là ghi sao cho không bao giờ dở dang, và đọc sao cho không tin file.

| Kỹ thuật | Tác động |
|---|---|
| Giải mã từng giá trị | 395 ms, mốc ban đầu |
| Đọc thẳng vào mảng | 109 ms, nhanh 3,6 lần |
| mmap | 0,66 ms để mở 624 MB; 1.000 truy vấn đầu chậm thêm 43 ms vì lỗi trang |
| Căn từng phần theo 64 KB, CRC tiêu đề, byte cờ dự phòng | mmap được từng phần, không tin số hỏng, mở rộng định dạng sau này |
| File tạm, đổi tên nguyên tử, Sync file và thư mục | Không bao giờ có file dở dang, kể cả khi mất điện |
| Kiểm biên tại chỗ dùng thay vì quét nội dung | Giữ thời gian mở dưới 1 ms mà id hỏng vẫn bị chặn |

Trên máy x86 các kết luận về nạp lại giữ nguyên (giải mã 382 ms, đọc thẳng 79,5 ms, mmap 0,66 ms), còn phần chậm thêm của 1.000 truy vấn đầu sau mmap gần như biến mất (5 ms). Điều đổi hẳn là chi phí lưu: trên ổ đĩa cứng, lưu 624 MB mất gần 5 giây, và bỏ `Sync` không làm nó nhanh hơn.

## Kiến thức đã dùng

| Kiến thức | Ở đâu trong chương |
|---|---|
| Định dạng file trùng bố cục bộ nhớ | định dạng file, bước 2, 3 |
| Chỉ số thay con trỏ làm dữ liệu ghi thẳng ra đĩa được | định dạng file |
| Căn theo trang | định dạng file |
| Số phiên bản và mã kiểm tra | định dạng file |
| Bộ đệm file của hệ điều hành | bước 2, ghi an toàn |
| Bộ nhớ ảo, `mmap`, lỗi trang, nạp lười | bước 3 |
| Bộ nhớ ngoài heap và GC | bước 3 |
| Ghi nguyên tử bằng file tạm và đổi tên | ghi an toàn |
| `fsync` cho file và cho thư mục | ghi an toàn |
| Kiểm tra đầu vào từ đĩa | không tin file |

## Tự kiểm tra

1. Vì sao bước 4 của ghi an toàn phải `Sync` thư mục chứ không phải file? Điều gì có thể xảy ra nếu bỏ nó và máy mất điện ngay sau bước 3?
2. Sau `OpenSnapshot` với `LoadMmap`, xóa file bằng `rm` trong lúc chỉ mục đang được dùng. Truy vấn có còn chạy không, vì sao? Nếu thay vì xóa, file bị cắt ngắn bằng `truncate` thì sao?
3. Thêm mã CRC32 cho từng phần vào tiêu đề, và một hàm `Verify` đọc toàn bộ file để kiểm tra. Nó mất bao lâu cho 624 MB?
4. Bản ánh xạ hiện dùng `MAP_SHARED` với `PROT_READ`. Đổi thành `MAP_PRIVATE` với `PROT_READ|PROT_WRITE`. Giờ ghi vào mảng thì chuyện gì xảy ra với file trên đĩa, và với RAM?
5. Viết chương trình đo 1.000 truy vấn đầu tiên sau khi ép hệ điều hành bỏ file khỏi bộ đệm (trên macOS: `sudo purge`). So với 125 ms ở trên.
6. Bản sách giáo khoa của chương 4 dùng con trỏ giữa các nút. Viết ra các bước cần làm để lưu nó xuống đĩa và nạp lại. Bước nào tốn thời gian nhất?
