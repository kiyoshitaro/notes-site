---
title: "Chương 6: Đồng thời"
pubDate: "2026-11-26"
published: true
description: "Chia sẻ giả, chi phí khóa, khóa theo nút và dựng chỉ mục song song trên nhiều nhân."
useKatex: false
---

Mọi số đo từ chương 0 đến chương 5 dùng một nhân CPU. Máy này có 28 nhân.
Chương này trả lời hai câu hỏi: làm sao để nhiều nhân cùng phục vụ truy vấn, và làm sao để nhiều nhân cùng dựng chỉ mục, mà không làm hỏng dữ liệu và không tự giẫm chân nhau.

Kết quả cuối chương:

| | 1 luồng | 8 luồng | 20 luồng |
|---|---:|---:|---:|
| Tìm kiếm trên 1 triệu vector, truy vấn mỗi giây | 12 nghìn | 92 nghìn | khoảng 140 nghìn |
| Chèn vào chỉ mục, micrô giây mỗi vector | 111 | 15,9 | 9,93 |

Code: `lab/06-concurrency/`, `lab/04-hnsw/go/hnsw/graph.go`.
Chạy lại: `go run ./bench/runner run --chapter 06 --runs 3`.

| Mục | Giá trị |
|---|---|
| CPU | Apple M3 Ultra |
| OS | Darwin 25.5.0 arm64 |
| clang | Apple clang version 21.0.0 (clang-2100.1.1.101) |
| go | go version go1.26.5 darwin/arm64 |
| rustc | rustc 1.96.0 (ac68faa20 2026-05-25) (Homebrew) |
| ngày đo | 2026-11-25 |

Chương này còn được đo lại trên một máy x86 chạy Linux, mọi bản C/C++ dịch với `-march=native` và Go với `GOAMD64=v3`:

| Mục | Giá trị |
|---|---|
| CPU | 11th Gen Intel(R) Core(TM) i7-11700 @ 2.50GHz |
| OS | Linux 7.0.0-43-generic x86_64 |
| clang | clang version 23.1.7 (https://github.com/llvm/llvm-project 6532c21545b74e8dbc62183785d397da73e2442e) |
| go | go version go1.26.10 linux/amd64 |
| rustc | rustc 1.100.1 (20ddd0171 2026-11-25) |
| ngày đo | 2026-12-03 |

Máy này nhỏ hơn nhiều: 8 nhân vật lý, mỗi nhân chạy hai luồng phần cứng (SMT), tổng cộng 16 luồng, không có nhân tiết kiệm điện. Ở cột 20 và 28 luồng, số luồng vượt quá số luồng phần cứng và hệ điều hành phải chia lượt cho chúng, nên trên x86 hai cột đó chỉ cho biết chuyện gì xảy ra khi đặt quá nhiều luồng. Đây là một máy để bàn đang chạy giao diện đồ họa, bộ điều tốc CPU ở chế độ `powersave` (vẫn lên turbo), nên độ dao động có thể còn lớn hơn trên M3.

Trong mọi bảng của chương này, thời gian là thời gian đồng hồ chia cho tổng số việc mà tất cả các luồng làm được. Con số giảm một nửa nghĩa là thông lượng tăng gấp đôi. Nếu thêm luồng mà con số không giảm, các luồng thêm vào không đóng góp gì.

Độ dao động ở chương này cao hơn các chương trước, nhất là từ 16 luồng trở lên. Hãy đọc xu hướng, đừng so từng phần trăm.

## Thí nghiệm mở đầu: ba cách đếm

Trước khi đụng tới chỉ mục, một thí nghiệm cô lập hiện tượng quan trọng nhất của lập trình đa luồng. Mỗi luồng tăng một bộ đếm bốn triệu lần. Ba cách bố trí bộ đếm:

```go
// shared: mọi luồng cộng vào cùng một bộ đếm
var total atomic.Uint64
total.Add(1)

// adjacent: mỗi luồng một bộ đếm riêng, nằm sát nhau trong một mảng
counters := make([]atomic.Uint64, threads)
counters[w].Add(1)

// padded: mỗi luồng một bộ đếm riêng, mỗi bộ đếm chiếm trọn một dòng cache
type paddedCounter struct {
	v atomic.Uint64
	_ [120]byte
}
counters[w].v.Add(1)
```

Thời gian tính bằng nanô giây cho một lần tăng:

| Số luồng | go/shared (ns) | go/adjacent (ns) | go/padded (ns) |
|---:|---:|---:|---:|
| 1 | 2.13 | 1.98 | 1.99 |
| 2 | 6.42 | 7.13 | 1.00 |
| 4 | 17.4 | 17.5 | 0.50 |
| 8 | 45.4 | 44.7 | 0.25 |
| 16 | 61.2 | 53.9 | 0.17 |
| 20 | 59.9 | 41.9 | 0.17 |
| 28 | 64.3 | 27.9 | 0.15 |

**`shared`: càng thêm luồng càng chậm.** Một luồng tăng bộ đếm mất 2 ns. Với 16 luồng, mỗi lần tăng mất 61 ns tính trên toàn hệ thống: 16 nhân cùng làm việc cho ra thông lượng bằng một phần ba mươi của một nhân.

Lý do nằm ở cách cache hoạt động giữa các nhân. Mỗi nhân có L1 riêng. Muốn ghi vào một dòng cache, nhân đó phải giữ dòng ấy độc quyền; mọi bản sao ở nhân khác bị hủy. Khi 16 nhân cùng ghi vào một dòng, dòng đó bị giật qua giật lại giữa chúng, và mỗi lần chuyển tay tốn hàng chục nanô giây. Các nhân không tính toán song song; chúng xếp hàng chờ một dòng cache. ((Nhiều nhân cùng ghi một dòng cache thì dòng đó bị chuyền tay liên tục: 16 nhân cho thông lượng chỉ bằng một phần ba mươi của một nhân.))

**`adjacent`: không chia sẻ dữ liệu, vẫn chậm y như vậy.** Ở đây mỗi luồng có bộ đếm riêng, không luồng nào đụng vào số của luồng khác. Nhưng tới 8 luồng, kết quả giống hệt `shared`: 44,7 ns.

Tám bộ đếm 8 byte nằm sát nhau chiếm 64 byte, tất cả trong cùng một dòng cache 128 byte. CPU không theo dõi quyền sở hữu theo từng byte mà theo từng dòng. Tám luồng ghi vào tám biến khác nhau vẫn là tám luồng tranh một dòng. Hiện tượng này gọi là chia sẻ giả (false sharing): chương trình không chia sẻ gì, nhưng phần cứng thì có. ((Chia sẻ giả: CPU giữ quyền ghi theo cả dòng 128 byte, nên bộ đếm riêng của từng luồng nằm sát nhau vẫn tranh chấp như bộ đếm chung.))

Ở 28 luồng, bản này đỡ hơn (27,9 ns) vì 28 bộ đếm trải trên hai dòng cache, nên mỗi dòng ít luồng tranh hơn.

**`padded`: tăng tuyến tính.** Mỗi bộ đếm được độn thêm 120 byte để chiếm trọn một dòng. Không còn tranh chấp: 2 luồng nhanh gấp 2, 4 luồng gấp 4, 8 luồng gấp 8.

Đây là lúc lời hứa ở chương 2 được thực hiện. Ở đó, căn chỉnh theo dòng cache không làm phép đọc nhanh hơn chút nào. Ở đây nó tạo ra khác biệt hơn 300 lần ở 16 luồng. Căn chỉnh là công cụ chống tranh chấp, không phải công cụ tăng tốc đọc. ((Độn mỗi bộ đếm cho đủ một dòng cache: tăng tuyến tính, khác biệt hơn 300 lần ở 16 luồng. Căn chỉnh để chống tranh chấp, không để đọc nhanh.))

**Trần của máy.** Bản `padded` nhanh gấp 8 ở 8 luồng, nhưng chỉ gấp 11,7 ở 16 và 20 luồng, và gấp 13 ở 28 luồng. Các luồng ở đây hoàn toàn độc lập, không chung dòng cache nào, không dùng bộ nhớ ngoài L1. Vậy mà máy 28 nhân vẫn chỉ cho khoảng 12 đến 13 lần.

Tôi không xác định được nguyên nhân. Các khả năng gồm tần số nhân giảm khi nhiều nhân cùng chạy, cách hệ điều hành xếp luồng lên nhân, và việc 8 trong 28 nhân là nhân tiết kiệm điện. Dù nguyên nhân là gì, con số này là mốc đối chứng cho phần còn lại của chương: **trên máy này, công việc song song hoàn hảo đạt khoảng 12 lần ở 16 đến 20 luồng.** Thứ gì đạt gần mức đó là đã tận dụng hết máy. ((Đo trước mốc song song hoàn hảo của máy, ở đây khoảng 12 lần, rồi so mọi mức tăng với mốc đó thay vì với số nhân.))

**Trên x86 (i7-11700, Linux).** Cùng thí nghiệm, thời gian cho một lần tăng:

| Số luồng | go/shared (ns) | go/adjacent (ns) | go/padded (ns) |
|---:|---:|---:|---:|
| 1 | 4.28 | 4.28 | 4.28 |
| 2 | 9.30 | 9.11 | 2.14 |
| 4 | 8.70 | 9.46 | 1.09 |
| 8 | 9.76 | 10.4 | 0.63 |
| 16 | 10.1 | 8.66 | 0.62 |
| 20 | 10.2 | 8.16 | 0.69 |
| 28 | 9.81 | 7.21 | 0.75 |

Một luồng tăng bộ đếm nguyên tử mất 4,28 ns, gấp đôi M3; ở 4,9 GHz đó là khoảng 20 chu kỳ cho một lệnh cộng nguyên tử của x86. Khác biệt lớn hơn nằm ở cột `shared`: trên x86, chi phí mỗi lần tăng gần như đứng yên ở 9 đến 10 ns từ 2 tới 28 luồng, trong khi trên M3 nó tăng từ 6,4 lên 64 ns. Dòng cache vẫn bị chuyền tay và các nhân vẫn xếp hàng, nên thêm luồng không cho thêm thông lượng, nhưng mỗi lần chuyền tay không đắt lên khi nhiều nhân cùng chờ. Số đo ở đây không đủ để giải thích vì sao M3 thì có; một khác biệt đáng để ý là M3 Ultra ghép hai khuôn chip, còn 8 nhân của i7-11700 nằm trên một khuôn và dùng chung một L3. Hệ quả là khoảng cách giữa `shared` và `padded` ở 16 luồng chỉ còn khoảng 16 lần (10,1 so với 0,62 ns), thay vì hơn 300 lần. Kết luận vẫn đúng, chỉ có độ lớn đổi.

Cột `adjacent` cũng khớp với kích thước dòng cache của x86. Dòng ở đây dài 64 byte, vừa đúng tám bộ đếm 8 byte, nên tới 8 luồng `adjacent` chậm y như `shared`. Từ 16 luồng, các bộ đếm trải ra hai dòng trở lên và `adjacent` đỡ hơn một chút (8,66 rồi 7,21 ns), sớm hơn trên M3, nơi 16 bộ đếm vẫn nằm gọn trong một dòng 128 byte.

Bản `padded` vẫn độn tới 128 byte, tức hai dòng 64 byte trên x86, nên hai bộ đếm kề nhau cách nhau một dòng trống. Trên x86 chỉ cần 64 byte là đủ tách dòng, nhưng bộ nạp trước dòng kề (adjacent-line prefetcher) của Intel nạp dòng theo từng cặp 128 byte, và đó là một lý do quen thuộc khiến nhiều thư viện độn tới 128 byte trên Intel. Lab không đo bản độn 64 byte trên x86; câu hỏi 2 cuối chương vẫn để ngỏ. ((Trên Intel dòng cache dài 64 byte nhưng bộ nạp trước kéo dòng theo cặp 128 byte, nên độn 128 byte vẫn là lựa chọn an toàn trên cả hai kiến trúc.))

Mốc đối chứng của máy này thấp hơn nhiều: `padded` nhanh gấp 2,0 ở 2 luồng, 3,9 ở 4 luồng, 6,8 ở 8 luồng, rồi dừng ở 6,9 với 16 luồng. Hai luồng phần cứng trên cùng một nhân không cộng thêm gì cho công việc này. Mức 6,8 thay vì 8 ở 8 nhân có một phần lời giải biết trước: theo thông số của Intel, i7-11700 lên 4,9 GHz khi ít nhân chạy nhưng chỉ khoảng 4,4 GHz khi mọi nhân cùng chạy. Máy này không có nhân tiết kiệm điện, nên khả năng thứ ba ở đoạn trên không áp dụng, và chương không có thí nghiệm nhân tiết kiệm điện trên x86. Từ 20 luồng trở lên con số tệ đi (6,2 rồi 5,7 lần) vì các luồng phải chia lượt trên 16 luồng phần cứng. **Trên máy x86, công việc song song hoàn hảo đạt khoảng 7 lần, ở 8 luồng.**

## Tìm kiếm từ nhiều luồng

Chỉ mục một triệu vector SIFT của chương 4, `efSearch = 80`. Mỗi luồng chạy 1.000 truy vấn.

Thời gian tính bằng micrô giây cho một truy vấn, tính trên toàn hệ thống:

| Số luồng | go/mutex (µs) | go/rwmutex (µs) | go/nolock (µs) | go/nodelock (µs) |
|---:|---:|---:|---:|---:|
| 1 | 82.4 | 81.5 | 82.1 | 85.4 |
| 2 | 75.2 | 41.6 | 41.1 | 43.2 |
| 4 | 86.5 | 21.0 | 21.3 | 22.6 |
| 8 | 88.2 | 10.9 | 10.9 | 11.6 |
| 16 | 91.9 | 7.14 | 6.50 | 8.05 |
| 20 | 92.3 | 6.81 | 7.14 | 7.97 |
| 28 | 92.1 | 7.68 | 7.57 | 8.09 |

### Bước 0: một khóa cho tất cả

Cách tự nhiên nhất để làm một cấu trúc an toàn với nhiều luồng là bọc nó trong một khóa:

```go
s.mu.Lock()
result = g.Search(q, ...)
s.mu.Unlock()
```

**Thông lượng không tăng, thậm chí giảm nhẹ:** 82 µs mỗi truy vấn với 1 luồng, 92 µs với 20 luồng. Mỗi lúc chỉ một luồng được tìm kiếm; các luồng khác đứng chờ. Hai mươi nhân làm việc của một nhân, cộng thêm chi phí chuyển khóa. ((Một khóa toàn cục tuần tự hóa mọi truy vấn: 20 nhân chỉ làm được việc của một nhân, còn chậm hơn vì chuyển khóa.))

### Bước 1: khóa đọc ghi

Các truy vấn chỉ đọc chỉ mục, và nhiều luồng đọc cùng lúc thì không hại gì. `sync.RWMutex` cho phép nhiều luồng giữ khóa đọc cùng lúc:

```go
s.rw.RLock()
result = g.Search(q, ...)
s.rw.RUnlock()
```

**Tăng gần tuyến tính tới 8 luồng:** 81,5 → 41,6 → 21,0 → 10,9 µs.

### Bước 2: không khóa

Nếu không có luồng nào ghi thì không cần khóa gì cả.

**Kết quả gần như trùng với bản khóa đọc ghi** ở mọi số luồng.

Điều này thoạt nhìn mâu thuẫn với thí nghiệm bộ đếm. `RLock` phải tăng một bộ đếm số luồng đang đọc, và đó là một bộ đếm dùng chung, đúng loại `shared` tốn tới 60 ns khi bị tranh chấp. Nhưng một truy vấn dài 80.000 ns. Thêm 60 ns hai lần mỗi truy vấn là chưa tới 0,2%.

Quy tắc rút ra: chi phí của một khóa phải được so với độ dài của đoạn mã nó bảo vệ. Khóa đắt khi bảo vệ một việc vài nanô giây, như một bộ đếm. Khóa gần như miễn phí khi bảo vệ một việc hàng chục micrô giây. ((Chi phí khóa phải so với đoạn mã nó bảo vệ: 60 ns tranh chấp trên một truy vấn 80.000 ns là chưa tới 0,2%.))

Vậy vì sao không dừng ở `RWMutex`? Vì nó chỉ rẻ khi không ai ghi. Một lần chèn phải lấy khóa ghi, và trong lúc đó mọi luồng đọc phải chờ. Chèn một vector mất khoảng 110 µs, dài hơn cả một truy vấn. Với một DB vừa đọc vừa ghi, mỗi lần chèn làm đứng toàn bộ truy vấn. ((RWMutex chỉ rẻ khi không ai ghi: một lần chèn 110 µs giữ khóa ghi làm đứng mọi truy vấn đang chờ.))

**Điều kiện để chạy được không khóa.** Mỗi luồng phải có ngữ cảnh tìm kiếm riêng: heap, tập đã thăm, bộ đệm. Bước 2 của chương 4 tách các thứ đó ra khỏi chỉ mục để khỏi cấp phát; ở đây chính việc tách đó cho phép nhiều luồng dùng chung một chỉ mục mà không dùng chung trạng thái nào có thể ghi. ((Mỗi luồng một ngữ cảnh tìm kiếm riêng, tách khỏi chỉ mục, là điều kiện để nhiều luồng đọc chung chỉ mục mà không khóa.))

### Mức tăng đạt được

| Số luồng | Bản không khóa, µs | So với 1 luồng | Bộ đếm `padded` |
|---:|---:|---:|---:|
| 1 | 82,1 | 1× | 1× |
| 2 | 41,1 | 2,0× | 2,0× |
| 4 | 21,3 | 3,9× | 4,0× |
| 8 | 10,9 | 7,5× | 8,0× |
| 16 | 6,50 | 12,6× | 11,7× |
| 20 | 7,14 | 11,5× | 11,7× |
| 28 | 7,57 | 10,8× | 13,3× |

Tìm kiếm bám sát mốc đối chứng ở mọi số luồng. Tức là tới khoảng 16 luồng, tìm kiếm song song trên chỉ mục này không bị gì kìm lại ngoài chính cái máy. Ở 28 luồng nó tụt lại sau mốc đối chứng; ở mức đó các luồng tìm kiếm còn tranh nhau băng thông bộ nhớ, thứ mà bộ đếm không dùng.

**Trên x86 (i7-11700, Linux).** Cùng chỉ mục, cùng truy vấn, micrô giây cho một truy vấn tính trên toàn hệ thống:

| Số luồng | go/mutex (µs) | go/rwmutex (µs) | go/nolock (µs) | go/nodelock (µs) |
|---:|---:|---:|---:|---:|
| 1 | 129 | 129 | 130 | 134 |
| 2 | 131 | 77.5 | 77.6 | 79.6 |
| 4 | 132 | 49.7 | 49.7 | 51.5 |
| 8 | 134 | 35.3 | 38.5 | 38.1 |
| 16 | 135 | 38.8 | 40.8 | 41.8 |
| 20 | 136 | 42.6 | 42.6 | 43.1 |
| 28 | 136 | 43.1 | 43.3 | 43.5 |

| Số luồng | Bản không khóa, µs | So với 1 luồng | Bộ đếm `padded` |
|---:|---:|---:|---:|
| 1 | 130 | 1× | 1× |
| 2 | 77,6 | 1,7× | 2,0× |
| 4 | 49,7 | 2,6× | 3,9× |
| 8 | 38,5 | 3,4× | 6,8× |
| 16 | 40,8 | 3,2× | 6,9× |

Hai kết luận đầu đứng vững. Một khóa toàn cục vẫn giữ thông lượng đứng yên ở 129 đến 136 µs mỗi truy vấn, và khóa đọc ghi vẫn cho kết quả ngang bản không khóa, vì một lần chuyền tay dòng cache khoảng 10 ns trên x86 còn nhỏ hơn nữa so với một truy vấn 130.000 ns.

Kết luận thứ ba thì không. Trên M3, tìm kiếm bám sát mốc đối chứng tới 16 luồng; trên x86 nó chỉ đạt 3,4 lần ở 8 luồng, bằng một nửa mốc 6,8 lần, và thêm luồng phần cứng thứ hai trên mỗi nhân còn làm nó chậm đi. Bộ đếm và tìm kiếm khác nhau ở đúng một điểm: tìm kiếm đọc khắp 512 MB vector cùng đồ thị, vượt xa L3 16 MB, nên phần lớn lần đọc phải xuống DRAM, còn bộ đếm thì không đụng tới bộ nhớ. i7-11700 chỉ có hai kênh DDR4, trong khi M3 Ultra có hệ thống bộ nhớ rộng hơn nhiều lần, và hiện tượng mà M3 chỉ gặp ở 28 luồng thì máy để bàn này gặp ngay từ 8 luồng. Chính một truy vấn một luồng cũng chậm hơn, 130 so với 82 µs, cùng lý do. ((Trên máy để bàn hai kênh nhớ, tìm kiếm trên một triệu vector chỉ nhanh 3,4 lần ở 8 nhân vì nó bị giới hạn bởi bộ nhớ chứ không phải bởi số nhân.)) Mốc đối chứng chỉ là trần cho công việc không đụng bộ nhớ; với công việc đọc DRAM, trần thật có thể thấp hơn nhiều, và phải đo mới biết.

## Dựng chỉ mục từ nhiều luồng

Dựng một triệu vector mất 185 giây trên một nhân (chương 4). Đây mới là chỗ thật sự cần nhiều nhân, và cũng là chỗ khó: chèn là ghi.

Thí nghiệm: chèn 50.000 vector SIFT. Thời gian tính bằng micrô giây cho một vector, tính trên toàn hệ thống:

| Số luồng | go/global (µs) | go/nodelock (µs) |
|---:|---:|---:|
| 1 | 108 | 111 |
| 2 | 113 | 60.6 |
| 4 | 113 | 31.4 |
| 8 | 114 | 15.9 |
| 16 | 113 | 11.3 |
| 20 | 113 | 9.93 |
| 28 | 113 | 8.29 |

Tổng thời gian dựng, giây:

| Bản | Variant | 1 | 2 | 4 | 8 | 16 | 20 | 28 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| go | global | 5.34 | 5.64 | 5.68 | 5.66 | 5.69 | 5.64 | 5.66 |
| go | nodelock | 5.54 | 3.04 | 1.56 | 0.81 | 0.564 | 0.424 | 0.502 |

Recall@10 của chỉ mục vừa dựng, ở `efSearch = 100`:

| Bản | Variant | 1 | 2 | 4 | 8 | 16 | 20 | 28 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| go | global | 0.997 | 0.997 | 0.997 | 0.997 | 0.997 | 0.997 | 0.997 |
| go | nodelock | 0.997 | 0.997 | 0.995 | 0.993 | 0.991 | 0.988 | 0.99 |

### Bước 0: một khóa quanh mỗi lần chèn

**Không tăng được gì:** 108 µs với 1 luồng, 113 µs với 28 luồng. Giống hệt bản một khóa của phần tìm kiếm.

### Bước 1: khóa theo từng nút

Một lần chèn dành gần hết thời gian để tìm kiếm, tức là đọc. Nó chỉ ghi vào danh sách láng giềng của nút mới và của vài chục nút được nối tới. Hai lần chèn ở hai vùng khác nhau của đồ thị không đụng vào cùng danh sách nào.

Vậy mỗi nút có khóa riêng, bảo vệ danh sách láng giềng của riêng nó:

```go
type Graph struct {
	...
	locks []sync.Mutex   // mỗi nút một khóa
}
```

Luồng đọc lấy khóa của nút, chép danh sách ra bộ đệm riêng, rồi nhả khóa ngay:

```go
func (g *Graph) nbrs(id uint32, level int, c *SearchCtx) []uint32 {
	g.locks[id].Lock()
	l := g.links(id, level)
	c.nbuf = append(c.nbuf[:0], l[1:1+l[0]]...)
	g.locks[id].Unlock()
	return c.nbuf
}
```

Luồng ghi lấy khóa của nút trong lúc sửa danh sách của nút đó.

**Kết quả: nhanh gấp 7 ở 8 luồng, gấp 11 ở 20 luồng, gấp 13 ở 28 luồng.** Lại bám sát mốc đối chứng. Dựng 50.000 vector giảm từ 5,5 giây xuống khoảng nửa giây. ((Ý giá trị nhất chương: chèn chủ yếu là đọc và chỉ ghi vài chục danh sách láng giềng, nên khóa theo từng nút cho dựng nhanh gấp 11 ở 20 luồng.))

Bốn quyết định thiết kế làm cho cách này đúng, không chỉ nhanh.

**Không bao giờ giữ hai khóa cùng lúc.** Bế tắc (deadlock) xảy ra khi luồng A giữ khóa 1 và chờ khóa 2, trong khi luồng B giữ khóa 2 và chờ khóa 1. Trong bản này, mỗi thao tác lấy một khóa, làm việc trên một danh sách, rồi nhả, trước khi đụng tới nút khác. Không luồng nào từng giữ hai khóa, nên bế tắc không thể xảy ra. Đây là lý do luồng đọc chép danh sách ra thay vì giữ khóa trong lúc tính khoảng cách. ((Không bao giờ giữ hai khóa cùng lúc thì bế tắc không thể xảy ra; luồng đọc chép danh sách ra rồi nhả khóa ngay.))

**Vector không bao giờ thay đổi.** Phần lớn dữ liệu mà một lần tìm đọc là vector, và vector được ghi một lần trước khi nút xuất hiện trong đồ thị. Dữ liệu bất biến đọc được từ bao nhiêu luồng cũng không cần khóa. ((Vector được ghi một lần trước khi nút xuất hiện rồi bất biến, nên phần dữ liệu đọc nhiều nhất không cần khóa.))

**Bộ nhớ không bao giờ di chuyển.** Bản một luồng của chương 4 nới rộng mảng cạnh của các tầng trên bằng `append` mỗi khi cần. `append` có thể cấp phát mảng mới và chép dữ liệu sang, và một luồng đang đọc mảng cũ sẽ đọc dữ liệu đã lỗi thời. Bản này rút sẵn tầng của mọi nút từ đầu, nên biết chính xác cần bao nhiêu chỗ và cấp phát một lần. ((Rút tầng trước và cấp phát một lần vì append có thể dời mảng, khiến luồng đang đọc thấy dữ liệu lỗi thời.))

**Điểm vào được đọc bằng một thao tác nguyên tử.** Mọi lần tìm bắt đầu từ điểm vào và tầng cao nhất. Hai giá trị đó được gói vào một số 64 bit và đọc bằng một lệnh `atomic.Load`, nên luồng đọc không bao giờ thấy điểm vào mới đi với tầng cũ. Những lần chèn tạo ra tầng mới, vốn rất hiếm, được xếp hàng bằng một khóa riêng. ((Gói điểm vào và tầng cao nhất vào một số 64 bit, đọc bằng một lệnh nguyên tử nên không bao giờ thấy cặp giá trị lệch nhau.))

### Cái giá: recall và chi phí khóa

**Recall giảm nhẹ khi dựng song song:** 0,997 với 1 luồng, khoảng 0,990 với 20 đến 28 luồng. Khi 28 vector được chèn cùng lúc, chúng không thấy nhau: mỗi vector tìm láng giềng trong một đồ thị chưa có 27 vector kia. Một số cạnh tốt vì thế không được tạo ra. Mất mát nhỏ, và có thể bù bằng `efSearch` lớn hơn một chút. ((Dựng song song mất chút recall, 0,997 xuống khoảng 0,990, vì các vector chèn cùng lúc không thấy nhau; bù bằng efSearch lớn hơn.))

**Khóa theo nút làm tìm kiếm chậm đi vài phần trăm.** Bản `nodelock` trong bảng tìm kiếm là chỉ mục có khóa theo nút, khi không có luồng nào ghi: 85,4 so với 82,1 µs ở 1 luồng, 11,6 so với 10,9 µs ở 8 luồng. Đó là giá của khoảng 100 lần lấy và nhả khóa cộng 100 lần chép danh sách mỗi truy vấn, trả ngay cả khi không ai ghi. Đổi lại, tìm kiếm chạy được trong lúc đang chèn, và một lần chèn chỉ chặn luồng đọc trong vài chục nanô giây ở đúng một nút. ((Khóa theo nút tốn vài phần trăm khi chỉ đọc, đổi lại tìm kiếm chạy được trong lúc chèn và chỉ bị chặn ở đúng một nút.))

**Trên x86 (i7-11700, Linux).** Chèn 50.000 vector, micrô giây cho một vector tính trên toàn hệ thống, và recall@10 của chỉ mục vừa dựng:

| Số luồng | go/global (µs) | go/nodelock (µs) |
|---:|---:|---:|
| 1 | 107 | 110 |
| 2 | 109 | 56.0 |
| 4 | 108 | 29.8 |
| 8 | 110 | 23.4 |
| 16 | 109 | 18.5 |
| 20 | 108 | 18.9 |
| 28 | 108 | 18.4 |

| Bản | Variant | 1 | 2 | 4 | 8 | 16 | 20 | 28 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| go | global | 0.997 | 0.997 | 0.997 | 0.997 | 0.997 | 0.997 | 0.997 |
| go | nodelock | 0.997 | 0.996 | 0.995 | 0.994 | 0.99 | 0.989 | 0.988 |

Khóa toàn cục vẫn không tăng được gì, và khóa theo nút vẫn cho mức tăng thật: gấp 1,96 ở 2 luồng, 3,7 ở 4 luồng, 4,7 ở 8 luồng và 5,9 ở 16 luồng; tổng thời gian dựng giảm từ 5,48 xuống 0,93 giây. Recall giảm y như trên M3, từ 0,997 xuống 0,990 ở 16 luồng và 0,988 ở 28 luồng. Bản `nodelock` trong bảng tìm kiếm x86 cũng chậm hơn bản không khóa chừng 3% ở 1 luồng (134 so với 130 µs), cùng cỡ với M3.

Điều đáng chú ý là trên x86, dựng mở rộng tốt hơn tìm kiếm: 4,7 lần ở 8 luồng so với 3,4 lần, và luồng phần cứng thứ hai trên mỗi nhân giúp dựng (23,4 xuống 18,5 µs) trong khi làm tìm kiếm chậm đi. Thí nghiệm dựng chỉ chèn 50.000 vector, tức khoảng 25,6 MB vector, không lớn hơn L3 16 MB bao nhiêu, còn thí nghiệm tìm kiếm chạy trên 512 MB. Một lần chèn một luồng trên x86 cũng tốn đúng như trên M3, 110 so với 111 µs, trong khi một truy vấn trên chỉ mục một triệu vector thì chậm hơn hẳn. Cả ba số đo cùng chỉ về một hướng: khi dữ liệu nằm gần cache, một nhân x86 ngang một nhân M3 và các nhân mở rộng khá; khi dữ liệu nằm ở DRAM, máy để bàn này bị bộ nhớ chặn lại. Vì sao luồng phần cứng thứ hai giúp được ở bài dựng thì số đo không chỉ ra; cách đọc hợp lý là khi một luồng chờ bộ nhớ hay chờ khóa, luồng kia trên cùng nhân có việc để làm, miễn là bộ nhớ chưa bão hòa.

### Kiểm chứng tính đúng

Lỗi đa luồng không lộ ra trong test thông thường: chương trình chạy đúng một nghìn lần rồi sai ở lần thứ một nghìn lẻ một. Go có công cụ dò tranh chấp dữ liệu, theo dõi mọi lần đọc ghi bộ nhớ và báo khi hai luồng đụng cùng một ô mà không có đồng bộ:

```
go test -race ./lab/04-hnsw/go/hnsw
```

Bộ test có hai bài cho phần này: dựng bằng 8 luồng rồi kiểm tra cấu trúc đồ thị và recall, và chạy 4 luồng tìm kiếm trong lúc 4 luồng khác đang chèn. Cả hai qua được công cụ dò tranh chấp.

## Chưa làm: đọc hoàn toàn không khóa

Bước tiếp theo là bỏ nốt khóa ở phía đọc: luồng đọc đi thẳng vào danh sách láng giềng mà không lấy khóa, không chép. Việc này đòi hỏi luồng ghi phải thay danh sách theo cách mà luồng đọc đang đi dở vẫn thấy một trạng thái hợp lệ, thường bằng cách dựng danh sách mới ở chỗ khác rồi đổi con trỏ bằng một thao tác nguyên tử, và chỉ giải phóng danh sách cũ khi chắc chắn không còn ai đọc.

Phần lợi tối đa đã đo được ở trên: khoảng 4 đến 6% thời gian truy vấn. Phần phức tạp thêm vào thì lớn. Tôi dừng ở khóa theo nút vì tỉ lệ đó; với tải nặng về ghi, hoặc khi cần xóa, phép tính có thể khác. ((Đọc hoàn toàn không khóa chỉ lợi tối đa 4 đến 6% thời gian truy vấn mà độ phức tạp tăng nhiều, nên chưa đáng làm.))

## Hệ thống thật làm thế nào

- **hnswlib** dùng đúng cấu trúc của chương này: một khóa cho mỗi nút bảo vệ danh sách láng giềng, và một khóa toàn cục chỉ dùng khi một lần chèn tạo ra tầng mới. Tập đã thăm lấy từ một bể để mỗi luồng có bản riêng.
- **Redis** xử lý lệnh trên một luồng chính. Theo hiểu biết của tôi, vector sets cho phép phần tìm kiếm chạy ở luồng phụ, và có tùy chọn để phần tìm láng giềng của lệnh thêm vector cũng chạy ở luồng phụ, rồi luồng chính mới ghi kết quả vào đồ thị.
- **Qdrant** chia dữ liệu thành nhiều phân đoạn. Phân đoạn đã đầy thì bất biến và đọc không cần khóa; ghi chỉ đi vào phân đoạn đang mở. Đây là cách né bài toán thay vì giải nó: không sửa cấu trúc đang được đọc.

Các mô tả trên là theo hiểu biết của tôi; hãy đối chiếu mã nguồn của từng hệ thống.

Cách của Qdrant đáng suy nghĩ: bất biến là cách đơn giản nhất để an toàn với nhiều luồng, như vector trong chương này.

## Tóm tắt: kỹ thuật và tác động

Song song nhanh hay chậm là ở chỗ các luồng có ghi chung dòng cache hay chờ chung một khóa hay không. Tìm kiếm chỉ đọc nên gần như không cần khóa; dựng chỉ mục thì chỉ ghi vài chục danh sách mỗi lần chèn, nên khóa theo từng nút là đủ.

| Kỹ thuật | Tác động |
|---|---|
| Độn mỗi bộ đếm đủ một dòng cache | Khác biệt hơn 300 lần ở 16 luồng |
| Đo trước mốc song song của máy | Khoảng 12 lần; mọi mức tăng được so với mốc này |
| Khóa đọc ghi hoặc không khóa khi tìm kiếm | Chi phí khóa dưới 0,2% truy vấn; nhưng RWMutex làm đứng truy vấn khi có ghi |
| Mỗi luồng một ngữ cảnh tìm kiếm | Nhiều luồng đọc chung chỉ mục mà không khóa |
| Khóa theo từng nút khi dựng | Nhanh 11 lần ở 20 luồng; recall 0,997 xuống khoảng 0,990 |
| Không giữ hai khóa, vector bất biến, điểm vào đọc nguyên tử 64 bit | Không bế tắc, không thấy dữ liệu lệch |
| Đọc hoàn toàn không khóa | Chưa làm: lợi tối đa 4 đến 6% |

Trên máy x86 tám nhân, các kết luận về khóa đều giữ nguyên, nhưng các con số đổi cỡ: độn bộ đếm chỉ tạo khác biệt khoảng 16 lần ở 16 luồng, mốc đối chứng là khoảng 7 lần, dựng bằng khóa theo nút nhanh 5,9 lần ở 16 luồng, và tìm kiếm trên một triệu vector chỉ nhanh 3,4 lần ở 8 luồng vì bị bộ nhớ chặn trước khi chạm mốc đó.

## Kiến thức đã dùng

| Kiến thức | Ở đâu trong chương |
|---|---|
| Quyền sở hữu dòng cache giữa các nhân | thí nghiệm bộ đếm |
| Chia sẻ giả và độn theo dòng cache | thí nghiệm bộ đếm |
| Mốc đối chứng cho mức tăng song song | thí nghiệm bộ đếm |
| Khóa toàn cục và giới hạn của nó | tìm kiếm bước 0, dựng bước 0 |
| Chi phí khóa so với độ dài đoạn được bảo vệ | tìm kiếm bước 1, 2 |
| Trạng thái riêng cho mỗi luồng | tìm kiếm bước 2 |
| Khóa mịn theo nút | dựng bước 1 |
| Tránh bế tắc bằng cách không giữ hai khóa | dựng bước 1 |
| Dữ liệu bất biến, bộ nhớ không di chuyển | dựng bước 1 |
| Thao tác nguyên tử để đọc trạng thái nhất quán | dựng bước 1 |
| Công cụ dò tranh chấp dữ liệu | kiểm chứng |

## Tự kiểm tra

1. Trong thí nghiệm bộ đếm, bản `adjacent` ở 16 luồng chậm hơn ở 28 luồng. Vẽ ra các bộ đếm nằm trên những dòng cache nào ở mỗi trường hợp.
2. Độn `paddedCounter` 56 byte thay vì 120 byte, tức mỗi bộ đếm 64 byte. Kết quả trên máy này sẽ thế nào, và trên máy x86 có dòng cache 64 byte thì sao?
3. Viết một thí nghiệm trộn: 20 luồng tìm kiếm cùng với 1 luồng chèn liên tục, so `RWMutex` với khóa theo nút. Đo thông lượng tìm kiếm và độ trễ lớn nhất của một truy vấn.
4. Vì sao luồng đọc chép danh sách láng giềng ra bộ đệm thay vì giữ khóa trong lúc tính khoảng cách? Nêu hai lý do.
5. Thay một triệu `sync.Mutex` (8 MB) bằng một mảng 1.024 khóa, nút `id` dùng khóa `id % 1024`. Tốc độ dựng ở 28 luồng thay đổi thế nào? Điều gì xảy ra với lý lẽ "không bao giờ giữ hai khóa"?
6. Recall giảm khi dựng song song. Đề xuất một cách dựng lấy lại recall đó mà vẫn dùng nhiều luồng, và ước lượng chi phí.
