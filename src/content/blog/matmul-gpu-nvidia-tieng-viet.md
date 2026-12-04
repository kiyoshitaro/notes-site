---
title: "Bên trong GPU NVIDIA"
pubDate: "2026-06-24"
published: true
description: "Consensus"
useKatex: false
---

# Bên trong GPU NVIDIA: Giải phẫu các kernel matmul hiệu năng cao

> Bản diễn giải tiếng Việt (dễ hiểu, có hình minh hoạ) của bài viết **"Inside NVIDIA GPUs: Anatomy of high performance matmul kernels"** — tác giả **Aleksa Gordić**.
> Bài gốc: <https://www.aleksagordic.com/blog/matmul>
>
> *Đây là bản trình bày lại theo cách dễ tiếp thu: mỗi ý được giải thích bằng ngôn ngữ đời thường kèm ví von, các hình trong bài gốc được chèn trực tiếp và diễn giải ngay trong mạch bài. Ảnh được nhúng qua đường link tới bài gốc — cần có mạng để hiển thị.*

---

## Mục lục

- [Bên trong GPU NVIDIA: Giải phẫu các kernel matmul hiệu năng cao](#bên-trong-gpu-nvidia-giải-phẫu-các-kernel-matmul-hiệu-năng-cao)
  - [Mục lục](#mục-lục)
  - [0. Bức tranh lớn: tại sao lại quan tâm đến matmul?](#0-bức-tranh-lớn-tại-sao-lại-quan-tâm-đến-matmul)
  - [Phần 1 — Làm quen kiến trúc GPU](#phần-1--làm-quen-kiến-trúc-gpu)
    - [1.1. Bộ nhớ: một cái tủ nhiều ngăn](#11-bộ-nhớ-một-cái-tủ-nhiều-ngăn)
    - [1.2. Bộ phận tính toán](#12-bộ-phận-tính-toán)
    - [1.3. "Tốc độ ánh sáng" và chuyện tụt điện](#13-tốc-độ-ánh-sáng-và-chuyện-tụt-điện)
    - [1.4. Mô hình lập trình CUDA](#14-mô-hình-lập-trình-cuda)
  - [Phần 2 — Hiểu sâu từng tầng bộ nhớ](#phần-2--hiểu-sâu-từng-tầng-bộ-nhớ)
    - [2.1. GMEM — bộ nhớ toàn cục](#21-gmem--bộ-nhớ-toàn-cục)
    - [2.2. SMEM — bộ nhớ chia sẻ](#22-smem--bộ-nhớ-chia-sẻ)
    - [2.3. L1 — cache cấp 1](#23-l1--cache-cấp-1)
  - [Phần 3 — PTX và SASS: hai tầng "tiếng máy"](#phần-3--ptx-và-sass-hai-tầng-tiếng-máy)
  - [Phần 4 — Kernel matmul đồng bộ (gần SOTA)](#phần-4--kernel-matmul-đồng-bộ-gần-sota)
    - [4.1. Phiên bản ngây thơ nhất](#41-phiên-bản-ngây-thơ-nhất)
    - [4.2. Occupancy và "sóng" (waves)](#42-occupancy-và-sóng-waves)
    - [4.3. Nhìn vào PTX và SASS](#43-nhìn-vào-ptx-và-sass)
    - [4.4. Roofline: bạn đang nghẽn ở đâu?](#44-roofline-bạn-đang-nghẽn-ở-đâu)
    - [4.5. Coalescing: bài học 13 lần](#45-coalescing-bài-học-13-lần)
    - [4.6. Đổi góc nhìn: matmul là tổng các outer product](#46-đổi-góc-nhìn-matmul-là-tổng-các-outer-product)
    - [4.7. Thuật toán warp-tiling](#47-thuật-toán-warp-tiling)
  - [Phần 5 — Kernel bất đồng bộ SOTA trên Hopper](#phần-5--kernel-bất-đồng-bộ-sota-trên-hopper)
    - [5.1. TMA — "người giao hàng" tự động](#51-tma--người-giao-hàng-tự-động)
    - [5.2. Swizzling — xáo địa chỉ bằng XOR](#52-swizzling--xáo-địa-chỉ-bằng-xor)
    - [5.3. Tensor Cores và lệnh WGMMA](#53-tensor-cores-và-lệnh-wgmma)
    - [5.4. Pipeline producer–consumer](#54-pipeline-producerconsumer)
    - [5.5. Hai consumer warp-group](#55-hai-consumer-warp-group)
    - [5.6. Persistent kernels](#56-persistent-kernels)
    - [5.7. Lập lịch tile thông minh](#57-lập-lịch-tile-thông-minh)
    - [5.8. Thread block clusters](#58-thread-block-clusters)
    - [5.9. Hành trình hiệu năng](#59-hành-trình-hiệu-năng)
  - [Lời kết](#lời-kết)
  - [Tài liệu tham khảo](#tài-liệu-tham-khảo)
  - [Ghi chú của người dịch](#ghi-chú-của-người-dịch)

---

## 0. Bức tranh lớn: tại sao lại quan tâm đến matmul?

Hãy tưởng tượng một mô hình AI khổng lồ (ChatGPT, Llama…) đang "suy nghĩ". Bên dưới lớp vỏ ngôn ngữ, **phần lớn công sức của máy tính chỉ là nhân ma trận với nhau** — gọi tắt là **matmul** (matrix multiplication). Cả lúc *huấn luyện* lẫn lúc *trả lời*, kiến trúc Transformer đều dựa vào matmul.

May mắn là matmul **dễ chia việc đến mức "đáng xấu hổ"** (embarrassingly parallel): mỗi ô của ma trận kết quả tính được độc lập với mọi ô khác. Bạn có 10.000 nhân công? Cứ chia mỗi người một ô. GPU được sinh ra đúng cho kiểu công việc này — nó có hàng nghìn "nhân công" chạy song song.

Bài viết dẫn ta đi từ **vật lý của con chip** đến chỗ tự viết một kernel matmul đạt **đỉnh thế giới (SOTA)**, thậm chí nhanh hơn thư viện cuBLAS của chính NVIDIA trên vài kích thước ma trận.

Một câu thần chú xuyên suốt — nếu chỉ nhớ một câu, hãy nhớ câu này:

> **Giữ dữ liệu hay dùng nhất ở càng sát chỗ tính toán càng tốt.**

Vì sao? Vì lấy dữ liệu từ xa thì *chậm và tốn điện*; lấy dữ liệu ở gần thì *nhanh*. Toàn bộ nghệ thuật tối ưu chỉ là biến thể của câu này.

---

## Phần 1 — Làm quen kiến trúc GPU

Tác giả lấy GPU **NVIDIA Hopper H100** làm "vật mẫu mổ xẻ". Hiểu kỹ một con chip thì các thế hệ khác (Blackwell, Rubin mới hơn; Ampere, Volta cũ hơn) chỉ là biến tấu.

Một GPU thực ra chỉ làm hai việc: **(1) chuyển & cất dữ liệu** (hệ thống bộ nhớ) và **(2) tính toán trên dữ liệu** (các pipeline tính toán). Hình tổng quan dưới đây tô **xanh** cho bộ nhớ/đường truyền dữ liệu và **đỏ** cho các đơn vị tính toán "nóng":

![Mô hình GPU NVIDIA Hopper H100](https://www.aleksagordic.com/blog/matmul/h100_model.png)

Chưa cần hiểu từng khối trong hình ngay. Cứ coi nó như bản đồ một thành phố có hai loại khu phố: khu xanh lo kho bãi và vận chuyển, khu đỏ lo sản xuất. Phần còn lại của bài lần lượt ghé thăm từng khu.

### 1.1. Bộ nhớ: một cái tủ nhiều ngăn

Vì sao bộ nhớ phải chia tầng? Vì có một sự đánh đổi vật lý không tránh được:

- **SRAM**: nhanh, nhưng *to và đắt* (mạch giúp nó nhanh cũng làm nó cồng kềnh).
- **DRAM**: chậm hơn, nhưng *nhỏ gọn, rẻ, chứa được nhiều*.

Không thể có loại "vừa nhanh vừa nhiều vừa rẻ", nên người ta xếp nhiều tầng — giống như bàn làm việc của bạn: thứ hay dùng để ngay trên bàn (nhanh lấy), thứ ít dùng cất trong kho (xa nhưng chứa được nhiều).

![Phân cấp bộ nhớ của H100 SXM5](https://www.aleksagordic.com/blog/matmul/mem_hierarchy.png)

Hình xếp năm tầng bộ nhớ của H100, mỗi tầng ghi kèm băng thông (từ GB/s đến TB/s) và dung lượng. Liệt kê từ xa nhất — kho lớn và chậm — vào đến sát chỗ tính toán, ta có:

| Tầng | Tên | Là gì | Ghi nhớ nhanh |
|---|---|---|---|
| 1 | **Device Memory (VRAM/GMEM)** | DRAM (HBM) ngoài die, cùng bo mạch | "Kho" lớn nhất, chậm nhất |
| 2 | **L2 Cache** | SRAM dùng chung, chia 2 phân vùng | Mỗi SM nối thẳng 1 phân vùng, sang phân vùng kia qua crossbar |
| 3 | **DSMEM** (Distributed SMEM) | Gộp SMEM của các SM gần nhau | Cho SM "hàng xóm" đọc bộ nhớ của nhau |
| 4 | **L1 + Shared Memory (SMEM)** | SRAM, **chung một vùng vật lý** | L1 do phần cứng quản; SMEM do *lập trình viên* quản |
| 5 | **Register (RMEM)** | SRAM sát ngay ALU | Nhanh nhất, **riêng từng thread** |

Đọc bảng từ trên xuống, tức là đi dần vào gần chỗ tính toán, ta thấy một quy luật vàng: **băng thông tăng vọt, còn độ trễ và dung lượng giảm vọt** (theo cấp số nhân). Vì thế chiến thuật tối ưu luôn là kéo dữ liệu lên tầng gần (SMEM, register) và *vắt kiệt* nó trước khi phải quay về kho GMEM.

> **Một nhân vật quan trọng:** **TMA (Tensor Memory Accelerator)** — engine phần cứng mới của Hopper, chuyên chép dữ liệu **bất đồng bộ** GMEM↔SMEM và tự "xáo bài" (swizzling) để tránh tắc nghẽn. Sẽ gặp lại ở Phần 5.

### 1.2. Bộ phận tính toán

Trái tim tính toán là **Streaming Multiprocessor (SM)** — coi như một "phân xưởng". H100 có **132 SM**, gom thành **8 cụm GPC**, mỗi cụm **18 SM**.

Trong mỗi SM (phân xưởng) có các "tổ thợ":

- **Tensor Cores** — tổ chuyên nhân ma trận trên các *miếng* (tile) nhỏ như `64×16 @ 16×256`, cực nhanh. Vì matmul lớn = ghép vô số miếng nhỏ, nên **tận dụng tensor core là bắt buộc** nếu muốn chạm đỉnh.
- **CUDA cores & SFU** — làm phép cộng/nhân thường (FMA: `c = a*b + c`) và các hàm đặc biệt (`sin`, `exp`, `sqrt`…).
- **Load/Store units** — lo việc nạp/ghi, phối hợp với TMA.
- **Warp scheduler** — "tổ trưởng" phát lệnh cho từng nhóm **32 thread** (gọi là **warp**).

Mỗi SM chia 4 góc, mỗi góc có 1 scheduler. Từ đó có một phân biệt **rất dễ nhầm**:

- **Song song thật:** mỗi chu kỳ, một SM phát lệnh cho **tối đa 4 warp = 128 thread** chạy *cùng lúc thật sự*.
- **Đồng thời (cư trú):** một SM **chứa được tới 2048 thread (64 warp)**, nhưng chúng *thay phiên* nhau.

Đây là mẹo **giấu độ trễ**: warp này ngồi chờ dữ liệu thì scheduler quay sang phát lệnh cho warp khác đã sẵn sàng — như một đầu bếp xào món A trong lúc chờ nồi B sôi. Nhờ vậy "bếp" không bao giờ đứng yên.

### 1.3. "Tốc độ ánh sáng" và chuyện tụt điện

**Speed of Light (SoL)** là tốc độ tối đa *lý thuyết* mà chip đạt được — trần do vật lý quy định. Trần này phụ thuộc kiểu số: huấn luyện LLM thường dùng `bf16`; inference ngày càng dùng `fp8`, 4-bit. Công thức:

```
hiệu năng đỉnh = (xung nhịp tối đa) × (số tensor core) × (FLOP mỗi tensor core mỗi chu kỳ)
```

![Suy ra speed-of-light bf16 của H100 SXM5](https://www.aleksagordic.com/blog/matmul/h100_sol.png)

Con số trong hình đến từ một phép nhân dây chuyền: số SM nhân số tensor core trong mỗi SM, nhân số FLOP mỗi tensor core làm được trong một chu kỳ, rồi nhân xung nhịp. Với H100 SXM5 ở bf16, trần này **vào khoảng ~990 TFLOP/s (~1 PFLOP/s)** ở chế độ dense *(xem [Ghi chú người dịch](#ghi-chú-của-người-dịch) về con số chính xác)*. Đây là cái mốc để hiểu vì sao kernel cuối đạt **764 TFLOP/s** đã được coi là "sát trần".

Nhưng trần này **không cố định**. Khi chip nóng hoặc thiếu điện, nó tự **hạ xung nhịp** (throttling):

![Power throttling hạ xung nhịp và hạ trần hiệu năng](https://www.aleksagordic.com/blog/matmul/clk.png)

Vì xung nhịp là một thừa số trong phép nhân ở trên, clock tụt bao nhiêu thì trần hiệu năng tụt theo bấy nhiêu — hình đặt hai mức xung nhịp cạnh nhau để thấy rõ điều đó. Nói cách khác, trần *lý thuyết* và trần *thực tế khi máy đã nóng* là hai con số khác nhau, và lúc đo benchmark phải tính đến chuyện này.

### 1.4. Mô hình lập trình CUDA

CUDA "đóng gói" phần cứng thành các tầng trừu tượng khớp với phần cứng:

1. **Thread** — một "nhân công".
2. **Warp** — 32 thread đi đều bước (lockstep).
3. **Block** — nhiều warp, **ở trọn trong một SM**.
4. **Cluster** — nhóm block trên các SM gần nhau (đặc trưng Hopper).
5. **Grid** — toàn bộ block/cluster được tung ra.

![Mô hình lập trình CUDA: threads, warps, blocks, clusters, grids](https://www.aleksagordic.com/blog/matmul/cuda_model.png)

Các hình chữ nhật lồng vào nhau theo kiểu to chứa nhỏ: thread gói thành warp, warp gói thành block, block gói thành cluster, và tất cả hợp thành grid — giống như người → tổ → phân xưởng → cụm phân xưởng → cả nhà máy.

Làm sao mỗi thread biết "mình là ai, đứng đâu"? Nhờ 4 biến dựng sẵn: `gridDim` (cả grid to bao nhiêu), `blockIdx` (block của tôi số mấy), `blockDim` (block to bao nhiêu), `threadIdx` (tôi là thread thứ mấy trong block).

![Các biến dựng sẵn của CUDA](https://www.aleksagordic.com/blog/matmul/cuda_model2.png)

Hình vẽ một grid 2D gồm nhiều block, đánh số bằng `blockIdx.x/.y`; bên trong mỗi block lại là một lưới thread 2D đánh số bằng `threadIdx.x/.y`. Ghép hai cấp toạ độ ấy lại là ra vị trí **toàn cục** của một thread:

```cpp
const int x = blockIdx.x * blockDim.x + threadIdx.x;
const int y = blockIdx.y * blockDim.y + threadIdx.y;
```

Tức "vị trí toàn cục = (block của tôi × kích thước block) + (vị trí trong block)" — y hệt cách bạn tìm ghế trong rạp: *(số hàng × ghế mỗi hàng) + số ghế*.

**Một luật ngón tay cái quan trọng:** mỗi block nên có **ít nhất 4 warp (128 thread)**. Lý do: mỗi block nằm gọn trong 1 SM, mà SM có 4 scheduler — ít hơn 4 warp thì có scheduler "ngồi chơi". Ngoài ra, trên Hopper **warp-group (4 warp)** chính là đơn vị chạy lệnh tensor core WGMMA.

---

## Phần 2 — Hiểu sâu từng tầng bộ nhớ

Muốn tối ưu thì phải biết "tính nết" từng tầng: GMEM, SMEM, L1.

### 2.1. GMEM — bộ nhớ toàn cục

GMEM làm bằng **DRAM**, và tính nết của DRAM khiến **cách bạn truy cập quan trọng hơn bạn tưởng**.

Mỗi ô nhớ DRAM chỉ là *một transistor + một tụ điện* (tụ giữ điện = giữ bit):

![Bên trong một ô DRAM](https://www.aleksagordic.com/blog/matmul/gmem_dram_cell.png)

Mỗi ô được điều khiển bởi hai đường dây: **wordline** đóng vai công tắc cho phép truy cập, còn **bitline** là đường dẫn dữ liệu ra vào. Khi wordline bật, transistor mở, điện tích trên tụ chảy ra bitline (đọc) hoặc được nạp vào từ bitline (ghi).

Các ô này xếp thành ma trận hàng–cột, gom thành nhiều **bank** chạy song song:

![Mô hình GMEM](https://www.aleksagordic.com/blog/matmul/gmem.png)

Muốn đọc một hàng, phần cứng phải làm thủ tục **precharge → activate**, giống như kéo cả một ngăn kéo ra rồi mới lấy được đồ bên trong. Kéo ngăn thì tốn thời gian, nhưng khi ngăn đã mở thì lấy thêm bao nhiêu món trong đó cũng nhanh.

Đó là lý do **mẫu truy cập** quyết định tốc độ:

![Tác động của mẫu truy cập trong GMEM](https://www.aleksagordic.com/blog/matmul/gmem_example.png)

Ở bên trái, các thread đọc những phần tử liền nhau trong cùng một hàng, nên ngăn kéo chỉ phải mở một lần. Ở bên phải, các thread đọc rải rác qua nhiều hàng, ngăn kéo bị mở rồi đóng liên tục và tốc độ tụt hẳn. Quan sát này chính là gốc rễ của khái niệm **coalescing**:

> Các thread trong một warp nên đọc **các ô liền nhau** để chạm vào ít hàng DRAM nhất.

### 2.2. SMEM — bộ nhớ chia sẻ

SMEM làm bằng **SRAM** nên nhanh hơn GMEM nhiều. Nó được chia thành **32 bank** độc lập, mỗi bank rộng 4 byte. Trong **một chu kỳ**, SMEM phục vụ được cả 32 bank (128 byte) — *với một điều kiện*:

![Mô hình SMEM](https://www.aleksagordic.com/blog/matmul/smem_pt1.png)

Hãy coi mỗi bank trong hình là một quầy thu ngân, còn 32 thread của warp là 32 khách. Nếu mỗi khách vào một quầy riêng thì cả nhóm xong trong một nhịp. Rắc rối chỉ xảy ra khi nhiều khách chen vào **cùng một quầy mà đòi những món khác nhau** — lúc đó họ phải xếp hàng lần lượt, và hiện tượng này gọi là **bank conflict**:

![SMEM: mẫu truy cập tốt vs. xấu](https://www.aleksagordic.com/blog/matmul/smem_pt2.png)

Ví dụ trong hình dùng một warp 5 thread cho dễ nhìn. Khi mỗi thread rơi vào một bank riêng, mọi thứ xong trong **1 chu kỳ**; khi các thread chụm vào vài bank, phải mất **3 chu kỳ**. Đẩy đến cực đoan, 32 thread đòi 32 địa chỉ khác nhau trên cùng một bank sẽ khiến truy cập chậm gấp **32 lần**.

Có một ngoại lệ *vui*: nếu nhiều thread đòi **đúng cùng một địa chỉ**, SMEM phát một lần cho tất cả (broadcast/multicast):

![SMEM: multicasting trong một chu kỳ](https://www.aleksagordic.com/blog/matmul/smem_pt3.png)

Vẫn là một quầy, nhưng mọi khách đều đòi đúng một món y hệt, nên quầy chỉ cần đưa ra một lần là ai cũng có — xong trong một nhịp dù đông đến đâu. Ranh giới nằm ở chỗ: cùng bank *khác địa chỉ* thì conflict, cùng bank *cùng địa chỉ* thì broadcast.

### 2.3. L1 — cache cấp 1

L1 là một lớp cache **do phần cứng tự quản**, dùng chung vùng vật lý với SMEM. Nó xử lý hai loại yêu cầu khác nhau:

![Mô hình cache L1](https://www.aleksagordic.com/blog/matmul/l1.png)

Yêu cầu từ warp đi vào pipeline MIO rồi tới router LSUIN, nơi đóng vai người gác cổng. Router rẽ nhánh: yêu cầu tới **SMEM** được phục vụ ngay, còn yêu cầu tới **GMEM** phải qua bước so khớp tag để biết dữ liệu đã có sẵn trong cache chưa. Có sẵn (hit) thì lấy luôn; chưa có (miss) thì phải xuống L2 hoặc xa hơn.

Việc kiểm tra "có sẵn hay chưa" diễn ra theo cấu trúc **set-associative k-way**:

![Phân rã cache set-associative k-way](https://www.aleksagordic.com/blog/matmul/kway.png)

Từ địa chỉ GMEM, phần cứng tách ra mấy bit **set-id** để biết dữ liệu thuộc ngăn nào, rồi so **song song mọi tag trong ngăn đó**. Nếu có tag khớp và dòng còn hợp lệ (valid) thì lấy dữ liệu ra. Nếu miss, yêu cầu đi xuống L2; khi dữ liệu về, nó chiếm chỗ một dòng cũ (dòng bị đẩy ra được chọn theo chính sách kiểu pseudo-LRU) và đồng thời được giao cho warp đang chờ. Có thể hình dung như tủ khoá ở phòng gym: mỗi món đồ được gán vào một dãy tủ cố định, muốn tìm thì chỉ cần kiểm đúng dãy đó.

---

## Phần 3 — PTX và SASS: hai tầng "tiếng máy"

NVIDIA có **hai** loại "tiếng máy":

- **PTX** — tiếng máy *ảo*, trừu tượng, **không chạy trực tiếp**. Như "bản vẽ kỹ thuật".
- **SASS** — tiếng máy *thật* mà GPU thực thi. Như "sản phẩm đúc xong".

Trình biên dịch `ptxas` dịch PTX → SASS. Lợi ích là **tương thích về sau**: code dịch ra PTX nhiều năm trước vẫn chạy được trên GPU mới nhờ **JIT** dịch PTX sang SASS hiện đại lúc chạy.

![Luồng biên dịch CUDA: CUDA C++ → PTX → SASS](https://www.aleksagordic.com/blog/matmul/ptx_sass_hierarchy.png)

Luồng đi là CUDA C++ → PTX (tầng trung gian) → SASS (lệnh máy), và cả PTX lẫn SASS đều được nhúng sẵn trong file binary. Lúc chạy, nếu có SASS hợp với kiến trúc GPU thì dùng luôn, còn không thì JIT dịch PTX tại chỗ. Lý do phải đào xuống tận đây là hiệu năng thật nằm trong những chi tiết cấp thấp mà CUDA C++ không phơi ra: viết `#pragma unroll` chưa chắc trình biên dịch đã làm đúng ý, phải mở SASS ra mới kiểm chứng được.

---

## Phần 4 — Kernel matmul đồng bộ (gần SOTA)

Bài toán: tính `C = alpha * A @ B + beta * C`.

### 4.1. Phiên bản ngây thơ nhất

Ý tưởng giản dị: **mỗi thread tính đúng một ô** của `C`. Ô `(row, col)` = tích vô hướng giữa *hàng row của A* và *cột col của B*. Trên CPU nó chỉ là 3 vòng lặp lồng nhau:

![Ví dụ matmul ngây thơ trên CPU](https://www.aleksagordic.com/blog/matmul/cpu_kernel_example.png)

Vòng ngoài duyệt hàng `i`, vòng giữa duyệt cột `j`, vòng trong cộng dồn `A[i][k]*B[k][j]` — đúng định nghĩa sách giáo khoa của matmul.

Trên GPU, ta trải các ô đó lên lưới thread:

![Tổ chức thread trong kernel naive](https://www.aleksagordic.com/blog/matmul/simple_kernel_logical.png)

Mỗi thread nhận một ô đầu ra, và một block 32×32 thread phủ trọn một miếng 32×32 của `C`. Chỉ số được tính như sau:

```cpp
row = blockIdx.x * BLOCKSIZE + (threadIdx.x / BLOCKSIZE);
col = blockIdx.y * BLOCKSIZE + (threadIdx.x % BLOCKSIZE);
```

Mã CUDA của kernel naive trông như sau:

![Kernel matmul naive](https://www.aleksagordic.com/blog/matmul/simple_kernel.png)

Mỗi thread chạy một vòng `k` để cộng dồn dot product rồi ghi kết quả ra. Với `M=N=4096` và `BLOCKSIZE=32`, kernel cần tới **16.384 block**, mỗi block **1.024 thread** — đủ nhiều để câu hỏi tiếp theo trở nên quan trọng: GPU chứa được bao nhiêu block cùng lúc?

### 4.2. Occupancy và "sóng" (waves)

**Occupancy** = tỉ lệ "số thread đang thực sự cư trú / số thread tối đa của SM". Cao thì scheduler dễ giấu độ trễ.

![Nsight Compute: Occupancy, Waves](https://www.aleksagordic.com/blog/matmul/occupancy_waves.png)

Công cụ profiling Nsight Compute báo cả occupancy lẫn số "wave" của kernel, và ta có thể tự tính lại các con số này. Mỗi block 1.024 thread, mỗi thread dùng 32 register, tổng cộng 32.768 register; một SM có 65.536 register nên chứa tối đa **2 block**. Với 114 SM (như H100 PCIe), GPU chạy được khoảng 228 block cùng lúc, trong khi kernel có tới 16.384 block, nên phải chạy nối tiếp khoảng **71 "đợt sóng"**.

![Wave quantization](https://www.aleksagordic.com/blog/matmul/wave_quant.png)

Chạy theo từng đợt sóng kéo theo hiện tượng **wave quantization**: nếu số block chỉ *nhỉnh hơn* sức chứa một chút, GPU phải chạy thêm hẳn một đợt gần như rỗng, và thời gian có thể gần gấp đôi. Giống xe buýt 50 chỗ phải chở 51 khách: chuyến thứ hai lăn bánh chỉ để chở một người.

### 4.3. Nhìn vào PTX và SASS

Để biết trình biên dịch đã làm gì với kernel naive, ta mở mã PTX của nó ra:

![Mã PTX của kernel naive](https://www.aleksagordic.com/blog/matmul/ptx.png)

Ngay ở tầng PTX đã thấy dấu vết tối ưu: thread nằm ngoài biên được cho **thoát sớm**, vòng lặp được **unroll ×4** và tách thành vòng chính cùng một vòng đuôi xử lý phần dư.

![Mã SASS của kernel naive](https://www.aleksagordic.com/blog/matmul/sass.png)

Xuống tới SASS, trình biên dịch còn mạnh tay hơn: vòng lặp được **unroll ×16**, các lệnh load được dồn lên đầu mỗi khối còn FMA dồn về cuối, kèm theo hai vòng đuôi (×8 và ×4) và một vòng vô hướng. Mọi biến đổi này nhằm phơi bày **song song mức lệnh (ILP)**, để scheduler luôn có lệnh để phát trong khi lệnh trước còn đang chờ dữ liệu.

### 4.4. Roofline: bạn đang nghẽn ở đâu?

Trước khi tối ưu, cần biết **mình đang nghẽn vì cái gì** — vì bộ nhớ hay vì tính toán? Công cụ trả lời là **mô hình Roofline**:

![Mô hình Roofline](https://www.aleksagordic.com/blog/matmul/roofline.png)

Trục ngang là **arithmetic intensity (AI)**, tức số phép tính trên mỗi byte nạp vào (FLOP/byte); trục dọc là hiệu năng đạt được. "Mái nhà" gồm hai đoạn: đoạn **dốc**, nơi hiệu năng bị băng thông giới hạn (*memory-bound*), và đoạn **ngang**, nơi bị sức tính giới hạn (*compute-bound*). Hai đoạn gặp nhau ở điểm gãy ("ridge"), trên H100 PCIe vào khoảng **~410 FLOP/byte**.

- AI thấp → bạn ở vùng dốc: tensor core ngồi *đói* chờ dữ liệu. Lãng phí.
- AI cao → bạn ở vùng ngang: đã vắt kiệt compute.

Kernel naive nằm sâu trong vùng memory-bound. **Mục tiêu của mọi tối ưu tiếp theo: đẩy AI sang phải.**

Một hệ quả của việc chia tile cố định là **tile quantization**:

![Tile quantization](https://www.aleksagordic.com/blog/matmul/tile_quantization.png)

Khi kích thước ma trận không chia hết cho kích thước tile, các tile ở rìa có một số thread rơi ra ngoài vùng hợp lệ: chúng vẫn được khởi chạy, vẫn phải kiểm tra biên, nhưng không làm việc gì có ích. Với 4096 chia hết cho 32 thì kernel của ta không gặp chuyện này.

### 4.5. Coalescing: bài học 13 lần

Vẫn kernel đó, chỉ **hoán đổi `%` và `/`** trong công thức chỉ số:

![Tổ chức logic mới của row2, col2](https://www.aleksagordic.com/blog/matmul/simple_kernel_uncoalesced_logical.png)

Sau khi hoán đổi, mỗi thread được ánh xạ tới một ô khác, và mẫu truy cập bộ nhớ của cả warp đổi theo.

![Kernel naive với truy cập GMEM không coalesced](https://www.aleksagordic.com/blog/matmul/simple_kernel_uncoalesced.png)

Giờ các thread trong cùng warp đọc những địa chỉ **rải rác**, nên DRAM phải mở rồi đóng "ngăn kéo" liên tục như đã thấy ở Phần 2. Kết quả đo được:

| Phiên bản | Hiệu năng |
|---|---|
| **Coalesced** (đọc liền nhau) | ~**3.171 GFLOP/s** |
| **Uncoalesced** (đọc rải rác) | ~**243 GFLOP/s** |

→ **Chậm đi ~13 lần** chỉ vì đổi một ký tự. Đây là bằng chứng sống động: *không hiểu phần cứng = trả giá đắt*.

### 4.6. Đổi góc nhìn: matmul là tổng các outer product

Đột phá nằm ở chỗ **đổi thứ tự vòng lặp**: đưa `k` ra ngoài cùng.

```cpp
for k in K:
    for m in M:
        a = A[m][k]        // nạp 1 lần, dùng lại N lần!
        for n in N:
            C[m][n] += a * B[k][n]
```

![Matmul như tổng các outer product riêng phần](https://www.aleksagordic.com/blog/matmul/outer.png)

Mỗi vòng `k` giờ là một **outer product** (tích ngoài): lấy một cột của A nhân với một hàng của B để được cả một "lớp" ma trận, rồi cộng lớp đó vào kết quả (còn gọi là cập nhật hạng-1). Điểm mấu chốt là mỗi phần tử của A chỉ nạp một lần nhưng được dùng tới N lần, nên lưu lượng bộ nhớ giảm mạnh.

![Dot product = tổng các dot product riêng phần](https://www.aleksagordic.com/blog/matmul/block_tile_equivalence.png)

Cùng ý đó nhìn từ phía một ô kết quả: một dot product dài có thể **cắt thành từng đoạn dài Bk** rồi cộng các kết quả lại. Chính nhờ cắt khúc như vậy mà ta nhét vừa từng khối nhỏ vào SMEM.

![Arithmetic intensity tăng khi mỗi thread tính nhiều output và tile gần vuông](https://www.aleksagordic.com/blog/matmul/arithmetic_intensity.png)

Từ hai góc nhìn trên rút ra hai cách tăng AI: **(1) cho mỗi thread tính nhiều ô**, để dữ liệu đã nạp được dùng lại nhiều lần, và **(2) chọn tile càng gần vuông càng tốt**, vì với cùng diện tích, hình vuông có chu vi nhỏ nhất, tức là ít byte phải nạp nhất cho mỗi FLOP. Một tile vuông luôn "lời" hơn một tile chữ nhật dẹt.

### 4.7. Thuật toán warp-tiling

Gộp các ý trên lại, ta có **warp-tiling** (còn gọi block-tiling), tổ chức theo 3 tầng miếng lồng nhau: **block-tile** (`Bm×Bn`, thường 128×128) → **warp-tile** → **thread-tile** (`TM×TN`, mỗi thread giữ trong register).

![Cấu trúc tổng thể của warp-tiling (block tiling)](https://www.aleksagordic.com/blog/matmul/warp_tiling_pt1.png)

Vòng lặp lớn chạy qua từng "lát" theo chiều `k`: nạp A và B vào SMEM, đồng bộ, tính, rồi lặp lại. Các tham số chính là `Bm, Bn` (kích thước miếng đầu ra) và `Bk` (độ dày mỗi lát, khoảng 16–32), với ràng buộc A-tile và B-tile phải vừa trong SMEM (~96 KB).

![Nạp một chunk của B vào Bs](https://www.aleksagordic.com/blog/matmul/warp_tiling_pt2_smem_load_b.png)

Để nạp B, cả 4 warp cùng dùng lệnh **vector hoá** `LDG.128` (đọc 4 float một lần) rồi ghi vào SMEM bằng `STS.128`. Các thread liền nhau đọc các phần tử liền nhau, nên truy cập coalesced trọn vẹn.

![Nạp một chunk của A vào As (lưu chuyển vị)](https://www.aleksagordic.com/blog/matmul/warp_tiling_pt2_smem_load.png)

A được nạp tinh tế hơn: đọc **theo hàng** để coalesced tốt, nhưng khi cất vào SMEM thì **chuyển vị thành cột**. Lý do chịu khó như vậy là ở pha tính, layout cột cho phép đọc vector hoá bằng `LDS.128`. Cái giá phải trả là bank conflict *lúc ghi*, nhưng ghi chỉ xảy ra **một lần** còn đọc xảy ra **nhiều lần**, nên đánh đổi này có lời.

![Tính matmul As @ Bs như chuỗi outer product cấp thread](https://www.aleksagordic.com/blog/matmul/warp_tiling_pt3_compute.png)

Đến pha tính, mỗi thread nạp các lát từ As và Bs vào register, làm outer product riêng phần rồi cộng dồn vào accumulator; vòng trong cùng chỉ toàn lệnh **FMA**. Cách làm này lời hai lần: nhiều FMA độc lập chạy chồng lên nhau nên độ trễ được giấu đi (ILP), và dữ liệu được dùng lại ngay trong register, nhanh hơn nhiều so với chạm SMEM hay GMEM liên tục.

Tổng kết Phần 4: warp-tiling đẩy AI từ ~0,5 lên ~10, kéo kernel vào (gần) vùng compute-bound. Nhưng đây là biến thể **đồng bộ** — mỗi bước `k` có một rào barrier, đảm bảo đúng nhưng để pipeline "ngồi không" đôi lúc. Phần 5 sẽ xoá khoảng nhàn rỗi đó.

---

## Phần 5 — Kernel bất đồng bộ SOTA trên Hopper

### 5.1. TMA — "người giao hàng" tự động

Ở warp-tiling, việc khuân dữ liệu GMEM→SMEM phải do các warp tự làm thủ công → tính toán phải *dừng chờ* hàng về. Hopper đưa ra **TMA**: một "người giao hàng" phần cứng chạy **độc lập**. Chỉ cần **một thread** đặt lệnh (`cp_async_bulk_tensor_2d_global_to_shared()`), TMA tự khuân hàng, tự "xáo bài" (swizzle), và thread đặt lệnh **đi làm việc khác ngay**. Đồng bộ về sau qua **barrier trên SMEM** đếm cả số thread lẫn số byte đã ghi.

Ý tưởng vàng: **chồng lấp (overlap)** — TMA khuân lát sau trong khi tensor core đang xử lý lát trước. Bếp không bao giờ ngừng.

![Vẫn giữ cấu trúc block-tiling tổng thể](https://www.aleksagordic.com/blog/matmul/high_level_block_structure.png)

Khung "nạp → tính → lặp" vẫn giữ nguyên. Khác biệt duy nhất là pha nạp giờ do TMA lặng lẽ đảm nhận, nên các warp được giải phóng để chỉ tập trung tính.

### 5.2. Swizzling — xáo địa chỉ bằng XOR

**Vấn đề:** đọc một *cột* của ma trận lưu theo hàng → cả 32 thread dễ đập vào **cùng một bank** → conflict 32 chiều → chậm 32 lần.

**Giải pháp:** **swizzling** — hoán vị địa chỉ bằng phép **XOR**, biến truy cập cột thành mẫu *chéo*, mỗi thread rơi vào một bank khác nhau → hết conflict.

![Ví dụ swizzling](https://www.aleksagordic.com/blog/matmul/swizzle_example.png)

Các ô trong SMEM được đổi chỗ theo một quy tắc cố định, sao cho dữ liệu vốn dồn vào vài bank giờ tản đều ra.

![Không còn bank conflict khi nạp hàng hay cột](https://www.aleksagordic.com/blog/matmul/swizzle_property.png)

Nhờ vậy, sau khi swizzle, dù đọc theo hàng hay theo cột thì các thread cũng phủ đều 32 bank, và mỗi lần đọc chỉ mất một chu kỳ.

![Trực giác hàm swizzle](https://www.aleksagordic.com/blog/matmul/swizzle_function_intuition.png)

Bên dưới, hàm swizzle (ở chế độ 128B là `Swizzle<3,4,3>`) thao tác trực tiếp trên các bit của địa chỉ: lấy nhóm bit "điều khiển" (bit 7–9), dịch xuống rồi **XOR** với nhóm bit thấp (bit 4–6). Bit 4–6 mới bằng `(bit 7–9) ⊕ (bit 4–6)`, các bit còn lại giữ nguyên. Nói cách khác, nhóm bit điều khiển quyết định có lật các bit thấp hay không, và chính điều đó tạo ra một hoán vị đều.

![Nối hàm swizzle với ví dụ ma trận](https://www.aleksagordic.com/blog/matmul/swizzle_apply.png)

Ráp phép thao tác bit trừu tượng ấy trở lại góc nhìn ma trận, ta thấy được hàng và cột nào của ma trận gốc rơi vào đâu sau khi xáo, và xác nhận dữ liệu kề nhau đã tản đều ra các bank. Có một điểm đẹp: XOR là phép **đối hợp** — áp dụng hai lần thì về như cũ — nên TMA *swizzle khi nạp* và *tự gỡ swizzle khi ghi ra*, lập trình viên không phải tự theo dõi.

### 5.3. Tensor Cores và lệnh WGMMA

Lệnh `wgmma.mma_async` cho **cả một warp-group (4 warp = 128 thread)** cùng nhân ma trận bất đồng bộ. Ví dụ `m64n64k16` cho ra tile fp32 64×64 từ toán hạng bf16. Bao quanh nó là bộ "dấu ngoặc đồng bộ":

1. `wgmma.fence` — chốt thứ tự trước khi MMA chạy.
2. `wgmma.mma_async` — phát phép nhân (không chờ).
3. `wgmma.commit_group` — gom các MMA thành một nhóm.
4. `wgmma.wait_group` — chờ nhóm xong.

![Vì sao 4 lệnh wgmma 64×16 @ 16×64 = một matmul 64×64 @ 64×64](https://www.aleksagordic.com/blog/matmul/4_wgmma_calls.png)

Một matmul 64×64 @ 64×64 được cắt theo chiều `k` thành **4 khối nhỏ** 64×16 @ 16×64. Phát 4 lệnh WGMMA cùng cộng dồn vào một tập register thì các tích riêng phần tự gộp thành kết quả đầy đủ. Tập register tích luỹ này được chia ra trên 128 thread, mỗi thread giữ một mảnh và cộng dần vào mảnh của mình.

### 5.4. Pipeline producer–consumer

Để không "đứng hình", ta chia block thành hai vai trò, vận hành như dây chuyền:

![Đang lãng phí chu kỳ TMA và TC](https://www.aleksagordic.com/blog/matmul/better_pipeline.png)

Cách làm ngây thơ chạy tuần tự: TMA nạp xong mới tới tensor core tính, tính xong lại đứng chờ lần nạp kế tiếp. Rất nhiều chu kỳ bị bỏ phí ở những khoảng chờ đó. Điều ta muốn là cho TMA, tensor core và bước ghi kết quả chạy **chồng lên nhau**.

![Pipeline TC/TMA hiệu quả với circular buffer](https://www.aleksagordic.com/blog/matmul/kernel4_pipeline.png)

Công cụ để làm điều đó là một **circular buffer** (hàng đợi vòng, 2–5 ô) chia sẻ giữa hai vai trò:
- **Producer warp-group:** chỉ thread 0 phát lệnh TMA; chờ ô `empty` trống → khuân A/B vào → báo `full`.
- **Consumer warp-group:** chờ ô `full` → phát WGMMA tính → xong thì đánh dấu `empty` để producer tái dùng.

Trong lúc consumer tính ô N, producer đã **prefetch** ô N+1, N+2 → giấu trọn độ trễ. Hai barrier `full`/`empty` chính là "đèn tín hiệu" điều phối.

### 5.5. Hai consumer warp-group

Muốn phình tile **128×128 → 128×256** thì một consumer **không đủ register** để chứa accumulator. Giải pháp: thêm consumer thứ hai, **chia đôi** việc.

![Hai consumer warp-group: phình tile mà không tràn register](https://www.aleksagordic.com/blog/matmul/2wgs.png)

Consumer thứ nhất lo nửa trên (64×256), consumer thứ hai lo nửa dưới. Mỗi nhóm chỉ giữ accumulator cho một nửa nên vừa ngân sách register (~256 register mỗi thread). **Producer vẫn chỉ có một**, nuôi cả hai consumer từ cùng một circular buffer.

### 5.6. Persistent kernels

Kernel thường: mỗi tile đầu ra một block, block xong là chết → lãng phí khởi chạy và mất cache. **Persistent kernel** làm ngược lại:

![Persistent kernels: chồng lấp store với load](https://www.aleksagordic.com/blog/matmul/overlap_stores.png)

Ta chỉ khởi chạy **đúng một block sống lâu trên mỗi SM**; block này lặp, lấy hết tile này đến tile khác từ một hàng đợi. Nhờ vậy, việc ghi kết quả của tile hiện tại có thể **chồng lấp** với TMA load của tile kế: không còn khoảng chết giữa hai tile, cache không bị evict, và phía CPU đỡ chi phí khởi chạy.

### 5.7. Lập lịch tile thông minh

Thứ tự gán tile cho SM ảnh hưởng lớn đến **tái dùng L2**. Có ba kiểu, tốt dần.

Cách đơn giản nhất là gán tile theo hàng (row-major). Nó bỏ qua chuyện các tile gần nhau dùng chung dữ liệu đầu vào, nên L2 miss nhiều.

![Lập lịch naive](https://www.aleksagordic.com/blog/matmul/naive_schedule.png)

Tốt hơn là gom các tile **dùng chung hàng hoặc cột đầu vào** vào gần nhau; chẳng hạn C[0,0], C[0,1], C[0,2] cùng dùng lại các hàng của A. Khi chúng chạy sát nhau về thời gian, dữ liệu vẫn còn trong L2 và tỉ lệ hit tăng.

![Lập lịch cache-aware theo khối](https://www.aleksagordic.com/blog/matmul/blockwise_schedule.png)

Tốt nhất là đi theo **đường cong Hilbert**, một đường fractal lấp đầy không gian sao cho hai ô kề nhau trên đường cong cũng kề nhau trong không gian 2D. Kiểu này cho tái dùng L2 cao nhất trong ba cách — giống như chọn lộ trình giao hàng ghé các nhà gần nhau, thay vì chạy hết phố này mới sang phố kia.

![Lập lịch theo đường cong Hilbert](https://www.aleksagordic.com/blog/matmul/hilbert_schedule.png)

### 5.8. Thread block clusters

Lập lịch khéo giúp L2 hit nhiều hơn, nhưng mỗi block vẫn phải tự kéo dữ liệu từ L2 về. Hopper cho phép đi xa hơn một bước:

![Dùng thread block clusters để giảm load L2/GMEM](https://www.aleksagordic.com/blog/matmul/clusters.png)

Nhiều block (2–8) được gom thành một **cluster**, và các block trong cluster **đọc thẳng SMEM của nhau** qua **DSMEM**, không cần vòng qua L2. Một block khuân A/B vào SMEM cục bộ, các block hàng xóm dùng ké luôn, nên áp lực lên L2/GMEM giảm tỉ lệ với kích thước cluster. Việc lập lịch ở cấp cluster vẫn theo đường cong Hilbert, chỉ là ở mức thô hơn (xử lý siêu-tile 256×256 thay vì 128×256).

### 5.9. Hành trình hiệu năng

Cộng dồn các tối ưu, ta đi từ kernel tensor-core/TMA cơ sở tới chỗ vượt cuBLAS:

| Bước tối ưu | Trước (TFLOP/s) | Sau (TFLOP/s) |
|---|---|---|
| Cơ sở (warp-tiling) → tensor cores + TMA | 32 | 317 |
| Tăng kích thước tile đầu ra | 317 | 423 |
| Pipeline chồng lấp TMA/TC | 423 | 498 |
| Hai consumer warp-group (tile 128×256) | 498 | 610 |
| Persistent kernels | 610 | 660 |
| Barrier PTX nhanh hơn | 660 | 704 |
| Clusters + TMA multicast | 704 | 734 |
| Vi tối ưu (cân bằng register, async store, `setmaxnreg`) | 734 | 747 |
| TMA async stores | 747 | 758 |
| Lập lịch Hilbert-curve | 758 | **764** |

Con số cuối **~764 TFLOP/s** vượt cuBLAS khoảng **~1%** trên vài kích thước ma trận — minh chứng: chú trọng đồng bộ, bố cục bộ nhớ, lập lịch và tính năng phần cứng thì *vắt* được thêm hiệu năng ngay cả khi đấu với thư viện đã tối ưu cao độ.

---

## Lời kết

Thông điệp lớn nhất: **GPU không phải hộp đen — nó là hệ thống hiểu được nếu đi từng bước có hệ thống.** Bắt đầu từ *vật lý* (DRAM/SRAM), leo qua *phân cấp bộ nhớ*, *trừu tượng CUDA*, *assembly*, *thuật toán đồng bộ*, rồi *các tính năng bất đồng bộ* của Hopper — mỗi tầng xây trên tầng dưới. Khi đó bạn hiểu được *vì sao*: vì sao coalescing quan trọng (vật lý DRAM), vì sao có bank conflict (32 bank SRAM), vì sao warp-tiling tăng AI (roofline), vì sao TMA + pipeline + cluster đẩy hiệu năng sát "tốc độ ánh sáng".

---

## Tài liệu tham khảo

**Nguồn chính được nhắc trong bài:**

- *NVIDIA Hopper Architecture In-Depth* — deep-dive chính thức về Hopper.
- *NVIDIA Ampere Architecture In-Depth* — đối chiếu thế hệ trước.
- Blog tối ưu CUDA matmul của **Simon Boehm** — các kernel warp-tiling cơ sở.
- Worklog **fast.cu** của **Pranjal** — nguồn chính cho tối ưu SOTA trên Hopper.
- Tài liệu **CUTLASS Efficient GEMM** — cài đặt tham chiếu.
- Tài liệu **PTX ISA** — ngữ nghĩa lệnh và inline assembly.
- Bài của **Horace He** về power throttling — xung nhịp động và "speed of light" hữu dụng.
- Các tài nguyên microbenchmark/profiling — hướng dẫn Nsight Compute, phân tích bank conflict.

---

## Ghi chú của người dịch

1. **Bản chất tài liệu.** Đây là bản *diễn giải lại* (không phải dịch nguyên văn) bài của Aleksa Gordić, kèm phần giải thích dễ hiểu và các hình minh hoạ được nhúng trực tiếp từ bài gốc. Để xem code/sơ đồ/số liệu nguyên bản chính xác tuyệt đối, đọc: <https://www.aleksagordic.com/blog/matmul>.

2. **Ảnh nhúng qua link.** Tất cả ảnh được nhúng bằng URL trỏ về máy chủ của tác giả (`aleksagordic.com`), nên cần có **kết nối mạng** để hiển thị. Nếu muốn file hoàn toàn ngoại tuyến, cần tải ảnh về và sửa đường dẫn thành cục bộ — báo nếu bạn cần tôi làm việc đó.

3. **Về con số Speed-of-Light (hình `h100_sol.png`).** Công cụ trích xuất cho ra giá trị **không nhất quán** ở mục này. Tôi dùng giá trị chuẩn đã biết của H100 SXM5 bf16 dense **≈ 990 TFLOP/s (~1 PFLOP/s)** vì nó nhất quán với việc kernel cuối đạt 764 TFLOP/s "sát trần". **Khuyến nghị đối chiếu trực tiếp hình trong bài gốc** để lấy đúng cách tác giả phân rã các thừa số.

4. **Các con số TFLOP/s ở mục 5.9, cùng vài chỉ số (114/132 SM, ~410 FLOP/byte, các giá trị trung gian)** được trích qua công cụ tóm tắt và phần lớn khớp kiến thức chung về H100; nếu cần trích dẫn chính xác tuyệt đối, hãy kiểm chứng lại với bài gốc và các biểu đồ tương ứng.
