---
title: "Chương 3: Tìm chính xác"
pubDate: "2026-11-26"
published: true
description: "Tìm chính xác top-k bằng heap, phân tích thoát, KD-tree và lời nguyền số chiều."
useKatex: false
---

Hai chương trước trả lời "tính một khoảng cách nhanh thế nào" và "lấy vector từ bộ nhớ nhanh thế nào".
Chương này ghép chúng thành một truy vấn hoàn chỉnh: cho một vector, tìm 10 vector gần nó nhất trong 100.000 vector, và kết quả phải đúng tuyệt đối.

Chương có hai nửa:

1. Quét toàn bộ rồi giữ lại 10 kết quả tốt nhất. Phần quét đã được tối ưu ở chương 2; ở đây là phần "giữ lại 10 tốt nhất", thứ tưởng nhỏ nhưng viết tự nhiên thì tốn gấp 10 lần chính phần quét.
2. Cấu trúc cây chia không gian, lời giải kinh điển để khỏi phải quét hết, và vì sao nó sụp đổ khi số chiều tăng. Đây là lý do HNSW ở chương 4 tồn tại.

Code: `lab/03-exact/`. Chạy lại: `go run ./bench/runner run --chapter 03`.

| Mục | Giá trị |
|---|---|
| CPU | Apple M3 Ultra |
| OS | Darwin 25.5.0 arm64 |
| clang | Apple clang version 21.0.0 (clang-2100.1.1.101) |
| go | go version go1.26.5 darwin/arm64 |
| rustc | rustc 1.96.0 (ac68faa20 2026-05-25) (Homebrew) |
| ngày đo | 2026-11-25 |

Chương này còn được đo lại trên một máy x86 chạy Linux, mọi bản C/C++ dịch bằng clang với -march=native, Go dịch với GOAMD64=v3:

| Mục | Giá trị |
|---|---|
| CPU | 11th Gen Intel(R) Core(TM) i7-11700 @ 2.50GHz |
| OS | Linux 7.0.0-43-generic x86_64 |
| clang | clang version 23.1.7 (https://github.com/llvm/llvm-project 6532c21545b74e8dbc62183785d397da73e2442e) |
| go | go version go1.26.10 linux/amd64 |
| rustc | rustc 1.100.1 (20ddd0171 2026-11-25) |
| ngày đo | 2026-12-03 |

Máy này là máy bàn đang chạy giao diện đồ họa, bộ điều tốc CPU để ở chế độ powersave, nên cột dao động của các bảng x86 có thể lớn hơn.

## Phần 1: giữ lại k kết quả tốt nhất

Thời gian tính bằng mili giây cho một truy vấn trên 100.000 vector, lấy 10 kết quả.

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | sort | 11.5 | 15.8 | 1.6% |
| go | sort-typed | 10.3 | 14.4 | 1.8% |
| go | heap-std | 5.23 | 9.32 | 34.7% |
| go | heap | 1.18 | 5.24 | 2.8% |
| go | heap-batch | 0.95 | 5.23 | 4.4% |

| Bản | Variant | 128 | 768 |
|---|---|---:|---:|
| go | sort | 1.00× | 1.00× |
| go | sort-typed | 1.12× | 1.10× |
| go | heap-std | 2.21× | 1.69× |
| go | heap | 9.82× | 3.01× |
| go | heap-batch | 12.20× | 3.02× |

Mốc so sánh từ chương 2: riêng việc tính 100.000 khoảng cách mất khoảng 1,3 ms ở 128 chiều và 5,2 ms ở 768 chiều. Mọi thứ vượt quá con số đó là chi phí của việc chọn top-k.

**Trên x86 (i7-11700, Linux).**

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | sort | 12.3 | 22.9 | 1.6% |
| go | sort-typed | 10.8 | 21.1 | 0.8% |
| go | heap-std | 5.55 | 19.2 | 6.7% |
| go | heap | 2.07 | 12.5 | 2.1% |
| go | heap-batch | 2.00 | 12.4 | 3.1% |

| Bản | Variant | 128 | 768 |
|---|---|---:|---:|
| go | sort | 1.00× | 1.00× |
| go | sort-typed | 1.14× | 1.08× |
| go | heap-std | 2.22× | 1.19× |
| go | heap | 5.94× | 1.83× |
| go | heap-batch | 6.14× | 1.85× |

Mốc quét trên máy này, cũng từ chương 2, là khoảng 2,1 ms ở 128 chiều và 12,4 ms ở 768 chiều, vì quét tuần tự ở đây bị trần khoảng 25 GB mỗi giây của một nhân. Thứ tự các bản giữ nguyên, và phần sắp xếp vẫn tốn khoảng 10 ms ở cả hai cột như trên M3, vì nó chỉ phụ thuộc số vector. Điều khác là các hệ số tăng tốc nhỏ hơn, 5,9 lần thay vì 9,8 lần ở 128 chiều, đơn giản vì phần quét chiếm tỉ trọng lớn hơn trong tổng thời gian. Số lần cấp phát và số KB giống hệt M3 ở mọi dòng, như mong đợi với cùng một đoạn code Go.

### Bước 0: tính hết, sắp xếp hết

```go
func topkSort(q, base []float32, n, dim int) []cand {
	all := make([]cand, n)
	for i := range all {
		all[i] = cand{vek.L2(q, base[i*dim:(i+1)*dim]), uint32(i)}
	}
	sort.Slice(all, func(i, j int) bool { return all[i].d < all[j].d })
	return all[:k]
}
```

**11,5 ms ở 128 chiều.** Phần quét chỉ chiếm 1,3 ms. Chín phần mười thời gian là để sắp xếp 100.000 phần tử, trong khi ta chỉ cần 10. ((Sắp xếp toàn bộ để lấy 10 phần tử là lãng phí: chín phần mười thời gian là sort, với hàng triệu nhánh đoán sai.))

Sắp xếp 100.000 phần tử cần khoảng 1,7 triệu phép so sánh, và kết quả của mỗi phép so sánh giữa hai khoảng cách ngẫu nhiên là không đoán được. Đây chính là thí nghiệm `filter` của chương 0 ở quy mô lớn: hàng triệu nhánh đoán sai.

Chi phí sắp xếp gần như không đổi theo số chiều (khoảng 10 ms ở cả hai cột), vì nó chỉ phụ thuộc số vector. Vector càng ngắn thì phần lãng phí này càng lấn át.

### Bước 1: bản sort có kiểu

`sort.Slice` làm việc qua cơ chế phản chiếu (reflection) để hoán đổi phần tử. `slices.SortFunc` là bản generic, compiler sinh mã riêng cho kiểu `cand`. Bản này cũng dùng lại bộ đệm thay vì cấp phát 800 KB cho mỗi truy vấn.

**10,3 ms, nhanh hơn 12%.** Có cải thiện, nhưng không đáng kể, vì vấn đề không nằm ở cách sắp xếp mà ở việc sắp xếp. Tối ưu cài đặt của một thuật toán sai chỉ cho ra một thuật toán sai chạy nhanh hơn chút. ((Tối ưu cài đặt của thuật toán sai chỉ được 12%; chọn đúng thuật toán trước rồi mới tối ưu cài đặt.))

### Bước 2: heap của thư viện chuẩn

Ý tưởng đúng: chỉ giữ 10 ứng viên tốt nhất tính đến hiện tại. Cấu trúc phù hợp là max-heap, một cây mà gốc luôn là phần tử lớn nhất, ở đây là ứng viên tệ nhất trong 10 ứng viên đang giữ. Ứng viên mới chỉ cần so với gốc. ((Max-heap k phần tử: gốc là ứng viên tệ nhất đang giữ, nên mỗi ứng viên mới chỉ cần một phép so với gốc.))

Viết theo sách với `container/heap`: đẩy mọi ứng viên vào, nếu quá 10 thì lấy phần tử tệ nhất ra.

```go
for i := 0; i < n; i++ {
	heap.Push(h, cand{vek.L2(q, base[i*dim:(i+1)*dim]), uint32(i)})
	if h.Len() > k {
		heap.Pop(h)
	}
}
```

**5,2 ms, nhanh gấp đôi sort**, nhưng vẫn gấp 4 lần phần quét. Bảng cấp phát cho thấy vì sao:

| Bản | Variant | 128 | 768 |
|---|---|---:|---:|
| go | sort | 3 | 3 |
| go | sort-typed | 0 | 0 |
| go | heap-std | 200K | 200K |
| go | heap | 1 | 1 |
| go | heap-batch | 1 | 1 |

| Bản | Variant | 128 | 768 |
|---|---|---:|---:|
| go | sort | 784 | 784 |
| go | sort-typed | 0 | 0 |
| go | heap-std | 1563 | 1563 |
| go | heap | 0.0938 | 0.0938 |
| go | heap-batch | 0.0938 | 0.0938 |

Bảng đầu là số lần cấp phát trên heap cho mỗi truy vấn, bảng sau là số KB.
Bản `heap-std` cấp phát gần 200.000 lần, 1,5 MB, cho một truy vấn.

`container/heap` làm việc với kiểu `any`. Mỗi lần `heap.Push` nhận một `cand`, Go phải bọc nó vào một giá trị interface, và việc bọc đó cấp phát bộ nhớ. `heap.Pop` trả về `any` nên lại cấp phát lần nữa. Hai lần cấp phát cho mỗi vector, rồi GC phải đi dọn tất cả. ((container/heap dùng kiểu any nên mỗi Push và Pop đều bọc interface và cấp phát, gần 200.000 lần mỗi truy vấn.))

Còn một lãng phí nữa: nó đẩy cả những ứng viên chắc chắn bị loại vào heap rồi mới lấy ra.

### Bước 3: heap viết tay

```go
type topK struct {
	n int
	h [k]cand        // mảng cố định, không interface, không cấp phát
}

for i := 0; i < n; i++ {
	d := vek.L2(q, base[i*dim:(i+1)*dim])
	if d < t.worst() {              // so với gốc của heap
		t.push(cand{d, uint32(i)})
	}
}
```

**1,18 ms ở 128 chiều, 5,24 ms ở 768 chiều.** Bằng đúng thời gian của phần quét. Việc chọn top-k giờ gần như miễn phí. ((Ý giá trị nhất chương: heap mảng cố định cộng phép so ngưỡng trước khi đẩy làm top-k gần như miễn phí, nhanh 9,8 lần so với sort ở 128 chiều.))

Hai lý do:

- **Heap hầu như không bị đụng tới.** Với dữ liệu đến theo thứ tự ngẫu nhiên, số lần một ứng viên lọt vào top-k xấp xỉ `k · ln(n/k)`. Với k = 10 và n = 100.000, đó là khoảng 90 lần trong 100.000 ứng viên. 99,9% số lần, phép so sánh `d < t.worst()` trả về sai. ((Chỉ khoảng 90 trong 100.000 ứng viên lọt vào heap, nên nhánh so ngưỡng gần như luôn sai và CPU đoán đúng, không cần code không nhánh.))
- **Vì gần như luôn sai, nhánh đó được đoán đúng.** Đây là mặt kia của thí nghiệm `filter` ở chương 0: nhánh khó đoán thì đắt, nhánh lệch hẳn về một phía thì gần như miễn phí. Không cần viết kiểu không nhánh ở đây.

Điểm thứ hai sẽ không còn đúng ở chương 4. Khi duyệt đồ thị, các ứng viên đến theo thứ tự gần dần, nên tỉ lệ lọt vào heap cao hơn nhiều và nhánh trở nên khó đoán. ((Lợi thế nhánh dễ đoán phụ thuộc thứ tự dữ liệu: khi duyệt đồ thị, ứng viên đến gần dần nên nhánh sẽ khó đoán.))

**Một lần cấp phát còn sót lại.** Bảng cho thấy bản này vẫn cấp phát 1 lần, 96 byte, mỗi truy vấn. Hỏi compiler:

```
$ go build -gcflags=-m ./lab/03-exact/go 2>&1 | grep 'moved to heap'
lab/03-exact/go/topk.go:136:6: moved to heap: t
```

Hàm trả về `t.h[:t.n]`, một slice trỏ vào biến cục bộ `t`. Vì slice đó sống lâu hơn lời gọi hàm, compiler buộc phải đặt `t` trên heap thay vì stack. Quá trình compiler quyết định điều này gọi là phân tích thoát (escape analysis), và `-gcflags=-m` in ra mọi quyết định của nó.
Cách bỏ: để hàm gọi truyền vào bộ đệm kết quả. Một lần cấp phát mỗi truy vấn chưa đáng lo ở đây, nhưng ở chương 4 và 7 mục tiêu sẽ là không cấp phát gì trên đường nóng. ((Dùng gcflags -m để xem biến nào thoát lên heap; để hàm gọi truyền bộ đệm kết quả thì đường nóng không cấp phát.))

### Bước 4: tính theo lô

Ghép với `L2Batch` của chương 2: tính 256 khoảng cách bằng một lần gọi assembly, rồi lọc qua heap.

**0,95 ms ở 128 chiều, nhanh hơn 20%; không đổi ở 768 chiều.** Đúng như chương 2 đã thấy: phí gọi hàm đáng kể với vector ngắn, còn với vector dài thì băng thông bộ nhớ mới là giới hạn. ((Tính theo lô chỉ giúp vector ngắn, nhanh 20% ở 128 chiều; vector dài đã bị giới hạn bởi băng thông bộ nhớ.))

Trên x86, `heap-batch` gần như không nhanh hơn `heap` ở cả hai cột (2,00 so với 2,07 ms, 12,4 so với 12,5 ms). Chương 2 đã cho thấy lý do: trên máy này ngay cả quét vector 128 chiều đã chạm trần băng thông, nên phí gọi hàm không còn lộ ra.

### Mốc để so sánh về sau

| | 128 chiều | 768 chiều |
|---|---:|---:|
| Thời gian một truy vấn, 100.000 vector | 0,95 ms | 5,2 ms |
| Truy vấn mỗi giây, một nhân | khoảng 1000 | khoảng 190 |
| Ngoại suy cho 1 triệu vector, một nhân | khoảng 100 | khoảng 19 |

Trên x86, cùng bản cuối mất 2,00 ms và 12,4 ms, tức khoảng 500 và 80 truy vấn mỗi giây trên một nhân, ngoại suy cho 1 triệu vector là khoảng 50 và 8; chậm hơn M3 hai đến hai lần rưỡi, khớp với tỉ lệ băng thông quét của hai máy.

Tìm kiếm chính xác tăng tuyến tính theo số vector, và không còn gì để vắt thêm: bản cuối đã chạy ở tốc độ của bộ nhớ.
Muốn nhanh hơn một bậc độ lớn thì phải thôi so với mọi vector. ((Brute-force đã chạy ở tốc độ bộ nhớ và tăng tuyến tính theo số vector; muốn nhanh hơn một bậc phải thôi so với mọi vector.))

## Phần 2: cây chia không gian

Ý tưởng kinh điển để khỏi phải so với mọi điểm: chia không gian thành các vùng, và khi tìm kiếm thì bỏ qua cả vùng nếu biết chắc nó không chứa kết quả.

KD-tree làm điều đó như sau. Chọn một trục tọa độ, tìm điểm trung vị theo trục đó, và chia tập điểm thành hai nửa: bên trái và bên phải mặt phẳng đi qua trung vị. Lặp lại cho mỗi nửa với trục kế tiếp.

Khi tìm, đi xuống nhánh chứa điểm truy vấn trước. Lúc quay lên, ở mỗi nút đặt câu hỏi: phía bên kia mặt phẳng chia có thể chứa điểm nào gần hơn điểm tốt nhất đã tìm được không? Nếu khoảng cách từ truy vấn tới mặt phẳng đã lớn hơn khoảng cách tốt nhất thì chắc chắn không, và cả nửa cây đó bị bỏ qua. ((Cắt tỉa KD-tree: nếu truy vấn cách mặt phẳng chia xa hơn điểm tốt nhất thì bỏ cả nửa cây mà kết quả vẫn chính xác.))

```go
t.search(q, nearLo, nearHi, depth+1, s)     // phía chứa truy vấn
if diff*diff < s.best {                     // mặt phẳng chia có đủ gần không?
	t.search(q, farLo, farHi, depth+1, s)   // chỉ khi đó mới sang phía kia
}
```

Kết quả vẫn chính xác tuyệt đối; bộ test so từng kết quả với brute-force.

Thí nghiệm: 100.000 điểm phân bố đều, tìm 1 điểm gần nhất, thay đổi số chiều. Thời gian tính bằng micrô giây cho một truy vấn.

| Số chiều | go/brute (µs) | go/kdtree (µs) |
|---:|---:|---:|
| 2 | 199 | 0.30 |
| 4 | 255 | 1.10 |
| 8 | 383 | 32.3 |
| 16 | 633 | 2920 |
| 32 | 1267 | 5138 |
| 64 | 3393 | 9830 |
| 128 | 8190 | 21532 |

Tỉ lệ phần trăm số điểm mà cây phải tính khoảng cách tới:

| Bản | Variant | 2 | 4 | 8 | 16 | 32 | 64 | 128 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| go | brute | | | | | | | |
| go | kdtree | 0.0228 | 0.076 | 1.44 | 91.8 | 100 | 100 | 100 |

**Trên x86 (i7-11700, Linux).**

| Số chiều | go/brute (µs) | go/kdtree (µs) |
|---:|---:|---:|
| 2 | 194 | 0.29 |
| 4 | 238 | 1.50 |
| 8 | 322 | 30.7 |
| 16 | 610 | 2132 |
| 32 | 1373 | 3773 |
| 64 | 3488 | 9492 |
| 128 | 7586 | 17853 |

Tỉ lệ điểm phải thăm trên x86 giống hệt từng chữ số, vì dữ liệu và thuật toán là một; chỉ thời gian khác. Câu chuyện bên dưới đúng cho cả hai máy.

**Ở 2 chiều, cây là phép màu.** Nó chỉ thăm 0,02% số điểm, khoảng 23 điểm trong 100.000, và nhanh hơn quét hết hơn 600 lần.

**Ở 8 chiều, đã phải thăm 1,4%.** Vẫn nhanh hơn 12 lần.

**Ở 16 chiều, cây thăm 92% số điểm và chậm hơn quét hết 4,6 lần.** Từ 32 chiều trở lên nó thăm tất cả.

Khi phải thăm gần hết, cây thua đậm brute-force vì nó làm đúng số phép tính đó nhưng theo thứ tự nhảy lung tung trong bộ nhớ, cộng thêm chi phí đệ quy. Chương 2 đã định giá việc này: truy cập ngẫu nhiên đắt gấp nhiều lần tuần tự. ((Cây nhanh hơn 600 lần ở 2 chiều nhưng chậm hơn quét hết 4,6 lần ở 16 chiều: cùng số phép tính mà truy cập ngẫu nhiên, cộng chi phí đệ quy.))

Trên x86 các mốc gần như trùng: nhanh hơn quét hết khoảng 670 lần ở 2 chiều, 10,5 lần ở 8 chiều, và chậm hơn 3,5 lần ở 16 chiều. Mức thua ở 16 chiều nhẹ hơn M3 một chút, có lẽ vì như chương 2 đã đo, trên máy này truy cập ngẫu nhiên chỉ đắt hơn tuần tự khoảng 1,8 lần; nhưng kết luận không đổi.

### Vì sao cây sụp đổ

Quy tắc cắt tỉa so sánh hai đại lượng:

- khoảng cách từ truy vấn tới mặt phẳng chia, chỉ là chênh lệch trên **một** tọa độ;
- khoảng cách tới điểm tốt nhất hiện có, là tổng chênh lệch trên **mọi** tọa độ.

Ở 2 chiều, hai đại lượng này cùng cỡ, nên mặt phẳng chia thường ở xa hơn điểm tốt nhất và nhánh bị cắt.
Ở 128 chiều, khoảng cách tới điểm gần nhất là tổng của 128 số hạng, còn khoảng cách tới mặt phẳng chỉ là một số hạng. Một số hạng gần như không bao giờ lớn hơn tổng của 128 số hạng cùng loại. Điều kiện cắt tỉa hầu như không bao giờ thỏa. ((Lời nguyền số chiều: khoảng cách tới mặt phẳng chỉ là một số hạng, còn khoảng cách tới điểm gần nhất là tổng 128 số hạng, nên hầu như không cắt tỉa được.))

Còn một cách nhìn khác: cây với 100.000 điểm chỉ sâu khoảng 17 tầng, tức là chỉ 17 trục đầu tiên được dùng để chia. Ở 128 chiều, 111 trục còn lại không hề được cây biết tới.

Hiện tượng này có tên là lời nguyền số chiều (curse of dimensionality), và nó đánh vào mọi phương pháp chia không gian theo tọa độ, không riêng gì KD-tree.

### Lối thoát

Dữ liệu trong thí nghiệm trên là phân bố đều, trường hợp tệ nhất. Embedding thật không như vậy: 768 tọa độ của chúng phụ thuộc lẫn nhau rất nhiều, và các điểm tụ thành cụm. Cấu trúc đó khai thác được, nhưng không phải bằng cách cắt theo tọa độ.

Cái giá phải trả để thoát là tính chính xác. Thay vì bảo đảm tìm đúng 10 điểm gần nhất, ta chấp nhận tìm đúng 9,5 trong 10 điểm, tính trung bình, và đổi lại chỉ phải xét vài nghìn điểm thay vì cả triệu. Đây gọi là tìm kiếm láng giềng gần đúng (approximate nearest neighbor), và tỉ lệ tìm đúng gọi là recall. ((Đánh đổi chính xác lấy tốc độ: chấp nhận tìm đúng khoảng 9,5 trong 10 để chỉ xét vài nghìn điểm thay vì cả triệu.))

Các họ phương pháp chính:

| Họ | Ý tưởng | Đại diện |
|---|---|---|
| Phân cụm | chia vector thành các cụm, chỉ tìm trong vài cụm gần truy vấn nhất | IVF trong Faiss |
| Cây ngẫu nhiên | nhiều cây chia theo hướng ngẫu nhiên thay vì theo trục | Annoy |
| Băm | hàm băm sao cho vector gần nhau rơi vào cùng ô | LSH |
| Đồ thị | nối mỗi vector với các vector gần nó, tìm bằng cách đi dọc các cạnh | HNSW |

Đồ thị là họ cho đánh đổi giữa recall và tốc độ tốt nhất khi dữ liệu nằm trong RAM, và là thứ mà Redis, Qdrant, Weaviate, Elasticsearch, pgvector đều dùng. Chương 4 xây nó.

## Hệ thống thật làm thế nào

Brute-force không biến mất khi có chỉ mục; mọi hệ thống đều giữ nó cho những chỗ nó thắng:

- **Tập nhỏ.** Với vài nghìn vector, quét hết nhanh hơn duyệt đồ thị và không tốn công dựng chỉ mục. Faiss có hẳn một loại chỉ mục chỉ là quét phẳng; các DB khác tự chuyển sang quét hết cho các phân đoạn nhỏ.
- **Truy vấn có bộ lọc chặt.** Nếu điều kiện lọc chỉ để lại vài trăm vector, quét hết số đó nhanh và chính xác hơn là duyệt đồ thị rồi loại bỏ gần hết kết quả.
- **Chấm lại.** Tìm thô bằng vector nén để lấy vài trăm ứng viên, rồi tính lại khoảng cách chính xác và chọn top-k trong số đó. Chương 5 dùng đúng `topK` của chương này cho việc đó.
- **Đo recall.** Muốn biết chỉ mục gần đúng trả lời đúng bao nhiêu, phải có đáp án chính xác để so. Bản `heap-batch` của chương này là thứ sinh ra đáp án đó cho chương 4.

Về top-k: các hệ thống trên đều dùng heap kích thước cố định với phép so ngưỡng trước khi đẩy, đúng dạng của bước 3.

## Tóm tắt: kỹ thuật và tác động

Chọn đúng thuật toán trước rồi mới tối ưu cài đặt: top-k bằng heap thay vì sort, viết sao cho không cấp phát. Khi top-k đã gần như miễn phí thì brute-force chạy ở tốc độ bộ nhớ, và cây chia không gian không cứu được ở số chiều cao. Lối ra duy nhất là chấp nhận kết quả gần đúng.

| Kỹ thuật | Tác động |
|---|---|
| Sort có kiểu thay sort tổng quát | Chỉ được 12%: tối ưu sai thuật toán |
| Max-heap k phần tử, so ngưỡng trước khi đẩy | Nhanh 9,8 lần so với sort ở 128 chiều; chỉ khoảng 90 trong 100.000 ứng viên lọt vào heap |
| Heap mảng cố định thay container/heap | Bỏ gần 200.000 lần cấp phát mỗi truy vấn |
| Truyền bộ đệm kết quả từ hàm gọi | Đường nóng không cấp phát; kiểm bằng gcflags -m |
| Tính theo lô | Nhanh 20% ở 128 chiều, không giúp vector dài |
| KD-tree | Nhanh 600 lần ở 2 chiều nhưng chậm hơn quét hết 4,6 lần ở 16 chiều |
| Tìm gần đúng | Đổi khoảng 9,5 trên 10 kết quả đúng lấy việc chỉ xét vài nghìn điểm thay vì cả triệu |

Trên x86 (i7-11700, Linux), mọi kết luận giữ nguyên; chỉ các hệ số co lại vì phần quét chậm hơn: heap nhanh 5,9 lần so với sort thay vì 9,8 lần, tính theo lô không giúp cả ở 128 chiều, và KD-tree chậm hơn quét hết 3,5 lần ở 16 chiều thay vì 4,6 lần.

## Kiến thức đã dùng

| Kiến thức | Ở đâu trong chương |
|---|---|
| Chọn thuật toán trước khi tối ưu cài đặt | bước 0, 1 |
| Top-k bằng heap kích thước cố định | bước 2, 3 |
| Chi phí của interface và boxing trong Go | bước 2 |
| Nhánh lệch hẳn một phía gần như miễn phí | bước 3 |
| Phân tích thoát, `-gcflags=-m` | bước 3 |
| Tính theo lô | bước 4 |
| KD-tree và cắt tỉa | phần 2 |
| Lời nguyền số chiều | phần 2 |
| Truy cập ngẫu nhiên làm cây thua brute-force | phần 2 |
| Tìm gần đúng và recall | lối thoát |

## Tự kiểm tra

1. Công thức `k · ln(n/k)` dự đoán bao nhiêu lần đẩy vào heap với k = 100, n = 1.000.000? Thêm một bộ đếm vào `topkHeap` và kiểm chứng trên dữ liệu của lab.
2. Nếu các vector được sắp theo khoảng cách giảm dần tới truy vấn, tức xa nhất đến trước, thì `topkHeap` chậm đi bao nhiêu? Vì sao?
3. Sửa `topkHeap` để nhận bộ đệm kết quả từ hàm gọi, rồi dùng `-gcflags=-m` xác nhận `t` không còn bị chuyển lên heap.
4. Thay `sort` bằng thuật toán chọn nhanh (quickselect) để lấy 10 phần tử nhỏ nhất mà không sắp xếp phần còn lại. Nó đứng ở đâu giữa `sort-typed` và `heap`?
5. Chạy thí nghiệm KD-tree trên dữ liệu phân cụm thay vì phân bố đều (dùng `bench/synth`). Ở 16 chiều, tỉ lệ điểm phải thăm thay đổi thế nào?
6. Ở 8 chiều cây thăm 1,4% số điểm nhưng chỉ nhanh hơn brute-force 12 lần, không phải 70 lần. Phần chênh lệch đi đâu?
