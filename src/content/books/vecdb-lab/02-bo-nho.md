---
title: "Chương 2: Bộ nhớ"
pubDate: "2026-11-26"
published: true
description: "Bố cục phẳng, căn chỉnh, tính theo lô, prefetch và chi phí GC khi dữ liệu không còn nằm trong cache."
useKatex: false
---

Chương 1 đưa một phép khoảng cách 768 chiều xuống khoảng 45 ns, với điều kiện dữ liệu đã nằm sẵn trong L1.
Điều kiện đó không bao giờ đúng trong một vector DB thật: một trăm nghìn vector 768 chiều đã chiếm 307 MB, gấp 19 lần L2.

Chương này giữ nguyên kernel (bản NEON 8 thanh ghi của chương 1) và chỉ thay đổi một thứ: vector nằm ở đâu, và code tìm đến chúng bằng cách nào.

Kết quả cuối chương, ở 768 chiều, tính bằng ns cho một phép khoảng cách:

| Tình huống | ns | Ghi chú |
|---|---:|---|
| Vector trong L1 (chương 1) | 45 | mốc tính toán thuần túy |
| Đọc tuần tự, khối phẳng | 52 | gần bằng mốc |
| Đọc theo id, vector nằm rải rác | 420 | chậm hơn 8 lần |
| Đọc ngẫu nhiên, khối phẳng | 430 | đây là kiểu truy cập của HNSW |
| Đọc ngẫu nhiên, có prefetch | 135 | lấy lại hơn 3 lần |

Code: `lab/02-memory/`. Chạy lại: `go run ./bench/runner run --chapter 02`.

| Mục | Giá trị |
|---|---|
| CPU | Apple M3 Ultra |
| OS | Darwin 25.5.0 arm64 |
| clang | Apple clang version 21.0.0 (clang-2100.1.1.101) |
| go | go version go1.26.5 darwin/arm64 |
| rustc | rustc 1.96.0 (ac68faa20 2026-05-25) (Homebrew) |
| ngày đo | 2026-11-25 |

Chương này còn được đo lại trên một máy x86 chạy Linux, mọi bản C/C++ dịch bằng clang với -march=native, Go dịch với GOAMD64=v3, kernel là bản AVX2+FMA 8 thanh ghi viết lại bằng assembly Go theo đúng thuật toán của bản NEON:

| Mục | Giá trị |
|---|---|
| CPU | 11th Gen Intel(R) Core(TM) i7-11700 @ 2.50GHz |
| OS | Linux 7.0.0-43-generic x86_64 |
| clang | clang version 23.1.7 (https://github.com/llvm/llvm-project 6532c21545b74e8dbc62183785d397da73e2442e) |
| go | go version go1.26.10 linux/amd64 |
| rustc | rustc 1.100.1 (20ddd0171 2026-11-25) |
| ngày đo | 2026-12-03 |

Máy này có dòng cache 64 byte, trang 4 KB, L2 512 KB mỗi nhân và L3 16 MB dùng chung. Nó là máy bàn đang chạy giao diện đồ họa, bộ điều tốc CPU để ở chế độ powersave, nên cột dao động của các bảng x86 có thể lớn hơn.

Dữ liệu: 100.000 vector, ở 128 chiều (51 MB) và 768 chiều (307 MB). Cả hai đều lớn hơn L2.
Độ dao động ở chương này lớn hơn chương 1, có lúc tới 30 đến 40% ở các bản truy cập ngẫu nhiên, vì thời gian phụ thuộc vào trạng thái bộ nhớ của cả máy. Hãy đọc các số ở mức "gấp mấy lần", đừng so từng phần trăm.

## Bước 0: bản tự nhiên

Cách tự nhiên nhất để giữ nhiều vector trong Go là một slice các slice:

```go
vectors := make([][]float32, n)
for i := range vectors {
	vectors[i] = make([]float32, dim)
}
```

Mỗi vector là một lần cấp phát riêng. `vectors[i]` là một bộ ba (con trỏ, độ dài, sức chứa) nặng 24 byte, trỏ tới nơi dữ liệu thật sự nằm.

Bài kiểm tra đầu tiên, `scan`: tính khoảng cách từ truy vấn tới mọi vector, theo thứ tự id.

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | slices | 13.5 | 52.5 | 3.6% |
| go | slices-aged | 73.6 | 420 | 20.5% |
| go | flat | 13.2 | 52.5 | 4.8% |
| go | flat-unaligned | 13.6 | 54.2 | 2.1% |
| go | flat-batch | 9.83 | 51.6 | 6.4% |
| c | flat | 7.99 | 51.1 | 5.1% |
| c | flat-inline | 8.03 | 53.8 | 5.4% |
| rust | vecs | 8.45 | 60.0 | 4.4% |
| rust | vecs-aged | 71.8 | 404 | 24.0% |
| rust | flat | 7.99 | 51.3 | 3.9% |

| Bản | Variant | 128 | 768 |
|---|---|---:|---:|
| go | slices | 1.00× | 1.00× |
| go | slices-aged | 0.18× | 0.12× |
| go | flat | 1.02× | 1.00× |
| go | flat-unaligned | 0.99× | 0.97× |
| go | flat-batch | 1.37× | 1.02× |
| c | flat | 1.69× | 1.03× |
| c | flat-inline | 1.68× | 0.98× |
| rust | vecs | 1.59× | 0.87× |
| rust | vecs-aged | 0.19× | 0.13× |
| rust | flat | 1.68× | 1.02× |

Có hai dòng cho bố cục này, và chúng kể hai câu chuyện khác hẳn nhau.

**`slices`: 52,5 ns, không hề chậm.** Bản này cấp phát 100.000 vector liên tiếp trong một vòng lặp. Bộ cấp phát của Go xếp các khối cùng kích thước cạnh nhau, nên các vector tình cờ nằm liền nhau theo đúng thứ tự id. Duyệt qua chúng là truy cập tuần tự, và chương 0 đã cho thấy truy cập tuần tự gần như miễn phí.

**`slices-aged`: 420 ns, chậm hơn 8 lần.** Dữ liệu y hệt, code duyệt y hệt, chỉ khác là các vector được cấp phát theo thứ tự ngẫu nhiên. Vector số 0 nằm một nơi, vector số 1 nằm cách đó hàng chục MB.

Bản thứ hai mới là thực tế. Một DB chạy lâu thêm vector xen kẽ với hàng nghìn lần cấp phát khác, xóa, rồi thêm lại. Sau vài giờ, vị trí của vector trong bộ nhớ không còn liên quan gì đến id.
Benchmark nạp dữ liệu một lần rồi đo ngay sẽ luôn cho thấy bản đầu, và giấu mất bản sau. ((Mảng các slice chỉ nhanh nhờ may mắn lúc mới cấp phát; khi DB già đi, vector nằm rải rác và cùng phép quét chậm 8 lần.))

Rust cho đúng kết quả đó với `Vec<Vec<f32>>`: 60 ns khi cấp phát theo thứ tự, 404 ns khi không. Đây không phải chuyện của ngôn ngữ; đây là chuyện dữ liệu nằm ở đâu.

**Vì sao 420 ns, khi một lần đọc RAM chỉ tốn khoảng 130 ns?** Một vector 768 chiều dài 3072 byte, tức 24 dòng cache. Nhảy tới một vector ở chỗ lạ không phải một lần trượt cache mà là một loạt: dòng đầu tiên phải chờ trọn vẹn, và bộ nạp trước của CPU cần thấy vài dòng liên tiếp mới bắt đầu kéo trước phần còn lại. Mỗi vector lại nằm trên một trang bộ nhớ khác, nên thêm cả chi phí dịch địa chỉ.

**Trên x86 (i7-11700, Linux).**

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | slices | 23.0 | 126 | 3.2% |
| go | slices-aged | 65.9 | 225 | 7.8% |
| go | flat | 20.9 | 124 | 3.2% |
| go | flat-unaligned | 21.5 | 126 | 2.5% |
| go | flat-batch | 20.9 | 124 | 3.1% |
| c | flat | 20.4 | 124 | 4.0% |
| c | flat-inline | 20.7 | 125 | 8.5% |
| rust | vecs | 22.6 | 128 | 2.3% |
| rust | vecs-aged | 71.7 | 237 | 1.6% |
| rust | flat | 20.4 | 124 | 2.6% |

Kết luận vẫn đứng, nhưng khoảng cách hẹp lại rất nhiều: ở 768 chiều `slices-aged` mất 225 ns so với 126 ns của `slices`, tức chậm 1,8 lần chứ không phải 8 lần, và ở 128 chiều là 2,9 lần. Khoảng cách hẹp lại từ cả hai phía. Quét tuần tự trên máy này chậm hơn hẳn M3: 124 ns cho 3072 byte là khoảng 25 GB mỗi giây, và đó là trần của một nhân. Trong khi đó đọc rải rác lại rẻ hơn M3 về số tuyệt đối, 225 so với 420 ns. Rust với `Vec<Vec<f32>>` cho cùng tỉ lệ, 128 và 237 ns.

## Bước 1: khối phẳng

Thay vì `n` lần cấp phát, dùng một lần cấp phát chứa mọi vector nối đuôi nhau:

```go
base := make([]float32, n*dim)

// vector thứ i:
v := base[i*dim : (i+1)*dim]
```

**Kết quả: 52,5 ns**, bằng đúng bản `slices` lúc mới cấp phát. Trên x86 cũng vậy: 124 so với 126 ns.

Về tốc độ thuần túy, khối phẳng không nhanh hơn bố cục slice ở trạng thái tốt nhất. Cái nó mang lại là sự bảo đảm: ((Khối phẳng không nhanh hơn ở trạng thái tốt nhất, nhưng bảo đảm thứ tự bộ nhớ trùng id, địa chỉ tính bằng một phép nhân, và GC chỉ thấy một đối tượng.))

- **Thứ tự trong bộ nhớ luôn trùng với thứ tự id**, bất kể DB đã chạy bao lâu. Bố cục slice chỉ có được điều này nhờ may mắn.
- **Địa chỉ của vector tính được từ id** bằng một phép nhân, không cần đọc bộ nhớ. Với bố cục slice, muốn biết vector `i` ở đâu phải đọc `vectors[i]` trước, tức thêm một lần đọc có thể trượt cache. Điều này trở nên quan trọng ở bước 4.
- **Ít bộ nhớ hơn.** Không còn 24 byte tiêu đề slice cho mỗi vector, không còn phần dư do bộ cấp phát làm tròn kích thước.
- **Một đối tượng thay cho `n` đối tượng** với bộ dọn rác. Bước 5 đo điều này.

Cái giá là khối phẳng không tự lớn lên được. Thêm vector vượt quá sức chứa đòi hỏi cấp phát khối mới và chép toàn bộ. Các chương sau xử lý bằng cách cấp phát theo từng đoạn lớn cố định.

## Bước 2: căn chỉnh

Một lời khuyên quen thuộc: căn dữ liệu theo dòng cache (128 byte trên máy này), nếu không các lệnh đọc vector sẽ nằm vắt qua ranh giới hai dòng và chậm đi.

Bản `flat-unaligned` kiểm tra điều đó bằng cách đặt cả khối lệch đi 4 byte.

**Kết quả: 54,2 so với 52,5 ns, trong phạm vi nhiễu.** Trên CPU này, đọc lệch căn không tốn kém đo được trong bài toán này.

**Trên x86 (i7-11700, Linux).** Dòng cache ở đây chỉ 64 byte, nên một lệnh đọc 32 byte của AVX2 lệch 4 byte vắt qua ranh giới dòng thường hơn trên M3. Dù vậy kết quả vẫn trong phạm vi nhiễu: 126 so với 124 ns ở 768 chiều, 21,5 so với 20,9 ns ở 128 chiều.

Căn chỉnh theo dòng cache vẫn có lý do tồn tại, nhưng lý do đó là tranh chấp giữa các luồng (false sharing), không phải tốc độ đọc. Chương 6 quay lại chủ đề này với một thí nghiệm cho thấy nó thật sự gây hại. ((Đọc lệch căn không tốn kém đo được trên CPU này; lý do thật để căn theo dòng cache là tránh false sharing giữa các luồng.))

## Bước 3: tính theo lô

Chương 1 để lại một khoản nợ: mỗi lần gọi hàm assembly từ Go tốn thêm 6 đến 10 ns cố định, và có dự đoán rằng nên gọi một lần cho cả lô vector.

Bản `flat-batch` làm điều đó. Hàm assembly nhận truy vấn, con trỏ tới vector đầu tiên, số vector, và ghi các khoảng cách ra một mảng:

```go
// func l2neon8Batch(q, base *float32, dim, n int, out *float32)

for i := 0; i < c.N; i += block {        // block = 256
	n := min(block, c.N-i)
	out := s.out[:n]
	L2Batch(q, s.base[i*c.Dim:], out)
	for _, d := range out {
		sum += float64(d)
	}
}
```

Vòng lặp qua các vector nằm trong assembly (`lab/02-memory/go/l2_arm64.s`): sau mỗi vector, con trỏ dữ liệu đã đứng sẵn ở đầu vector kế tiếp, chỉ cần đưa con trỏ truy vấn về đầu.
Lô 256 vector là để mảng kết quả (1 KB) nằm gọn trong L1.

**Kết quả:**

| | 128 chiều | 768 chiều |
|---|---:|---:|
| `flat`, một lần gọi mỗi vector | 13,2 | 52,5 |
| `flat-batch` | 9,83 | 51,6 |
| C, kernel được inline | 8,03 | 53,8 |

Ở 128 chiều nhanh hơn 26% và tiến gần tới C. Ở 768 chiều không đổi gì.

Lý do ở 768 chiều: 52 ns cho 3072 byte là khoảng 58 GB mỗi giây. Vòng quét đã chạm trần tốc độ đưa dữ liệu từ RAM về CPU; bớt vài nanô giây phí gọi hàm không giúp được khi CPU đang ngồi chờ dữ liệu. Cùng lý do đó, bản C có inline hay không cũng như nhau. ((Tính theo lô bỏ phí gọi assembly: nhanh 26% ở 128 chiều, nhưng vô ích ở 768 chiều vì vòng quét đã chạm trần băng thông khoảng 58 GB mỗi giây.))

Đây lại là bài học của bước 1 chương 1: chỉ tối ưu đúng nút cổ chai mới có tác dụng, và nút cổ chai thay đổi theo kích thước dữ liệu.

**Trên x86 (i7-11700, Linux).** Tính theo lô không giúp gì ở cả hai cột: `flat` và `flat-batch` cùng 20,9 ns ở 128 chiều và cùng 124 ns ở 768 chiều, còn C có inline hay không là 20,4 và 20,7 ns. Lý do vẫn là băng thông, chỉ khác là ở máy này trần đến sớm hơn. 512 byte trong 20,9 ns là khoảng 24,5 GB mỗi giây, 3072 byte trong 124 ns là khoảng 24,8 GB mỗi giây; hai cột chạm cùng một trần, nên ngay cả vector 128 chiều cũng đã là bài toán chờ bộ nhớ, và phí gọi hàm bị che hoàn toàn. Cùng một kỹ thuật, ở cùng 128 chiều, nhanh 26% trên M3 mà vô dụng trên x86, vì nút cổ chai nằm ở chỗ khác.

## Truy cập ngẫu nhiên: số phận của HNSW

Mọi thứ ở trên là quét tuần tự. Nhưng chỉ mục HNSW của chương 4 không quét: nó đi từ một nút sang các hàng xóm của nút đó, và hàng xóm của một vector có thể nằm bất cứ đâu trong bộ nhớ.

Bài kiểm tra thứ hai, `gather`, mô phỏng đúng điều đó: tính khoảng cách tới mọi vector, mỗi vector đúng một lần, theo một thứ tự ngẫu nhiên cho trước. Dữ liệu nằm trong khối phẳng.

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | flat | 86.5 | 430 | 13.7% |
| go | batch | 73.7 | 418 | 15.0% |
| go | batch-pf2 | 30.1 | 135 | 23.6% |
| go | batch-pf4 | 22.2 | 136 | 8.8% |
| go | batch-pf16 | 14.3 | 142 | 5.6% |
| c | plain | 80.0 | 410 | 27.7% |
| c | pf-a2-all | 29.0 | 129 | 15.9% |
| c | pf-a4-l1 | 57.6 | 366 | 40.3% |
| c | pf-a4-all | 20.5 | 129 | 17.5% |
| c | pf-a16-all | 11.8 | 135 | 4.6% |
| rust | plain | 71.2 | 411 | 35.3% |
| rust | pf4 | 20.6 | 129 | 12.9% |
| rust | pf16 | 11.8 | 134 | 6.5% |

| Bản | Variant | 128 | 768 |
|---|---|---:|---:|
| go | flat | 1.00× | 1.00× |
| go | batch | 1.17× | 1.03× |
| go | batch-pf2 | 2.88× | 3.19× |
| go | batch-pf4 | 3.89× | 3.16× |
| go | batch-pf16 | 6.06× | 3.03× |
| c | plain | 1.08× | 1.05× |
| c | pf-a2-all | 2.98× | 3.33× |
| c | pf-a4-l1 | 1.50× | 1.17× |
| c | pf-a4-all | 4.22× | 3.34× |
| c | pf-a16-all | 7.33× | 3.19× |
| rust | plain | 1.21× | 1.05× |
| rust | pf4 | 4.20× | 3.34× |
| rust | pf16 | 7.31× | 3.20× |

**`flat`: 430 ns ở 768 chiều.** Bằng với `slices-aged`. Khối phẳng không cứu được truy cập ngẫu nhiên; khi thứ tự thăm đã ngẫu nhiên thì dữ liệu xếp đẹp đến đâu cũng vậy.

**`batch`: 418 ns.** Đưa vòng lặp vào assembly cũng không giúp gì.

So với mốc 45 ns của chương 1, chín phần mười thời gian ở đây là chờ bộ nhớ. Kernel đã được tối ưu 16 lần ở chương trước giờ chỉ còn là phần nhỏ của bài toán. ((Với truy cập ngẫu nhiên kiểu HNSW, chín phần mười thời gian là chờ bộ nhớ; khối phẳng hay vòng lặp trong assembly đều không cứu được.))

**Trên x86 (i7-11700, Linux).**

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | flat | 65.4 | 223 | 2.1% |
| go | batch | 66.2 | 224 | 1.5% |
| go | batch-pf2 | 46.7 | 191 | 3.2% |
| go | batch-pf4 | 45.6 | 192 | 4.3% |
| go | batch-pf16 | 45.2 | 205 | 2.0% |
| c | plain | 66.8 | 226 | 2.2% |
| c | pf-a2-all | 46.9 | 196 | 3.3% |
| c | pf-a4-l1 | 56.5 | 197 | 2.7% |
| c | pf-a4-all | 46.4 | 196 | 1.9% |
| c | pf-a16-all | 45.7 | 208 | 2.4% |
| rust | plain | 68.4 | 230 | 3.0% |
| rust | pf4 | 45.8 | 195 | 1.9% |
| rust | pf16 | 45.6 | 209 | 2.2% |

| Bản | Variant | 128 | 768 |
|---|---|---:|---:|
| go | flat | 1.00× | 1.00× |
| go | batch | 0.99× | 1.00× |
| go | batch-pf2 | 1.40× | 1.16× |
| go | batch-pf4 | 1.43× | 1.16× |
| go | batch-pf16 | 1.45× | 1.09× |
| c | plain | 0.98× | 0.99× |
| c | pf-a2-all | 1.39× | 1.14× |
| c | pf-a4-l1 | 1.16× | 1.13× |
| c | pf-a4-all | 1.41× | 1.13× |
| c | pf-a16-all | 1.43× | 1.07× |
| rust | plain | 0.96× | 0.97× |
| rust | pf4 | 1.43× | 1.14× |
| rust | pf16 | 1.43× | 1.07× |

Không prefetch, `flat` mất 223 ns ở 768 chiều, chỉ bằng một nửa con số 430 ns của M3. So với mốc khoảng 35 ns của kernel AVX2 khi dữ liệu nằm trong L1 ở chương 1, khoảng 85% thời gian vẫn là chờ bộ nhớ, nên kết luận của mục này đứng vững. Điều khác là khoảng cách giữa ngẫu nhiên và tuần tự: 223 so với 124 ns, chỉ 1,8 lần thay vì 8 lần, vì trên máy này chính quét tuần tự đã bị trần khoảng 25 GB mỗi giây của một nhân giữ lại. Phần mà prefetch có thể lấy lại vì thế nhỏ hơn nhiều, và cột tăng tốc ở bảng thứ hai khiêm tốn hơn hẳn M3, như bước 4 sẽ bàn.

## Bước 4: prefetch

Thí nghiệm 2 của chương 0 đã chỉ ra lối thoát: CPU chờ được nhiều lần đọc cùng lúc, miễn là nó biết địa chỉ sớm.

Trong `gather`, danh sách id có sẵn từ đầu. Ta biết vector nào sẽ cần sau 4 bước nữa, và vì dữ liệu nằm trong khối phẳng, địa chỉ của nó tính được ngay bằng một phép nhân. Lệnh prefetch nói với CPU: hãy bắt đầu kéo địa chỉ này về cache, tôi sẽ cần nó sau. Lệnh này không chờ, không gây lỗi, và không đổi kết quả chương trình. ((Ý giá trị nhất chương: biết trước id và tính được địa chỉ từ id thì prefetch biến chờ nối đuôi thành chờ song song, nhanh 3,2 lần ở 768 chiều.))

Bản C:

```c
for (size_t i = 0; i < n; i++) {
    if (i + ahead < n) {
        const char *p = (const char *)(base + (size_t)ids[i + ahead] * dim);
        for (size_t off = 0; off < bytes; off += LINE)  // mỗi dòng cache một lệnh: LINE = 128 trên M3, 64 trên x86
            __builtin_prefetch(p + off, 0, 3);
    }
    sum += l2_neon8(query, base + (size_t)ids[i] * dim, dim);
}
```

Go không có hàm prefetch công khai, nên nó nằm trong assembly, bằng lệnh `PRFM`:

```
	MOVWU (R7)(R11<<2), R12     // id của vector sẽ cần sau `ahead` bước
	MUL   R10, R12, R12
	ADD   R1, R12, R12          // địa chỉ của nó
	MOVD  R10, R13              // số byte cần gọi về
gatherpf:
	PRFM (R12), PLDL1KEEP       // một lệnh cho mỗi dòng cache 128 byte
	ADD  $128, R12
	SUBS $128, R13, R13
	BGT  gatherpf
```

Rust cũng không có hàm prefetch ổn định; bản Rust chèn thẳng lệnh `prfm` bằng `asm!`.

**Kết quả ở 768 chiều: 430 → 135 ns, nhanh hơn 3,2 lần.** Ở 128 chiều: 86,5 → 14,3 ns, nhanh hơn 6 lần, gần bằng tốc độ quét tuần tự (13,2 ns).

Hai tham số quyết định hiệu quả.

**Gọi về bao nhiêu dòng.** Bản C `pf-a4-l1` chỉ gọi dòng cache đầu tiên của mỗi vector. Ở 768 chiều nó gần như vô dụng: 366 ns. Một vector 768 chiều có 24 dòng; gọi trước 1 dòng thì 23 dòng còn lại vẫn phải chờ. Phải gọi cả vector. ((Phải prefetch đủ mọi dòng cache của vector; chỉ gọi dòng đầu thì gần như vô dụng, vẫn 366 ns.))

**Gọi trước bao xa.**

| Gọi trước | 128 chiều | 768 chiều |
|---|---:|---:|
| không prefetch | 73,7 | 418 |
| 2 vector | 30,1 | 135 |
| 4 vector | 22,2 | 136 |
| 16 vector | 14,3 | 142 |

Ở 128 chiều, xa hơn thì tốt hơn. Ở 768 chiều, 2 là đủ và xa hơn không giúp thêm.
Quy tắc ước lượng: khoảng cách prefetch bằng độ trễ bộ nhớ chia cho thời gian xử lý một phần tử. Một lần đọc RAM mất khoảng 130 ns. Xử lý một vector 128 chiều mất khoảng 10 ns, nên phải gọi trước hơn chục vector thì dữ liệu mới kịp về. Xử lý một vector 768 chiều mất hơn 100 ns, nên gọi trước một hai vector là vừa. ((Khoảng cách prefetch bằng độ trễ bộ nhớ chia thời gian xử lý một vector: vector ngắn cần gọi trước hơn chục, vector 768 chiều một hai là đủ.))
Gọi quá xa có hại theo cách khác: dữ liệu về sớm rồi bị đẩy khỏi cache trước khi kịp dùng.

**Giới hạn còn lại.** 135 ns cho 3072 byte là khoảng 23 GB mỗi giây, vẫn chậm hơn 2,5 lần so với quét tuần tự. Prefetch biến chờ nối đuôi thành chờ song song, nhưng không làm RAM nhanh hơn. Muốn vượt mốc này thì phải đọc ít byte hơn cho mỗi vector, và đó là việc của lượng tử hóa ở chương 5. ((Prefetch không làm RAM nhanh hơn: vẫn chậm 2,5 lần so với quét tuần tự, muốn vượt mốc này phải đọc ít byte hơn mỗi vector.))

**Trên x86 (i7-11700, Linux).** Ở đây code prefetch bước theo dòng 64 byte, nên một vector 768 chiều cần 48 lệnh `PREFETCHT0` thay vì 24 lệnh `PRFM`. Kết quả ở bảng x86 phía trên nhỏ hơn M3 rất nhiều: ở 768 chiều, 223 → 191 ns, chỉ nhanh 1,16 lần; ở 128 chiều, 65,4 → 45,2 ns, nhanh 1,45 lần. Ba bản Go, C, Rust cho cùng mức đó, nên đây là đặc điểm của máy chứ không phải của cài đặt.

Hai quy tắc về tham số cũng đổi. Bản `pf-a4-l1`, chỉ gọi dòng đầu, ở 768 chiều đạt 197 ns, ngang bản gọi cả vector (196 ns), trong khi trên M3 nó gần như vô dụng. Điều này khớp với việc bộ nạp trước phần cứng của Intel tự kéo tiếp các dòng liền sau trong cùng trang 4 KB khi thấy chúng được đọc tuần tự: trên máy này phần đắt chủ yếu là lần trượt đầu tiên của mỗi vector, phần còn lại phần cứng đã lo. Ở 128 chiều thì gọi cả vector vẫn hơn (46,4 so với 56,5 ns). Về khoảng cách, gọi trước 16 vector ở 768 chiều lại chậm hơn (205 đến 209 ns so với 191 đến 196 ns), còn ở 128 chiều gọi trước 2, 4 hay 16 vector đều quanh 45 đến 47 ns, không tốt dần lên như trên M3. ((Trên x86 prefetch chỉ nhanh 1,16 lần ở 768 chiều, và gọi riêng dòng đầu đã đủ, vì bộ nạp trước phần cứng tự kéo phần còn lại của vector.))

Giới hạn còn lại cũng khác. 191 ns cho 3072 byte là khoảng 16 GB mỗi giây, chậm hơn quét tuần tự 1,5 lần chứ không phải 2,5 lần. Riêng ở 128 chiều, bản có prefetch dừng ở khoảng 45 ns, gấp đôi quét tuần tự (20,9 ns), trong khi trên M3 nó gần chạm mức quét tuần tự; tôi chưa giải thích được vì sao trên máy này nó dừng ở đó.

## Bước 5: bộ nhớ và bộ dọn rác

Go tự thu hồi bộ nhớ không còn dùng. Để làm việc đó, bộ dọn rác (GC) định kỳ đi qua mọi đối tượng còn sống trên heap và đánh dấu chúng. Chi phí của một lượt tỉ lệ với số đối tượng và số con trỏ phải lần theo, không phải với số byte.

Thí nghiệm `gc`: giữ 128 MB vector (một triệu vector 32 chiều) theo ba cách, rồi đo thời gian một lượt `runtime.GC()`.

| Bản | Variant | 128M | Dao động |
|---|---|---:|---:|
| go | slices | 4.48 | 2.7% |
| go | flat | 0.27 | 11.5% |
| go | mmap | 0.32 | 14.0% |

Bảng tính bằng mili giây cho một lượt GC: 4,5 ms với một triệu slice, 0,27 ms với một khối phẳng, 0,32 ms với bộ nhớ lấy thẳng từ hệ điều hành. ((Chi phí GC theo số đối tượng và con trỏ, không theo số byte: một khối phẳng không chứa con trỏ giảm một lượt GC từ 4,5 ms xuống 0,27 ms.))

- **`slices`:** GC phải đi qua một triệu tiêu đề slice và đánh dấu một triệu đối tượng. Mỗi lượt GC tốn thêm hơn 4 ms thời gian CPU, và nó lặp lại mãi chừng nào chương trình còn cấp phát.
- **`flat`:** một đối tượng duy nhất, và vì kiểu `float32` không chứa con trỏ, GC đánh dấu nó rồi đi tiếp mà không nhìn vào bên trong. Phần 0,27 ms là chi phí cố định của một lượt GC trên chương trình này.
- **`mmap`:** bộ nhớ xin trực tiếp từ hệ điều hành, GC không biết đến sự tồn tại của nó. Thời gian ngang với `flat`.

**Trên x86 (i7-11700, Linux).**

| Bản | Variant | 128M | Dao động |
|---|---|---:|---:|
| go | slices | 5.07 | 1.5% |
| go | flat | 0.08 | 0.9% |
| go | mmap | 0.08 | 23.6% |

Kết luận giữ nguyên, thậm chí rõ hơn: một triệu slice tốn 5,07 ms mỗi lượt GC, còn khối phẳng và bộ nhớ `mmap` cùng 0,08 ms, chênh khoảng 63 lần. Phần chi phí cố định của một lượt GC trên máy này nhỏ hơn M3 (0,08 so với 0,27 ms), nên tỉ lệ mới lớn như vậy; chi phí cho mỗi đối tượng thì hai máy cùng cỡ.

Về thời gian GC, `flat` và `mmap` ngang nhau. Khác biệt giữa hai cách nằm ở chỗ khác:

- Go quyết định khi nào chạy GC dựa trên kích thước heap. Khối phẳng nằm trên heap nên được tính vào; với thiết lập mặc định, Go cho phép heap lớn gấp đôi phần đang sống trước khi dọn. Bộ nhớ `mmap` nằm ngoài phép tính đó. ((Bộ nhớ mmap nằm ngoài heap nên không đẩy nhịp GC, và ánh xạ thẳng được từ file để khởi động nhanh.))
- Bộ nhớ `mmap` có thể ánh xạ thẳng từ một file. Chương 8 dùng điều này để khởi động DB mà không phải đọc và dựng lại chỉ mục.

Cách xin bộ nhớ ngoài heap trong Go:

```go
b, err := syscall.Mmap(-1, 0, size,
	syscall.PROT_READ|syscall.PROT_WRITE,
	syscall.MAP_ANON|syscall.MAP_PRIVATE)
vectors := unsafe.Slice((*float32)(unsafe.Pointer(unsafe.SliceData(b))), size/4)
```

Đổi lại là ba trách nhiệm mà GC vốn gánh thay:

1. Phải tự trả bộ nhớ bằng `syscall.Munmap`. Quên thì rò rỉ; trả sớm thì chương trình sập khi đọc.
2. Không được cất con trỏ Go vào vùng nhớ này. GC không nhìn vào đó, nên nó sẽ thu hồi đối tượng mà con trỏ ấy trỏ tới.
3. Vì lý do thứ hai, mọi cấu trúc đặt ngoài heap phải dùng chỉ số thay cho con trỏ. Đồ thị HNSW ở chương 4 lưu hàng xóm bằng id kiểu `uint32`, không phải `*Node`.

Điểm thứ ba thoạt nhìn là ràng buộc, nhưng thực ra là lợi thế: id 4 byte gọn bằng nửa con trỏ 8 byte, và cấu trúc không có con trỏ thì ghi thẳng ra đĩa được. ((Lưu hàng xóm bằng id uint32 thay con trỏ: gọn bằng nửa, an toàn ngoài heap, và ghi thẳng ra đĩa được.))

## Trang lớn (chỉ trên Linux)

Mỗi vector 768 chiều nằm trên một trang 16 KB khác nhau, và truy cập ngẫu nhiên trên 307 MB chạm vào khoảng 19.000 trang, nhiều hơn số ô của TLB.
Trên x86 trang chỉ 4 KB, nên cùng 307 MB là khoảng 75.000 trang, và gần như mỗi lần nhảy tới một vector mới đều trượt TLB.
Trên Linux có thể xin trang lớn 2 MB bằng `madvise(MADV_HUGEPAGE)` để một ô TLB phủ được nhiều dữ liệu hơn.
macOS trên ARM không cung cấp cơ chế tương đương cho ứng dụng, nên thí nghiệm này chỉ đo được trên máy x86 chạy Linux.

Bốn bản mới của `gather` chép vector vào một vùng `mmap` rồi đánh dấu vùng đó bằng `MADV_NOHUGEPAGE` (đuôi `-4k`, ép dùng trang 4 KB) hoặc `MADV_HUGEPAGE` (đuôi `-2m`, xin trang lớn 2 MB qua cơ chế transparent huge pages). Mỗi kiểu trang được đo với vòng lặp không prefetch (`flat`) và với prefetch trước 4 vector (`batch-pf4`). Lời xin chỉ là gợi ý, nên cần kiểm tra hệ điều hành có cấp thật không: bộ đếm `AnonHugePages` báo 51.200 kB ở 128 chiều và 301.056 kB ở 768 chiều, tức 25 và 147 trang 2 MB, phủ trọn khối vector.

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | flat | 65.4 | 223 | 2.1% |
| go | batch-pf4 | 45.6 | 192 | 4.3% |
| go | flat-4k | 64.8 | 223 | 3.6% |
| go | flat-2m | 58.3 | 192 | 1.7% |
| go | batch-pf4-4k | 45.3 | 194 | 9.1% |
| go | batch-pf4-2m | 46.2 | 180 | 2.1% |

| Bản | Variant | 128 | 768 |
|---|---|---:|---:|
| go | flat | 1.00× | 1.00× |
| go | batch-pf4 | 1.43× | 1.16× |
| go | flat-4k | 1.01× | 1.00× |
| go | flat-2m | 1.12× | 1.16× |
| go | batch-pf4-4k | 1.44× | 1.15× |
| go | batch-pf4-2m | 1.41× | 1.23× |

`flat-4k` cho đúng số của `flat` (64,8 so với 65,4 ns, 223 so với 223 ns), nghĩa là khối phẳng trên heap của Go vốn đã chạy trên trang 4 KB: ở chế độ madvise của máy này, Linux chỉ cấp trang lớn cho vùng nào xin.

Khi không có prefetch, trang lớn có tác dụng rõ: 64,8 → 58,3 ns ở 128 chiều (nhanh 1,11 lần) và 223 → 192 ns ở 768 chiều (nhanh 1,16 lần). Ở 768 chiều, riêng việc đổi kiểu trang đã ngang với toàn bộ lợi ích của prefetch (192 so với 191 đến 196 ns), mà không phải sửa vòng lặp nào. Với 147 trang lớn, cả khối vector nằm gọn trong TLB, nên phần dò bảng trang của mỗi lần nhảy tới vector mới biến mất.

Khi đã có prefetch, hai kỹ thuật phần lớn trùng nhau. Ở 128 chiều trang lớn không thêm gì (45,3 so với 46,2 ns). Ở 768 chiều nó đưa 194 xuống 180 ns, số tốt nhất của chương trên máy này, nhưng chênh 7% đó chỉ ngang cột dao động 9,1% của bản `batch-pf4-4k`, nên chỉ nên coi là một cải thiện nhỏ chưa chắc chắn. Sự trùng nhau này có lý do: lệnh prefetch cũng phải dịch địa chỉ trước khi gọi dữ liệu về, nên khi nó chạy trước vài vector thì phép dò bảng trang cũng đã được làm trước, và trang lớn không còn gì nhiều để tiết kiệm. ((Trang lớn 2 MB nhanh 1,16 lần khi truy cập ngẫu nhiên không prefetch ở 768 chiều trên x86, ngang toàn bộ lợi ích của prefetch; đã có prefetch thì gần như không thêm gì. macOS trên ARM không đo được.))

## Hệ thống thật làm thế nào

- **hnswlib** để mọi thứ của tầng 0 trong một khối nhớ liền: với mỗi nút, danh sách hàng xóm rồi đến vector rồi đến nhãn, kích thước mỗi nút cố định, địa chỉ tính từ id. Trong vòng lặp duyệt hàng xóm, nó prefetch dữ liệu của hàng xóm kế tiếp trước khi tính khoảng cách tới hàng xóm hiện tại, đúng kỹ thuật ở bước 4.
- **Faiss** lưu vector trong một mảng phẳng và có các hàm khoảng cách tính 4 vector mỗi lần gọi, đúng hướng của bước 3.
- **Qdrant** lưu vector trong các khối lớn, có thể là file ánh xạ bộ nhớ, tách khỏi đồ thị.
- **Redis** viết bằng C nên không có bộ dọn rác, nhưng gặp đúng vấn đề của `slices-aged`: mỗi nút là một lần cấp phát riêng và bộ nhớ phân mảnh dần theo thời gian. Redis có cơ chế chống phân mảnh chủ động để xử lý việc đó.
- **Các hệ thống viết bằng Go** phải tính đến chi phí ở bước 5. Hướng chung là giảm số đối tượng trên heap: dùng mảng phẳng và chỉ số thay cho cấu trúc nhiều con trỏ.

Các mô tả trên là theo hiểu biết của tôi về thiết kế của từng hệ thống; chi tiết có thể đã đổi giữa các phiên bản.

## Tóm tắt: kỹ thuật và tác động

Bố cục bộ nhớ quyết định tốc độ quét, nhưng khi truy cập ngẫu nhiên như HNSW thì chín phần mười thời gian là chờ RAM. Khi đó chỉ còn hai cách: cho CPU biết trước địa chỉ để chờ song song, hoặc đọc ít byte hơn mỗi vector.

| Kỹ thuật | Tác động |
|---|---|
| Khối phẳng thay mảng các slice | Không bị chậm 8 lần khi DB già đi; địa chỉ tính bằng một phép nhân, GC chỉ thấy một đối tượng |
| Căn theo dòng cache | Không nhanh hơn khi đọc; lý do thật là tránh false sharing |
| Tính theo lô | Nhanh 26% ở 128 chiều, vô ích ở 768 chiều vì đã chạm trần khoảng 58 GB mỗi giây |
| Prefetch đủ mọi dòng cache của vector | Nhanh 3,2 lần khi truy cập ngẫu nhiên ở 768 chiều; vẫn chậm 2,5 lần so với quét tuần tự |
| Khối không chứa con trỏ | Một lượt GC từ 4,5 ms xuống 0,27 ms |
| Bộ nhớ mmap, láng giềng lưu bằng id uint32 | Nằm ngoài heap, gọn bằng nửa con trỏ, ghi thẳng ra đĩa được |
| Trang lớn 2 MB, chỉ đo trên x86 Linux | Không prefetch: nhanh 1,16 lần ở 768 chiều; đã có prefetch thì gần như không thêm gì |

Trên x86 (i7-11700, Linux), các kết luận về bố cục, căn chỉnh và GC giữ nguyên, nhưng mọi khoảng chênh liên quan tới truy cập bộ nhớ đều co lại vì quét tuần tự đã bị trần khoảng 25 GB mỗi giây của một nhân: bố cục rải rác chỉ chậm 1,8 lần thay vì 8 lần, tính theo lô không giúp cả ở 128 chiều, và prefetch chỉ nhanh 1,16 lần ở 768 chiều, đến mức chỉ gọi dòng đầu của vector cũng đủ. Khoảng chênh GC thì ngược lại, lớn hơn: 5,07 ms xuống 0,08 ms.

## Kiến thức đã dùng

| Kiến thức | Ở đâu trong chương |
|---|---|
| Tính cục bộ không gian, bộ nạp trước phần cứng | bước 0, 1 |
| Bố cục dữ liệu: mảng con trỏ so với mảng phẳng | bước 0, 1 |
| Benchmark trên bộ nhớ mới cấp phát che giấu phân mảnh | bước 0 |
| Căn chỉnh theo dòng cache | bước 2 (không có tác dụng ở đây) |
| Phí gọi hàm, tính theo lô | bước 3 |
| Trần băng thông bộ nhớ | bước 3, 4 |
| Song song mức bộ nhớ, prefetch bằng phần mềm | bước 4 |
| Chọn khoảng cách prefetch | bước 4 |
| GC quét gì, chi phí theo số đối tượng | bước 5 |
| Bộ nhớ ngoài heap, `mmap`, chỉ số thay con trỏ | bước 5 |
| TLB và trang lớn | mục trang lớn (đo trên x86 Linux) |

## Tự kiểm tra

1. Bản `slices` nhanh ngang `flat`. Thiết kế một thí nghiệm cho thấy nó chậm dần khi DB "già đi": xen kẽ thêm và xóa vector, đo lại sau mỗi đợt.
2. Dự đoán khoảng cách prefetch tốt nhất cho vector 1536 chiều, rồi thêm 1536 vào ma trận của chương 02 trong `bench/impls.json` và kiểm chứng.
3. Trong `gather`, thử gọi trước 12 dòng đầu của mỗi vector 768 chiều thay vì cả 24. Kết quả nằm ở đâu giữa 135 và 366 ns, và điều đó nói gì về bộ nạp trước phần cứng?
4. Thí nghiệm `gc` dùng vector 32 chiều. Chạy lại với cùng 128 MB nhưng vector 768 chiều. Thời gian GC của bản `slices` thay đổi thế nào, vì sao?
5. Viết một kiểu `Arena` cấp phát theo từng đoạn `mmap` 64 MB, cho phép thêm vector mà không bao giờ phải chép dữ liệu cũ. Địa chỉ của vector `i` tính thế nào?
6. Vì sao prefetch trong bước 4 cần khối phẳng? Với bố cục `[][]float32`, cần thêm bước gì trước khi prefetch được vector `ids[i+4]`?
