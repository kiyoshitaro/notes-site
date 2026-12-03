---
title: "Chương 7: RESP và mạng"
pubDate: "2026-11-26"
published: true
description: "Phân tích RESP không chép, vector nhị phân, chi phí lời gọi hệ thống và pipelining."
useKatex: false
---

Sáu chương trước tối ưu những gì xảy ra bên trong tiến trình. Một DB còn phải nhận câu hỏi từ bên ngoài và gửi câu trả lời đi.
Chương này đo phần đó, và kết quả đặt mọi thứ trước đó vào đúng tỉ lệ: một vòng hỏi đáp qua mạng trên máy này tốn nhiều thời gian hơn một nửa lần tìm kiếm trên một triệu vector.

Kết quả cuối chương:

| | Bản tự nhiên | Bản tối ưu | Tỉ lệ |
|---|---:|---:|---:|
| Phân tích một lệnh | 692 ns, 20 lần cấp phát | 52 ns, không cấp phát | 13× |
| Giải mã một vector 128 chiều | 3.293 ns (văn bản) | 6,5 ns (nhị phân) | 500× |
| Một lệnh `PING`, 256 lệnh mỗi lượt gửi | 2.471 ns | 175 ns | 14× |
| Một lệnh `PING`, từng lệnh một | 43.000 ns | 43.000 ns | 1× |

Dòng cuối là bài học chính của chương.

Code: `lab/07-resp/`. Chạy lại: `go run ./bench/runner run --chapter 07 --runs 5`.

| Mục | Giá trị |
|---|---|
| CPU | Apple M3 Ultra |
| OS | Darwin 25.5.0 arm64 |
| clang | Apple clang version 21.0.0 (clang-2100.1.1.101) |
| go | go version go1.26.5 darwin/arm64 |
| rustc | rustc 1.96.0 (ac68faa20 2026-05-25) (Homebrew) |
| ngày đo | 2026-11-25 |

Chương này còn được đo lại trên một máy x86 chạy Linux, Intel Core i7-11700 với 8 nhân và 16 luồng phần cứng, mọi bản C/C++ dịch với `-march=native` và Go với `GOAMD64=v3`:

| Mục | Giá trị |
|---|---|
| CPU | 11th Gen Intel(R) Core(TM) i7-11700 @ 2.50GHz |
| OS | Linux 7.0.0-43-generic x86_64 |
| clang | clang version 23.1.7 (https://github.com/llvm/llvm-project 6532c21545b74e8dbc62183785d397da73e2442e) |
| go | go version go1.26.10 linux/amd64 |
| rustc | rustc 1.100.1 (20ddd0171 2026-11-25) |
| ngày đo | 2026-12-03 |

Đây là một máy để bàn đang chạy giao diện đồ họa, bộ điều tốc CPU ở chế độ `powersave` (vẫn lên turbo), nên độ dao động của các bảng x86 có thể lớn hơn. Trên máy này, phần 3 có thêm một bản viết bằng C để đo `io_uring`, thứ chỉ có trên Linux.

## Vì sao là RESP

RESP là giao thức của Redis. Chọn nó thay vì tự thiết kế giao thức riêng hoặc dùng HTTP có một lý do thực dụng: mọi ngôn ngữ đều đã có thư viện client Redis, có sẵn gộp kết nối, pipelining, thử lại. Một server nói RESP dùng được ngay với tất cả, và với `redis-cli` để gỡ lỗi. ((Nói RESP là dùng ngay được mọi thư viện client Redis có sẵn gộp kết nối, pipelining, thử lại, và redis-cli để gỡ lỗi.))

Giao thức đủ đơn giản để đọc bằng mắt. Lệnh `VSIM docs COUNT 10` đi trên dây như sau:

```
*4\r\n          mảng 4 phần tử
$4\r\n          phần tử dài 4 byte
VSIM\r\n
$4\r\n
docs\r\n
$5\r\n
COUNT\r\n
$2\r\n
10\r\n
```

Mỗi phần tử khai báo độ dài của nó trước, nên bộ đọc không bao giờ phải dò tìm điểm kết thúc trong dữ liệu, và dữ liệu có thể là byte nhị phân bất kỳ. Tính chất này là thứ làm cho bước 2 của phần 1 khả thi. ((Giao thức có tiền tố độ dài: bộ đọc không phải dò điểm kết thúc và dữ liệu có thể là byte nhị phân bất kỳ.))

## Phần 1: phân tích lệnh

Thí nghiệm: phân tích lệnh `VSIM docs FP32 <vector nhị phân> COUNT 10`, với vector 128 và 768 chiều, đọc từ bộ nhớ để loại trừ mạng.

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | naive | 692 | 1109 | 10.4% |
| go | zero-copy | 52.1 | 95.9 | 5.3% |

Số lần cấp phát bộ nhớ cho mỗi lệnh:

| Bản | Variant | 128 | 768 |
|---|---|---:|---:|
| go | naive | 20 | 20 |
| go | zero-copy | 0 | 0 |

### Bước 0: bản tự nhiên

```go
line, _ := r.ReadString('\n')                // "*6\r\n"
n, _ := strconv.Atoi(strings.TrimRight(line, "\r\n")[1:])
args := make([]string, 0, n)
for i := 0; i < n; i++ {
	head, _ := r.ReadString('\n')            // "$512\r\n"
	size, _ := strconv.Atoi(strings.TrimRight(head, "\r\n")[1:])
	data := make([]byte, size+2)
	io.ReadFull(r, data)
	args = append(args, string(data[:size]))
}
```

Đọc từng dòng, chuyển thành chuỗi, trả về một slice các chuỗi. **692 ns và 20 lần cấp phát cho một lệnh 6 phần tử.**

Mỗi `ReadString` cấp phát một chuỗi. Mỗi phần tử cấp phát một bộ đệm rồi chép dữ liệu vào, rồi `string(...)` cấp phát và chép lần nữa. Vector 512 byte được chép ba lần trước khi tới tay phần xử lý. ((Bản tự nhiên chậm vì cấp phát 20 lần và chép vector ba lần mỗi lệnh, không phải vì bản thân việc phân tích.))

### Bước 1: không chép, không cấp phát

Bộ đọc trong `lab/07-resp/go/resp/reader.go` giữ một bộ đệm duy nhất. Dữ liệu từ kết nối được đọc thẳng vào đó, và mỗi phần tử của lệnh được trả về dưới dạng một lát cắt của chính bộ đệm ấy:

```go
p.args = append(p.args, b[next:end:end])     // một lát cắt, không chép gì
```

Hai chi tiết làm cho cách này đúng:

**Lệnh có thể đến dở dang.** Dữ liệu mạng đến theo từng mẩu có kích thước tùy ý; một lệnh có thể bị cắt ở bất kỳ byte nào. Bộ đọc thử phân tích những gì đang có. Nếu lệnh chưa đủ, nó đọc thêm từ kết nối rồi phân tích lại từ đầu lệnh. Không có trạng thái dở dang nào phải nhớ giữa hai lần thử. ((Lệnh đến dở thì đọc thêm rồi phân tích lại từ đầu lệnh: không cần nhớ trạng thái dở dang, đơn giản và dễ test.)) Bộ test chạy bộ đọc trên một nguồn chỉ đưa ra mỗi lần một byte, tức mọi cách cắt có thể có, và so kết quả với bản tự nhiên.

**Các lát cắt chỉ sống tới lệnh kế tiếp.** Khi đọc lệnh sau, bộ đệm được dùng lại và các lát cắt cũ trỏ vào dữ liệu mới. Phần xử lý lệnh muốn giữ gì lâu hơn thì phải tự chép. Đây là cái giá của việc không chép: một quy ước mà compiler không kiểm tra giúp. Trong `vecdb`, vector của lệnh thêm được chép vào kho vector ngay trong lúc xử lý, nên quy ước này được giữ một cách tự nhiên. ((Giá của không chép: lát cắt chỉ sống tới lệnh kế tiếp, muốn giữ lâu hơn phải tự chép, compiler không kiểm giúp.))

**52 ns, không cấp phát, nhanh hơn 13 lần.** ((Một bộ đệm duy nhất, mỗi phần tử là lát cắt trỏ vào nó: không chép, không cấp phát, nhanh hơn 13 lần.))

**Trên x86 (i7-11700, Linux).** Cùng thí nghiệm phân tích lệnh, nanô giây cho một lệnh:

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | naive | 646 | 1203 | 35.5% |
| go | zero-copy | 74.6 | 105 | 22.9% |

Số lần cấp phát giống hệt (20 và 0), và bản không chép vẫn nhanh hơn 8,7 lần ở 128 chiều, 11,5 lần ở 768 chiều. Bản không chép chậm hơn trên M3 một chút (74,6 so với 52,1 ns), nhưng độ dao động của hai dòng này trên x86 tới 23 và 35%, nên tôi không đọc gì thêm từ chênh lệch đó.

**Đầu vào không đáng tin.** Bộ đọc nhận dữ liệu từ mạng, tức là từ bất kỳ ai. Một client gửi `$999999999` không được phép khiến server cấp phát một GB. Bộ đọc có giới hạn cho kích thước một lệnh và số phần tử, từ chối độ dài âm và ký tự lạ ở chỗ phải là số. Bộ test có một nhóm đầu vào hỏng cho các trường hợp này. ((Dữ liệu từ mạng không đáng tin: giới hạn kích thước lệnh và số phần tử để một độ dài giả không khiến server cấp phát cả GB.))

## Phần 2: vector dưới dạng văn bản hay nhị phân

Có hai cách gửi một vector trong một lệnh: mỗi số là một chuỗi thập phân như `0.1375`, hoặc cả vector là một khối byte, mỗi số 4 byte theo đúng cách máy lưu `float32`.

Thời gian giải mã một vector, nanô giây:

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | text | 3293 | 20113 | 1.9% |
| go | binary-loop | 92.0 | 525 | 1.6% |
| go | binary-copy | 6.46 | 36.1 | 1.6% |

- **`text`:** `strconv.ParseFloat` cho từng số. 3,3 µs cho 128 chiều, 20 µs cho 768 chiều.
- **`binary-loop`:** ghép 4 byte thành một số, từng số một. Nhanh hơn 36 lần.
- **`binary-copy`:** vì máy vốn lưu `float32` đúng theo thứ tự byte đó, giải mã chỉ là chép một khối nhớ. 6,5 ns cho 128 chiều, nhanh hơn văn bản 500 lần. ((Gửi vector dạng nhị phân: giải mã chỉ là chép một khối nhớ, nhanh hơn ParseFloat từng số 500 lần.))

Đặt vào bối cảnh: phân tích một vector truy vấn 768 chiều ở dạng văn bản mất 20 µs. Tìm kiếm trên một triệu vector mất 82 µs. Chỉ riêng việc đọc các con số đã bằng một phần tư thời gian tìm kiếm. ((Vector 768 chiều dạng văn bản tốn 20 µs chỉ để giải mã, bằng một phần tư lần tìm trên một triệu vector; client nghiêm túc nên gửi FP32.))

Redis vector sets nhận cả hai dạng: `VALUES n v1 v2 ...` cho văn bản và `FP32` cho khối nhị phân. Dạng văn bản tiện để thử bằng tay; mọi client nghiêm túc nên gửi `FP32`.

Bản `binary-copy` dựa vào việc máy là little-endian. Mọi nền tảng mà lab này nhắm tới (x86, ARM) đều vậy.

**Trên x86 (i7-11700, Linux).** Thời gian giải mã một vector, nanô giây:

| Bản | Variant | 128 | 768 | Dao động |
|---|---|---:|---:|---:|
| go | text | 3346 | 20278 | 0.7% |
| go | binary-loop | 115 | 663 | 0.7% |
| go | binary-copy | 6.22 | 20.9 | 2.0% |

Bản nhị phân chạy đúng trên x86 mà không phải đổi gì, đúng như lập luận little-endian ở trên. Văn bản tốn gần như y hệt M3, 3,3 µs và 20 µs. Bản chép khối nhớ nhanh hơn văn bản 538 lần ở 128 chiều và 968 lần ở 768 chiều; ở 768 chiều nó còn nhanh hơn trên M3 (20,9 so với 36,1 ns). Kết luận giữ nguyên: client nghiêm túc nên gửi `FP32`.

## Phần 3: lời gọi hệ thống và pipelining

Giờ tới mạng thật: một server và một client trong cùng tiến trình, nối với nhau qua TCP trên `127.0.0.1`. Lệnh là `PING`, để chỉ còn lại chi phí của việc trao đổi.

Client gửi một lượt nhiều lệnh rồi mới đọc các phản hồi; số lệnh mỗi lượt là cột của bảng. Kỹ thuật gửi nhiều lệnh không chờ phản hồi từng cái gọi là pipelining.

Thời gian tính bằng nanô giây cho một lệnh:

| Bản | Variant | 1 | 4 | 16 | 64 | 256 | Dao động |
|---|---|---:|---:|---:|---:|---:|---:|
| go | naive | 42978 | 11168 | 4046 | 2933 | 2471 | 33.8% |
| go | batched | 43767 | 9755 | 2768 | 639 | 175 | 43.8% |

| Bản | Variant | 1 | 4 | 16 | 64 | 256 |
|---|---|---:|---:|---:|---:|---:|
| go | naive | 1.00× | 1.00× | 1.00× | 1.00× | 1.00× |
| go | batched | 0.98× | 1.14× | 1.46× | 4.59× | 14.12× |

### Cột đầu tiên: 43 micrô giây, với cả hai bản

Khi client gửi một lệnh rồi chờ phản hồi, mỗi lệnh tốn 43 µs, bất kể server được viết thế nào.

Phân tích lệnh mất 52 ns hay 692 ns đều không đáng kể ở đây: chênh lệch đó là 1,5% của 43 µs. Toàn bộ thời gian đi vào việc khác. Mỗi vòng hỏi đáp cần ít nhất bốn lời gọi hệ thống (client ghi, server đọc, server ghi, client đọc), mỗi lời gọi là một lần chuyển giữa chương trình và nhân hệ điều hành, và hai lần một bên phải được đánh thức khi dữ liệu tới. ((Mỗi vòng hỏi đáp tốn ít nhất bốn lời gọi hệ thống và hai lần đánh thức; tối ưu phân tích chỉ chạm 1,5% của 43 µs.))

Con số 43 µs là trên macOS, qua loopback, với cả hai đầu viết bằng Go. Tôi không tách được phần của client và phần của server, và Linux thường có loopback nhanh hơn; cuối phần này có số đo trên Linux để kiểm tra điều đó. Nhưng bậc độ lớn thì đúng ở mọi nơi: một vòng hỏi đáp qua socket tốn hàng chục micrô giây.

Đây là điều đặt cả lab vào tỉ lệ. Chương 1 tiết kiệm 700 ns cho mỗi phép khoảng cách. Chương 4 đưa một truy vấn từ 409 xuống 80 µs. Và một vòng mạng tốn 43 µs. ((Ý giá trị nhất chương: một vòng mạng 43 µs ngang nửa lần tìm kiếm, nên mọi tối ưu phải so với tổng chi phí của cả đường đi.))

### Các cột sau: gộp lời gọi hệ thống

Với pipelining, nhiều lệnh đi trong một lần ghi của client, và server đọc được tất cả trong một lần đọc. Phía nhận đã được gộp. Còn phía gửi của server thì tùy cách viết.

**Bản `naive` ghi mỗi phản hồi bằng một lời gọi hệ thống riêng.** Ở 256 lệnh mỗi lượt, nó vẫn tốn 2,5 µs mỗi lệnh: đó là giá của một lời gọi `write`.

**Bản `batched` chỉ gửi khi không còn lệnh nào đang chờ trong bộ đệm:**

```go
h(c, args)                                   // xử lý, ghi phản hồi vào bộ đệm
if !r.Buffered() || c.W.Pending() > 1<<20 {  // hết lệnh đang chờ: gửi tất cả
	c.W.Flush()
}
```

Nếu client đã gửi sẵn lệnh kế tiếp, server xử lý tiếp và dồn phản hồi lại. 256 phản hồi đi trong một lời gọi hệ thống. ((Chỉ flush khi không còn lệnh chờ trong bộ đệm đọc: 256 phản hồi đi trong một lời gọi write, nhanh hơn bản naive 14 lần.))

**175 ns mỗi lệnh ở 256 lệnh mỗi lượt:** nhanh hơn bản `naive` 14 lần, và nhanh hơn gửi từng lệnh một 245 lần.

Quy tắc gửi này không cần client khai báo gì và không làm chậm trường hợp một lệnh: khi chỉ có một lệnh, bộ đệm trống ngay sau khi xử lý và phản hồi đi luôn. Server tự thích nghi với cách client gửi. ((Quy tắc gửi tự thích nghi: không cần client khai báo, không làm chậm trường hợp một lệnh.))

### Trên x86 (i7-11700, Linux)

Cùng thí nghiệm `PING`, nanô giây cho một lệnh. Hai dòng `c` là phần mới của mục sau:

| Bản | Variant | 1 | 4 | 16 | 64 | 256 | Dao động |
|---|---|---:|---:|---:|---:|---:|---:|
| go | naive | 6783 | 3846 | 2763 | 2497 | 2462 | 6.5% |
| go | batched | 6395 | 1628 | 420 | 117 | 42.5 | 0.9% |
| c | batched | 9205 | 2269 | 584 | 140 | 37.8 | 18.2% |
| c | uring | 10249 | 2523 | 636 | 155 | 45.6 | 18.5% |

Câu "Linux thường có loopback nhanh hơn" đúng, và đúng với biên độ lớn: một vòng hỏi đáp từng lệnh một tốn 6,4 đến 6,8 µs với cả hai bản Go, nhanh hơn con số 43 µs của macOS khoảng 6,5 lần. Bậc độ lớn vẫn là micrô giây, nhưng là vài micrô giây chứ không phải hàng chục.

Hai điều khác đi theo. Thứ nhất, bản `naive` ở 256 lệnh mỗi lượt vẫn tốn khoảng 2,5 µs mỗi lệnh, gần như trùng với M3, nên giá của một lời gọi `write` gửi một mẩu TCP nhỏ ở hai máy không khác nhau mấy; trong khi đó bản `batched` xuống tới 42,5 ns mỗi lệnh, nhanh hơn `naive` 58 lần thay vì 14 lần, và nhanh hơn gửi từng lệnh một khoảng 150 lần. Thứ hai, khi vòng mạng rẻ đi, phần việc trong tiến trình nặng lên tương đối: chênh lệch giữa hai bộ phân tích lệnh trên x86 là khoảng 570 ns, tức gần 9% của một vòng hỏi đáp 6,4 µs, chứ không còn 1,5%. ((Trên Linux vòng mạng chỉ khoảng 6,4 µs, nên tối ưu phân tích lệnh chiếm gần 9% chứ không còn 1,5%: tỉ lệ phụ thuộc vào hệ điều hành.)) Quy tắc của chương vẫn đứng, chỉ là tỉ lệ phụ thuộc vào máy và hệ điều hành, nên phải đo trên máy sẽ chạy thật.

### Trên Linux: `io_uring`

Bản `batched` của phần trên vẫn cần ít nhất hai lời gọi hệ thống cho mỗi bên trong một vòng: một lần gửi, một lần nhận. `io_uring` cho phép chương trình xếp nhiều thao tác vào một hàng đợi chung với nhân hệ điều hành và nộp cả hàng bằng một lời gọi `io_uring_enter`. Câu hỏi là bỏ được một nửa số lời gọi hệ thống thì một vòng hỏi đáp có rẻ đi không.

Để trả lời, `lab/07-resp/c/main.c` làm lại đúng thí nghiệm `PING` của Go bằng C, chỉ chạy trên Linux: server và client là hai luồng trong cùng tiến trình, nối qua TCP loopback, client gửi một lượt nhiều lệnh và server trả tất cả phản hồi trong một lần gửi. Phần phân tích lệnh rút lại thành việc đếm các lệnh có kích thước cố định, để chỉ còn chi phí trao đổi. Bản `c/batched` dùng `send` và `recv` chặn thông thường ở cả hai đầu, tức hai lời gọi hệ thống mỗi bên mỗi vòng. Bản `c/uring` dùng `io_uring` ở cả hai đầu và nối "gửi rồi nhận" thành một chuỗi trong cùng một lần nộp, tức một lời gọi `io_uring_enter` mỗi bên mỗi vòng.

Kết quả ở hai dòng `c` của bảng trên: **`io_uring` không nhanh hơn.** Gửi từng lệnh một, `c/uring` tốn 10,2 µs so với 9,2 µs của `c/batched`; ở 256 lệnh mỗi lượt là 45,6 so với 37,8 ns. Bản `io_uring` chậm hơn 11 đến 21%, trong khi độ dao động của hai dòng này khoảng 18%, nên kết luận chắc chắn được là nó không thắng, chứ không phải nó thua bao nhiêu.

Số lời gọi hệ thống giảm một nửa mà thời gian không giảm, nghĩa là lời gọi hệ thống không phải phần đắt của một vòng hỏi đáp trên loopback. Một lần vào ra nhân hệ điều hành cỡ trăm nanô giây, còn một vòng tốn vài micrô giây; phần lớn thời gian nằm ở đường đi qua ngăn TCP và ở việc đánh thức luồng đang ngủ ở đầu bên kia, và `io_uring` không bỏ được cả hai thứ đó: lời gọi nộp xong vẫn phải ngủ chờ dữ liệu tới. Chỗ `io_uring` thật sự có lợi là khi một lần nộp gom thao tác của nhiều socket hay nhiều tệp, như một server có hàng nghìn kết nối, và thí nghiệm một kết nối này không đo trường hợp đó. ((io_uring chỉ bớt lời gọi hệ thống, mà trên loopback một kết nối, phần đắt là ngăn TCP và việc đánh thức luồng, nên nó không nhanh hơn send và recv thường.))

Bảng còn một điểm tôi không giải thích được. Gửi từng lệnh một, bản C với lời gọi chặn thường (9,2 µs) chậm hơn bản Go (6,4 µs), dù Go phải đi qua bộ thăm dò mạng của nó. Một giả thuyết là bộ lập lịch của Go quay chờ một lúc trước khi cho luồng ngủ, còn luồng C chặn trong nhân ngay lập tức và có thể bị đánh thức từ trạng thái nghỉ sâu hơn, nhất là với bộ điều tốc `powersave`; tôi chưa kiểm tra giả thuyết này. Ở 256 lệnh mỗi lượt, khi phần việc theo từng lệnh chiếm ưu thế, bản C lại nhanh hơn một chút (37,8 so với 42,5 ns).

## Phần 4: tìm kiếm qua mạng

Ghép tất cả: lệnh `VSIM` với vector nhị phân, tìm trên chỉ mục một triệu vector SIFT ở `efSearch = 80`, trả về 10 id.
Bản `direct` gọi hàm tìm kiếm trực tiếp trong tiến trình, như chương 6. Bản `resp` đi qua TCP, mỗi kết nối gửi từng lệnh một.

Cột là số kết nối đồng thời. Thời gian tính bằng micrô giây cho một truy vấn, tính trên toàn hệ thống:

| Bản | Variant | 1 | 2 | 4 | 8 | 16 | Dao động |
|---|---|---:|---:|---:|---:|---:|---:|
| go | direct | 81.8 | 42.0 | 21.2 | 10.8 | 7.91 | 25.3% |
| go | resp | 148 | 76.9 | 43.6 | 27.5 | 21.1 | 23.9% |

Với một kết nối: 148 µs qua mạng so với 82 µs gọi trực tiếp. Mạng cộng thêm khoảng 66 µs, gần bằng chính lần tìm kiếm.

Với 16 kết nối: khoảng 47 nghìn truy vấn mỗi giây qua mạng, so với khoảng 126 nghìn khi gọi trực tiếp.

**Trên x86 (i7-11700, Linux).** Cùng thí nghiệm, micrô giây cho một truy vấn tính trên toàn hệ thống:

| Bản | Variant | 1 | 2 | 4 | 8 | 16 | Dao động |
|---|---|---:|---:|---:|---:|---:|---:|
| go | direct | 132 | 79.1 | 51.0 | 38.3 | 40.4 | 17.7% |
| go | resp | 143 | 90.5 | 57.8 | 45.9 | 43.8 | 3.5% |

Ở đây bức tranh khác hẳn. Với một kết nối, mạng chỉ cộng thêm khoảng 11 µs vào một truy vấn 132 µs, tức chừng 8%, thay vì gần gấp đôi như trên M3. Hai thứ cùng đẩy về một phía: vòng loopback trên Linux rẻ hơn macOS khoảng 6,5 lần, còn chính lần tìm kiếm trên máy để bàn này chậm hơn M3 vì bị bộ nhớ chặn (chương 6). Với 16 kết nối, qua mạng được khoảng 23 nghìn truy vấn mỗi giây so với khoảng 25 nghìn khi gọi trực tiếp; trần ở đây là bộ nhớ của máy, không phải mạng.

Hai hệ quả thiết kế cho mục tiêu của dự án này:

**Cho ứng dụng nhúng và semantic cache, gọi trong tiến trình khi có thể.** Nếu ứng dụng và chỉ mục chạy trên cùng một máy, dùng chỉ mục như một thư viện bỏ được hẳn chi phí mạng, tức gần một nửa thời gian của mỗi truy vấn trên M3, dù trên máy Linux x86 phần đó chỉ còn khoảng 8%. ((Cùng máy thì dùng chỉ mục như thư viện trong tiến trình: 82 µs thay vì 148 µs qua mạng, bỏ gần nửa thời gian mỗi truy vấn.)) Server RESP dành cho khi cần chia sẻ chỉ mục giữa nhiều tiến trình hoặc nhiều máy.

**Khi phải đi qua mạng, gộp truy vấn.** Pipelining ở phần 3 áp dụng nguyên vẹn cho `VSIM`: gửi 16 truy vấn trong một lượt chỉ trả một lần chi phí vòng mạng. ((Bắt buộc qua mạng thì gộp truy vấn bằng pipelining để chia chi phí vòng mạng cho nhiều lệnh.))

## Mỗi kết nối một goroutine

Server ở đây dùng mô hình đơn giản nhất mà Go cho phép: mỗi kết nối một goroutine, viết như code tuần tự.

```go
for {
	nc, _ := l.Accept()
	go serveConn(nc, h)
}
```

Ở các ngôn ngữ khác, mỗi kết nối một luồng hệ điều hành là mô hình không chịu được nhiều kết nối, và server hiệu năng cao phải viết thành vòng lặp sự kiện với `epoll` hoặc `kqueue`. Go làm việc đó ở tầng dưới: khi một goroutine chờ dữ liệu từ socket, bộ chạy của Go cất nó đi và đăng ký socket với `kqueue` (trên macOS) hoặc `epoll` (trên Linux). Một goroutine đang chờ chỉ tốn vài KB bộ nhớ, không chiếm luồng hệ điều hành nào. ((Bộ chạy Go tự đăng ký socket với kqueue hoặc epoll, nên mỗi kết nối một goroutine vẫn rẻ mà code viết tuần tự.))

Chương này không đo mô hình đó ở hàng nghìn kết nối; đó là một thí nghiệm đáng làm nếu bạn định phục vụ nhiều client.

## Hệ thống thật làm thế nào

- **Redis** dùng một vòng lặp sự kiện trên một luồng. Nó áp dụng cùng nguyên tắc gộp của phần 3: phản hồi được dồn vào bộ đệm của từng client và ghi ra socket một lần ở cuối mỗi vòng lặp, không phải sau từng lệnh. Các phiên bản gần đây có thêm luồng phụ chỉ để đọc và ghi socket, vì với lệnh nhanh, chính phần mạng mới là nút cổ chai, đúng như cột đầu tiên của bảng `PING`.
- **Các thư viện client Redis** đều hỗ trợ pipelining và đều cho gửi lệnh tùy ý, nên dùng được với một server có lệnh riêng như `VSIM`.
- **Các vector DB khác** (Qdrant, Weaviate, Milvus) dùng gRPC hoặc HTTP. Chúng mang vector dạng nhị phân trong gRPC vì lý do của phần 2, và có API tìm kiếm theo lô vì lý do của phần 3.

## Chưa đo

- Unix domain socket thay cho TCP loopback, thường nhanh hơn khi client và server cùng máy.
- Hành vi với hàng nghìn kết nối, phần lớn nhàn rỗi.

## Tóm tắt: kỹ thuật và tác động

Phân tích lệnh nhanh 13 lần nhưng chỉ chạm 1,5% của một vòng mạng 43 µs. Thứ đáng tối ưu là số lời gọi hệ thống và số vòng mạng, và cách tốt nhất là bỏ hẳn mạng khi được.

| Kỹ thuật | Tác động |
|---|---|
| Dùng RESP | Mọi client Redis và redis-cli dùng được ngay |
| Phân tích không chép, không cấp phát | Nhanh 13 lần; lát cắt chỉ sống tới lệnh kế tiếp |
| Giới hạn kích thước lệnh | Độ dài giả không khiến server cấp phát cả GB |
| Vector dạng nhị phân thay văn bản | Giải mã nhanh 500 lần; văn bản 768 chiều tốn 20 µs |
| Chỉ flush khi không còn lệnh chờ | Pipelining nhanh 14 lần, không làm chậm trường hợp một lệnh |
| Gọi chỉ mục trong tiến trình | 82 µs thay vì 148 µs qua mạng |
| Mỗi kết nối một goroutine | Code tuần tự, runtime lo kqueue hoặc epoll |

Trên máy Linux x86, các kỹ thuật vẫn cho cùng chiều tác động, nhưng vòng mạng chỉ còn khoảng 6,4 µs thay vì 43 µs, pipelining nhanh 58 lần thay vì 14 lần, gọi trong tiến trình chỉ tiết kiệm khoảng 8% một truy vấn, và `io_uring` với một kết nối không nhanh hơn `send` và `recv` thường.

## Kiến thức đã dùng

| Kiến thức | Ở đâu trong chương |
|---|---|
| Giao thức có tiền tố độ dài | vì sao là RESP |
| Phân tích không chép, vòng đời của lát cắt | phần 1 |
| Xử lý dữ liệu đến dở dang | phần 1 |
| Giới hạn cho đầu vào không đáng tin | phần 1 |
| Chi phí chuyển số từ văn bản | phần 2 |
| Thứ tự byte, giải mã bằng chép khối nhớ | phần 2 |
| Chi phí lời gọi hệ thống | phần 3 |
| Pipelining, gộp ghi | phần 3 |
| Tối ưu phải so với tổng chi phí của cả đường đi | phần 3, 4 |
| Goroutine, bộ thăm dò mạng của Go | mục goroutine |

## Tự kiểm tra

1. Bản `naive` ở 256 lệnh mỗi lượt tốn 2,5 µs mỗi lệnh. Thay `fmt.Fprint(nc, ...)` bằng một `bufio.Writer` có `Flush` sau mỗi lệnh. Số đo có đổi không, vì sao?
2. Viết một handler vi phạm quy ước vòng đời: cất `args[1]` vào một map rồi đọc lại ở lệnh sau. Nó trả về gì? Viết test bắt được lỗi này.
3. Dùng `redis-cli -p <cổng>` nối vào server của `TestServePipelined` (cho nó chạy lâu hơn). Lệnh nào hoạt động, lệnh nào không, và `redis-cli` gửi gì lúc mới kết nối?
4. Đo lại bài `PING` với Unix domain socket. Cột đầu tiên giảm bao nhiêu?
5. Thêm lệnh `VSIMM` nhận nhiều vector truy vấn trong một lệnh và trả về kết quả của tất cả. So với pipelining 16 lệnh `VSIM`, nó nhanh hơn không, và vì sao khác biệt nhỏ?
6. Điều kiện gửi của bản `batched` có vế `c.W.Pending() > 1<<20`. Nếu bỏ vế đó, một client gửi liên tục không ngừng sẽ gây ra chuyện gì?
