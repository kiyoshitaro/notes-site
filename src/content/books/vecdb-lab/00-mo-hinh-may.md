---
title: "Chương 0: Mô hình máy"
pubDate: "2026-11-26"
published: true
description: "Năm thí nghiệm nhỏ đo cache, TLB, thực thi ngoài thứ tự và dự đoán rẽ nhánh trên chính máy của bạn."
useKatex: false
---

Trước khi tối ưu bất cứ thứ gì, cần biết cái máy thật sự cư xử thế nào.
Chương này không có vector, không có đồ thị. Nó gồm năm thí nghiệm rất nhỏ, mỗi thí nghiệm cô lập đúng một hiện tượng phần cứng, và đo hiện tượng đó trên chính máy của bạn.
Mọi chương sau đều quay lại dùng năm con số rút ra ở đây.

Mô hình trong đầu của đa số lập trình viên là: CPU chạy từng lệnh một, lệnh nào cũng tốn chừng ấy thời gian, bộ nhớ là một mảng phẳng truy cập chỗ nào cũng như nhau.
Cả ba ý đều sai, và sai lệch có thể lên tới hai bậc độ lớn.

Code: `lab/00-machine/go/main.go`, `lab/00-machine/c/main.c`.
Chạy lại: `go run ./bench/runner run --chapter 00`.

## Máy đo

| Mục | Giá trị |
|---|---|
| CPU | Apple M3 Ultra |
| OS | Darwin 25.5.0 arm64 |
| clang | Apple clang version 21.0.0 (clang-2100.1.1.101) |
| go | go version go1.26.5 darwin/arm64 |
| rustc | rustc 1.96.0 (ac68faa20 2026-05-25) (Homebrew) |
| ngày đo | 2026-11-25 |

Máy này có 20 nhân hiệu năng (nhân P) và 8 nhân tiết kiệm điện (nhân E).
Hệ điều hành báo các thông số sau qua `sysctl hw.perflevel0` và `hw.perflevel1`:

| | Nhân P | Nhân E |
|---|---:|---:|
| Cache L1 dữ liệu, riêng mỗi nhân | 128 KB | 64 KB |
| Cache L2, dùng chung trong cụm | 16 MB cho 5 nhân | 4 MB cho 4 nhân |
| Dòng cache | 128 byte | 128 byte |
| Trang bộ nhớ | 16 KB | 16 KB |

Nhân P chạy quanh 4 GHz, nên một chu kỳ dài khoảng 0,25 ns.
Con số này dùng suốt chương để đổi nanô giây sang chu kỳ.

Chương này còn được đo lại trên một máy x86 chạy Linux, mọi bản C và C++ biên dịch với `-march=native`, Go với `GOAMD64=v3`:

| Mục | Giá trị |
|---|---|
| CPU | 11th Gen Intel(R) Core(TM) i7-11700 @ 2.50GHz |
| OS | Linux 7.0.0-43-generic x86_64 |
| clang | clang version 23.1.7 (https://github.com/llvm/llvm-project 6532c21545b74e8dbc62183785d397da73e2442e) |
| go | go version go1.26.10 linux/amd64 |
| rustc | rustc 1.100.1 (20ddd0171 2026-11-25) |
| ngày đo | 2026-12-03 |

Máy này có 8 nhân giống hệt nhau, mỗi nhân chạy hai luồng (SMT), không có nhân tiết kiệm điện. Bộ nhớ đệm khác máy M3 ở cả kích thước lẫn số tầng:

| | i7-11700 |
|---|---:|
| Cache L1 dữ liệu, riêng mỗi nhân | 48 KB |
| Cache L2, riêng mỗi nhân | 512 KB |
| Cache L3, dùng chung 8 nhân | 16 MB |
| Dòng cache | 64 byte |
| Trang bộ nhớ | 4 KB |

Nhân chạy tới 4,9 GHz khi tăng tốc, một chu kỳ khoảng 0,2 ns. Đây là máy để bàn đang chạy giao diện đồ họa và trình duyệt, bộ điều tốc CPU ở chế độ `powersave` (vẫn tăng tốc), nên cột dao động của các bảng x86 có thể lớn hơn.

Mọi thời gian dưới đây tính bằng nanô giây cho một phần tử, là trung vị của 7 lần đo.
Cột "Dao động" là `(max − min) / trung vị` của 7 lần đó.

## Thí nghiệm 1: một lần đọc bộ nhớ tốn bao lâu

**Câu hỏi.** Đọc một số từ bộ nhớ mất bao nhiêu thời gian?

**Cách đo.** Tạo một mảng `uint32`, mỗi phần tử chứa chỉ số của phần tử kế tiếp, sắp thành một vòng ngẫu nhiên đi qua mọi phần tử.
Rồi nhảy theo vòng đó:

```go
for i := 0; i < hops; i++ {
	p = next[p]
}
```

Điểm mấu chốt: địa chỉ của lần đọc sau là kết quả của lần đọc trước.
CPU không thể bắt đầu lần đọc sau khi chưa xong lần trước, nên thời gian mỗi bước nhảy đúng bằng độ trễ của một lần đọc. ((Đuổi con trỏ: mỗi địa chỉ phụ thuộc lần đọc trước nên không gì chạy song song được, đo ra đúng độ trễ thuần của bộ nhớ.))
Chỉ thay đổi một thứ là kích thước mảng.

| Kích thước | go/chase (ns) |
|---:|---:|
| 16K | 1.41 |
| 32K | 1.41 |
| 64K | 1.41 |
| 128K | 1.43 |
| 256K | 4.67 |
| 512K | 6.18 |
| 1M | 6.97 |
| 2M | 7.78 |
| 4M | 12.7 |
| 8M | 23.9 |
| 16M | 48.3 |
| 32M | 95.9 |
| 64M | 118 |
| 128M | 129 |
| 256M | 135 |
| 512M | 138 |
| 1G | 148 |

**Đọc kết quả.** Cùng một dòng code, thời gian chênh nhau khoảng 100 lần, và nó đi theo bậc thang:

- **Đến 128 KB: khoảng 1,4 ns.** Mảng nằm gọn trong L1 (128 KB). Đây là tốc độ của bộ nhớ khi mọi thứ đã ở sát CPU.
- **256 KB đến 2 MB: 5 đến 8 ns.** Mảng tràn khỏi L1, dữ liệu phải lấy từ L2.
- **4 MB đến 32 MB: tăng dần từ 13 lên gần 100 ns.** L2 có 16 MB nhưng thời gian đã tăng từ 4 MB. Tôi không đo được nguyên nhân trực tiếp vì macOS không cho đọc bộ đếm hiệu năng dễ dàng. Hai yếu tố khớp với hình dạng này là L2 dùng chung cho 5 nhân, và bảng dịch địa chỉ (TLB, xem bên dưới) không còn phủ hết mảng.
- **Từ 64 MB: 120 đến 150 ns.** Gần như mọi bước nhảy đều phải ra RAM. ((Cùng một dòng code chênh khoảng 100 lần: 1,4 ns khi nằm trong L1, 120 đến 150 ns khi phải ra RAM.))

**TLB là gì.** Chương trình dùng địa chỉ ảo; CPU phải dịch sang địa chỉ vật lý trước khi đọc.
Bản dịch của mỗi trang (16 KB trên máy này) được nhớ trong một bảng nhỏ gọi là TLB.
Khi dữ liệu trải trên nhiều trang hơn số ô của TLB, mỗi lần đọc ngẫu nhiên phải dò bảng trang trước, tức là thêm vài lần đọc bộ nhớ nữa.

**Trên x86 (i7-11700, Linux).**

| Kích thước | go/chase (ns) |
|---:|---:|
| 16K | 1.09 |
| 32K | 1.18 |
| 64K | 1.61 |
| 128K | 2.37 |
| 256K | 4.71 |
| 512K | 5.06 |
| 1M | 7.80 |
| 2M | 10.0 |
| 4M | 11.6 |
| 8M | 16.6 |
| 16M | 89.8 |
| 32M | 96.8 |
| 64M | 121 |
| 128M | 103 |
| 256M | 112 |
| 512M | 114 |
| 1G | 126 |

Bậc thang vẫn còn, nhưng các bậc nằm ở chỗ khác vì cache khác. Đến 32 KB, mảng nằm trong L1 48 KB và mỗi bước tốn khoảng 1,1 ns, tức khoảng 5 chu kỳ. Ở 64 KB và 128 KB, mảng đã tràn L1 nên thời gian tăng dần lên 2,4 ns, và từ 256 KB đến 512 KB mảng nằm trong L2 riêng của nhân với khoảng 5 ns. Máy này có thêm một bậc mà bảng M3 không có: từ 1 MB đến 8 MB dữ liệu lấy từ L3, 8 đến 17 ns. Bậc RAM bắt đầu ngay ở 16 MB (90 ns), dù L3 cũng là 16 MB, vì L3 dùng chung cho cả 8 nhân và mọi chương trình đang chạy, nên một mảng bằng đúng kích thước L3 không thể nằm trọn trong đó. Từ 64 MB trở lên, mỗi bước tốn 100 đến 126 ns, hơi thấp hơn 120 đến 150 ns của M3. Bảng này không có cột dao động, và việc 128 MB (103 ns) nhanh hơn 64 MB (121 ns) không có nguyên nhân phần cứng nào tôi biết, nên tôi coi chênh lệch đó là nhiễu của máy để bàn.
Kết luận về vector DB giữ nguyên và còn mạnh hơn: chương 1 đo được một khoảng cách 768 chiều trên máy này mất khoảng 35 ns, trong khi chạm một vector mới ngoài cache tốn trên 100 ns.

**Ý nghĩa cho vector DB.** Một triệu vector 768 chiều chiếm 3 GB.
Duyệt đồ thị HNSW là nhảy từ nút này sang nút hàng xóm ở vị trí bất kỳ trong 3 GB đó, đúng kiểu truy cập của thí nghiệm này.
Mỗi lần chạm vào một vector mới tốn khoảng 130 ns chỉ để dữ liệu về tới CPU, trước khi tính được phép nào.
Chương 1 sẽ cho thấy tính xong một khoảng cách 768 chiều mất khoảng 45 ns.
Nghĩa là trên dữ liệu lớn, chờ bộ nhớ đắt hơn tính toán, và đó là lý do chương 2 tồn tại. ((Trên dữ liệu lớn, chạm một vector mới tốn khoảng 130 ns chờ bộ nhớ, gần gấp ba thời gian tính khoảng cách 768 chiều.))

## Thí nghiệm 2: thứ tự truy cập

**Câu hỏi.** Cùng dữ liệu, cùng phép tính, chỉ đổi thứ tự thăm thì khác nhau bao nhiêu?

**Cách đo.** Cộng mọi phần tử của một mảng, đi theo một mảng chỉ số.
Bản `seq` có chỉ số 0, 1, 2, ...; bản `rand` có đúng các chỉ số đó nhưng xáo trộn.
Code của hai bản giống hệt nhau:

```go
for _, i := range s.idx {
	sum += uint64(data[i])
}
```

| Bản | Variant | 32K | 4M | 256M | Dao động |
|---|---|---:|---:|---:|---:|
| go | seq | 0.33 | 0.34 | 0.34 | 2.3% |
| go | rand | 0.34 | 0.72 | 3.94 | 3.3% |

| Bản | Variant | 32K | 4M | 256M |
|---|---|---:|---:|---:|
| go | seq | 1.00× | 1.00× | 1.00× |
| go | rand | 0.98× | 0.47× | 0.09× |

**Đọc kết quả.**

- **Tuần tự: 0,33 ns ở mọi kích thước**, kể cả 256 MB nằm hẳn ngoài RAM. Bộ nạp trước của CPU (hardware prefetcher) nhận ra mẫu truy cập đều và kéo dữ liệu về trước khi code cần. Với truy cập tuần tự, kích thước dữ liệu gần như không quan trọng. ((Truy cập tuần tự gần như miễn phí ở mọi kích thước, kể cả 256 MB, nhờ bộ nạp trước phần cứng.))
- **Ngẫu nhiên: chậm dần theo kích thước**, tới khoảng 4 ns ở 256 MB, chậm hơn tuần tự khoảng 12 lần. Bộ nạp trước không đoán được địa chỉ ngẫu nhiên.

**Điểm đáng chú ý nhất** nằm ở chỗ so với thí nghiệm 1.
Cùng là truy cập ngẫu nhiên trên 256 MB, ở đây mỗi phần tử tốn khoảng 4 ns, còn đuổi con trỏ tốn khoảng 135 ns: chênh hơn 30 lần.
Khác biệt duy nhất là ở đây CPU biết trước mọi địa chỉ (chúng nằm sẵn trong `idx`), nên nó phát đi hàng chục lần đọc cùng lúc và chờ chúng song song.
Ở thí nghiệm 1, mỗi địa chỉ chỉ lộ ra khi lần đọc trước xong, nên các lần chờ xếp hàng nối đuôi nhau.

Khả năng chờ nhiều lần đọc cùng lúc này gọi là song song mức bộ nhớ (memory-level parallelism). ((Ý giá trị nhất chương: cùng truy cập ngẫu nhiên, biết trước địa chỉ thì khoảng 4 ns, nối đuôi thì khoảng 135 ns. Cho CPU biết địa chỉ sớm để chờ song song.))

**Trên x86 (i7-11700, Linux).**

| Bản | Variant | 32K | 4M | 256M | Dao động |
|---|---|---:|---:|---:|---:|
| go | seq | 0.34 | 0.42 | 0.53 | 7.8% |
| go | rand | 0.34 | 1.11 | 12.8 | 4.3% |

| Bản | Variant | 32K | 4M | 256M |
|---|---|---:|---:|---:|
| go | seq | 1.00× | 1.00× | 1.00× |
| go | rand | 0.99× | 0.37× | 0.04× |

Truy cập tuần tự vẫn gần như miễn phí, chỉ nhích từ 0,34 lên 0,53 ns ở 256 MB. Truy cập ngẫu nhiên thì đắt hơn hẳn so với M3: 12,8 ns ở 256 MB, chậm hơn tuần tự khoảng 24 lần thay vì 12 lần.
Song song mức bộ nhớ vẫn có tác dụng, vì đuổi con trỏ ở cùng kích thước tốn 112 ns, nhưng khoảng cách chỉ còn chừng 9 lần thay vì hơn 30 lần.
Tôi không tách được nguyên nhân bằng phép đo này. Hai yếu tố khớp với số liệu: trang 4 KB khiến 256 MB trải trên 65.536 trang, gấp bốn lần số trang trên M3, nên TLB phủ được phần nhỏ hơn hẳn và nhiều lần đọc phải dò bảng trang; và số lần đọc đang chờ cùng lúc mà một nhân theo dõi được là có hạn, khác nhau giữa hai thiết kế CPU. Bài học không đổi, chỉ có mức lợi nhỏ hơn: biết trước địa chỉ vẫn nhanh hơn nối đuôi khoảng 9 lần.

**Ý nghĩa cho vector DB.** Hai bài học tách biệt:

1. Dữ liệu sẽ được đọc cùng nhau thì đặt liền nhau. Đây là lý do chương 2 bỏ `[][]float32` để dùng một khối phẳng. ((Dữ liệu đọc cùng nhau thì đặt liền nhau trong một khối phẳng, để bộ nạp trước làm việc thay bạn.))
2. Khi không thể tránh truy cập ngẫu nhiên, hãy cho CPU biết địa chỉ sớm. Duyệt đồ thị biết trước danh sách hàng xóm của một nút; báo cho CPU nạp tất cả chúng ngay lập tức (prefetch) biến chuỗi chờ nối đuôi thành chờ song song. Đây là kỹ thuật đáng giá nhất ở chương 4.

## Thí nghiệm 3: nhiều phép tính cùng lúc

**Câu hỏi.** CPU có thật sự chạy từng lệnh một không?

**Cách đo.** Cộng 8192 số `float32` nằm gọn trong L1, theo năm cách chỉ khác nhau ở số biến tích lũy:

```go
// acc1
for _, v := range f {
	s += v
}

// acc4
for i := 0; i+4 <= len(f); i += 4 {
	x := f[i : i+4 : i+4]
	s0 += x[0]
	s1 += x[1]
	s2 += x[2]
	s3 += x[3]
}
```

Số phép cộng trong cả năm bản là như nhau.

| Bản | Variant | 32K | Dao động |
|---|---|---:|---:|
| go | acc1 | 0.77 | 1.1% |
| go | acc2 | 0.37 | 1.6% |
| go | acc4 | 0.21 | 0.9% |
| go | acc8 | 0.11 | 1.3% |
| go | acc16 | 0.24 | 0.7% |
| c-o2 | acc1 | 0.76 | 2.3% |
| c-o2 | acc2 | 0.37 | 1.5% |
| c-o2 | acc4 | 0.20 | 1.2% |
| c-o2 | acc8 | 0.11 | 0.8% |
| c-o2 | acc16 | 0.08 | 1.4% |
| c-o3 | acc1 | 0.75 | 1.2% |
| c-o3 | acc2 | 0.37 | 1.4% |
| c-o3 | acc4 | 0.20 | 1.4% |
| c-o3 | acc8 | 0.11 | 2.0% |
| c-o3 | acc16 | 0.08 | 1.8% |

| Bản | Variant | 32K |
|---|---|---:|
| go | acc1 | 1.00× |
| go | acc2 | 2.11× |
| go | acc4 | 3.72× |
| go | acc8 | 7.30× |
| go | acc16 | 3.22× |
| c-o2 | acc1 | 1.01× |
| c-o2 | acc2 | 2.06× |
| c-o2 | acc4 | 3.87× |
| c-o2 | acc8 | 7.24× |
| c-o2 | acc16 | 10.03× |
| c-o3 | acc1 | 1.02× |
| c-o3 | acc2 | 2.09× |
| c-o3 | acc4 | 3.89× |
| c-o3 | acc8 | 7.14× |
| c-o3 | acc16 | 10.03× |

**Đọc kết quả.** Bản `acc1` tốn 0,77 ns mỗi phần tử, tức khoảng 3 chu kỳ.
Đó là độ trễ của một phép cộng số thực: từ lúc có hai số hạng đến lúc có tổng mất 3 chu kỳ.
Trong `acc1`, phép cộng sau cần kết quả của phép cộng trước (`s` mới phụ thuộc `s` cũ), nên chúng buộc phải nối đuôi, mỗi phép 3 chu kỳ.
Chuỗi phụ thuộc này (dependency chain) mới là thứ giới hạn tốc độ, không phải số lệnh. ((acc1 tốn khoảng 3 chu kỳ mỗi phần tử, đúng độ trễ một phép cộng số thực: tốc độ bị chặn bởi chuỗi phụ thuộc chứ không bởi số lệnh.))

Tách thành 2, 4, 8 biến tích lũy thì có 2, 4, 8 chuỗi độc lập.
CPU hiện đại thực thi ngoài thứ tự (out-of-order): nó nhìn trước hàng trăm lệnh và chạy bất cứ lệnh nào đã đủ đầu vào, nên các chuỗi độc lập chạy chồng lên nhau.
Kết quả gần như tuyến tính: 2,1 lần, 3,7 lần, 7,3 lần. ((Tách thành nhiều biến tích lũy độc lập để CPU chạy chồng các chuỗi: 8 biến nhanh 7,3 lần với cùng số phép cộng.))

Hai chi tiết đáng nhớ:

- **Go, clang `-O2` và clang `-O3` cho số gần như giống hệt nhau** ở `acc1` đến `acc8`. Compiler không tự tách chuỗi giúp bạn, vì cộng số thực theo thứ tự khác cho kết quả khác ở những bit cuối, và compiler không được phép đổi kết quả. Chương 1 quay lại điểm này. ((Compiler không tự tách chuỗi cộng số thực vì sẽ đổi bit cuối của kết quả; việc này phải tự làm.))
- **`acc16` trong Go chậm đi (0,24 ns) trong khi trong C vẫn nhanh lên (0,08 ns).** Bản Go dùng mảng 16 phần tử và compiler Go để mảng đó trên stack, mỗi phép cộng thành đọc, cộng, ghi bộ nhớ. Clang giữ cả 16 giá trị trong thanh ghi. Cùng một ý tưởng, kết quả ngược nhau tùy compiler: phải đo, không suy ra được. ((Nhiều biến hơn chưa chắc nhanh hơn: acc16 trong Go bị đẩy ra stack nên chậm đi, trong C vẫn nhanh 10 lần.))

**Trên x86 (i7-11700, Linux).**

| Bản | Variant | 32K | Dao động |
|---|---|---:|---:|
| go | acc1 | 0.86 | 0.4% |
| go | acc2 | 0.43 | 0.2% |
| go | acc4 | 0.22 | 0.2% |
| go | acc8 | 0.12 | 1.0% |
| go | acc16 | 0.28 | 0.4% |
| c-o2 | acc1 | 0.86 | 1.0% |
| c-o2 | acc8 | 0.13 | 0.5% |
| c-o2 | acc16 | 0.12 | 0.3% |
| c-o3 | acc1 | 0.86 | 0.4% |
| c-o3 | acc8 | 0.11 | 0.8% |
| c-o3 | acc16 | 0.06 | 0.4% |

| Bản | Variant | 32K |
|---|---|---:|
| go | acc2 | 1.99× |
| go | acc4 | 3.97× |
| go | acc8 | 7.41× |
| go | acc16 | 3.08× |
| c-o2 | acc16 | 7.33× |
| c-o3 | acc16 | 15.12× |

Bản `acc1` tốn 0,86 ns, khoảng 4 chu kỳ, vì trên các nhân Intel đời này một phép cộng số thực có độ trễ 4 chu kỳ chứ không phải 3. Từ đó suy ra trong lúc đo nhân chạy quanh 4,6 đến 4,7 GHz. Phần còn lại lặp lại đúng hình dạng của M3: 2, 4, 8 chuỗi nhanh gần đúng 2, 4, 7,4 lần, và `acc16` của Go lại chậm đi vì mảng bị đẩy ra stack.
Khác biệt nằm ở `acc16` của C. Với `-O2`, 16 biến không nhanh hơn 8 biến (0,12 so với 0,13 ns), trong khi trên M3 nó còn nhanh thêm. Nhân Intel này có hai cổng thực hiện phép cộng số thực, mỗi phép 4 chu kỳ, nên cùng lúc chỉ có tối đa 8 phép cộng đang chạy: 8 chuỗi đã lấp đầy máy, chuỗi thứ chín không có chỗ chạy. Với `-O3`, clang trên x86 gom 16 tổng độc lập vào 2 thanh ghi vector 8 số (`vaddps` trên thanh ghi YMM, xem bằng `objdump`), một phép biến đổi hợp lệ vì mỗi tổng vẫn cộng đúng thứ tự của nó, và bản này nhanh 15 lần. ((Số biến tích lũy tối ưu bằng độ trễ nhân số phép chạy song song: x86 này có 2 cổng cộng, mỗi phép 4 chu kỳ, nên 8 biến vô hướng đã đủ.))

**Ý nghĩa cho vector DB.** Phép khoảng cách `Σ(a[i]-b[i])²` chính là một phép cộng dồn.
Viết tự nhiên thì nó là `acc1`. Toàn bộ chương 1 là hành trình thoát khỏi chuỗi phụ thuộc đó.

## Thí nghiệm 4: rẽ nhánh

**Câu hỏi.** Một lệnh `if` tốn bao nhiêu?

CPU không chờ biết điều kiện đúng hay sai rồi mới chạy tiếp. Nó đoán, chạy trước theo hướng đã đoán, và nếu đoán sai thì vứt bỏ phần đã chạy rồi làm lại.
Đoán đúng thì `if` gần như miễn phí. Đoán sai thì mất hơn chục chu kỳ.

**Cách đo, lần thử đầu.** Cộng các phần tử lớn hơn hoặc bằng 128 trong một mảng byte ngẫu nhiên.
Một nửa số phần tử thỏa điều kiện, không theo quy luật nào, nên không thể đoán.
Bản `sorted` dùng đúng dữ liệu đó nhưng đã sắp xếp, nên điều kiện sai liên tục rồi đúng liên tục, cực dễ đoán.

```go
for _, v := range b {
	if v >= 128 {
		sum += uint64(v)
	}
}
```

| Bản | Variant | 32K | Dao động |
|---|---|---:|---:|
| go | unsorted | 0.57 | 1.5% |
| go | sorted | 0.57 | 1.8% |
| go | branchless | 0.38 | 0.6% |
| c-o2 | unsorted | 0.33 | 1.4% |
| c-o2 | sorted | 0.33 | 1.2% |
| c-o2 | branchless | 0.37 | 1.6% |
| c-o3 | unsorted | 0.06 | 1.4% |
| c-o3 | sorted | 0.06 | 2.2% |
| c-o3 | branchless | 0.21 | 1.4% |

**Kết quả ngược với dự đoán: sắp xếp hay không cũng như nhau.**
Lý do nằm trong mã máy. Compiler Go đã thay `if` bằng lệnh chọn có điều kiện `CSEL`, tức là luôn tính cả hai khả năng rồi chọn một, không có lệnh nhảy nào phụ thuộc dữ liệu:

```
MOVBU (R1)(R2), R4      ; đọc v
ADD   R4, R3, R4        ; tính sẵn sum + v
CMPW  $128, R5
CSEL  HS, R4, R3, R3    ; sum = (v >= 128) ? sum + v : sum
```

Clang cũng làm vậy bằng phép che bit, và ở `-O3` còn vector hóa luôn vòng lặp (0,06 ns mỗi phần tử).
Không có nhánh thì không có gì để đoán sai.

Thí nghiệm này được giữ lại vì nó dạy một điều: đừng tin vào hình dung về code nguồn, hãy đọc mã máy. ((Compiler thường đã thay if bằng CSEL hoặc vector hóa luôn vòng lặp; đọc mã máy trước khi kết luận về rẽ nhánh.))

**Trên x86 (i7-11700, Linux).**

| Bản | Variant | 32K | Dao động |
|---|---|---:|---:|
| go | unsorted | 0.44 | 1.0% |
| go | sorted | 0.46 | 0.6% |
| go | branchless | 0.49 | 1.9% |
| c-o2 | unsorted | 0.27 | 0.4% |
| c-o2 | sorted | 0.27 | 0.6% |
| c-o2 | branchless | 0.30 | 0.5% |
| c-o3 | unsorted | 0.06 | 0.2% |
| c-o3 | sorted | 0.06 | 0.4% |
| c-o3 | branchless | 0.10 | 1.6% |

Kết quả y hệt: sắp xếp không đổi gì. Compiler Go trên amd64 sinh lệnh `CMOVAE` đúng vào chỗ `CSEL` ở trên (cộng sẵn `sum + v` rồi chọn có điều kiện), và clang `-O3` vẫn vector hóa vòng lặp xuống 0,06 ns mỗi phần tử.

**Cách đo, lần thử hai.** Cần một `if` mà compiler không thể gỡ.
Ghi bộ nhớ có điều kiện là trường hợp như vậy, vì phép ghi không được phép xảy ra khi điều kiện sai:

```go
// filter: chép các phần tử >= 128 sang mảng khác
for _, v := range s.in {
	if v >= 128 {
		out[k] = v
		k++
	}
}
```

| Bản | Variant | 32K | Dao động |
|---|---|---:|---:|
| go | unsorted | 2.47 | 3.8% |
| go | sorted | 0.36 | 1.8% |
| go | branchless | 0.34 | 1.1% |
| c-o2 | unsorted | 2.48 | 1.9% |
| c-o2 | sorted | 0.37 | 1.4% |
| c-o2 | branchless | 0.58 | 1.0% |
| c-o3 | unsorted | 2.48 | 4.1% |
| c-o3 | sorted | 0.36 | 3.2% |
| c-o3 | branchless | 0.58 | 1.7% |

| Bản | Variant | 32K |
|---|---|---:|
| go | unsorted | 1.00× |
| go | sorted | 6.79× |
| go | branchless | 7.29× |
| c-o2 | unsorted | 0.99× |
| c-o2 | sorted | 6.72× |
| c-o2 | branchless | 4.25× |
| c-o3 | unsorted | 0.99× |
| c-o3 | sorted | 6.79× |
| c-o3 | branchless | 4.27× |

**Đọc kết quả.** Lần này hiệu ứng lộ rõ: dữ liệu ngẫu nhiên tốn khoảng 2,5 ns mỗi phần tử, dữ liệu đã sắp xếp tốn 0,36 ns, chênh gần 7 lần với cùng một đoạn mã máy.
Phần chênh khoảng 2,1 ns là giá trung bình của việc đoán sai.
Với dữ liệu ngẫu nhiên, bộ dự đoán sai khoảng một nửa số lần, nên mỗi lần đoán sai tốn cỡ 4 ns, khoảng 17 chu kỳ. Đây là ước lượng từ phép đo, không phải thông số nhà sản xuất. ((Đoán sai nhánh tốn cỡ 17 chu kỳ: cùng mã máy, dữ liệu ngẫu nhiên chậm gần 7 lần so với dữ liệu đã sắp xếp.))

Bản `branchless` viết lại để không còn nhánh: luôn ghi, và tiến vị trí ghi thêm 0 hoặc 1.

```go
for _, v := range s.in {
	out[k] = v
	k += int(v >> 7)
}
```

Phần tử bị loại vẫn được ghi ra, nhưng bị phần tử sau ghi đè vì `k` không tiến.
Trên dữ liệu ngẫu nhiên nó nhanh hơn bản có nhánh khoảng 7 lần trong Go, 4 lần trong C. ((Bỏ nhánh bằng cách luôn ghi rồi tiến vị trí thêm 0 hoặc 1: không còn gì để đoán sai, nên tốc độ không phụ thuộc dữ liệu.))

**Trên x86 (i7-11700, Linux).**

| Bản | Variant | 32K | Dao động |
|---|---|---:|---:|
| go | unsorted | 2.72 | 1.7% |
| go | sorted | 0.32 | 1.7% |
| go | branchless | 0.44 | 1.9% |
| c-o2 | unsorted | 3.04 | 1.5% |
| c-o2 | sorted | 0.33 | 0.5% |
| c-o2 | branchless | 0.56 | 0.6% |
| c-o3 | unsorted | 3.02 | 1.7% |
| c-o3 | sorted | 0.33 | 0.4% |
| c-o3 | branchless | 0.54 | 0.5% |

| Bản | Variant | 32K |
|---|---|---:|
| go | sorted | 8.43× |
| go | branchless | 6.16× |
| c-o2 | sorted | 8.31× |
| c-o2 | branchless | 4.87× |

Hiệu ứng còn rõ hơn so với trên M3: dữ liệu ngẫu nhiên chậm hơn dữ liệu đã sắp xếp khoảng 8 lần thay vì 7 lần. Phần chênh là 2,4 ns mỗi phần tử trong Go và 2,7 ns trong C; chia cho nửa số phần tử bị đoán sai thì mỗi lần đoán sai tốn khoảng 4,8 đến 5,4 ns, cỡ 22 đến 26 chu kỳ ở tần số đã suy ra từ thí nghiệm 3. Cũng như trên M3, đây là ước lượng gộp cả phần việc bị vứt bỏ, không phải thông số nhà sản xuất. Bản `branchless` vẫn thắng bản có nhánh trên dữ liệu ngẫu nhiên, khoảng 6 lần trong Go và 5 lần trong C.

**Ý nghĩa cho vector DB.** Tìm kiếm top-k liên tục hỏi "ứng viên này có tốt hơn phần tử tệ nhất đang giữ không".
Câu trả lời phụ thuộc dữ liệu và khó đoán, nhất là ở giai đoạn đầu của truy vấn.
Chương 3 và 4 dùng lại đúng kỹ thuật `branchless` này cho heap và cho bước lọc ứng viên.

## Thí nghiệm 5: không phải nhân nào cũng như nhau

macOS không cho ghim tiến trình vào một nhân cụ thể.
Cách gần nhất là `taskpolicy -b`, hạ tiến trình xuống mức ưu tiên nền; ở mức này hệ điều hành xếp nó lên nhân E.

```
go run ./bench/runner run --chapter 00 --label ecore --task depchain --only go --prefix "taskpolicy -b"
```

| Bản | Variant | 32K | Dao động |
|---|---|---:|---:|
| go | acc1 | 2.14 | 44.2% |
| go | acc2 | 0.90 | 47.9% |
| go | acc4 | 0.47 | 43.9% |
| go | acc8 | 0.44 | 24.3% |
| go | acc16 | 1.15 | 14.0% |

Cùng binary, cùng dữ liệu, bản `acc1` chậm hơn khoảng 2,8 lần so với chạy trên nhân P.
Độ dao động ở đây lên tới vài chục phần trăm, nên chỉ nên đọc các số này ở mức "chậm hơn hai đến ba lần".
Đáng chú ý là từ `acc4` lên `acc8` gần như không còn cải thiện: nhân E chạy được ít phép số thực cùng lúc hơn nhân P. ((Tham số tối ưu cho nhân P không tự đúng trên nhân E: chậm khoảng 2,8 lần và hết lợi từ acc4 lên acc8.))

**Ý nghĩa.** Một tham số tối ưu cho nhân P (ví dụ số biến tích lũy) không nhất thiết đúng cho nhân E hay cho chip của thiết bị edge.
Và khi benchmark, phải biết mình đang chạy trên nhân nào; mọi số ở các chương sau đều đo ở mức ưu tiên mặc định, tức trên nhân P.

Máy x86 i7-11700 không có nhân tiết kiệm điện, tám nhân của nó giống hệt nhau, nên thí nghiệm này không có bản x86.

## Năm con số mang theo

| Hiện tượng | Số đo trên máy này | Trên x86 i7-11700 | Dùng ở chương |
|---|---|---|---|
| Đọc từ L1 | khoảng 1,4 ns | khoảng 1,1 ns | 2 |
| Đọc ngẫu nhiên từ RAM, nối đuôi | 120 đến 150 ns | 100 đến 126 ns | 2, 4 |
| Đọc ngẫu nhiên từ RAM, biết trước địa chỉ | khoảng 4 ns | khoảng 13 ns | 2, 4 |
| Một phép cộng số thực trong chuỗi phụ thuộc | khoảng 3 chu kỳ, 0,77 ns | khoảng 4 chu kỳ, 0,86 ns | 1 |
| Một lần đoán sai nhánh | cỡ 17 chu kỳ, 4 ns | cỡ 22 đến 26 chu kỳ, 5 ns | 3, 4 |

Mô hình máy đúng hơn để mang sang các chương sau:

1. CPU chạy nhiều lệnh cùng lúc, miễn là chúng không phụ thuộc nhau. Tốc độ bị chặn bởi chuỗi phụ thuộc dài nhất, không phải bởi số lệnh.
2. Bộ nhớ có nhiều tầng, chênh nhau hai bậc độ lớn. Truy cập tuần tự gần như miễn phí; truy cập ngẫu nhiên thì không.
3. Chờ bộ nhớ song song được, nếu CPU biết địa chỉ sớm.
4. Nhánh khó đoán rất đắt; nhánh dễ đoán gần như miễn phí; không có nhánh thì khỏi phải đoán.
5. Compiler biến đổi code của bạn nhiều hơn bạn nghĩ, và mỗi compiler làm một kiểu. Kết luận phải dựa trên số đo và mã máy.

## Tóm tắt: kỹ thuật và tác động

Cả chương quy về một điều: CPU nhanh khi nó biết trước việc tiếp theo, dù là địa chỉ cần đọc, phép cộng không phụ thuộc phép trước, hay nhánh sẽ rẽ. Mỗi kỹ thuật dưới đây là một cách cho CPU biết sớm hơn.

| Kỹ thuật | Tác động |
|---|---|
| Đuổi con trỏ để đo độ trễ | L1 khoảng 1,4 ns, RAM 120 đến 150 ns: chênh khoảng 100 lần |
| Truy cập tuần tự, dữ liệu liền khối | Gần như miễn phí ở mọi kích thước nhờ bộ nạp trước phần cứng |
| Biết trước địa chỉ khi truy cập ngẫu nhiên | Khoảng 4 ns so với 135 ns khi nối đuôi |
| Tách nhiều biến tích lũy | 8 biến nhanh 7,3 lần với cùng số phép cộng; compiler không tự làm với số thực |
| Đọc mã máy trước khi tối ưu nhánh | Compiler thường đã thay if bằng CSEL |
| Code không nhánh | Bỏ 17 chu kỳ mỗi lần đoán sai; dữ liệu ngẫu nhiên vốn chậm gần 7 lần |
| Tinh chỉnh riêng cho nhân E | Nhân E chậm khoảng 2,8 lần và hết lợi từ acc4 lên acc8 |

Trên máy x86 i7-11700, mọi kết luận trong bảng giữ nguyên chiều; chỉ có hai con số đổi đáng kể. Biết trước địa chỉ chỉ còn nhanh hơn nối đuôi khoảng 9 lần thay vì hơn 30 lần, và tách biến tích lũy vô hướng không còn có lợi sau 8 biến vì máy chỉ chạy được 8 phép cộng cùng lúc.

## Tự kiểm tra

1. Vì sao thí nghiệm 1 phải dùng một vòng duy nhất đi qua mọi phần tử, thay vì một hoán vị ngẫu nhiên bất kỳ? Gợi ý: hoán vị ngẫu nhiên có thể chứa những vòng rất ngắn.
2. Thí nghiệm 2 ở 32 KB cho `seq` và `rand` bằng nhau. Vì sao?
3. Dự đoán rồi kiểm chứng: nếu đổi mảng trong thí nghiệm 1 từ `uint32` sang `uint64`, bậc thang dịch chuyển thế nào?
4. Thêm bản `acc3` vào `depchain`. Kết quả có nằm giữa `acc2` và `acc4` không?
5. Trong thí nghiệm `filter`, thử dữ liệu mà 90% phần tử thỏa điều kiện thay vì 50%. Bản có nhánh nhanh lên hay chậm đi, vì sao?
