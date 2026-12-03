---
title: "Chương 4: HNSW"
pubDate: "2026-11-26"
published: true
description: "Xây HNSW từ bản sách giáo khoa tới đồ thị mảng phẳng không cấp phát, đo trên SIFT1M và so với hnswlib."
useKatex: false
---

Chương 3 kết thúc ở một bức tường: tìm chính xác phải xét mọi vector, và cấu trúc cây không giúp được ở số chiều cao.
Chương này xây lời giải mà hầu hết vector DB đang dùng: một đồ thị, trong đó mỗi vector nối với vài vector gần nó, và tìm kiếm là đi dọc các cạnh.

Chương có ba phần:

1. Thuật toán, xây dần từ ý tưởng đơn giản nhất.
2. Bản cài đặt đọc như bài báo, rồi tám bước tối ưu, mỗi bước là một kiến thức của các chương trước áp vào đúng một chỗ.
3. Đối chiếu với hnswlib, bản cài đặt tham chiếu của chính tác giả thuật toán.

Mọi bước tối ưu ở phần 2 giữ nguyên thuật toán và tham số. Bộ test kiểm tra rằng mọi bản trả về **cùng một kết quả, từng id một**, với bản đầu tiên. Thứ duy nhất thay đổi là cách dữ liệu nằm trong bộ nhớ và cách code chạm vào nó.

Code: `lab/04-hnsw/`. Dữ liệu: `./bench/get-sift.sh`. Chạy lại: `go run ./bench/runner run --chapter 04`.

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

Máy này là máy bàn có giao diện đồ họa đang chạy và bộ điều tốc CPU ở chế độ powersave (vẫn lên turbo), nên cột dao động có thể lớn hơn trên M3.

## Phần 1: thuật toán

### Ý tưởng: đi về phía đích

Hình dung mỗi vector là một thành phố, và mỗi thành phố có đường nối tới vài thành phố gần nó.
Muốn tìm thành phố gần một điểm cho trước nhất, bắt đầu ở một thành phố bất kỳ, nhìn các thành phố láng giềng, đi tới láng giềng nào gần đích hơn chỗ đang đứng. Lặp lại cho tới khi không láng giềng nào gần hơn nữa.

Mỗi bước chỉ tính khoảng cách tới vài láng giềng, và mỗi bước tiến gần đích hơn. Số vector phải xét tỉ lệ với số bước nhân số láng giềng, không phải với tổng số vector.

Cách đi tham lam này có hai vấn đề, và HNSW là hai lời giải ghép lại.

### Vấn đề 1: kẹt ở chỗ gần đúng

Đi tham lam dừng ở điểm mà mọi láng giềng đều xa đích hơn nó. Điểm đó có thể không phải điểm gần nhất thật sự, chỉ là điểm tốt nhất trong vùng lân cận.

Lời giải: đừng chỉ giữ một điểm, hãy giữ một danh sách `ef` điểm tốt nhất đã thấy, và luôn mở rộng điểm gần đích nhất chưa được mở rộng. Dừng khi điểm gần nhất chưa mở rộng còn xa hơn cả điểm tệ nhất trong danh sách. Đây là hàm `searchLayer`, trái tim của thuật toán:

```go
for cands.Len() > 0 {
	c := heap.Pop(cands).(tbItem)                    // điểm gần đích nhất chưa mở rộng
	if res.Len() >= ef && c.d > res.items[0].d {
		break                                        // nó tệ hơn mọi thứ đang giữ: dừng
	}
	for _, nb := range c.node.links[level] {
		if visited[nb] {
			continue
		}
		visited[nb] = true
		d := vek.L2(q, nb.vec)
		if res.Len() < ef || d < res.items[0].d {    // lọt vào top ef?
			heap.Push(cands, tbItem{d, nb})
			heap.Push(res, tbItem{d, nb})
			if res.Len() > ef {
				heap.Pop(res)                        // bỏ điểm tệ nhất
			}
		}
	}
}
```

Hai hàng đợi ưu tiên làm hai việc khác nhau: `cands` trả về điểm gần nhất để mở rộng tiếp, `res` giữ `ef` điểm tốt nhất và cho biết ngưỡng phải vượt. Cả hai đều là heap của chương 3. ((Giữ ef điểm tốt nhất thay vì một điểm giúp thoát cực tiểu cục bộ; ef là nút vặn đổi tốc độ lấy recall.))

`ef` là nút vặn đánh đổi: `ef` lớn thì khảo sát rộng hơn, recall cao hơn, chậm hơn.

### Vấn đề 2: xuất phát quá xa

Nếu mỗi nút chỉ nối với các láng giềng gần, đi từ đầu này sang đầu kia của một triệu điểm cần rất nhiều bước ngắn.

Lời giải: xây nhiều tầng đồ thị. Tầng 0 chứa mọi điểm. Tầng 1 chứa khoảng 1/16 số điểm, tầng 2 chứa 1/256, cứ thế. Ở tầng cao, điểm thưa nên cạnh nối các điểm ở xa nhau: đó là đường cao tốc. Tìm kiếm bắt đầu ở tầng cao nhất, đi tham lam tới điểm gần đích nhất của tầng đó, rồi xuống tầng dưới và đi tiếp từ đúng điểm ấy. ((Tầng trên thưa là đường cao tốc: vài bước nhảy xa đưa tìm kiếm tới đúng vùng, rồi tầng 0 mới tìm kỹ.))

Mỗi điểm được gán tầng cao nhất của nó một cách ngẫu nhiên lúc chèn, theo phân phối mũ:

```go
func randomLevel(r *xorshift, mL float64) int {
	u := (float64(r.next()>>11) + 1) / (1 << 53) // đều trong (0, 1]
	return int(-math.Log(u) * mL)                // mL = 1 / ln(M)
}
```

Tên HNSW ghép từ ba ý này: Hierarchical (nhiều tầng), Navigable (đi tham lam mà tới đích), Small World (vài bước là tới bất cứ đâu).

### Chèn một điểm

Chèn dùng chính phép tìm kiếm: tìm các điểm gần điểm mới nhất, rồi nối với chúng.

1. Rút ngẫu nhiên tầng cao nhất `L` cho điểm mới.
2. Từ điểm vào ở tầng cao nhất, đi tham lam xuống tới tầng `L+1`.
3. Ở mỗi tầng từ `L` xuống 0: chạy `searchLayer` với `ef = efConstruction` để lấy ứng viên, chọn `M` láng giềng trong số đó, nối hai chiều.
4. Nếu một láng giềng vì thế có quá nhiều cạnh, chọn lại danh sách của nó.

Vì chèn là tìm kiếm, mọi tối ưu cho tìm kiếm ở phần 2 cũng làm thời gian dựng chỉ mục ngắn lại. ((Chèn chính là tìm kiếm, nên tối ưu truy vấn cũng rút thời gian dựng: từ 123 xuống 28,9 giây.))

### Chọn láng giềng: gần nhất chưa chắc tốt nhất

Bước 3 có một chi tiết quyết định chất lượng đồ thị. Nếu chỉ lấy `M` ứng viên gần nhất, một điểm nằm trong cụm dày sẽ dùng hết `M` cạnh để nối vào chính cụm đó, và không còn cạnh nào dẫn ra ngoài. Đồ thị vỡ thành các ốc đảo.

Quy tắc của HNSW: xét ứng viên từ gần tới xa, và bỏ qua ứng viên nào gần một láng giềng đã chọn hơn là gần điểm mới.

```go
for _, c := range cands {                           // đã sắp từ gần tới xa
	ok := true
	for _, s := range sel {
		if vek.L2(c.node.vec, s.node.vec) < c.d {   // c gần s hơn gần điểm mới
			ok = false                              // muốn tới c thì cứ đi qua s
			break
		}
	}
	if ok {
		sel = append(sel, c)
	}
}
```

Lý lẽ: nếu ứng viên `c` gần láng giềng `s` đã chọn hơn, thì từ điểm mới có thể tới `c` qua `s`, nên cạnh trực tiếp tới `c` là thừa. Cạnh tiết kiệm được dành cho hướng khác. Kết quả là các cạnh tỏa ra nhiều hướng thay vì chụm vào một cụm. ((Bỏ ứng viên gần một láng giềng đã chọn hơn gần điểm mới: cạnh tỏa nhiều hướng, đồ thị không vỡ thành ốc đảo.))

### Tham số

| Tham số | Ý nghĩa | Giá trị trong lab |
|---|---|---|
| `M` | số cạnh tối đa mỗi nút ở các tầng trên; tầng 0 được `2M` | 16 |
| `efConstruction` | độ rộng tìm kiếm khi chèn; lớn hơn thì đồ thị tốt hơn và dựng lâu hơn | 200 |
| `efSearch` | độ rộng tìm kiếm khi truy vấn; chỉnh được cho từng truy vấn | 100 ở phần 2 |

Đây là các giá trị mặc định của hnswlib.

## Phần 2: từ bài báo tới bộ nhớ

Dữ liệu: 200.000 vector đầu của SIFT1M (128 chiều), 1.000 truy vấn, lấy 10 kết quả, `efSearch = 100`.
Đáp án chính xác được tính bằng brute-force của chương 3.

Thời gian tính bằng micrô giây cho một truy vấn, trên một nhân:

| Bản | Variant | 200000 | Dao động |
|---|---|---:|---:|
| go | textbook | 409 | 8.9% |
| go | flat | 308 | 3.9% |
| go | pool | 266 | 5.3% |
| go | tags32 | 189 | 5.1% |
| go | tags8 | 181 | 7.3% |
| go | bits | 180 | 4.6% |
| go | gather | 179 | 8.0% |
| go | pf4 | 103 | 2.8% |
| go | pf32 | 87.7 | 2.3% |
| go | final | 80.1 | 3.4% |
| go | colocate | 82.1 | 3.2% |
| hnswlib | hnswlib | 161 | 7.1% |

| Bản | Variant | 200000 |
|---|---|---:|
| go | textbook | 1.00× |
| go | flat | 1.33× |
| go | pool | 1.54× |
| go | tags32 | 2.17× |
| go | tags8 | 2.27× |
| go | bits | 2.27× |
| go | gather | 2.29× |
| go | pf4 | 3.96× |
| go | pf32 | 4.67× |
| go | final | 5.11× |
| go | colocate | 4.99× |
| hnswlib | hnswlib | 2.55× |

Recall@10, tức trung bình bao nhiêu phần trong 10 kết quả đúng được tìm thấy:

| Bản | Variant | 200000 |
|---|---|---:|
| go | textbook | 0.994 |
| go | flat | 0.994 |
| go | pool | 0.994 |
| go | tags32 | 0.994 |
| go | tags8 | 0.994 |
| go | bits | 0.994 |
| go | gather | 0.994 |
| go | pf4 | 0.994 |
| go | pf32 | 0.994 |
| go | final | 0.994 |
| go | colocate | 0.994 |
| hnswlib | hnswlib | 0.994 |

Mọi bản Go cho cùng recall tới chữ số cuối, vì chúng trả về cùng kết quả. Mọi khác biệt về thời gian bên dưới đến từ cách cài đặt, không đến từ việc làm ít việc hơn.

Thời gian dựng chỉ mục, tính bằng giây, một luồng:

| Bản | Variant | 200000 |
|---|---|---:|
| go | textbook | 123 |
| go | flat | 88.3 |
| go | pool | 78.6 |
| go | tags32 | 52.8 |
| go | tags8 | 51.2 |
| go | bits | 50.1 |
| go | gather | 49.1 |
| go | pf4 | 34 |
| go | pf32 | 31.3 |
| go | final | 28.9 |
| go | colocate | 29.3 |
| hnswlib | hnswlib | 45 |

Số lần cấp phát bộ nhớ cho mỗi truy vấn:

| Bản | Variant | 200000 |
|---|---|---:|
| go | textbook | 953 |
| go | flat | 41.8 |
| go | pool | 0 |
| go | tags32 | 0 |
| go | tags8 | 0 |
| go | bits | 0 |
| go | gather | 0 |
| go | pf4 | 0 |
| go | pf32 | 0 |
| go | final | 0 |
| go | colocate | 0 |
| hnswlib | hnswlib | |

Bộ nhớ của chỉ mục, tính bằng MB, gồm cả vector:

| Bản | Variant | 200000 |
|---|---|---:|
| go | textbook | 160 |
| go | flat | 124 |
| go | pool | 124 |
| go | tags32 | 124 |
| go | tags8 | 124 |
| go | bits | 124 |
| go | gather | 124 |
| go | pf4 | 124 |
| go | pf32 | 124 |
| go | final | 124 |
| go | colocate | 124 |
| hnswlib | hnswlib | 124 |

Một truy vấn ở các thiết lập này mở rộng khoảng 100 nút và tính khoảng 1.500 khoảng cách. Hai con số đó giống nhau ở mọi bản; tôi đo chúng bằng một bộ đếm tạm thời.

**Trên x86 (i7-11700, Linux).** Thời gian một truy vấn, micrô giây, và thời gian dựng, giây:

| Bản | Variant | 200000 | Dao động |
|---|---|---:|---:|
| go | textbook | 386 | 2.6% |
| go | flat | 253 | 1.2% |
| go | pool | 222 | 0.9% |
| go | tags32 | 148 | 1.8% |
| go | tags8 | 143 | 1.9% |
| go | bits | 142 | 0.9% |
| go | gather | 138 | 1.8% |
| go | pf4 | 117 | 2.7% |
| go | pf32 | 123 | 1.1% |
| go | final | 117 | 1.0% |
| go | colocate | 132 | 0.7% |
| hnswlib | hnswlib | 133 | 1.8% |

| Bản | Variant | 200000 |
|---|---|---:|
| go | textbook | 116 |
| go | flat | 74.2 |
| go | pool | 63.9 |
| go | tags32 | 43.5 |
| go | tags8 | 42.4 |
| go | bits | 42.2 |
| go | gather | 41.4 |
| go | pf4 | 36.5 |
| go | pf32 | 38 |
| go | final | 35.7 |
| go | colocate | 40.2 |
| hnswlib | hnswlib | 41.8 |

Recall@10, số lần cấp phát và bộ nhớ giống hệt bảng của M3 tới chữ số cuối (0,994 ở mọi bản; 953, 41,8 rồi 0 lần cấp phát; 160 rồi 124 MB), vì đồ thị và thuật toán là một. Chỉ thời gian khác, và nó khác theo một kiểu có cấu trúc. Bản sách giáo khoa trên x86 hơi nhanh hơn M3 (386 so với 409 µs), nhưng bản cuối chậm hơn rõ (117 so với 80,1 µs), nên cả chuỗi tối ưu chỉ cho 3,30 lần thay vì 5,11 lần. Chênh lệch nằm gần như trọn ở hai bước prefetch. Các bước về bố cục và cấp phát (1 đến 4) cho trên x86 nhiều hơn trên M3: từ `textbook` tới `gather` là 2,79 lần, so với 2,29 lần. Còn từ `gather` tới `final`, nơi M3 nhanh gấp 2,2 lần, x86 chỉ được 1,18 lần. Các bước bên dưới kể từng chỗ khác biệt.

### Bước 0: bản sách giáo khoa (409 µs)

`lab/04-hnsw/go/hnsw/textbook.go` viết đúng như bài báo mô tả:

```go
type tbNode struct {
	id    uint32
	vec   []float32
	links [][]*tbNode // links[tầng] = các láng giềng ở tầng đó
}
```

Nút là đối tượng, cạnh là con trỏ, tập đã thăm là `map[*tbNode]bool`, hai hàng đợi là `container/heap`.

Bản này đúng, dễ đọc, và mỗi lựa chọn trong nó đã được định giá ở các chương trước:

| Lựa chọn | Vấn đề | Đã thấy ở |
|---|---|---|
| mỗi nút một đối tượng, mỗi vector một slice | dữ liệu rải rác; GC phải lần theo hàng triệu con trỏ | chương 2, bước 0 và 5 |
| `container/heap` | bọc interface, cấp phát mỗi lần đẩy | chương 3, bước 2 |
| `map` cho tập đã thăm | băm và dò bảng cho mỗi lần kiểm tra | chương này |
| cấu trúc tạm tạo mới mỗi truy vấn | 953 lần cấp phát mỗi truy vấn | chương 3 |

### Bước 1: mảng phẳng và chỉ số (308 µs)

Thay con trỏ bằng số thứ tự, và gom mọi thứ cùng loại vào một mảng:

```go
type Graph struct {
	vecs   []float32 // n * dim, như chương 2
	links0 []uint32  // tầng 0: nút i giữ links0[i*(m0+1) : (i+1)*(m0+1)]
	upper  []uint32  // các tầng trên, chỉ cho những nút có tầng trên
	...
}
```

Mỗi nút có một ô cố định 33 số `uint32` ở tầng 0: số đầu là số láng giềng, 32 số sau là id của chúng. Địa chỉ của ô tính từ id bằng một phép nhân.
Hai hàng đợi thành heap có kiểu của chương 3.

Nhanh hơn 1,33 lần, bộ nhớ giảm từ 160 xuống 124 MB, số lần cấp phát giảm từ 953 xuống 42. ((Thay con trỏ bằng id trong mảng phẳng: địa chỉ ô cạnh tính bằng một phép nhân, nhanh 1,33 lần và bớt 36 MB.))

Về bộ nhớ: 98 MB là vector, 25 MB là cạnh tầng 0 (200.000 nút × 33 × 4 byte). Phần cạnh chiếm khoảng một phần năm. Với vector ngắn, chi phí cạnh là đáng kể; đây là điều cần nhớ khi chọn `M`.

Trên x86 bước này cho nhiều hơn: 386 xuống 253 µs, nhanh 1,52 lần.

### Bước 2: không cấp phát (266 µs)

42 lần cấp phát còn lại là các cấu trúc tạm của một lần tìm: hai heap, tập đã thăm, bộ đệm. Bản `pool` giữ chúng trong một ngữ cảnh tìm kiếm và dùng lại cho truy vấn sau:

```go
func (g *Graph) Search(q []float32, k, ef int, c *sctx, out []uint32) []uint32
```

Hàm gọi cấp ngữ cảnh `c` và bộ đệm kết quả `out`. Từ đây trở đi, một truy vấn không cấp phát byte nào trên heap.

Nhanh hơn 14%. Lợi ích lớn hơn không nằm trong bảng này: không cấp phát nghĩa là không tạo việc cho GC, và khi nhiều luồng cùng truy vấn (chương 6), chúng không tranh nhau bộ cấp phát. ((Dùng lại ngữ cảnh tìm kiếm để không cấp phát trên đường nóng: nhanh 14%, và quan trọng hơn là không tạo việc cho GC.))

### Bước 3: tập đã thăm (189 → 180 µs)

Mỗi truy vấn hỏi "nút này đã thăm chưa" khoảng 3.000 lần. Với `map`, mỗi lần hỏi là một phép băm và một lần dò bảng.

Vì id là số nguyên liên tiếp từ 0, một mảng đánh chỉ số thẳng bằng id là đủ. Vấn đề là xóa mảng sau mỗi truy vấn. Ba cách:

**Thẻ thế hệ 32 bit (`tags32`, 189 µs).** Mỗi nút một số `uint32`. Mỗi lần tìm có một số thứ tự; nút đã thăm khi thẻ của nó bằng số thứ tự hiện tại. Sang lần tìm sau chỉ cần tăng số thứ tự, không phải xóa gì.

```go
func (c *sctx) seen(id uint32) bool {
	if c.tags[id] == c.epoch {
		return true
	}
	c.tags[id] = c.epoch
	return false
}
```

Nhanh hơn `map` 1,4 lần. Đây là bước đem lại nhiều nhất trong nhóm này. ((Id liên tiếp nên thay map bằng mảng thẻ thế hệ: không băm, không xóa giữa các truy vấn, nhanh 1,4 lần.))

**Thẻ 8 bit (`tags8`, 181 µs).** Cùng ý tưởng với một byte mỗi nút. Mảng nhỏ đi 4 lần nên vừa cache hơn; đổi lại phải xóa cả mảng mỗi 255 lần tìm.

**Bitset (`bits`, 180 µs).** Một bit mỗi nút, xóa cả mảng trước mỗi lần tìm. Với 200.000 nút, mảng chỉ có 25 KB, nằm gọn trong L1, và xóa 25 KB nhanh hơn một phép khoảng cách.

Từ `tags32` sang `bits` được thêm 5%. Trên x86 các tỉ lệ gần như y hệt: `pool` sang `tags32` nhanh 1,50 lần (222 xuống 148 µs), `tags32` sang `bits` thêm 4%. Tôi đã kỳ vọng nhiều hơn, và lý do kỳ vọng sai đáng được kể lại.
Hồ sơ CPU của bản `tags32` quy 26% thời gian cho hàm `seen`. Con số đó gợi ý rằng mảng thẻ 800 KB đang trượt cache. Nhưng bộ lấy mẫu quy thời gian chờ cho lệnh đang chờ dữ liệu, và lệnh đầu tiên dùng tới id của láng giềng lại nằm trong `seen` (đã được inline vào vòng lặp). Thứ thật sự trượt cache là việc đọc danh sách láng giềng của nút vừa được mở rộng. Bước 6 xử lý đúng chỗ đó và thu về nhiều hơn.

Bài học: hồ sơ CPU chỉ ra dòng lệnh đang chờ, không chỉ ra dữ liệu nào gây chờ. ((Profiler quy thời gian chờ cho lệnh đầu tiên dùng dữ liệu; thủ phạm thật là đọc danh sách láng giềng, không phải mảng thẻ.))

### Bước 4: gom rồi tính (179 µs)

Thay vì tính khoảng cách tới từng láng giềng ngay khi gặp, bản `gather` gom các láng giềng chưa thăm của một nút vào một bộ đệm, rồi gọi `L2Gather` của chương 2 một lần:

```go
ids := c.ids[:0]
for _, nb := range nbs {
	if !c.seen(nb) {
		ids = append(ids, nb)
	}
}
vek.L2Gather(q, g.vecs, ids, dists, g.opt.Ahead)
for i, nb := range ids {
	c.consider(nb, dists[i], ef)
}
```

**Không nhanh hơn.** Phí gọi hàm mà bước này tiết kiệm là vài nanô giây cho mỗi vector, không đáng gì so với thời gian chờ bộ nhớ. Đúng như chương 2 đã thấy với bản `batch` không prefetch.

Bước này tự nó vô ích, nhưng nó tạo ra thứ mà bước sau cần: danh sách đầy đủ các địa chỉ sắp đọc, biết trước khi đọc. ((Gom láng giềng chưa thăm thành lô tự nó không nhanh hơn, nhưng biết trước mọi địa chỉ sắp đọc là điều kiện để prefetch.))

### Bước 5: prefetch vector (103 → 87,7 µs)

Khi đã có danh sách id, yêu cầu CPU kéo các vector đó về trước khi tính.

- `pf4`: trong lúc tính vector thứ `i`, gọi trước vector thứ `i+4`. 103 µs.
- `pf32`: gọi trước tất cả vector của lô ngay từ đầu, rồi mới tính. 87,7 µs.

Nhanh gấp đôi so với không prefetch, và là bước đem lại nhiều nhất của cả chương. ((Prefetch vector cả lô: nhanh gấp đôi, từ 179 xuống 87,7 µs, vì thời gian truy vấn chủ yếu là chờ bộ nhớ.))

**Trên x86 bước này cho ít hơn hẳn, và thứ tự hai bản đảo ngược.** `pf4` đưa 138 xuống 117 µs, chỉ nhanh 1,18 lần, còn `pf32` lại chậm hơn `pf4` (123 so với 117 µs). Điều này khớp với chương 2 đo trên cùng máy: ở bài `gather` 128 chiều, prefetch chỉ đưa 65,4 xuống 45,6 ns mỗi vector, trong khi M3 xuống tới 14 ns. Số đo đó gợi ý rằng một nhân của máy này không giữ được nhiều lần đọc bộ nhớ đang bay như một nhân M3, nên gọi trước nhiều hơn không thêm được song song. Với dòng cache 64 byte, một vector 128 chiều cần 8 lệnh prefetch thay vì 4 trên M3, và `pf32` phát khoảng 120 lệnh cùng lúc cho một lô 15 vector. Giải thích hợp lý nhất mà tôi có là số lần trượt L1 mà một nhân Intel theo dõi cùng lúc bị giới hạn bởi khoảng một chục bộ đệm điền dòng (fill buffer), và các lệnh gọi trước dư ra phải xếp hàng chờ chỗ, chen vào trước những lần đọc thật sự cần ngay. Tôi chưa kiểm chứng điều này bằng bộ đếm phần cứng. ((Trên x86, gọi trước cả lô chậm hơn gọi trước 4 vector: số lần đọc bộ nhớ đang bay của một nhân có trần, và vượt trần thì prefetch dư chỉ xếp hàng.))

Gọi tất cả ngay từ đầu tốt hơn vì một lô chỉ có khoảng 15 vector. Với khoảng cách 4, bốn vector đầu của mỗi lô không bao giờ được gọi trước, tức hơn một phần tư số vector vẫn phải chờ trọn vẹn. ((Lô chỉ khoảng 15 vector nên prefetch theo khoảng cách cố định bỏ sót phần đầu lô; gọi trước tất cả mới che hết.))

Lần đầu viết bản này tôi đã mắc đúng lỗi đó ở dạng nặng hơn: hàm `L2Gather` của chương 2 chỉ gọi trước vector `i+ahead`, nên vài vector đầu của mỗi lần gọi không bao giờ được gọi trước. Ở chương 2 danh sách dài 100.000 phần tử nên không thấy gì. Ở đây danh sách dài 15, và phần bỏ sót lộ ra trong số đo. Bản trong `lab/common/go/vek` đã được sửa để gọi trước cả phần đầu.

### Bước 6: prefetch danh sách láng giềng (80,1 µs)

Thứ còn trượt cache là danh sách láng giềng của nút sắp được mở rộng: 132 byte ở một vị trí ngẫu nhiên trong mảng `links0`, mỗi lần mở rộng một lần.

Ta biết nút nào nhiều khả năng được mở rộng kế tiếp: nút đang đứng đầu heap ứng viên. Gọi trước danh sách của nó trong lúc đang xử lý nút hiện tại:

```go
if g.opt.PfLinks && len(c.cands) > 0 && level == 0 {
	vek.Prefetch(g.links0, int(c.cands[0].id)*(g.m0+1))
}
```

Nhanh thêm 9%. Đây là một phép đoán: nếu việc xử lý nút hiện tại đưa một ứng viên tốt hơn lên đầu heap thì lệnh gọi trước này thành thừa. Lệnh prefetch thừa không gây sai, chỉ tốn một chút băng thông. ((Đoán nút mở rộng kế tiếp là đỉnh heap ứng viên và prefetch cạnh của nó: nhanh thêm 9%, đoán sai chỉ tốn chút băng thông.))

Trên x86 bước này vẫn có ích, 123 xuống 117 µs, nhanh thêm 5%. Vì `final` được xây trên `pf32`, nó chỉ bù lại đúng phần `pf32` thua `pf4`, và kết quả cuối trên x86 bằng đúng `pf4` (117 µs). Một bản ghép `pf4` với prefetch danh sách láng giềng có thể nhanh hơn trên máy này; tôi chưa đo bản đó.

### Bước 7: đặt cạnh nhau (82,1 µs, không nhanh hơn)

hnswlib bố trí bộ nhớ theo cách khác: với mỗi nút, vector và danh sách láng giềng tầng 0 nằm liền nhau trong một bản ghi. Lý lẽ là khi kéo vector của một nút về để tính khoảng cách, danh sách láng giềng của nó về theo, và nếu nút đó được mở rộng sau này thì cạnh đã sẵn trong cache.

Bản `colocate` làm vậy: một mảng duy nhất, mỗi nút 161 từ 4 byte, 128 từ đầu là vector, 33 từ sau là cạnh. Kernel `L2GatherStride` gọi trước cả bản ghi.

**82,1 so với 80,1 µs: không khác biệt.** Trên máy này, với dữ liệu này, đặt cạnh nhau không hơn gì hai mảng riêng cộng với lệnh prefetch của bước 6.

Có lý do để kết quả hòa. Mỗi truy vấn tính khoảng cách tới 1.500 nút nhưng chỉ mở rộng 100 nút. Bố trí liền nhau kéo cạnh của cả 1.500 nút về, trong khi chỉ 100 danh sách được dùng. Bước 6 chỉ kéo đúng danh sách sắp dùng. ((Đặt vector và cạnh liền nhau kéo cạnh của 1.500 nút trong khi chỉ dùng 100; prefetch đúng danh sách sắp dùng cho kết quả ngang bằng.))

Bản `final` vì thế giữ hai mảng riêng. Bố trí liền nhau có thể thắng ở tình huống khác, ví dụ khi nhiều luồng cùng tranh băng thông bộ nhớ, hoặc với `M` nhỏ hơn; tôi chưa đo các tình huống đó.

**Trên x86, đặt cạnh nhau thua rõ: 132 so với 117 µs, chậm hơn 13%**, và chậm hơn cả `pf32` (123 µs), bản giống nó ở mọi điểm trừ bố cục. Trên M3 `colocate` còn nhanh hơn `pf32` một chút, vì cạnh của nút sắp mở rộng về theo vector. Một bản ghi 644 byte trên x86 là khoảng 11 dòng cache 64 byte phải gọi trước, so với 8 dòng cho riêng vector, tức mỗi vector tốn thêm khoảng 3 lệnh prefetch. Nếu số lần đọc đang bay là thứ khan hiếm như bước 5 gợi ý, ba dòng thêm đó chiếm chỗ của dữ liệu cần thật. Đây là suy luận từ số đo, chưa được kiểm chứng riêng.

### Tổng kết phần 2

| | Sách giáo khoa | Bản cuối | Tỉ lệ |
|---|---:|---:|---:|
| Một truy vấn | 409 µs | 80,1 µs | 5,1× |
| Dựng 200.000 vector | 123 s | 28,9 s | 4,3× |
| Cấp phát mỗi truy vấn | 953 | 0 | |
| Bộ nhớ | 160 MB | 124 MB | 0,78× |

Thuật toán không đổi một dòng.

Trên x86 cùng bảng đó là 386 xuống 117 µs (3,3 lần) cho một truy vấn và 116 xuống 35,7 giây (3,25 lần) cho việc dựng; cấp phát và bộ nhớ giống hệt.

**Vì sao vẫn 80 µs.** 1.500 khoảng cách trong 80 µs là hơn 50 ns mỗi phép. Chương 2 đạt 14 ns cho đúng loại vector này khi đọc ngẫu nhiên có prefetch. Chênh lệch nằm ở cấu trúc của bài toán: ở chương 2, toàn bộ danh sách địa chỉ có từ đầu, nên CPU luôn có hàng chục lần đọc đang bay. Ở đây, mỗi lần mở rộng chỉ lộ ra khoảng 15 địa chỉ mới, và phải tính xong chúng mới biết lần mở rộng kế tiếp là nút nào. Một truy vấn là 100 vòng nối đuôi nhau, mỗi vòng phải chờ bộ nhớ ít nhất một lượt.
Duyệt đồ thị là bài đuổi con trỏ của chương 0, với mỗi bước nhảy là một lô 15 vector. ((Ý giá trị nhất chương: mỗi lần mở rộng chỉ lộ khoảng 15 địa chỉ mới, nên một truy vấn là 100 vòng chờ bộ nhớ nối đuôi; đó là trần của duyệt đồ thị.))
Trên x86 cùng phép tính cho khoảng 78 ns mỗi khoảng cách (1.500 trong 117 µs), so với 45,6 ns mà chương 2 đo được trên máy đó cho bài `gather` có prefetch. Tỉ lệ giữa hai con số nhỏ hơn trên M3, vì ngay cả khi có sẵn cả danh sách địa chỉ, máy này cũng không kéo được nhiều vector song song như M3.

Hai cách còn lại để nhanh hơn đều là chủ đề của chương sau: làm mỗi vector nhỏ đi để nhiều vector hơn nằm sẵn trong cache (chương 5), và chạy nhiều truy vấn song song trên nhiều nhân (chương 6).

## Phần 3: một triệu vector, và hnswlib

Bản `final` trên toàn bộ SIFT1M, quét `efSearch` từ 10 tới 320. Đồ thị được dựng một lần rồi dùng lại cho mọi điểm đo.

Thời gian một truy vấn, tính bằng micrô giây:

| Bản | Variant | 10 | 20 | 40 | 80 | 160 | 320 | Dao động |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| go | final | 19.9 | 29.0 | 47.0 | 82.2 | 148 | 277 | 6.7% |
| hnswlib | hnswlib | 41.4 | 65.3 | 106 | 187 | 332 | 603 | 3.9% |

Recall@10:

| Bản | Variant | 10 | 20 | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|---:|---:|
| go | final | 0.693 | 0.822 | 0.917 | 0.973 | 0.993 | 0.998 |
| hnswlib | hnswlib | 0.686 | 0.822 | 0.92 | 0.972 | 0.992 | 0.998 |

Thời gian dựng, giây, một luồng:

| Bản | Variant | 10 | 20 | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|---:|---:|
| go | final | 185 | 185 | 185 | 185 | 185 | 185 |
| hnswlib | hnswlib | 349 | 349 | 349 | 349 | 349 | 349 |

**Đọc đường cong của bản Go.** Mỗi lần gấp đôi `efSearch`, thời gian tăng gần gấp đôi, còn recall tăng ngày càng ít: từ 0,69 lên 0,82, rồi 0,92, 0,97, 0,993, 0,998. Mười phần trăm recall đầu tiên rẻ; một phần trăm cuối cùng rất đắt. ((Gấp đôi efSearch thì gần gấp đôi thời gian nhưng recall tăng ngày càng ít; chọn efSearch là chọn điểm trên đường cong này.))

Hai điểm đáng nhớ:

| `efSearch` | Recall@10 | Một truy vấn | Truy vấn mỗi giây, một nhân |
|---:|---:|---:|---:|
| 80 | 0,973 | 82 µs | khoảng 12.000 |
| 160 | 0,993 | 148 µs | khoảng 6.800 |

So với tìm chính xác của chương 3 trên cùng một triệu vector (ngoại suy khoảng 10 ms mỗi truy vấn), HNSW ở recall 0,97 nhanh hơn khoảng 120 lần.

Dữ liệu tăng 5 lần so với phần 2 (từ 200.000 lên một triệu), nhưng thời gian truy vấn ở cùng `efSearch` chỉ tăng khoảng một phần năm: 80 µs ở phần 2, và khoảng 95 µs ở đây nếu nội suy giữa hai điểm 80 và 160. Đó là tính chất mà cấu trúc nhiều tầng mang lại. Trên x86 mức tăng lớn hơn một chút, khoảng một phần ba (117 µs ở phần 2, khoảng 156 µs nội suy từ bảng x86 bên dưới), nhưng vẫn xa con số 5 lần. ((Dữ liệu tăng 5 lần mà thời gian truy vấn chỉ tăng khoảng một phần năm, nhờ cấu trúc nhiều tầng.))

**So với hnswlib.** hnswlib là bản C++ do chính tác giả thuật toán viết, và là thứ mà nhiều hệ thống khác dựa vào hoặc lấy làm mẫu. Nó được đo qua cùng hợp đồng benchmark, cùng dữ liệu, cùng tham số, dựng bằng một luồng.

Đường cong recall của hai bản gần như chồng khít lên nhau ở mọi điểm. Hai bản cài đặt độc lập của cùng một thuật toán cho cùng chất lượng; đây là bằng chứng mạnh nhất rằng bản Go cài đúng thuật toán.

Về tốc độ, bản Go nhanh hơn khoảng 2 lần khi truy vấn và gần 2 lần khi dựng. **Con số này không có nghĩa Go nhanh hơn C++, và không nên trích dẫn như vậy.** hnswlib 0.8.0 được viết cho x86:

- Hàm khoảng cách SIMD của nó chỉ có bản SSE, AVX, AVX-512. Trên ARM nó dùng vòng lặp vô hướng. Để phép so sánh không bị chi phối bởi điều đó, tôi cấp cho nó kernel NEON của chương 1 qua giao diện `Space` mà hnswlib cho phép thay.
- Các lệnh prefetch của nó nằm trong `#ifdef USE_SSE`, nên trên ARM chúng biến mất khi biên dịch. hnswlib ở đây chạy không có prefetch.

Nhìn lại bảng của phần 2: hnswlib đạt 161 µs trên 200.000 vector, nằm giữa bản `gather` (179 µs, không prefetch) và bản `pf4` (103 µs). Đó chính là vị trí của một bản cài đặt tốt nhưng thiếu prefetch. Khoảng cách gấp đôi giữa hai bản là khoảng cách do prefetch tạo ra, đúng bằng những gì bước 5 đo được. ((hnswlib trên ARM mất prefetch vì nằm trong ifdef SSE; khoảng cách gấp đôi với bản Go đúng bằng phần prefetch đem lại.))

Trên x86, nơi hnswlib có đủ SIMD và prefetch, tôi dự đoán hai bản sẽ gần nhau hơn nhiều. Dự đoán đó giờ đã được đo. Trên i7-11700, hnswlib được biên dịch với `-march=native` và chạy nguyên bản: hàm khoảng cách SIMD của chính nó, các lệnh prefetch còn nguyên. Thời gian một truy vấn trên toàn bộ SIFT1M, micrô giây:

| Bản | Variant | 10 | 20 | 40 | 80 | 160 | 320 | Dao động |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| go | final | 29.7 | 45.4 | 75.3 | 130 | 234 | 424 | 13.0% |
| hnswlib | hnswlib | 32.7 | 50.7 | 83.3 | 146 | 266 | 486 | 2.7% |

Recall@10:

| Bản | Variant | 10 | 20 | 40 | 80 | 160 | 320 |
|---|---|---:|---:|---:|---:|---:|---:|
| go | final | 0.693 | 0.822 | 0.917 | 0.973 | 0.993 | 0.998 |
| hnswlib | hnswlib | 0.687 | 0.82 | 0.917 | 0.972 | 0.992 | 0.998 |

Thời gian dựng, giây, một luồng: bản Go 262, hnswlib 304.

Khoảng cách gấp đôi trên M3 co lại còn 10 đến 15%: bản Go nhanh hơn 1,10 lần ở `efSearch = 10` và 1,15 lần ở 320, dựng nhanh hơn 1,16 lần thay vì 1,89 lần. Recall vẫn chồng khít như trên M3. Hai bản gặp nhau từ hai phía. hnswlib trên x86 nhanh hơn chính nó trên M3 (146 so với 187 µs ở `efSearch = 80`) vì lấy lại được SIMD và prefetch, còn bản Go trên x86 chậm hơn trên M3 (130 so với 82,2 µs) vì, như phần 2 đã thấy, prefetch trên máy này đem lại ít hơn nhiều. Cột dao động 13% của bản Go là số lớn nhất chương, nên tỉ lệ ở từng điểm chỉ nên đọc như khoảng chừng; nhưng hnswlib chậm hơn ở cả sáu điểm đo. ((Trên x86 hnswlib có đủ SIMD và prefetch, và khoảng cách với bản Go co từ gấp đôi xuống 10 đến 15 phần trăm.))

Ở 200.000 vector của phần 2, hnswlib trên x86 đạt 133 µs so với 117 µs của `final`, và nằm gần như đúng chỗ bản `colocate` (132 µs). Đó cũng là bố cục mà hnswlib dùng: vector và cạnh tầng 0 liền nhau trong một bản ghi. Sự trùng khớp này hợp với cách giải thích ở bước 7, dù tôi không có số đo nào tách riêng phần chậm của hnswlib ra từng nguyên nhân.

Bài học thực tế: cùng một thư viện có thể mất một nửa hiệu năng khi chuyển sang kiến trúc CPU khác, không phải vì thuật toán mà vì các tối ưu ở mức phần cứng không đi theo. Số đo trên x86 cho thấy cả chiều ngược lại: chính các bước prefetch đem lại gấp đôi trên M3 chỉ đem lại 18% trên i7-11700, nên một con số tối ưu chỉ đúng cho máy mà nó được đo. Khi triển khai trên ARM (Apple Silicon, Graviton, thiết bị edge), đây là thứ cần kiểm tra.

## Hệ thống thật làm thế nào

- **hnswlib**: bố trí liền nhau như bước 7; tập đã thăm là mảng thẻ thế hệ 16 bit lấy từ một bể dùng chung, tức ý tưởng của bước 2 và 3; prefetch vector của láng giềng kế tiếp trong vòng lặp, như bước 5.
- **Faiss**: tập đã thăm là mảng thẻ 8 bit với số thế hệ, đúng bản `tags8`; cạnh của mọi tầng nằm trong một mảng phẳng với bảng vị trí bắt đầu.
- **Redis vector sets**: theo hiểu biết của tôi, mỗi nút là một lần cấp phát riêng và việc đánh dấu đã thăm dùng số thế hệ lưu ngay trong nút, có nhiều ô để nhiều luồng cùng tìm. Thiết kế này dễ hỗ trợ xóa nút hơn mảng phẳng, đổi lại chịu chi phí của bố cục rải rác.
- **Qdrant, Weaviate**: đều dùng bể ngữ cảnh tìm kiếm để không cấp phát mỗi truy vấn, và lưu cạnh bằng id thay cho con trỏ.

Các mô tả trên là theo hiểu biết của tôi về mã nguồn của từng hệ thống tại thời điểm viết; hãy đối chiếu trước khi dựa vào chi tiết.

Những thứ các hệ thống thật có mà chương này chưa làm:

| Tính năng | Vì sao cần | Ở đâu trong lab |
|---|---|---|
| Chèn song song | dựng một triệu vector trong 185 giây trên một nhân là quá lâu khi máy có 28 nhân | chương 6 |
| Tìm trong khi đang chèn | DB phải phục vụ đọc và ghi cùng lúc | chương 6 |
| Vector nén | 488 trong 622 MB của chỉ mục là vector | chương 5 |
| Xóa | chưa nằm trong phạm vi | |

## Tóm tắt: kỹ thuật và tác động

Thuật toán cho số điểm cần xét, còn bố cục và prefetch cho thời gian mỗi điểm. Bản sách giáo khoa 409 µs xuống 80 µs mà không đổi một dòng thuật toán nào. Từ đó trở đi, giới hạn là khoảng 100 vòng chờ bộ nhớ nối đuôi, không còn là số lệnh.

| Kỹ thuật | Tác động |
|---|---|
| Danh sách ef và tầng cao tốc | Thoát cực tiểu cục bộ; ef là nút vặn đổi tốc độ lấy recall |
| Chọn láng giềng theo hướng | Đồ thị không vỡ thành ốc đảo |
| Mảng phẳng và id thay con trỏ | Nhanh 1,33 lần, bớt 36 MB |
| Không cấp phát trên đường nóng | Nhanh 14%, không tạo việc cho GC |
| Thẻ thế hệ thay map | Nhanh 1,4 lần |
| Gom rồi prefetch cả lô vector | 179 xuống 87,7 µs, nhanh gấp đôi |
| Prefetch danh sách láng giềng của nút kế tiếp | Nhanh thêm 9%, còn 80,1 µs |
| Đặt vector và cạnh liền nhau | Không nhanh hơn: kéo về cạnh của 1.500 nút trong khi chỉ dùng 100 |
| Tối ưu truy vấn áp lên bước chèn | Dựng chỉ mục từ 123 xuống 28,9 giây |

Trên x86 (i7-11700) các bước bố cục, cấp phát và tập đã thăm giữ nguyên hoặc cho nhiều hơn, nhưng hai bước prefetch chỉ còn 1,18 lần thay vì gấp đôi, gọi trước cả lô thua gọi trước 4 vector, và đặt vector với cạnh liền nhau chậm hơn 13%; tổng cộng 386 xuống 117 µs (3,3 lần), dựng 116 xuống 35,7 giây, và hnswlib chạy nguyên bản chỉ chậm hơn bản Go 10 đến 15%.

## Kiến thức đã dùng

| Kiến thức | Ở đâu trong chương |
|---|---|
| Đồ thị small-world, tìm tham lam, nhiều tầng | phần 1 |
| `efSearch` và đánh đổi recall với tốc độ | phần 1, phần 3 |
| Chọn láng giềng đa dạng | phần 1 |
| Chỉ số thay con trỏ, mảng phẳng | bước 1 |
| Không cấp phát trên đường nóng | bước 2 |
| Tập đã thăm: map, thẻ thế hệ, bitset | bước 3 |
| Hồ sơ CPU quy thời gian chờ cho lệnh, không cho dữ liệu | bước 3 |
| Gom địa chỉ để có thể prefetch | bước 4 |
| Prefetch, và lỗi bỏ sót phần đầu lô | bước 5 |
| Prefetch theo dự đoán | bước 6 |
| Dữ liệu dùng cùng nhau thì đặt cạnh nhau, và khi nào điều đó không giúp | bước 7 |
| Truy cập phụ thuộc nối đuôi là giới hạn của duyệt đồ thị | tổng kết phần 2 |
| Tối ưu phần cứng không tự đi theo sang kiến trúc khác | phần 3 |

## Tự kiểm tra

1. Đổi `M` từ 16 thành 8 và 32. Recall, thời gian truy vấn, thời gian dựng và bộ nhớ thay đổi thế nào? Giải thích từng thay đổi.
2. Thay quy tắc chọn láng giềng bằng "lấy `M` ứng viên gần nhất". Recall ở `efSearch = 100` thay đổi bao nhiêu trên SIFT? Trên dữ liệu phân cụm mạnh của `bench/synth` thì sao?
3. Bộ test đòi mọi bản trả về đúng cùng kết quả với bản `flat`. Vì sao điều đó đạt được dù các bản dùng tập đã thăm khác nhau? Điều kiện nào về thứ tự duyệt phải giữ nguyên?
4. Bước 3 đo tập đã thăm ở 200.000 nút, nơi mảng thẻ 32 bit nặng 800 KB. Ở một triệu nút nó nặng 4 MB. Dự đoán khoảng cách giữa `tags32` và `bits` sẽ rộng ra hay hẹp lại, rồi đo.
5. Thêm một bộ đếm số lệnh prefetch ở bước 6 bị thừa, tức nút được gọi trước không phải nút được mở rộng kế tiếp. Tỉ lệ đó là bao nhiêu?
6. Chạy hnswlib với một bản vá thêm `__builtin_prefetch` vào các chỗ đang là `_mm_prefetch`. Nó thu hẹp được bao nhiêu khoảng cách với bản Go?
7. Thay SIFT bằng dữ liệu 768 chiều của `bench/synth`. Bước nào trong phần 2 quan trọng hơn, bước nào kém quan trọng đi, và vì sao?
