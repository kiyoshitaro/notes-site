---
title: "Chương 9: Hệ thống thật"
pubDate: "2026-11-26"
published: true
description: "Đối chiếu các kỹ thuật của lab với hnswlib, Redis vector sets, Faiss, Qdrant và Weaviate."
useKatex: false
---

Tám chương trước xây từng kỹ thuật một, mỗi kỹ thuật có một con số chứng minh. Chương này không có số đo mới. Nó xếp các kỹ thuật đó cạnh nhau và chỉ ra chúng nằm ở đâu trong các hệ thống đang chạy thật, để bạn mở mã nguồn của chúng ra và nhận ra những gì đang đọc.

Một lưu ý về độ tin cậy của chương này. Tôi chỉ đọc trực tiếp mã nguồn của hai hệ thống trong lúc viết lab:

- **hnswlib 0.8.0**, được tải về và biên dịch cho chương 4.

Mọi nhận định về hai hệ thống này đã được đối chiếu với mã. Nhận định về các hệ thống khác (Redis, Faiss, Qdrant, Weaviate) là theo hiểu biết của tôi, có thể đã lỗi thời, và được đánh dấu riêng.

## Bản đồ kỹ thuật

| Kỹ thuật | Chương | Số đo trong lab | hnswlib 0.8.0 |
|---|---|---|---|
| Khoảng cách bằng SIMD | 1 | 750 → 45,6 ns ở 768 chiều | intrinsics SSE, AVX, AVX-512; không có NEON |
| Nhiều biến tích lũy | 1 | 4 chuỗi nhanh gấp 3,7 lần 1 chuỗi | có |
| Kiểm tra biên theo khối | 1 | cần cho các bước sau | không áp dụng (C++) |
| Vector trong khối phẳng | 2 | rải rác chậm hơn 8 lần | có, liền với cạnh tầng 0 |
| Prefetch | 2, 4 | nhanh gấp 2 khi duyệt đồ thị trên M3, 1,18 lần trên x86 | có, nhưng chỉ khi biên dịch cho x86 |
| Top-k bằng heap có kiểu | 3 | nhanh gấp 10 so với sắp xếp | `std::priority_queue` |
| Cạnh bằng id trong mảng phẳng | 4 | bớt 22% bộ nhớ, 0 con trỏ | có |
| Tập đã thăm bằng thẻ thế hệ | 4 | nhanh gấp 1,4 so với `map` | thẻ 16 bit, lấy từ bể |
| Không cấp phát mỗi truy vấn | 4 | 953 → 0 lần cấp phát |
| Lượng tử hóa 8 bit và chấm lại | 5 |
| Khóa theo nút | 6 | dựng nhanh gấp 13 ở 28 luồng | có, cộng một khóa toàn cục cho tầng mới |
| Phân tích RESP không chép | 7 | nhanh gấp 13 | không áp dụng |
| Snapshot | 8 | mở trong 0,66 ms bằng `mmap` | ghi và đọc nguyên khối nhớ | 

Cột hnswlib mô tả những gì tôi thấy trong mã, không phải đánh giá hơn kém. Hai hệ thống đó làm nhiều thứ lab này không làm, kể ở dưới.

## hnswlib

Đây là bản cài đặt tham chiếu của thuật toán, và là nơi tốt nhất để đọc sau khi học xong chương 4. Toàn bộ nằm trong vài file tiêu đề.

**Bố cục bộ nhớ** (`hnswalg.h`). Mỗi nút ở tầng 0 chiếm một bản ghi kích thước cố định:

```
size_data_per_element_ = size_links_level0_ + data_size_ + sizeof(labeltype);
```

Danh sách láng giềng, rồi vector, rồi nhãn, liền nhau. Đây là bố cục mà bước 7 của chương 4 thử và thấy hòa với hai mảng riêng trên M3, còn trên x86 chậm hơn 13%.

**Tập đã thăm** (`visited_list_pool.h`). Một mảng `unsigned short` với số thế hệ, lấy từ một bể để mỗi luồng có bản riêng. Tương ứng với bản `tags32` của chương 4 ở độ rộng 16 bit, cộng với ý tưởng bể của bước 2. ((Thẻ thế hệ 16 bit lấy từ bể, mỗi luồng một bản: không phải xóa tập đã thăm sau mỗi truy vấn.))

**Khóa** (`hnswalg.h`). Mảng `link_list_locks_`, mỗi nút một `std::mutex`, lấy trong lúc đọc và sửa danh sách láng giềng của nút đó; và một khóa `global` lấy khi lần chèn tạo ra tầng mới. Đúng cấu trúc của chương 6. Một khác biệt: hnswlib giữ khóa của nút đang được chèn trong suốt lần chèn, còn bản của lab không bao giờ giữ hai khóa cùng lúc. ((Khóa theo nút cộng một khóa toàn cục cho lần chèn tạo tầng mới, đúng cấu trúc chương 6.))

**Khoảng cách** (`space_l2.h`, `space_ip.h`). Mỗi tập lệnh một hàm, chọn lúc khởi động; có hàm riêng cho phần dư khi số chiều không chia hết cho 16.

**Điểm đáng nhớ nhất**: các lệnh prefetch nằm trong `#ifdef USE_SSE`, và `USE_SSE` chỉ được định nghĩa trên x86. Trên ARM, hnswlib 0.8.0 chạy không có SIMD và không có prefetch. Chương 4 đo được hậu quả: trên M3, hnswlib chậm hơn bản Go khoảng 2 lần. Trên một máy x86 (i7-11700), nơi nó chạy nguyên bản với đủ SIMD và prefetch, khoảng cách đó co lại còn 10 đến 15% trên SIFT1M, ví dụ 146 so với 130 µs ở `efSearch = 80`. ((Cờ USE_SSE chỉ bật trên x86 nên trên ARM hnswlib 0.8.0 mất cả SIMD lẫn prefetch và chậm hơn bản Go khoảng 2 lần; trên x86 nó chỉ chậm hơn 10 đến 15 phần trăm.))

## Các hệ thống khác

Phần này theo hiểu biết của tôi, không qua đối chiếu mã nguồn trong lúc viết.

**Redis vector sets.** Viết bằng C, cùng tác giả với Redis. Điểm đáng chú ý so với lab:

- Chuẩn hóa vector lúc thêm vào và chỉ dùng tích vô hướng.
- Lượng tử hóa 8 bit là mặc định.
- Mỗi nút là một lần cấp phát riêng, cạnh là con trỏ. Lựa chọn này làm việc xóa nút thật sự và thu hồi bộ nhớ trở nên đơn giản, đổi lại chịu chi phí bố cục rải rác của chương 2. ((Redis đổi tốc độ của bố cục liền lấy việc xóa thật và thu hồi bộ nhớ đơn giản.))
- Tìm kiếm có thể chạy ở luồng phụ để không chặn vòng lặp chính.

Nên đọc: thư mục vector sets trong mã nguồn Redis, bắt đầu từ file cài đặt HNSW.

**Faiss.** Thư viện C++ của Meta, rộng nhất về số loại chỉ mục. Điểm đáng chú ý:

- Hàm khoảng cách có bản tính một truy vấn với 4 vector mỗi lần gọi (hướng "tính theo lô" của chương 2).
- Tập đã thăm là mảng thẻ 8 bit (bản `tags8` của chương 4).
- Lượng tử hóa vô hướng, lượng tử hóa tích, và cơ chế bọc một chỉ mục nén bằng bước chấm lại (chương 5).
- Tìm kiếm theo lô nhiều truy vấn với nhiều luồng.

**Qdrant.** Viết bằng Rust. Điểm đáng chú ý:

- Dữ liệu chia thành phân đoạn; phân đoạn đã đóng thì bất biến (cách né bài toán đồng thời ở chương 6).
- Vector và chỉ mục có thể nằm trong file ánh xạ bộ nhớ (chương 8).
- Lượng tử hóa vô hướng với thang đo theo phân vị và bước chấm lại (chương 5).

**Weaviate.** Viết bằng Go, nên gặp đúng các vấn đề của lab:

- Kernel khoảng cách là assembly cho Go, sinh ra từ C bằng công cụ thay vì viết tay (chương 1).
- Phải tính đến GC trong mọi cấu trúc lớn (chương 2).

## Những lựa chọn thiết kế lặp lại

Nhìn qua các hệ thống, có năm quyết định mà gần như ai cũng phải đưa ra, và lab đã cho số đo để cân nhắc từng cái. ((Ý giá trị nhất chương: hệ thống nào cũng phải chọn bố cục, cách viết kernel, lượng tử hóa, đồng thời và cách lưu; lab đã có số đo để cân từng lựa chọn.))

**1. Một khối liền hay nhiều lần cấp phát.** Khối liền nhanh và gọn (chương 2, 4), nhưng khó lớn lên và khó xóa. Cấp phát riêng từng nút thì ngược lại. Hệ thống nào coi trọng xóa và cập nhật nghiêng về cấp phát riêng; hệ thống coi trọng tốc độ đọc (hnswlib, Faiss) nghiêng về khối liền. ((Khối liền thắng về tốc độ đọc, cấp phát riêng thắng về xóa và cập nhật; chọn theo việc hệ thống coi trọng gì hơn.))

**2. Viết kernel bằng gì.** Intrinsics khi ngôn ngữ có (C, C++, Rust). Với Go: assembly viết tay (lab), assembly sinh từ C (Weaviate). Câu hỏi cần trả lời trước là sản phẩm phải chạy trên những kiến trúc CPU nào.

**3. Có lượng tử hóa mặc định không.** Redis có; phần lớn hệ thống khác để tùy chọn. Chương 5 cho thấy lợi ích phụ thuộc mạnh vào số chiều: lớn với vector dài, nhỏ với vector ngắn.

**4. Đồng thời bằng cách nào.** Khóa theo nút (hnswlib, lab), phân đoạn bất biến (Qdrant), hay một luồng ghi cộng nhiều luồng đọc (Redis). Chương 6 cho thấy khóa theo nút đạt tới trần của máy; phân đoạn bất biến đơn giản hơn nhiều nếu chấp nhận việc gộp phân đoạn ở nền. ((Khóa theo nút đạt trần của máy; phân đoạn bất biến đơn giản hơn nhiều, đổi lại phải gộp phân đoạn ở nền.))

**5. Lưu thế nào.** Snapshot định kỳ, nhật ký ghi nối, hay cả hai. Chương 8 làm snapshot; nó đủ cho cache, không đủ cho dữ liệu không được phép mất. ((Snapshot đủ cho cache; dữ liệu không được phép mất cần thêm nhật ký ghi nối.))

## Từ lab tới sản phẩm

Lab này đã có đủ các mảnh của một vector DB: kernel, kho vector, chỉ mục, lượng tử hóa, đồng thời, giao thức, lưu trữ. Ghép chúng thành `vecdb` còn cần những thứ mà một lab đo hiệu năng không cần tới:

| Việc | Vì sao lab chưa có |
|---|---|
| Chỉ mục lớn dần không giới hạn | lab cấp phát đủ chỗ từ đầu |
| Chọn kernel lúc chạy theo CPU | lab build riêng cho từng máy |
| Ghi tiếp sau khi nạp snapshot | lab nạp ở chế độ chỉ đọc |
| Lưu trong lúc đang ghi | lab lưu một chỉ mục đứng yên |
| Xóa và thời hạn sống | ngoài phạm vi đã chọn |
| Nhiều chỉ mục có tên | lab có một chỉ mục |

Hai mục cuối đáng cân nhắc lại trước khi làm `vecdb`. Mục tiêu ban đầu có semantic cache, và một cache không xóa được thì chỉ lớn lên. Byte cờ trong định dạng snapshot đã được để dành cho việc này.

## Tóm tắt: kỹ thuật và tác động

Năm lựa chọn lặp lại ở mọi hệ thống, và các chương trước đã có số đo để cân từng lựa chọn:

| Lựa chọn | Đánh đổi |
|---|---|
| Bố cục khối liền hay cấp phát riêng | Đọc nhanh hơn, hay xóa và cập nhật dễ hơn như Redis |
| Kernel SIMD và prefetch | hnswlib trên ARM thiếu cả hai, mất khoảng một nửa hiệu năng; trên x86 có đủ, chỉ chậm hơn bản Go 10 đến 15% |
| Tập đã thăm | Thẻ thế hệ từ bể, không phải xóa sau mỗi truy vấn |
| Khóa theo nút hay phân đoạn bất biến | Đạt trần của máy, hay đơn giản hơn nhưng phải gộp phân đoạn ở nền |
| Snapshot hay nhật ký ghi nối | Đủ cho cache, hay cần thiết khi dữ liệu không được mất |

## Đọc gì tiếp

- Bài báo gốc của HNSW (Malkov và Yashunin). Sau chương 4, các thuật toán đánh số trong bài sẽ đọc như mô tả của code bạn đã chạy.
- Mã nguồn hnswlib, file `hnswalg.h`. Khoảng một nghìn dòng cho toàn bộ thuật toán.
- Trang ann-benchmarks, nơi so sánh các thư viện trên cùng bộ dữ liệu, gồm cả SIFT1M của chương 4. Dùng nó để đặt số đo của bạn vào bối cảnh, nhớ rằng phần cứng khác nhau.
