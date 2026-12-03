---
title: "Chương 1: Phép khoảng cách"
pubDate: "2026-11-26"
published: true
description: "Tối ưu phép khoảng cách L2 từ 750 ns xuống 45,6 ns: chuỗi phụ thuộc, kiểm tra biên, SIMD, Go assembly và cgo."
useKatex: false
---

Toàn bộ một vector DB đứng trên một phép toán:

```
dist(a, b) = Σ (a[i] − b[i])²
```

Một truy vấn HNSW trên một triệu vector gọi phép này vài nghìn lần.
Chương này chỉ làm một việc: tính phép đó nhanh hơn, từng bước một, và ở mỗi bước chỉ ra vì sao nhanh hơn bằng số đo và mã máy.

Kết quả cuối chương, ở 768 chiều:

| Bước | ns mỗi phép | So với bản đầu |
|---|---:|---:|
| Vòng `for` tự nhiên | 750 | 1× |
| 8 biến tích lũy | 130 | 5,8× |
| NEON viết tay, 4 thanh ghi tích lũy | 55,5 | 13,5× |
| NEON viết tay, 8 thanh ghi tích lũy | 45,6 | 16,4× |

Bảng trên đo trên Apple M3 Ultra. Trên máy x86 i7-11700 đo lại ở mục x86 cuối chương, cùng các bước cho 636 ns, 200 ns, rồi 36,5 ns với AVX2 viết tay 4 thanh ghi và 35,3 ns với 8 thanh ghi.

Code: `lab/01-distance/`. Chạy lại: `go run ./bench/runner run --chapter 01`.
Mã máy của từng bản: `lab/01-distance/asm/`, sinh bằng `lab/01-distance/disasm.sh`.

## Cách đo

Mỗi bản tính khoảng cách từ một vector truy vấn tới 16 vector khác, lặp đi lặp lại.
16 vector 1536 chiều chiếm 98 KB, vừa trong L1 (128 KB), nên chương này đo thuần túy tốc độ tính toán, không dính tới bộ nhớ. Bộ nhớ là việc của chương 2.

Ba kích thước: 128 chiều (SIFT), 768 chiều (đa số mô hình embedding văn bản), 1536 chiều (embedding lớn).
Mọi kernel được gọi qua con trỏ hàm ở cả ba ngôn ngữ, để không bản nào được compiler nhập thẳng vào vòng đo.
Kết quả của mỗi bản được so với tổng tính bằng `float64`; sai quá 1e-4 thì bị loại.

| Mục | Giá trị |
|---|---|
| CPU | Apple M3 Ultra |
| OS | Darwin 25.5.0 arm64 |
| clang | Apple clang version 21.0.0 (clang-2100.1.1.101) |
| go | go version go1.26.5 darwin/arm64 |
| rustc | rustc 1.96.0 (ac68faa20 2026-05-25) (Homebrew) |
| ngày đo | 2026-11-25 |

Chương này còn được đo lại trên một máy x86 chạy Linux, các bản C biên dịch với `-march=native`, Go với `GOAMD64=v3`, Rust với `target-cpu=native`:

| Mục | Giá trị |
|---|---|
| CPU | 11th Gen Intel(R) Core(TM) i7-11700 @ 2.50GHz |
| OS | Linux 7.0.0-43-generic x86_64 |
| clang | clang version 23.1.7 (https://github.com/llvm/llvm-project 6532c21545b74e8dbc62183785d397da73e2442e) |
| go | go version go1.26.10 linux/amd64 |
| rustc | rustc 1.100.1 (20ddd0171 2026-11-25) |
| ngày đo | 2026-12-03 |

Máy này là máy để bàn đang chạy giao diện đồ họa, bộ điều tốc CPU ở chế độ `powersave`, nên dao động có thể lớn hơn. Cache L1 dữ liệu của nó chỉ có 48 KB, nên giả định "vừa trong L1" ở trên chỉ đúng với 128 chiều: 16 vector 768 chiều đã chiếm 48 KB, 16 vector 1536 chiều phải nằm ở cache L2 512 KB.

Bảng đầy đủ, thời gian tính bằng ns cho một phép khoảng cách:

| Bản | Variant | 128 | 768 | 1536 | Dao động |
|---|---|---:|---:|---:|---:|
| go | naive | 97.3 | 750 | 1528 | 2.6% |
| go | bce | 85.1 | 746 | 1564 | 2.3% |
| go | unroll4 | 31.9 | 203 | 409 | 1.2% |
| go | unroll8 | 24.9 | 130 | 260 | 1.8% |
| go | neon | 16.7 | 55.5 | 104 | 2.3% |
| go | neon8 | 13.8 | 45.6 | 88.1 | 1.0% |
| go-cgo | neon | 30.3 | 70.2 | 124 | 1.9% |
| c-o2 | naive | 82.9 | 750 | 1580 | 3.4% |
| c-o2 | unroll4 | 30.0 | 199 | 406 | 1.9% |
| c-o2 | neon | 9.06 | 45.8 | 97.8 | 2.0% |
| c-o2 | neon8 | 8.48 | 41.4 | 85.2 | 1.7% |
| c-o3 | naive | 52.2 | 503 | 1097 | 2.1% |
| c-o3 | unroll4 | 17.3 | 146 | 346 | 1.3% |
| c-o3 | neon | 9.14 | 47.3 | 98.7 | 2.5% |
| c-o3 | neon8 | 8.46 | 42.7 | 84.7 | 1.8% |
| c-fast | naive | 9.14 | 45.9 | 95.0 | 2.2% |
| c-fast | unroll4 | 27.2 | 191 | 395 | 1.9% |
| c-fast | neon | 9.14 | 45.7 | 95.1 | 1.9% |
| c-fast | neon8 | 8.68 | 41.3 | 81.6 | 1.8% |
| rust | naive | 53.1 | 506 | 1104 | 2.2% |
| rust | iter | 53.2 | 507 | 1110 | 2.4% |
| rust | chunks | 11.9 | 53.2 | 96.0 | 1.1% |
| rust | neon | 8.24 | 45.4 | 95.0 | 2.2% |

Tăng tốc so với `go/naive`:

| Bản | Variant | 128 | 768 | 1536 |
|---|---|---:|---:|---:|
| go | naive | 1.00× | 1.00× | 1.00× |
| go | bce | 1.14× | 1.00× | 0.98× |
| go | unroll4 | 3.05× | 3.70× | 3.73× |
| go | unroll8 | 3.91× | 5.76× | 5.88× |
| go | neon | 5.84× | 13.51× | 14.73× |
| go | neon8 | 7.03× | 16.46× | 17.35× |
| go-cgo | neon | 3.21× | 10.68× | 12.35× |
| c-o2 | naive | 1.17× | 1.00× | 0.97× |
| c-o2 | unroll4 | 3.25× | 3.76× | 3.76× |
| c-o2 | neon | 10.74× | 16.37× | 15.63× |
| c-o2 | neon8 | 11.47× | 18.10× | 17.94× |
| c-o3 | naive | 1.86× | 1.49× | 1.39× |
| c-o3 | unroll4 | 5.61× | 5.14× | 4.42× |
| c-o3 | neon | 10.64× | 15.84× | 15.49× |
| c-o3 | neon8 | 11.49× | 17.58× | 18.05× |
| c-fast | naive | 10.65× | 16.35× | 16.09× |
| c-fast | unroll4 | 3.58× | 3.93× | 3.87× |
| c-fast | neon | 10.65× | 16.40× | 16.08× |
| c-fast | neon8 | 11.21× | 18.14× | 18.73× |
| rust | naive | 1.83× | 1.48× | 1.38× |
| rust | iter | 1.83× | 1.48× | 1.38× |
| rust | chunks | 8.19× | 14.10× | 15.92× |
| rust | neon | 11.80× | 16.54× | 16.10× |

**Trên x86 (i7-11700, Linux)**, bảng tương ứng. Các bản `neon`, `neon8` được thay bằng `avx2` (4 thanh ghi YMM tích lũy) và `avx2x8` (8 thanh ghi), giải thích ở mục x86 cuối chương:

| Bản | Variant | 128 | 768 | 1536 | Dao động |
|---|---|---:|---:|---:|---:|
| go | naive | 86.9 | 636 | 1293 | 1.3% |
| go | bce | 78.8 | 627 | 1287 | 0.4% |
| go | unroll4 | 36.7 | 183 | 360 | 1.2% |
| go | unroll8 | 36.3 | 200 | 393 | 4.1% |
| go | avx2 | 9.55 | 36.5 | 70.9 | 1.9% |
| go | avx2x8 | 10.00 | 35.3 | 72.8 | 1.3% |
| go-cgo | avx2 | 31.3 | 57.0 | 90.8 | 5.3% |
| c-o2 | naive | 82.7 | 635 | 1291 | 0.4% |
| c-o2 | unroll4 | 37.3 | 192 | 377 | 0.6% |
| c-o2 | avx2 | 8.03 | 35.2 | 67.6 | 3.7% |
| c-o2 | avx2x8 | 8.30 | 36.1 | 71.2 | 0.8% |
| c-o3 | naive | 83.3 | 634 | 1291 | 0.5% |
| c-o3 | unroll4 | 27.3 | 161 | 326 | 0.5% |
| c-o3 | avx2 | 8.06 | 34.0 | 67.2 | 1.4% |
| c-o3 | avx2x8 | 8.38 | 36.0 | 71.2 | 1.4% |
| c-fast | naive | 8.62 | 33.6 | 67.0 | 3.1% |
| c-fast | unroll4 | 20.1 | 146 | 311 | 0.9% |
| c-fast | avx2 | 9.20 | 34.6 | 67.1 | 3.4% |
| c-fast | avx2x8 | 8.76 | 36.5 | 71.8 | 1.8% |
| rust | naive | 93.1 | 642 | 1300 | 2.7% |
| rust | iter | 90.9 | 642 | 1299 | 0.6% |
| rust | chunks | 11.3 | 38.4 | 75.3 | 4.4% |
| rust | avx2 | 7.88 | 35.3 | 69.5 | 3.4% |

Các mục dưới đây đi qua bảng M3 từng dòng một, và ở mỗi bước so với dòng tương ứng của bảng x86.

## Bước 0: bản tự nhiên

```go
func L2Naive(a, b []float32) float32 {
	var s float32
	for i := range a {
		d := a[i] - b[i]
		s += d * d
	}
	return s
}
```

750 ns cho 768 phần tử, tức 0,98 ns mỗi phần tử, khoảng 4 chu kỳ.

Bốn chu kỳ cho một phép trừ, một phép nhân, một phép cộng nghe có vẻ hợp lý. Nhưng chương 0 đã cho thấy CPU này chạy được nhiều phép cùng lúc. Vậy cái gì đang chặn?

Mã máy của vòng lặp (`asm/go-L2Naive.s`):

```
FMOVS  (R0)(R2<<2), F1      ; đọc a[i]
CMP    R2, R4               ; i có nằm trong b không?
BHI    ...                  ; không thì panic
FMOVS  (R3)(R2<<2), F2      ; đọc b[i]
FSUBS  F2, F1, F1           ; d = a[i] - b[i]
FMADDS F1, F0, F1, F0       ; s = s + d*d
ADD    $1, R2, R2
CMP    R2, R1
BLE    ...
```

Ba điều đọc được từ đây:

1. **Go không vector hóa.** Mỗi vòng xử lý đúng một phần tử bằng lệnh vô hướng (`FSUBS`, `FMADDS`, chữ S cuối là single, một số thực). Compiler Go không có bước tự động vector hóa.
2. **Go có gộp nhân và cộng** thành một lệnh `FMADDS` (fused multiply-add). Lệnh này có độ trễ khoảng 4 chu kỳ.
3. **`s` mới phụ thuộc `s` cũ qua `FMADDS`.** Đây chính là chuỗi phụ thuộc ở thí nghiệm 3 của chương 0, chỉ khác là mỗi mắt xích dài 4 chu kỳ thay vì 3.

Vậy 4 chu kỳ mỗi phần tử không phải là "tổng thời gian của ba phép tính". Phép đọc, phép trừ của các phần tử sau đã chạy xong từ lâu và đang xếp hàng chờ. Thứ duy nhất chặn là mỗi `FMADDS` phải đợi `FMADDS` trước nó. ((Bản tự nhiên chậm vì chuỗi phụ thuộc qua FMADDS, mỗi mắt xích 4 chu kỳ; phép đọc và trừ đã xong từ lâu, chỉ xếp hàng chờ.))

**Một chi tiết tinh tế ở 128 chiều.** Ở đó bản này tốn 0,76 ns mỗi phần tử, thấp hơn 0,98.
Chuỗi phụ thuộc bị cắt ở mỗi lần gọi hàm, vì `s` bắt đầu lại từ 0. CPU nhìn trước được vài trăm lệnh, đủ để bắt đầu lần gọi kế tiếp trong khi lần gọi hiện tại còn dang dở. Vector càng ngắn thì phần chồng lấn này càng đáng kể.
Hệ quả thực tế: số benchmark trên vector ngắn trông đẹp hơn thực lực của code. ((Ở 128 chiều các lần gọi liên tiếp chồng lấn nhau, nên benchmark trên vector ngắn phóng đại tốc độ thật.))

**Trên x86 (i7-11700, Linux).** `go/naive` tốn 636 ns ở 768 chiều, 0,83 ns mỗi phần tử, cũng khoảng 4 chu kỳ. Mã máy amd64 có cùng hình dạng: một `MOVSS` đọc `a[i]`, một `SUBSS` trừ thẳng `b[i]` từ bộ nhớ, rồi `VFMADD231SS` cộng dồn vào `s`. Chuỗi phụ thuộc qua phép FMA 4 chu kỳ vẫn là thứ duy nhất chặn, và ở 128 chiều hiệu ứng chồng lấn giữa các lần gọi vẫn còn (0,68 ns mỗi phần tử).

## Bước 1: bỏ kiểm tra biên

Trong mã máy trên có cặp `CMP R2, R4` / `BHI`: mỗi vòng lặp, Go kiểm tra `i < len(b)`.
Với `a[i]` thì không cần, vì `i` chạy theo `range a`. Với `b` thì compiler không biết `b` dài bao nhiêu.

Thêm một dòng để chứng minh điều đó một lần duy nhất, trước vòng lặp:

```go
func L2BCE(a, b []float32) float32 {
	b = b[:len(a)]   // panic ở đây nếu b ngắn hơn a
	...
```

Kiểm chứng bằng cờ của compiler, nó in ra mọi chỗ còn kiểm tra biên:

```
go build -gcflags='-d=ssa/check_bce/debug=1' ./lab/01-distance/go
```

Vòng lặp của `L2BCE` không còn `CMP`/`BHI`.

**Kết quả: không nhanh hơn.** 746 so với 750 ns ở 768 chiều; ở 1536 chiều còn chậm hơn khoảng 2%, một mức chênh tôi không truy nguyên và nhiều khả năng do vị trí mã trong bộ nhớ thay đổi.

Đây là bài học quan trọng hơn chính kỹ thuật này. Bỏ được hai lệnh mỗi vòng mà không được gì, vì hai lệnh đó chưa bao giờ nằm trên đường găng. Nhánh kiểm tra biên luôn được đoán đúng, và nó chạy song song với chuỗi `FMADDS` đang chặn. Tối ưu thứ không phải nút cổ chai thì không đổi được gì. ((Bỏ hai lệnh kiểm tra biên mỗi vòng mà không nhanh hơn: nhánh luôn đoán đúng và chạy song song với chuỗi FMADDS, không nằm trên đường găng.))

Bỏ kiểm tra biên vẫn cần thiết, nhưng cho các bước sau: khi chuỗi phụ thuộc đã được gỡ, số lệnh mỗi vòng mới bắt đầu có giá.

Trên x86 kết luận giữ nguyên: `go/bce` tốn 627 ns so với 636 ns của bản tự nhiên, chênh chưa tới 2%.

## Bước 2: gỡ chuỗi phụ thuộc

Áp dụng trực tiếp thí nghiệm 3 của chương 0: bốn biến tích lũy thay vì một.

```go
func L2Unroll4(a, b []float32) float32 {
	b = b[:len(a)]
	var s0, s1, s2, s3 float32
	i := 0
	for ; i+4 <= len(a); i += 4 {
		x := a[i : i+4 : i+4]
		y := b[i : i+4 : i+4]
		d0 := x[0] - y[0]
		d1 := x[1] - y[1]
		d2 := x[2] - y[2]
		d3 := x[3] - y[3]
		s0 += d0 * d0
		s1 += d1 * d1
		s2 += d2 * d2
		s3 += d3 * d3
	}
	for ; i < len(a); i++ {   // phần dư khi độ dài không chia hết cho 4
		d := a[i] - b[i]
		s0 += d * d
	}
	return (s0 + s1) + (s2 + s3)
}
```

Hai dòng `x := a[i : i+4 : i+4]` lấy ra một cửa sổ đúng 4 phần tử. Compiler kiểm tra biên một lần cho cả cửa sổ, sau đó `x[0]` đến `x[3]` không cần kiểm tra nữa. Viết `a[i+1]`, `a[i+2]` trực tiếp thì Go vẫn giữ kiểm tra cho từng phần tử. ((Cắt một cửa sổ đúng 4 phần tử để Go kiểm tra biên một lần cho cả cửa sổ thay vì từng phần tử.))

**Kết quả: 203 ns, nhanh hơn 3,7 lần.** Tám biến tích lũy: 130 ns, nhanh hơn 5,8 lần.

Dự đoán từ mô hình: bốn chuỗi độc lập, mỗi chuỗi một `FMADDS` 4 chu kỳ, vậy 4 phần tử mỗi 4 chu kỳ, tức 1 chu kỳ mỗi phần tử, khoảng 0,25 ns. Nhân 768 ra 192 ns. Đo được 203 ns.
Mô hình "tốc độ bằng độ trễ chia cho số chuỗi" khớp với số đo trong vòng 6%. ((Ý giá trị nhất chương: tốc độ bằng độ trễ chia cho số chuỗi độc lập. 4 chuỗi dự đoán 192 ns, đo 203 ns; 8 chuỗi xuống 130 ns, nhanh 5,8 lần.))

Với 8 chuỗi, mô hình dự đoán 96 ns nhưng đo được 130 ns.
Chuỗi phụ thuộc không còn là nút cổ chai duy nhất nữa. Mỗi vòng lặp của bản 8 chuỗi có khoảng 35 lệnh cho 8 phần tử, và số lệnh CPU xử lý được mỗi chu kỳ là có hạn. Đây là lúc số lệnh bắt đầu có giá, như đã hẹn ở bước 1. ((Gỡ chuỗi xong thì nút cổ chai chuyển sang số lệnh mỗi chu kỳ: 8 chuỗi dự đoán 96 ns nhưng đo 130 ns.))

**Kết quả của bản này khác bản tự nhiên ở những bit cuối.** `(s0+s1)+(s2+s3)` cộng theo thứ tự khác với cộng lần lượt từ trái sang phải, và phép cộng số thực không có tính kết hợp. Sai khác cỡ 1e-7 tương đối, vô hại cho tìm kiếm vector, nhưng nó là nguyên nhân của mọi chuyện ở mục kế tiếp.

**Trên x86 (i7-11700, Linux).** Bốn biến tích lũy cho 183 ns, nhanh hơn 3,5 lần, gần với dự đoán từ mô hình độ trễ: 1 chu kỳ mỗi phần tử, 768 chu kỳ, khoảng 165 ns ở tần số suy ra từ chương 0. Nhưng tám biến tích lũy không nhanh hơn mà còn chậm đi một chút, 200 ns.
Trên máy này, giới hạn thứ hai đến sớm hơn trên M3. Mỗi phần tử cần hai lần đọc bộ nhớ (`MOVSS` cho `a[i]`, `SUBSS` đọc thẳng `b[i]`), và nhân Intel này chỉ thực hiện được hai lần đọc mỗi chu kỳ, nên dù có bao nhiêu chuỗi thì cũng không xuống dưới 1 chu kỳ mỗi phần tử. Với bốn chuỗi, giới hạn độ trễ và giới hạn số lần đọc trùng nhau ở đúng 1 chu kỳ, nên chuỗi thứ năm trở đi không còn gì để gỡ. Phần chậm thêm khoảng 9% của bản tám chuỗi thì tôi không giải thích được; cột dao động của nó (4,1%) cũng lớn hơn các dòng khác. ((Tốc độ bị chặn bởi giới hạn chặt nhất trong nhiều giới hạn: trên x86 hai lần đọc mỗi chu kỳ chặn bản vô hướng ở 1 chu kỳ mỗi phần tử, nên 8 biến không hơn 4 biến.))

## Compiler làm được gì: đối chứng C và Rust

Cùng vòng lặp tự nhiên đó, viết bằng C và Rust:

```c
static float l2_naive(const float *a, const float *b, size_t n) {
    float s = 0;
    for (size_t i = 0; i < n; i++) {
        float d = a[i] - b[i];
        s += d * d;
    }
    return s;
}
```

| Bản | 768 chiều | Compiler đã làm gì |
|---|---:|---|
| Go | 750 ns | vô hướng, một chuỗi `FMADDS` |
| clang `-O2`, tắt vector hóa | 750 ns | giống hệt Go |
| clang `-O3` | 503 ns | vector hóa trừ và nhân, cộng vẫn tuần tự |
| rustc `--release` | 506 ns | như clang `-O3` |
| clang `-O3 -ffast-math` | 45,9 ns | vector hóa toàn bộ, 4 thanh ghi tích lũy |

**Go và clang `-O2` sinh cùng một vòng lặp.** Khi không vector hóa, hai compiler ngang nhau. Go không chậm vì sinh mã vô hướng kém; nó chậm vì thiếu hẳn một tầng tối ưu.

**clang `-O3` vector hóa nửa vời.** Mã máy của nó (`asm/c-o3-l2_naive.s`):

```
fsub.4s  v1, v1, v5        ; 4 phép trừ một lúc
fmul.4s  v1, v1, v1        ; 4 phép nhân một lúc
mov      s5, v1[3]         ; tách từng phần tử ra
mov      s6, v1[2]
mov      s7, v1[1]
fadd     s0, s0, s1        ; rồi cộng từng cái một,
fadd     s0, s0, s7        ; đúng thứ tự như code nguồn
fadd     s0, s0, s6
fadd     s0, s0, s5
```

Phép trừ và nhân được làm 4 cái một lúc, nhưng phép cộng dồn vẫn là một chuỗi 768 mắt xích.
Compiler buộc phải làm thế. Chuẩn C yêu cầu kết quả đúng như thể cộng lần lượt, mà cộng theo nhóm cho kết quả khác ở bit cuối. Compiler không được tự ý đổi kết quả của bạn, dù chỉ một bit. ((Không compiler nào tự gỡ chuỗi cộng số thực: clang O3 vector hóa trừ và nhân nhưng phép cộng vẫn là chuỗi 768 mắt xích.))
Nó nhanh hơn 750 ns chỉ vì mắt xích bây giờ là phép cộng 3 chu kỳ thay cho `FMADDS` 4 chu kỳ.

Rust cho ra đúng hình dạng này, kể cả bản dùng iterator (`iter`, 507 ns). Viết kiểu iterator bỏ được kiểm tra biên nhưng không bỏ được ràng buộc thứ tự cộng.

**`-ffast-math` gỡ ràng buộc đó.** Cờ này nói với compiler: tôi cho phép coi số thực như số thực trong toán học, được đổi thứ tự. Kết quả (`asm/c-fast-l2_naive.s`):

```
ldp      q4, q5, [x9, #-32]     ; đọc 16 số của a
ldp      q6, q7, [x9], #64
ldp      q16, q17, [x10, #-32]  ; đọc 16 số của b
ldp      q18, q19, [x10], #64
fsub.4s  v4, v4, v16
fsub.4s  v5, v5, v17
fsub.4s  v6, v6, v18
fsub.4s  v7, v7, v19
fmla.4s  v0, v4, v4             ; 4 thanh ghi tích lũy,
fmla.4s  v1, v5, v5             ; mỗi thanh ghi 4 số
fmla.4s  v2, v6, v6
fmla.4s  v3, v7, v7
subs     x11, x11, #16
b.ne     ...
```

Mười sáu phần tử mỗi vòng, mười sáu tổng chạy độc lập. Từ vòng `for` ba dòng, compiler sinh ra đúng thứ mà mục sau phải viết tay.
`-ffast-math` có cái giá: nó cũng cho phép compiler giả định không có NaN hay vô cực, nên phải dùng có ý thức. ((Cờ ffast-math cho phép đổi thứ tự cộng: vòng for tự nhiên xuống 45,9 ns, nhanh 16 lần, đổi lại compiler được giả định không có NaN hay vô cực.))

**Rust không có `-ffast-math`, nhưng có cách khác.** Thay vì xin phép đổi thứ tự, ta viết luôn thứ tự mình muốn:

```rust
pub fn l2_chunks(a: &[f32], b: &[f32]) -> f32 {
    let mut acc = [0f32; 16];
    let (ca, cb) = (a.chunks_exact(16), b.chunks_exact(16));
    let (ra, rb) = (ca.remainder(), cb.remainder());
    for (x, y) in ca.zip(cb) {
        for i in 0..16 {
            let d = x[i] - y[i];
            acc[i] += d * d;
        }
    }
    ...
```

Mười sáu tổng độc lập đã nằm sẵn trong code nguồn, nên xếp chúng lên 4 thanh ghi vector không đổi kết quả nào, và compiler được phép làm. Bản này đạt 53,2 ns, không cần `unsafe`, không cần cờ đặc biệt. ((Viết sẵn 16 tổng độc lập trong code nguồn thì vector hóa không đổi kết quả, compiler được phép làm mà không cần cờ.))

**Tự tay tách biến tích lũy trong C có thể phản tác dụng.** Bản `unroll4` viết tay trong C với `-ffast-math` tốn 191 ns, chậm hơn 4 lần so với để compiler tự làm từ vòng lặp tự nhiên (45,9 ns). Đọc mã máy (`asm/c-fast-l2_unroll4.s`) thì thấy vòng lặp chính bị dịch thành một chuỗi vô hướng cộng với một chuỗi vector 3 phần tử: vẫn chỉ 4 phần tử mỗi vòng, vẫn chờ một `fmla` 4 chu kỳ, đúng bằng tốc độ của bản vô hướng 4 biến. Trớ trêu là compiler lại vector hóa rất đẹp vòng lặp xử lý phần dư, thứ không bao giờ chạy quá 3 phần tử. Cấu trúc viết tay đã che mất hình dạng vòng lặp mà bộ vector hóa nhận ra được. ((Tự tách biến tích lũy có thể làm hỏng vector hóa tự động: 191 ns, chậm 4 lần so với để compiler làm từ vòng lặp tự nhiên.))

Tóm tắt phần đối chứng:

- Cả ba compiler đều không tự gỡ chuỗi cộng số thực, vì không được phép.
- C và Rust có lối ra ở mức ngôn ngữ (cờ `-ffast-math`, hoặc viết sẵn các tổng độc lập). Go thì không: dù viết thế nào, Go vẫn sinh mã vô hướng.
- Với Go, muốn dùng thanh ghi vector thì phải tự viết assembly.

**Trên x86 (i7-11700, Linux).**

| Bản | 768 chiều | Compiler đã làm gì |
|---|---:|---|
| Go | 636 ns | vô hướng, một chuỗi `VFMADD231SS` |
| clang `-O2`, tắt vector hóa | 635 ns | giống hệt Go |
| clang `-O3` | 634 ns | vô hướng, một chuỗi `VFMADD213SS`, trải 8 phần tử mỗi vòng |
| rustc `--release` | 642 ns | như clang `-O3` |
| clang `-O3 -ffast-math` | 33,6 ns | vector hóa toàn bộ, 4 thanh ghi YMM tích lũy |

Lợi thế nhỏ của clang `-O3` và Rust trên M3 biến mất trên x86, và nguyên nhân thấy được trong mã máy. Trên x86, clang không vector hóa nửa vời như trên ARM mà gộp luôn nhân và cộng thành lệnh FMA vô hướng, nên mắt xích của chuỗi vẫn là một phép FMA 4 chu kỳ như của Go. Kể cả nếu tách riêng phép cộng ra như trên ARM thì cũng không được gì, vì trên nhân Intel này phép cộng số thực cũng có độ trễ 4 chu kỳ, bằng FMA (chương 0, thí nghiệm 3).
Hai kết luận còn lại giữ nguyên. Bản `-ffast-math` của vòng lặp tự nhiên sinh đúng bốn cặp `vsubps` và `vfmadd231ps` trên bốn thanh ghi YMM mỗi vòng, tức là đúng thuật toán của bản viết tay ở bước 3, và nhanh hơn bản tự nhiên 19 lần. Còn bản `unroll4` tự tách tay vẫn chậm hơn nó 4,3 lần (146 ns). Bản `rust/chunks` đạt 38,4 ns: 16 tổng độc lập mỗi mắt xích 4 chu kỳ cho 4 phần tử mỗi chu kỳ, tức 192 chu kỳ, khoảng 40 ns cho 768 chiều, khớp với số đo.

## Bước 3: SIMD viết tay

SIMD (single instruction, multiple data) là các thanh ghi rộng chứa nhiều số và các lệnh xử lý tất cả chúng một lúc.
Trên ARM, tập lệnh này tên là NEON: 32 thanh ghi 128 bit, mỗi thanh ghi chứa 4 số `float32`.
Trên x86 là AVX2 (256 bit, 8 số) và AVX-512 (512 bit, 16 số).

Thuật toán không đổi so với bước 2, chỉ là mỗi "biến tích lũy" bây giờ là một thanh ghi 4 số.

Bản C dùng intrinsics, là các hàm C ứng một-một với lệnh máy:

```c
static float l2_neon(const float *a, const float *b, size_t n) {
    float32x4_t s0 = vdupq_n_f32(0), s1 = s0, s2 = s0, s3 = s0;
    size_t i = 0;
    for (; i + 16 <= n; i += 16) {
        float32x4_t d0 = vsubq_f32(vld1q_f32(a + i),      vld1q_f32(b + i));
        float32x4_t d1 = vsubq_f32(vld1q_f32(a + i + 4),  vld1q_f32(b + i + 4));
        float32x4_t d2 = vsubq_f32(vld1q_f32(a + i + 8),  vld1q_f32(b + i + 8));
        float32x4_t d3 = vsubq_f32(vld1q_f32(a + i + 12), vld1q_f32(b + i + 12));
        s0 = vfmaq_f32(s0, d0, d0);   // s0 += d0 * d0, trên cả 4 số
        s1 = vfmaq_f32(s1, d1, d1);
        s2 = vfmaq_f32(s2, d2, d2);
        s3 = vfmaq_f32(s3, d3, d3);
    }
    float s = vaddvq_f32(vaddq_f32(vaddq_f32(s0, s1), vaddq_f32(s2, s3)));
    for (; i < n; i++) { float d = a[i] - b[i]; s += d * d; }
    return s;
}
```

Go không có intrinsics, nên phải viết bằng assembly của Go (`lab/01-distance/go/l2_arm64.s`). Vòng lặp chính:

```
loop16:
	VLD1.P 64(R0), [V4.S4, V5.S4, V6.S4, V7.S4]       // 16 số của a, tiến con trỏ 64 byte
	VLD1.P 64(R1), [V16.S4, V17.S4, V18.S4, V19.S4]   // 16 số của b
	FSUB4(16, 4, 4)             // d = a - b
	FSUB4(17, 5, 5)
	FSUB4(18, 6, 6)
	FSUB4(19, 7, 7)
	VFMLA V4.S4, V4.S4, V0.S4   // acc += d * d
	VFMLA V5.S4, V5.S4, V1.S4
	VFMLA V6.S4, V6.S4, V2.S4
	VFMLA V7.S4, V7.S4, V3.S4
	SUB   $16, R2
	CMP   $16, R2
	BGE   loop16
```

Vài điều cần biết khi viết assembly cho Go:

- **Trình hợp ngữ arm64 của Go thiếu lệnh.** Nó không có tên cho phép trừ, cộng số thực trên vector. `FSUB4` ở trên là một macro tự định nghĩa, phát ra thẳng mã nhị phân của lệnh:

  ```
  #define FSUB4(m, n, d) WORD $(0x4EA0D400 | ((m)<<16) | ((n)<<5) | (d))
  ```

  Mã được tra từ tài liệu kiến trúc ARM, và kiểm lại bằng `go tool objdump`: trình dịch ngược của Go đọc đúng các từ này thành `FSUB V16.S4, V4.S4, V4.S4`.
- **Độ dài không chia hết cho 16** được xử lý bằng một vòng 4 phần tử rồi một vòng từng phần tử. Bộ test chạy mọi kernel trên các độ dài 0, 1, 3, 4, 7, 8, 15, 16, 17, 31, 33 để bắt lỗi ở đúng chỗ này.
- **Kiểm tra độ dài nằm ở Go**, không nằm trong assembly. Hàm bọc `L2NEON` panic nếu `b` ngắn hơn `a`, để assembly không bao giờ đọc quá cuối mảng.
- **`go vet` kiểm tra được assembly**: nó so khung stack và vị trí tham số với khai báo hàm bên Go.

**Kết quả ở 768 chiều:** Go assembly 55,5 ns, C 45,8 ns, Rust 45,4 ns. Nhanh hơn bản tự nhiên 13,5 đến 16,5 lần.

Kiểm tra bằng mô hình: 4 chuỗi `fmla`, mỗi mắt xích 4 chu kỳ và xử lý 4 phần tử, vậy 16 phần tử mỗi 4 chu kỳ, 0,25 chu kỳ mỗi phần tử, khoảng 0,062 ns. Nhân 768 ra 47 ns. Bản C đo được 45,8 ns.
Vậy ngay cả bản NEON này vẫn đang bị chặn bởi chuỗi phụ thuộc, y như bản tự nhiên, chỉ là ở tầng cao hơn 16 lần. ((NEON với 4 thanh ghi tích lũy vẫn bị chặn bởi chuỗi phụ thuộc: mô hình dự đoán 47 ns, đo 45,8 ns.))

### Vì sao Go assembly chậm hơn C 6 đến 10 ns

Cùng thuật toán, cùng lệnh máy trong vòng lặp, nhưng bản Go chậm hơn một lượng gần như cố định:

| | 128 | 768 | 1536 |
|---|---:|---:|---:|
| C `neon` | 9,06 | 45,8 | 97,8 |
| Go `neon` | 16,7 | 55,5 | 104 |
| Chênh | 7,6 | 9,7 | 6 |

Khoản chênh không tăng theo độ dài, nên nó là chi phí mỗi lần gọi, không phải chi phí mỗi phần tử. Hàm assembly trong Go không bao giờ được inline, tham số phải truyền qua stack theo quy ước gọi cũ của Go, và ở đây còn qua thêm một hàm bọc.

Ở 1536 chiều, 6 ns là 6%. Ở 128 chiều, 7,6 ns là gần một nửa thời gian.
Hệ quả thiết kế: trong Go, đừng gọi assembly cho từng cặp vector ngắn. Hãy để một lần gọi assembly tính khoảng cách từ truy vấn tới cả một lô vector. Chương 2 làm việc này. ((Go assembly mang phí gọi cố định 6 đến 10 ns vì không được inline; chia đều phí đó bằng cách tính cả lô vector mỗi lần gọi.))

Trên x86 (i7-11700, Linux), cùng phép so sánh giữa hai bản AVX2 4 thanh ghi cho khoản chênh nhỏ hơn hẳn:

| | 128 | 768 | 1536 |
|---|---:|---:|---:|
| C `avx2` (`-O2`) | 8,03 | 35,2 | 67,6 |
| Go `avx2` | 9,55 | 36,5 | 70,9 |
| Chênh | 1,5 | 1,3 | 3,3 |

Hàm assembly trên amd64 cũng không được inline và cũng nhận tham số qua stack, vậy mà khoản chênh chỉ còn 1,3 đến 3,3 ns. Tôi không biết vì sao nó nhỏ hơn trên arm64 nhiều như vậy; phép đo này không tách được phần nào của 6 đến 10 ns trên M3 là phí gọi, phần nào là khác biệt ở vòng xử lý phần dư hay ở bước cộng gộp cuối.

### cgo: mượn code C có đáng không

Vì C có intrinsics và compiler tốt, ý tưởng tự nhiên là gọi kernel C từ Go qua cgo. Bản `go-cgo` làm đúng vậy, với cùng hàm `l2_neon`:

| | 128 | 768 | 1536 |
|---|---:|---:|---:|
| C gọi trực tiếp | 9,06 | 45,8 | 97,8 |
| Go gọi qua cgo | 30,3 | 70,2 | 124 |
| Chênh | 21 | 24 | 26 |

Mỗi lần gọi cgo tốn thêm hơn 20 ns: Go phải chuyển sang stack của hệ thống và báo cho bộ lập lịch.
Ở 128 chiều, bản cgo chậm hơn cả bản Go thuần 8 biến tích lũy (24,9 ns). Ở 768 chiều nó vẫn chậm hơn Go assembly.

cgo còn phá mục tiêu "một file binary tĩnh" và làm phức tạp việc build chéo. Cho kernel nóng gọi hàng triệu lần mỗi giây, Go assembly là lựa chọn đúng. cgo chỉ hợp lý khi mỗi lần gọi làm rất nhiều việc. ((Mỗi lần gọi cgo tốn thêm hơn 20 ns; với kernel nóng gọi hàng triệu lần, Go assembly thắng dù C sinh mã tốt hơn.))

Trên x86 (i7-11700, Linux), bản `go-cgo` gọi hàm `l2_avx2` của C:

| | 128 | 768 | 1536 |
|---|---:|---:|---:|
| C gọi trực tiếp | 8,03 | 35,2 | 67,6 |
| Go gọi qua cgo | 31,3 | 57,0 | 90,8 |
| Chênh | 23 | 22 | 23 |

Phí cgo trên Linux gần như bằng trên macOS, khoảng 22 đến 23 ns mỗi lần gọi và không đổi theo độ dài vector, nên nó là chi phí của chính cơ chế chuyển stack và báo bộ lập lịch, và đổi hệ điều hành hay kiến trúc không làm nó nhỏ đi. Vì Go assembly trên máy này chỉ mang phí 1,3 đến 3,3 ns, khoảng cách giữa hai lối còn lớn hơn: ở 128 chiều bản cgo chậm hơn bản Go assembly 3,3 lần (31,3 so với 9,55 ns), ở 768 chiều vẫn chậm hơn 1,6 lần.

## Bước 4: thêm thanh ghi tích lũy

Nếu bản NEON vẫn bị chặn bởi chuỗi phụ thuộc, thì thuốc cũ vẫn dùng được: tăng số chuỗi từ 4 lên 8 thanh ghi, 32 phần tử mỗi vòng.

**Kết quả ở 768 chiều:** Go 55,5 → 45,6 ns, C 45,8 → 41,4 ns.

Mô hình độ trễ dự đoán nhanh gấp đôi. Thực tế chỉ được 10 đến 18%.
Chuỗi phụ thuộc đã thôi là nút cổ chai, và một giới hạn khác đã thay chỗ. Mỗi vòng lặp giờ có 16 lệnh đọc vector và 16 phép tính số thực; ứng viên hợp lý là số lệnh đọc hoặc số phép số thực mà nhân CPU chạy được mỗi chu kỳ. Tôi không xác minh được là cái nào, vì việc đó cần bộ đếm hiệu năng của CPU, thứ khó lấy trên macOS. Trên Linux, `perf stat` sẽ trả lời câu này. ((8 thanh ghi chỉ nhanh thêm 10 đến 18% thay vì gấp đôi: giới hạn đã chuyển sang thông lượng lệnh đọc hoặc phép số thực mỗi chu kỳ.))

Bản 8 thanh ghi của Go (45,6 ns) giờ ngang bản 4 thanh ghi của C (45,8 ns), dù vẫn mang khoản phí gọi hàm.

Trên x86 bước này không đem lại gì: bản 8 thanh ghi YMM của Go tốn 35,3 ns so với 36,5 ns của bản 4 thanh ghi, còn trong C bản 8 thanh ghi chậm hơn một chút. Mục x86 ngay sau giải thích vì sao.

Đây cũng là điểm dừng hợp lý cho phép tính đơn lẻ. Từ đây, muốn nhanh hơn phải đổi bài toán chứ không phải đổi vòng lặp: tính nhiều vector mỗi lần gọi (chương 2), hoặc dùng số nhỏ hơn `float32` để mỗi thanh ghi chứa nhiều phần tử hơn (chương 5). ((Hết đường ở vòng lặp: muốn nhanh hơn phải đổi bài toán, tính theo lô hoặc nén số để mỗi thanh ghi chứa nhiều phần tử hơn.))

## x86: AVX2

`lab/01-distance/go/l2_amd64.s` là cùng thuật toán cho x86 với AVX2 và FMA: 4 thanh ghi YMM, mỗi thanh ghi 8 số, 32 phần tử mỗi vòng.

Khi chương này được viết lần đầu, bản này chưa từng được chạy vì máy viết ra nó là ARM; nó mới chỉ qua trình hợp ngữ và `go vet` cho `GOARCH=amd64`. Giờ nó đã được đo trên máy x86 i7-11700 giới thiệu ở mục "Cách đo", và kết quả của nó qua được phép so với tổng `float64` của runner. Cùng lúc, lab có thêm các bản tương ứng với `neon` và `neon8`: `avx2` (4 thanh ghi YMM tích lũy) và `avx2x8` (8 thanh ghi YMM, 64 phần tử mỗi vòng) viết bằng Go assembly và bằng intrinsics C, bản `avx2` cho Rust, và `go-cgo/avx2` gọi hàm C qua cgo. Chạy lại trên máy x86 có AVX2:

```
GOAMD64=v3 go test ./lab/01-distance/go
go run ./bench/runner run --chapter 01
```

| Bản | Variant | 128 | 768 | 1536 | Dao động |
|---|---|---:|---:|---:|---:|
| go | naive | 86.9 | 636 | 1293 | 1.3% |
| go | avx2 | 9.55 | 36.5 | 70.9 | 1.9% |
| go | avx2x8 | 10.00 | 35.3 | 72.8 | 1.3% |
| c-o2 | avx2 | 8.03 | 35.2 | 67.6 | 3.7% |
| c-o2 | avx2x8 | 8.30 | 36.1 | 71.2 | 0.8% |
| c-fast | naive | 8.62 | 33.6 | 67.0 | 3.1% |
| rust | chunks | 11.3 | 38.4 | 75.3 | 4.4% |
| rust | avx2 | 7.88 | 35.3 | 69.5 | 3.4% |

Bản Go assembly tốn 36,5 ns ở 768 chiều, nhanh hơn bản tự nhiên 17,4 lần. Mọi bản AVX2 viết tay, bằng Go, C hay Rust, đều rơi vào khoảng 34 đến 36,5 ns ở 768 chiều và 67 đến 73 ns ở 1536 chiều, nhanh hơn bản NEON tốt nhất trên M3 (41,3 ns) chừng 15%.
Đáng chú ý nhất là bản `c-fast/naive`, tức vòng `for` ba dòng biên dịch với `-ffast-math`, đạt 33,6 ns, ngang hoặc nhỉnh hơn mọi bản viết tay. Đọc mã máy bằng `objdump` thì thấy lý do: clang sinh ra bốn cặp `vsubps` và `vfmadd231ps` trên bốn thanh ghi YMM mỗi vòng, cùng cấu trúc với vòng lặp chính trong `l2_amd64.s`. Trên x86, với C, viết tay không mua thêm được gì so với một cờ biên dịch; chỉ Go, vốn không có bước vector hóa, mới cần đến assembly.

Bước 4 không lặp lại được trên máy này: 8 thanh ghi tích lũy không nhanh hơn 4. Lý do nằm ở chỗ một thanh ghi YMM chứa 8 số chứ không phải 4, nên 4 thanh ghi YMM đã là 32 tổng chạy độc lập, bằng đúng 8 thanh ghi NEON trên M3. Theo mô hình độ trễ, 4 chuỗi FMA mỗi mắt xích 4 chu kỳ cho 32 phần tử mỗi 4 chu kỳ, tức 8 phần tử mỗi chu kỳ. Theo thông lượng, mỗi 8 phần tử cần hai lần đọc (`VMOVUPS` cho `a`, `VSUBPS` đọc thẳng `b`) và hai phép vector (`VSUBPS`, `VFMADD231PS`), trong khi nhân này có hai cổng đọc và hai cổng tính vector 256 bit, nên trần cũng là 8 phần tử mỗi chu kỳ. Bốn thanh ghi đã chạm trần thông lượng, thêm bốn thanh ghi nữa chỉ thêm việc. ((Số thanh ghi tích lũy cần tính theo số tổng đang chạy chứ không theo số thanh ghi: 4 thanh ghi YMM đã là 32 tổng, bằng 8 thanh ghi NEON.))

Có một điều tôi chưa giải thích được. Cả hai giới hạn trên đều dự đoán 96 chu kỳ cho 768 chiều, khoảng 20 ns, nhưng số đo là khoảng 35 ns. Chênh lệch giữa các cột cho thấy mỗi phần tử tốn khoảng 0,042 ns, cỡ 0,2 chu kỳ, tức chỉ khoảng 5 phần tử mỗi chu kỳ thay vì 8, và con số này như nhau từ 128 lên 768 chiều và từ 768 lên 1536 chiều. Vì 16 vector 128 chiều nằm gọn trong L1 còn 16 vector 1536 chiều thì không, việc dữ liệu tràn cache L1 48 KB không giải thích được khoảng chênh. Một ứng viên là các lần đọc 32 byte vắt qua ranh giới dòng cache 64 byte khi vector không căn lề 32 byte, nhưng tôi chưa kiểm; `perf stat` trên máy này là bước tiếp theo để trả lời.

File được gắn `//go:build amd64.v3`, nên nó chỉ được biên dịch khi bạn khai báo `GOAMD64=v3`, mức bảo đảm CPU có AVX2 và FMA. Cách này tránh phải dò tính năng CPU lúc chạy; bản `vecdb` ở chương 10 sẽ cần dò lúc chạy để một binary dùng được trên mọi máy.

## Trên nhân tiết kiệm điện

```
go run ./bench/runner run --chapter 01 --label ecore --only go --prefix "taskpolicy -b"
```

| Bản | Variant | 128 | 768 | 1536 | Dao động |
|---|---|---:|---:|---:|---:|
| go | naive | 262 | 1621 | 3779 | 49.3% |
| go | bce | 242 | 2359 | 3755 | 41.4% |
| go | unroll4 | 99.9 | 647 | 1337 | 57.0% |
| go | unroll8 | 76.8 | 509 | 880 | 34.5% |
| go | neon | 35.7 | 128 | 331 | 30.3% |

Mọi bản chậm đi hai đến ba lần, và độ dao động rất lớn nên chỉ nên đọc ở mức độ lớn.
Thứ tự giữa ba nhóm (một chuỗi, nhiều chuỗi, NEON) giữ nguyên: các bước tối ưu chính ở trên vẫn có lợi trên nhân yếu hơn. Khác biệt giữa `naive` và `bce` ở đây nằm trong nhiễu.

Máy x86 i7-11700 không có nhân tiết kiệm điện, nên mục này không có bản x86.

## Hệ thống thật làm thế nào

Mọi vector DB nghiêm túc đều viết tay phép này; không hệ thống nào trông vào compiler.

- **hnswlib** (C++): intrinsics SSE, AVX, AVX-512 cho L2 và tích vô hướng, chọn bản phù hợp lúc khởi động theo CPU. Có hàm riêng cho số chiều chia hết cho 16 và hàm riêng xử lý phần dư.
- **Faiss** (C++): một bộ hàm khoảng cách có bản AVX2, AVX-512, NEON. Ngoài hàm từng cặp, Faiss có các hàm tính một truy vấn với 4 vector cùng lúc, đúng hướng "tính theo lô" mà mục phí gọi hàm ở trên dẫn tới.
- **Qdrant** (Rust): intrinsics qua `std::arch`, dò tính năng CPU lúc chạy, có bản AVX, SSE, NEON. Tương ứng với bản `rust/neon` của chương này.
- **Weaviate** (Go): gặp đúng vấn đề của chương này và giải theo đúng cách này, là assembly cho Go. Điểm khác là họ không viết tay: họ viết C với intrinsics, biên dịch bằng clang, rồi dùng công cụ chuyển mã máy đó thành assembly của Go. Cách này lấy được chất lượng sinh mã của clang mà không trả phí cgo. ((Weaviate viết C intrinsics rồi chuyển mã máy clang sang Go assembly: chất lượng mã của clang, không trả phí cgo.))
- **Redis vector sets** (C): theo hiểu biết của tôi, Redis chuẩn hóa vector lúc thêm vào rồi chỉ dùng tích vô hướng, có đường AVX2 và AVX-512 riêng, và mặc định lượng tử hóa vector xuống 8 bit. Hãy đối chiếu với mã nguồn trước khi dựa vào chi tiết này.

Về phía Go: bản phát hành 1.26 có gói SIMD thử nghiệm bật bằng `GOEXPERIMENT`, theo tôi biết mới hỗ trợ x86. Nếu gói này trưởng thành và hỗ trợ ARM, phần assembly viết tay của chương này có thể thay bằng code Go. Hãy kiểm tra ghi chú phát hành của phiên bản bạn dùng.

Một kỹ thuật các hệ thống trên đều dùng mà chương này chưa làm: với khoảng cách cosine, chuẩn hóa mọi vector về độ dài 1 lúc ghi, thì lúc đọc chỉ cần tích vô hướng `Σ a[i]·b[i]`, bớt được phép trừ. ((Chuẩn hóa vector lúc ghi thì cosine chỉ còn là tích vô hướng, chuyển chi phí từ lúc đọc sang lúc ghi.))

## Tóm tắt: kỹ thuật và tác động

Hàm khoảng cách đi từ một chuỗi phụ thuộc dài 768 mắt xích tới chỗ bị chặn bởi số lệnh mỗi chu kỳ. Mỗi bước gỡ đúng giới hạn đang chặn, và bước nào không chạm vào giới hạn đó thì không nhanh hơn, dù bỏ được lệnh.

| Kỹ thuật | Tác động |
|---|---|
| Bỏ kiểm tra biên | Không nhanh hơn: nhánh nằm ngoài đường găng |
| Gỡ chuỗi phụ thuộc thành 4 rồi 8 chuỗi | 8 chuỗi xuống 130 ns, nhanh 5,8 lần; mô hình độ trễ chia số chuỗi khớp trong 6% |
| Cửa sổ 4 phần tử | Go kiểm biên một lần cho cả cửa sổ |
| ffast-math trong C | Vòng for tự nhiên nhanh 16 lần, đổi lấy giả định không có NaN hay vô cực |
| Viết sẵn tổng độc lập trong Rust | Compiler vector hóa mà không cần cờ; tự tách tay trong C lại chậm 4 lần |
| NEON viết tay trong Go assembly | 45,8 ns; vẫn bị chặn bởi chuỗi phụ thuộc |
| Tính theo lô thay vì gọi từng cặp | Chia đều phí gọi 6 đến 10 ns của Go assembly; cgo còn tốn thêm hơn 20 ns mỗi lần |
| 8 thanh ghi tích lũy | Chỉ thêm 10 đến 18%: đã hết đường ở vòng lặp, phải đổi bài toán |

Trên máy x86 i7-11700, ba dòng của bảng đổi kết luận. Tám biến tích lũy vô hướng không hơn bốn biến (200 so với 183 ns) vì hai lần đọc mỗi chu kỳ đã chặn ở 1 chu kỳ mỗi phần tử; clang `-O3` và Rust không còn lợi thế nhỏ nào so với Go vì phép cộng và FMA cùng trễ 4 chu kỳ; và 8 thanh ghi YMM không hơn 4 vì 4 thanh ghi đã chứa 32 tổng và chạm trần thông lượng. Kernel AVX2 viết tay, giờ đã được đo, đạt khoảng 35 ns ở 768 chiều, ngang với vòng lặp tự nhiên của C biên dịch với `-ffast-math`. Phí cgo giữ nguyên khoảng 22 ns, còn phí gọi Go assembly giảm xuống 1,3 đến 3,3 ns.

## Kiến thức đã dùng

| Kiến thức | Ở đâu trong chương |
|---|---|
| Chuỗi phụ thuộc, độ trễ lệnh | bước 0, 2, 3, 4 |
| Thực thi ngoài thứ tự | bước 2; hiệu ứng chồng lấn ở 128 chiều |
| Kiểm tra biên và cách bỏ | bước 1, 2 |
| Tối ưu sai chỗ thì vô ích | bước 1 |
| Vì sao compiler không vector hóa phép cộng số thực | đối chứng C và Rust |
| SIMD, NEON, AVX2, FMA | bước 3, mục x86 |
| Assembly của Go, giới hạn của trình hợp ngữ | bước 3 |
| Phí gọi hàm assembly, phí cgo | bước 3 |
| Đổi nút cổ chai sau mỗi bước | bước 2 (8 chuỗi), bước 4 |

## Tự kiểm tra

1. Không chạy code, dự đoán thời gian của một bản Go 2 biến tích lũy ở 768 chiều. Rồi viết và đo.
2. Bản `rust/chunks` đạt 53,2 ns không cần `unsafe`. Viết bản tương đương trong Go (mảng 16 tổng) và đo. Kết quả ở thí nghiệm 3 chương 0 gợi ý điều gì sẽ xảy ra?
3. Viết kernel tích vô hướng `Σ a[i]·b[i]` bằng Go assembly, dựa trên `l2_arm64.s`. Nó nhanh hơn L2 bao nhiêu, và vì sao không phải gấp đôi?
4. Sửa `l2neon` để nhận thẳng hai slice thay vì đi qua hàm bọc. Khoản phí cố định giảm được bao nhiêu?
5. Vì sao bộ test dùng độ dài 17 và 33 chứ không chỉ 16 và 32?
6. Thêm một bản cài đặt bằng ngôn ngữ thứ tư theo `bench/contract.md` và đưa nó vào bảng mà không sửa runner.
