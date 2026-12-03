---
title: "Chương 5: Lượng tử hóa"
pubDate: "2026-11-26"
published: true
description: "Lượng tử hóa 8 bit, SIMD số nguyên, tìm thô rồi chấm lại để giảm bộ nhớ của chỉ mục."
useKatex: false
---

Chương 4 dừng ở một giới hạn vật lý: duyệt đồ thị là chờ bộ nhớ, và chương 2 đã chỉ ra cách duy nhất để vượt trần băng thông là đọc ít byte hơn cho mỗi vector.
Còn một lý do nữa: trong 622 MB của chỉ mục một triệu vector SIFT, 488 MB là vector. Muốn chạy trên thiết bị ít RAM thì đây là chỗ phải cắt.

Lượng tử hóa vô hướng (scalar quantization) làm cả hai việc bằng một ý rất đơn giản: thay mỗi số `float32` 4 byte bằng một số nguyên 1 byte. ((Khi duyệt đồ thị đã chạm trần băng thông, cách duy nhất còn lại là đọc ít byte hơn cho mỗi vector.))

Kết quả cuối chương, ở `efSearch = 80`:

| | SIFT1M, 128 chiều | | 768 chiều, 100.000 vector | |
|---|---:|---:|---:|---:|
| | float32 | 8 bit + chấm lại | float32 | 8 bit + chấm lại |
| Bộ nhớ nóng | 622 MB | 256 MB | 306 MB | 87 MB |
| Một truy vấn | 80,8 µs | 67,3 µs | 96,0 µs | 69,3 µs |
| Recall@10 | 0,973 | 0,973 | 1,000 | 1,000 |

Code: `lab/04-hnsw/go/hnsw/sq8.go`, `lab/common/go/vek/u8_arm64.s`, `lab/05-quant/`.
Chạy lại: `go run ./bench/runner run --chapter 05`.

| Mục | Giá trị |
|---|---|
| CPU | Apple M3 Ultra |
| OS | Darwin 25.5.0 arm64 |
| clang | Apple clang version 21.0.0 (clang-2100.1.1.101) |
| go | go version go1.26.5 darwin/arm64 |
| rustc | rustc 1.96.0 (ac68faa20 2026-05-25) (Homebrew) |
| ngày đo | 2026-11-25 |

Chương này còn được đo lại trên một máy x86 chạy Linux, mọi bản C/C++ biên dịch với `-march=native`, Go với `GOAMD64=v3`:

| Mục | Giá trị |
|---|---|
| CPU | 11th Gen Intel(R) Core(TM) i7-11700 @ 2.50GHz |
| OS | Linux 7.0.0-43-generic x86_64 |
| clang | clang version 23.1.7 |
| go | go version go1.26.10 linux/amd64 |
| rustc | rustc 1.100.1 (20ddd0171 2026-11-25) |
| ngày đo | 2026-12-03 |

Máy này là máy bàn có giao diện đồ họa đang chạy và bộ điều tốc CPU ở chế độ powersave, nên cột dao động có thể lớn hơn. Kết luận lớn nhất từ máy này: trên SIFT, lượng tử hóa nhanh gần gấp đôi thay vì 1,24 lần, vì những lý do kể ở bước 3.

Đồ thị trong chương này là đồ thị của chương 4, dựng bằng vector `float32`. Chỉ có phép tìm kiếm thay đổi.

## Bước 0: bản tự nhiên

Bản `f32` là bản `final` của chương 4: duyệt đồ thị, tính khoảng cách trên vector `float32`.

## Bước 1: từ float32 sang một byte

Tìm giá trị nhỏ nhất và lớn nhất trong toàn bộ dữ liệu, chia đoạn đó thành 255 nấc, và thay mỗi số bằng số thứ tự của nấc gần nó nhất:

```go
// Scale = 255 / (max - min)
func (s *SQ8) Encode(v []float32, out []uint8) {
	out = out[:len(v)]
	for i, x := range v {
		c := (x-s.Min)*s.Scale + 0.5
		switch {
		case c <= 0:
			out[i] = 0
		case c >= 255:
			out[i] = 255
		default:
			out[i] = uint8(c)
		}
	}
}
```

Ba điều cần hiểu về đoạn code ngắn này.

**Sai số bị chặn.** Mỗi số lệch tối đa nửa nấc so với giá trị gốc. Bộ test kiểm tra đúng điều đó: giải mã mọi mã và so với số ban đầu.

**Một thang đo chung cho mọi chiều.** Có thể dùng thang riêng cho từng chiều để tận dụng 255 nấc tốt hơn. Nhưng khi đó một nấc ở chiều này dài khác một nấc ở chiều kia, và khoảng cách tính trên mã không còn tỉ lệ với khoảng cách thật. Với một thang chung, khoảng cách trên mã bằng khoảng cách thật nhân một hằng số, cộng sai số làm tròn. Thứ hạng, thứ duy nhất tìm kiếm cần, được giữ gần đúng. ((Dùng một thang đo chung cho mọi chiều: khoảng cách trên mã tỉ lệ với khoảng cách thật, nên thứ hạng được giữ.))

**Kẹp giá trị.** Vector truy vấn không nằm trong dữ liệu dùng để chọn thang đo, nên có thể có giá trị nằm ngoài. Nếu không kẹp về 0 và 255, phép ép kiểu sẽ quấn vòng và một giá trị hơi lớn hơn max thành một số nhỏ. ((Luôn kẹp giá trị khi mã hóa truy vấn: truy vấn có thể nằm ngoài khoảng min-max của dữ liệu.)) Bộ test có một trường hợp riêng cho việc này.

Vector truy vấn được mã hóa một lần ở đầu mỗi truy vấn, rồi mọi phép khoảng cách là giữa hai dãy byte.

## Bước 2: kernel cho số nguyên 8 bit

Khoảng cách giữa hai dãy byte vẫn là `Σ (a[i] − b[i])²`, nhưng trên số nguyên có ba lợi thế:

- Một thanh ghi NEON 128 bit chứa 16 byte, so với 4 số `float32`. Mỗi lệnh xử lý gấp 4 lần số phần tử.
- Một vector 128 chiều dài 128 byte, đúng bằng một dòng cache của máy này. Bản `float32` cần 4 dòng.
- Phép cộng số nguyên có tính kết hợp. Mọi rắc rối về thứ tự cộng của chương 1 biến mất, và kết quả chính xác tuyệt đối. ((Một byte mỗi chiều: thanh ghi chứa gấp 4 phần tử, vector 128 chiều vừa đúng một dòng cache, và tổng số nguyên chính xác tuyệt đối.)) Bộ test so từng kết quả bằng phép so sánh bằng, không cần dung sai.

Vòng lặp trong `lab/common/go/vek/u8_arm64.s`:

```
u8loop:
	VLD1.P 16(R5), [V4.B16]     // 16 byte của truy vấn
	VLD1.P 16(R14), [V5.B16]    // 16 byte của vector
	UABD16(5, 4, 4)             // |a - b| cho 16 byte; kết quả vừa một byte
	UMULL8(4, 4, 6)             // bình phương 8 byte thấp thành 8 số 16 bit
	UMULL28(4, 4, 7)            // bình phương 8 byte cao
	UADALP4(6, 0)               // cộng từng cặp số 16 bit vào 4 ô tích lũy 32 bit
	UADALP4(7, 1)
	SUBS   $16, R6, R6
	BGT    u8loop
```

Điều tinh tế ở đây là quản lý độ rộng của số để không bị tràn: ((Chuỗi uabd, umull, uadalp nới độ rộng từng bước 8 lên 16 lên 32 bit, vừa đủ để không tràn mà vẫn xử lý 16 byte mỗi lệnh.))

1. Hiệu của hai byte nằm trong −255 đến 255, không vừa một byte có dấu. Lệnh `uabd` lấy trị tuyệt đối của hiệu, nằm trong 0 đến 255, vừa một byte không dấu. Vì sau đó là bình phương nên dấu không quan trọng.
2. Bình phương của 255 là 65.025, vừa 16 bit. `umull` nhân hai byte ra kết quả 16 bit.
3. Cộng dồn nhiều số 16 bit sẽ tràn 16 bit, nên `uadalp` cộng từng cặp số 16 bit vào ô tích lũy 32 bit.

Cũng như ở chương 1, trình hợp ngữ của Go không có tên cho các lệnh này; chúng được phát ra bằng mã nhị phân, và `go tool objdump` đọc lại đúng là `VUABD`, `VUMULL`, `VUMULL2`, `VUADALP`.

Kernel này cũng gom id và prefetch như `L2Gather`, và với vector 128 chiều thì mỗi vector chỉ cần đúng một lệnh prefetch.

**Trên x86** kernel tương ứng là `lab/common/go/vek/u8_amd64.s`, viết bằng AVX2, và nó quản lý độ rộng theo một đường khác. AVX2 không có lệnh nào giống `uabd` rồi nhân nới rộng, nhưng có `vpmaddwd`: nhân từng cặp số 16 bit có dấu rồi cộng hai tích kề nhau thành một số 32 bit. Vì thế mỗi khối 16 byte đi qua bốn lệnh: `vpmovzxbw` nới 16 byte của mỗi vector thành 16 số 16 bit, `vpsubw` lấy hiệu (−255 đến 255, vừa 16 bit có dấu), `vpmaddwd` bình phương hiệu với chính nó và cộng từng cặp (2 × 65.025 vẫn vừa 32 bit), rồi `vpaddd` cộng vào ô tích lũy. Mỗi bước vẫn xử lý 16 phần tử như NEON, dù thanh ghi YMM rộng 256 bit, vì phần tử đã được nới lên 16 bit trước khi tính; vòng lặp xử lý hai khối mỗi lượt với hai ô tích lũy. Tổng vẫn chính xác tuyệt đối, và bộ test so bằng phép bằng như trên ARM. Khác biệt đáng kể với máy M3 nằm ở dòng cache: dòng của máy x86 dài 64 byte, nên một vector 128 chiều 8 bit chiếm 2 dòng và cần 2 lệnh prefetch, còn bản `float32` chiếm 8 dòng. Tỉ lệ 4 lần giữa hai bản vẫn giữ nguyên.

## Bước 3: duyệt đồ thị trên mã

Bản `sq8` chạy đúng thuật toán của chương 4, chỉ khác là mọi khoảng cách tính trên mã 8 bit.

### SIFT1M

Thời gian một truy vấn, micrô giây:

| Bản | Variant | 40 | 80 | 160 | 320 | Dao động |
|---|---|---:|---:|---:|---:|---:|
| go | f32 | 46.7 | 80.8 | 150 | 280 | 5.1% |
| go | sq8 | 36.5 | 64.9 | 120 | 229 | 4.6% |
| go | sq8-rescore | 37.5 | 67.3 | 127 | 243 | 5.0% |

| Bản | Variant | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|
| go | f32 | 1.00× | 1.00× | 1.00× | 1.00× |
| go | sq8 | 1.28× | 1.24× | 1.25× | 1.22× |
| go | sq8-rescore | 1.25× | 1.20× | 1.19× | 1.15× |

Recall@10:

| Bản | Variant | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|
| go | f32 | 0.917 | 0.973 | 0.993 | 0.998 |
| go | sq8 | 0.907 | 0.958 | 0.976 | 0.981 |
| go | sq8-rescore | 0.917 | 0.973 | 0.992 | 0.998 |

Bộ nhớ mà một truy vấn duyệt qua (mã hoặc vector, cộng với cạnh), MB:

| Bản | Variant | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|
| go | f32 | 622 | 622 | 622 | 622 |
| go | sq8 | 256 | 256 | 256 | 256 |
| go | sq8-rescore | 256 | 256 | 256 | 256 |

**Bộ nhớ: 622 → 256 MB.** Phần vector giảm đúng 4 lần, từ 488 xuống 122 MB. Phần cạnh (134 MB) không đổi, và giờ nó chiếm hơn nửa chỉ mục. Với vector ngắn như SIFT, sau khi lượng tử hóa thì cạnh mới là thứ đáng tối ưu tiếp.

**Tốc độ: nhanh hơn khoảng 1,24 lần.** Ít hơn nhiều so với con số 4 lần về byte. Lý do đã nêu ở cuối chương 4: thời gian của một truy vấn là 100 vòng mở rộng nối đuôi, mỗi vòng phải chờ bộ nhớ ít nhất một lượt. Vector nhỏ hơn làm mỗi lượt chờ nhẹ hơn, nhưng không bớt được số lượt. ((Giảm 4 lần byte chỉ cho nhanh 1,24 lần: độ trễ bị chi phối bởi số lượt chờ bộ nhớ nối đuôi, không phải dung lượng mỗi lượt.))

**Recall: giảm, và không lấy lại được bằng `efSearch`.** Ở `efSearch = 80`, recall giảm từ 0,973 xuống 0,958. Đáng chú ý hơn là cột cuối: bản `f32` đạt 0,998 ở `efSearch = 320`, còn bản `sq8` dừng ở 0,981. Tăng `efSearch` giúp tìm kiếm khảo sát rộng hơn, nhưng không giúp được khi hai ứng viên có khoảng cách thật khác nhau mà mã của chúng cho khoảng cách bằng nhau. Sai số đó nằm trong dữ liệu, không nằm trong việc tìm. ((Trần recall: sai số lượng tử nằm trong dữ liệu nên tăng efSearch không cứu được.))

**Trên x86 (i7-11700, Linux).** Thời gian một truy vấn, micrô giây, và tỉ lệ so với `f32`:

| Bản | Variant | 40 | 80 | 160 | 320 | Dao động |
|---|---|---:|---:|---:|---:|---:|
| go | f32 | 74.5 | 129 | 232 | 427 | 5.9% |
| go | sq8 | 37.4 | 66.4 | 124 | 235 | 4.7% |
| go | sq8-rescore | 41.2 | 74.2 | 138 | 264 | 1.7% |

| Bản | Variant | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|
| go | f32 | 1.00× | 1.00× | 1.00× | 1.00× |
| go | sq8 | 1.99× | 1.94× | 1.88× | 1.82× |
| go | sq8-rescore | 1.81× | 1.74× | 1.68× | 1.62× |

Recall và bộ nhớ nóng giống hệt bảng của M3 ở mọi ô (0,958 và 0,981 cho `sq8`, 256 MB), vì đồ thị và mã là một. Kết luận về tốc độ thì không giữ: trên x86, `sq8` nhanh hơn `f32` 1,82 đến 1,99 lần, gần gấp đôi, chứ không phải 1,24 lần. Nhìn hai cột `efSearch = 80` của hai máy sẽ thấy vì sao: `sq8` mất gần như cùng thời gian trên cả hai (66,4 so với 64,9 µs), còn `f32` trên x86 chậm hơn hẳn (129 so với 80,8 µs). Chương 4 đã cho thấy trên máy này prefetch che được ít thời gian chờ hơn trên M3, và một vector `float32` cần kéo 8 dòng 64 byte, trong khi mã 8 bit chỉ cần 2. Khi số lần đọc bộ nhớ đang bay là thứ khan hiếm, giảm số dòng mỗi vector giúp nhiều hơn so với trên M3, nơi số lượt chờ nối đuôi mới là giới hạn. Đó là cách đọc hợp với cả hai chương, chưa phải điều đã được đo trực tiếp. ((Trên x86 nén 4 lần cho nhanh gần gấp đôi chứ không chỉ 1,24 lần: bản float32 ở đó chờ bộ nhớ nhiều hơn, còn bản 8 bit chạy nhanh như trên M3.))

### Vector 768 chiều

100.000 vector 768 chiều phân cụm, sinh bằng `bench/synth`.

| Bản | Variant | 40 | 80 | 160 | 320 | Dao động |
|---|---|---:|---:|---:|---:|---:|
| go | f32 | 72.0 | 96.0 | 247 | 533 | 3.9% |
| go | sq8 | 37.5 | 54.1 | 131 | 283 | 2.6% |
| go | sq8-rescore | 45.1 | 69.3 | 163 | 348 | 3.1% |

| Bản | Variant | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|
| go | f32 | 1.00× | 1.00× | 1.00× | 1.00× |
| go | sq8 | 1.92× | 1.78× | 1.88× | 1.89× |
| go | sq8-rescore | 1.60× | 1.39× | 1.51× | 1.53× |

| Bản | Variant | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|
| go | f32 | 0.999 | 1 | 1 | 1 |
| go | sq8 | 0.941 | 0.942 | 0.942 | 0.942 |
| go | sq8-rescore | 0.999 | 1 | 1 | 1 |

| Bản | Variant | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|
| go | f32 | 306 | 306 | 306 | 306 |
| go | sq8 | 86.6 | 86.6 | 86.6 | 86.6 |
| go | sq8-rescore | 86.6 | 86.6 | 86.6 | 86.6 |

**Nhanh hơn 1,8 đến 1,9 lần, bộ nhớ nóng giảm 3,5 lần** (306 → 87 MB). Lợi ích lớn hơn hẳn so với SIFT, vì với vector dài, vector chiếm gần hết chỉ mục và gần hết thời gian. ((Lượng tử hóa đáng giá nhất khi vector dài: vector chiếm gần hết bộ nhớ và thời gian, nên lợi ích gần bằng tỉ lệ nén.)) Một vector 768 chiều co từ 24 dòng cache xuống 6.

**Recall kẹt ở 0,942 với mọi `efSearch`.** Đây là hiện tượng trần recall ở dạng rõ nhất. Dữ liệu này gồm các cụm chặt; mười điểm gần nhất của một truy vấn đều nằm trong cùng một cụm và cách truy vấn những khoảng gần bằng nhau. Sai số làm tròn của mã đủ lớn để xáo thứ tự giữa chúng, và không mức `efSearch` nào sửa được.

Dữ liệu tổng hợp này dễ cho việc tìm đúng cụm và khó cho việc xếp hạng trong cụm, nên nó phóng đại hiện tượng. Embedding thật thường nằm giữa hai bộ dữ liệu của chương này.

**Trên x86 (i7-11700, Linux).**

| Bản | Variant | 40 | 80 | 160 | 320 | Dao động |
|---|---|---:|---:|---:|---:|---:|
| go | f32 | 89.2 | 122 | 342 | 767 | 1.8% |
| go | sq8 | 47.2 | 66.4 | 175 | 387 | 7.7% |
| go | sq8-rescore | 58.7 | 88.7 | 226 | 498 | 1.3% |

| Bản | Variant | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|
| go | f32 | 1.00× | 1.00× | 1.00× | 1.00× |
| go | sq8 | 1.89× | 1.84× | 1.95× | 1.98× |
| go | sq8-rescore | 1.52× | 1.38× | 1.51× | 1.54× |

Ở 768 chiều hai máy đồng ý: `sq8` nhanh 1,84 đến 1,98 lần, gần như cùng khoảng 1,8 đến 1,9 lần của M3, recall cũng kẹt ở đúng 0,942 và bộ nhớ nóng vẫn 87 MB. Vector dài đã chiếm gần hết thời gian trên cả hai máy, nên lợi ích của nén ít phụ thuộc vào máy hơn. Thời gian tuyệt đối trên x86 chậm hơn M3 từ 1,2 đến 1,4 lần ở mọi bản. Bước nhảy lớn từ `efSearch = 80` lên 160 (122 lên 342 µs với `f32`) có cả trên M3 (96 lên 247 µs), nên nó thuộc về dữ liệu và đồ thị, không thuộc về máy.

## Bước 4: chấm lại

Mã 8 bit đủ tốt để tìm ra vùng lân cận đúng, nhưng không đủ tốt để xếp hạng chính xác bên trong vùng đó. Vậy thì chỉ dùng nó cho việc thứ nhất. ((Ý giá trị nhất chương: tìm thô trên mã nén, chấm lại bằng vector gốc cho vài chục ứng viên. Lấy lại toàn bộ recall với chi phí 2 đến 3 µs.))

Bản `sq8-rescore` duyệt đồ thị trên mã để lấy `efSearch` ứng viên, rồi tính lại khoảng cách chính xác bằng vector `float32` cho đúng những ứng viên đó, và chọn 10 kết quả từ đấy:

```go
// các ứng viên tốt nhất theo mã
ids := ...
vek.L2Gather(q, g.vecs, ids, exact, len(ids))     // khoảng cách thật, gọi trước tất cả
for i, id := range ids {
	c.tmp = append(c.tmp, cand{exact[i], id})
}
slices.SortFunc(c.tmp, byDist)
```

Danh sách ứng viên có sẵn từ đầu, nên toàn bộ vector cần đọc được gọi trước trong một lượt. ((Bước chấm lại biết trước mọi địa chỉ cần đọc, nên prefetch toàn bộ một lượt và giấu được độ trễ bộ nhớ.)) Đây là tình huống thuận lợi nhất cho prefetch, như bài `gather` của chương 2.

**Recall trở lại bằng bản `float32`** ở mọi điểm đo: 0,973 so với 0,973 ở `efSearch = 80` trên SIFT, và 1,000 trên dữ liệu 768 chiều.

**Chi phí:** 2 đến 3 µs mỗi truy vấn trên SIFT ở `efSearch = 80`. Trên dữ liệu 768 chiều đắt hơn (15 µs), vì mỗi vector chấm lại dài 3 KB. Bản có chấm lại vẫn nhanh hơn bản `float32` 1,2 lần trên SIFT và 1,4 đến 1,6 lần ở 768 chiều.

Trên x86 recall sau chấm lại cũng về đúng bằng bản `float32` (0,973 trên SIFT, 1,000 ở 768 chiều), nhưng bước chấm lại đắt hơn: khoảng 8 µs trên SIFT ở `efSearch = 80` (74,2 trừ 66,4) và 22 µs ở 768 chiều. Đây là đúng kiểu gọi trước cả lô mà chương 4 thấy kém hiệu quả trên máy này: 80 vector `float32` của SIFT là 640 dòng cache được gọi trước một lượt. Dù vậy, bản có chấm lại vẫn nhanh hơn bản `float32` 1,62 đến 1,81 lần trên SIFT, cao hơn hẳn trên M3, vì bản `float32` trên x86 chậm hơn nhiều.

Số ứng viên chấm lại ở đây bằng `efSearch`. Đó là lựa chọn an toàn; chấm lại ít hơn sẽ rẻ hơn và có thể vẫn đủ.

## Còn phải giữ vector gốc ở đâu

Chấm lại cần vector `float32`, nên chúng không biến mất. Nhưng vai trò của chúng đã khác:

- Mã và cạnh được đọc hàng nghìn lần mỗi truy vấn. Chúng phải nằm trong RAM.
- Vector gốc được đọc vài chục lần mỗi truy vấn, ở những vị trí biết trước. ((Tách nóng và nguội: mã và cạnh nằm trong RAM, vector gốc chỉ dùng để chấm lại có thể nằm trên đĩa qua mmap.)) Chúng có thể nằm trên đĩa, ánh xạ vào bộ nhớ bằng `mmap`, và để hệ điều hành giữ phần hay dùng trong RAM.

Vì thế bảng trên gọi 256 MB là "bộ nhớ nóng": đó là phần buộc phải nằm trong RAM. Chương 8 làm việc ánh xạ file.

Chương này cũng chưa lượng tử hóa lúc dựng đồ thị: đồ thị được dựng bằng vector `float32` đầy đủ. Dựng trên mã sẽ nhanh hơn và cho đồ thị kém hơn một chút; đó là một đánh đổi riêng mà chương này không đo.

## Hệ thống thật làm thế nào

- **Qdrant** có lượng tử hóa vô hướng 8 bit với đúng cấu trúc của chương này: mã nằm trong RAM, vector gốc có thể nằm trên đĩa, và có bước chấm lại bật tắt được. Nó cho chọn thang đo theo phân vị thay vì min và max, để vài giá trị ngoại lai không làm phí các nấc.
- **Faiss** có `ScalarQuantizer` với nhiều độ rộng (8 bit, 6 bit, 4 bit), có thể kết hợp với HNSW.
- **Lucene và Elasticsearch** có chỉ mục HNSW trên vector 8 bit.
- **Redis vector sets**: theo hiểu biết của tôi, lượng tử hóa 8 bit là mặc định khi thêm vector, với tùy chọn giữ nguyên `float32` hoặc nén xuống 1 bit.

Các mô tả trên là theo hiểu biết của tôi; hãy đối chiếu tài liệu của từng hệ thống.

Hai bước nén sâu hơn mà chương này không làm:

| Kỹ thuật | Nén | Ý tưởng |
|---|---|---|
| Lượng tử hóa nhị phân | 32 lần | mỗi chiều còn 1 bit; khoảng cách là số bit khác nhau, tính bằng lệnh đếm bit |
| Lượng tử hóa tích (PQ) | 16 đến 64 lần | cắt vector thành các đoạn, thay mỗi đoạn bằng số thứ tự của đoạn mẫu gần nhất trong một bảng học từ dữ liệu |

Cả hai mất nhiều recall hơn và phụ thuộc vào bước chấm lại nhiều hơn. Cấu trúc "tìm thô trên mã, chấm lại trên bản gốc" của bước 4 dùng được nguyên vẹn cho chúng. ((Nén càng sâu thì càng phụ thuộc bước chấm lại; khung tìm thô rồi chấm lại áp dụng chung cho SQ, nhị phân và PQ.))

## Tóm tắt: kỹ thuật và tác động

Đã chạm trần băng thông thì phải đọc ít byte hơn. Mã 8 bit làm được việc đó nhưng mất recall theo cách efSearch không bù được, nên mã chỉ dùng để tìm thô, còn vector gốc dùng để chấm lại.

| Kỹ thuật | Tác động |
|---|---|
| Lượng tử 8 bit với một thang đo chung | Phần vector giảm đúng 4 lần; thứ hạng được giữ gần đúng |
| Kernel SIMD số nguyên uabd, umull, uadalp | 16 phần tử mỗi lệnh, tổng chính xác tuyệt đối |
| Duyệt đồ thị trên mã | SIFT nhanh 1,24 lần, 768 chiều nhanh 1,8 đến 1,9 lần; recall SIFT từ 0,973 xuống 0,958, ở 768 chiều kẹt ở 0,942 với mọi efSearch |
| Chấm lại bằng float32 có prefetch | Recall về bằng bản float32 với chi phí 2 đến 3 µs trên SIFT |
| Tách nóng và nguội | Bộ nhớ nóng 622 xuống 256 MB trên SIFT, 306 xuống 87 MB ở 768 chiều; vector gốc có thể nằm trên đĩa |

Trên x86 (i7-11700), kernel 8 bit là AVX2 với `vpmaddwd`, recall và bộ nhớ giống hệt, kết quả ở 768 chiều gần như không đổi (nhanh 1,84 đến 1,98 lần), nhưng trên SIFT lượng tử hóa nhanh 1,82 đến 1,99 lần thay vì 1,24 lần, vì bản `float32` ở đó chờ bộ nhớ nhiều hơn hẳn; bước chấm lại tốn khoảng 8 µs thay vì 2 đến 3 µs.

## Kiến thức đã dùng

| Kiến thức | Ở đâu trong chương |
|---|---|
| Lượng tử hóa vô hướng, sai số bị chặn | bước 1 |
| Thang đo chung giữ thứ hạng | bước 1 |
| SIMD số nguyên, quản lý độ rộng để không tràn | bước 2 |
| Số phần tử mỗi thanh ghi và mỗi dòng cache | bước 2 |
| Nén bộ nhớ không tự động thành tăng tốc cùng tỉ lệ | bước 3 |
| Trần recall do sai số trong dữ liệu | bước 3 |
| Tìm thô rồi chấm lại | bước 4 |
| Dữ liệu nóng trong RAM, dữ liệu nguội trên đĩa | mục vector gốc |

## Tự kiểm tra

1. SIFT vốn là các số nguyên từ 0 đến khoảng 218. Vì sao lượng tử hóa nó về 0 đến 255 vẫn làm mất recall? Sửa `TrainSQ8` thế nào để không mất gì với riêng bộ dữ liệu này?
2. Thay thang đo min và max bằng phân vị 0,1% và 99,9%. Recall của bản `sq8` trên dữ liệu 768 chiều thay đổi thế nào?
3. Chấm lại `efSearch / 2` ứng viên thay vì `efSearch`. Recall và thời gian thay đổi bao nhiêu ở mỗi bộ dữ liệu?
4. Với một vector 768 chiều, tổng `Σ d²` trên mã có thể lớn tới bao nhiêu? Nó có vừa `uint32` không? Vừa `float32` mà không mất độ chính xác không?
5. Viết kernel khoảng cách cho lượng tử hóa nhị phân: phép XOR rồi đếm bit. Lệnh NEON nào đếm bit trong từng byte?
6. Sau khi lượng tử hóa SIFT, cạnh chiếm hơn nửa chỉ mục. Nêu hai cách giảm phần này và cái giá của mỗi cách.
