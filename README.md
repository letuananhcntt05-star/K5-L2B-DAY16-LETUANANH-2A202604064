# Day 16 · Đề B · Tìm "người ở cạnh ô tô" từ mô tả

> ⚠️ **TODO trước khi nộp:** điền mã nhóm vào `submission.json` và kết quả lượt kiểm 2 ở mục *Đối chứng và kết quả*. Tìm chữ `TODO` trong file này.

**Tóm tắt.** Trên cùng kho 5.000 ảnh COCO val2017 và cùng K = 20:

- Lọc theo tên lớp `person` + `car` (baseline) đạt precision@20 = **0/20**.
- CLIP tìm theo mô tả (proposed) đạt **2/20**.
- Quy tắc không gian trên box metadata (thử thách bổ sung) đạt **9/20**.

Kết luận chính: chỉ biết "ảnh có người và có ô tô" là không đủ để tìm *quan hệ* "người ở cạnh ô tô". CLIP trong lần chạy này cũng chưa nắm được quan hệ đó.

## Bản đồ tệp

| Tệp | Nội dung |
| --- | --- |
| `submission.json` | Cấu hình thử nghiệm |
| `data_manifest.csv` | 110 ảnh đã dùng: nguồn, giấy phép, checksum, vai trò |
| `evidence/selected.csv` | Danh sách baseline và proposed (K = 20), kết quả xác minh |
| `evidence/extra_methods.csv` | 5 danh sách của thử thách bổ sung |
| `evidence/verification.csv` | Kết quả kiểm mù cho từng ảnh (một ảnh một kết quả, dùng chung cho mọi danh sách) |
| `evidence/results_summary.csv` | precision@20, precision@10 và kết quả theo quy tắc chặt |
| `evidence/review_sheets/` | 14 tấm ghép dùng để kiểm mù (ảnh gắn mã r001–r110) |
| `evidence/review_key.csv` | Bảng nối mã mù với `sample_id` |
| `evidence/run_info.json` | Phiên bản thư viện, thiết bị, thời gian chạy |
| `evidence/proposed_top100.csv` | Top-100 điểm CLIP để phân tích thêm |
| `evidence/images/` | 13 ảnh minh họa đúng/sai |
| `day16_B_colab.ipynb` | Notebook chạy lại toàn bộ thử nghiệm |

## Khung báo cáo nộp bài

### Vấn đề và nghiên cứu

**Phạm vi.** Nhóm nghiệp vụ cần tìm ảnh có "người ở cạnh ô tô" trong một kho ảnh lớn đã có nhãn lớp. Đây là truy vấn về **quan hệ không gian** giữa hai đối tượng, không chỉ là sự có mặt của hai lớp.

**Câu hỏi nghiên cứu.**
1. Tìm theo tên lớp hoặc metadata có đủ không?
2. Có thể tìm đúng quan hệ giữa các đối tượng trong cảnh không?

**Giả thuyết.**
- H1: Lọc theo lớp `person` + `car` cho precision thấp, vì phần lớn ảnh có cả hai lớp nhưng người ở xa xe.
- H2: CLIP tìm theo mô tả cho precision cao hơn baseline, vì mô hình được huấn luyện để khớp ảnh với câu mô tả cả cảnh.
- H3: Quy tắc không gian trên khung bao (khoảng cách và mặt đất giữa box người và box xe) bắt quan hệ trực tiếp hơn CLIP.

**Tài liệu đã đọc.**
- Radford và cộng sự (2021), *Learning Transferable Visual Models From Natural Language Supervision* (CLIP), https://arxiv.org/abs/2103.00020. Đây là cơ sở để dùng CLIP tìm ảnh bằng câu mô tả mà không cần huấn luyện thêm.
- Yuksekgonul và cộng sự (ICLR 2023), *When and Why Vision-Language Models Behave like Bags-of-Words, and What to Do About It?*, https://arxiv.org/abs/2210.01936. Bài này chỉ ra các mô hình như CLIP thường xử lý câu như "túi từ", kém ở quan hệ và thứ tự. Đây là lý do nhóm thêm H3 và một phương pháp dựa trên hình học để so sánh.
- Lin và cộng sự (2014), *Microsoft COCO: Common Objects in Context*, https://arxiv.org/abs/1405.0312. Đây là nguồn của kho ảnh và nhãn box dùng cho baseline và quy tắc không gian.

**Lý do chọn phương pháp.** Slide đề gợi ý CLIP/VLM, tìm từ metadata, hoặc phát hiện vật thể kết hợp quy tắc không gian. Nhóm chọn CLIP làm cách đề xuất chính vì cài đặt nhanh và chạy được trên CPU. Lọc metadata làm đối chứng vì đó là cách "tìm theo tên lớp" mà câu hỏi nghiên cứu muốn kiểm. Quy tắc không gian được thêm làm thử thách bổ sung để trả lời câu hỏi 2.

### Dữ liệu và quyền sử dụng

**Dữ liệu.** COCO 2017 val, 5.000 ảnh, tải từ `images.cocodataset.org`. Nhóm chọn bộ này vì:
- Có sẵn nhãn lớp và khung bao, dùng được làm metadata cho baseline.
- Có giấy phép cho từng ảnh, nên ghi được quyền sử dụng cho từng mẫu.
- Đủ nhỏ để chạy trong buổi lab.

**Chia tập.**
- Toàn bộ 5.000 ảnh là kho ứng viên (`role=pool`), được chốt trước khi tìm.
- Nhóm **không huấn luyện hay tinh chỉnh gì**, nên không cần tập train/dev và không có tập kiểm tra nào bị dùng làm dữ liệu học.
- Câu mô tả, K = 20, seed và ngưỡng quy tắc không gian đều được ghi trong ô 1 của notebook trước khi chạy.
- Nhãn COCO chỉ được dùng như metadata có sẵn của kho (cho baseline và quy tắc không gian). Kết quả đúng/sai **không lấy từ nhãn COCO** mà từ việc xem từng ảnh.

**Số mẫu.**
- 359/5.000 ảnh có cả nhãn `person` và `car`.
- 49 ảnh qua quy tắc không gian.
- 7 danh sách × 20 ảnh, gộp lại được **110 ảnh khác nhau** (110 checksum SHA-256 khác nhau). Tất cả được liệt kê trong `data_manifest.csv`.
- COCO không cung cấp mã cảnh hay phiên chụp, nên `group_id=unknown`. Mỗi ảnh là một ảnh Flickr riêng; nhóm không xác định được ảnh nào cùng cảnh. Đây là một giới hạn.

**Quyền sử dụng.**
- Theo trang điều khoản COCO (https://cocodataset.org/#termsofuse), nhãn COCO dùng giấy phép CC BY 4.0, còn ảnh thuộc điều khoản Flickr và giấy phép riêng của từng ảnh.
- Cả 110 ảnh dùng đều có giấy phép Creative Commons:
  - BY: 23 ảnh
  - BY-SA: 7 ảnh
  - BY-ND: 8 ảnh
  - BY-NC: 16 ảnh
  - BY-NC-SA: 35 ảnh
  - BY-NC-ND: 21 ảnh
- Mục đích của nhóm là học tập phi thương mại, nên `rights_status=allowed`.
- 13 ảnh minh họa trong `evidence/images/` chỉ được nén lại JPEG, không cắt hay chỉnh sửa (phù hợp cả giấy phép ND), và có ghi nguồn bên dưới mỗi ảnh. Các ảnh còn lại không được chép vào repo; người chấm mở bằng `source_url` trong manifest.
- Mô hình: trọng số CLIP của OpenAI theo giấy phép MIT (https://github.com/openai/CLIP), thư viện `open_clip` theo giấy phép MIT (https://github.com/mlfoundations/open_clip).
- Dữ liệu không do nhóm tự thu và không phải dữ liệu diễn cảnh hay mô phỏng.

### Cài đặt và chạy lại

**Môi trường.** Google Colab, **CPU** (Colab báo không còn GPU miễn phí lúc chạy), Python 3.13, `torch` 2.14.1+cpu, `open_clip` 4.2.2, `numpy` 2.4.6, `pillow` 11.3.0. Chi tiết trong `evidence/run_info.json`. Embedding 5.000 ảnh mất 806 giây.

**Chạy lại.** Mở `day16_B_colab.ipynb` trên Colab, rồi chọn *Runtime → Run all*. Notebook gồm 6 ô:

| Ô | Việc làm |
| --- | --- |
| 1 | Cấu hình đã chốt: K = 20, seed 16 và seed phụ 17, 18, 3 câu mô tả, `MIN_AREA = 0.005` |
| 2 | Cài `open_clip_torch`, tải COCO val2017 và nhãn |
| 3 | Baseline (lọc lớp, rồi `random.Random(seed).sample`) và quy tắc không gian |
| 4 | CLIP: embedding ảnh, trung bình 3 câu mô tả, xếp hạng; thêm biến thể 1 câu và metadata + CLIP |
| 5 | Xuất danh sách, tấm ghép kiểm mù (xáo trộn bằng seed 116), manifest thô, `run_info.json` |
| 6 | Nén và tải `day16_B_results.zip` |

**Bước chạy lại khi demo.** Chạy lại ô 1 và ô 3 (mất vài giây). Ô 3 in ra `có person+car: 359 | qua quy tắc không gian: 49`, và `baseline_runs[16]` cho đúng danh sách trong `evidence/selected.csv`. Điều này cho thấy baseline lặp lại được nhờ seed cố định.

**Quy tắc không gian** (ô 3). Với mỗi cặp box người và box xe đều lớn hơn 0,5% diện tích ảnh, một cặp được giữ khi thỏa cả ba điều kiện:
- Khoảng hở ngang ≤ 0,5 × bề rộng người.
- Độ lệch giữa đáy box người và đáy box xe ≤ 0,5 × chiều cao xe (coi như cùng mặt đất).
- Tỉ lệ cao người/xe nằm trong khoảng 0,6–2,5.

Điểm của cặp = khoảng hở/bề rộng người + độ lệch đáy. Ảnh được xếp theo điểm nhỏ nhất của nó, tăng dần.

### Đối chứng và kết quả

**Điều kiện so sánh.**
- Mọi cách dùng cùng kho 5.000 ảnh, cùng K = 20, đơn vị đếm là **ảnh**.
- 110 ảnh trong hợp các danh sách được xáo trộn và gắn mã r001–r110 trước khi kiểm. Người kiểm không biết ảnh đến từ cách nào.
- Mỗi ảnh chỉ được kiểm một lần, nên một ảnh nằm trong nhiều danh sách luôn có cùng kết quả.

**Quy tắc xác minh.** Một ảnh đúng khi có ít nhất một **người thật ở bên ngoài một ô tô con** (sedan, SUV, bán tải, van nhỏ, taxi), chạm vào xe hoặc cách xe khoảng dưới 1 m, đứng cùng mặt đất.
- Không tính: người ngồi trong xe, xe buýt, xe tải lớn, tàu, tượng.
- Nếu không xác định được khoảng cách (ví dụ ảnh chụp ống kính tele) thì ghi `false`.
- Tư thế không bị giới hạn. Kịch bản ban đầu chỉ ghi "đứng, dựa hoặc cúi", nhưng khi kiểm, nhóm gặp người đi xe đạp/xe máy sát xe và trẻ em ngồi trên xe đẩy giữa hai ô tô. Vì vậy nhóm báo thêm cột **quy tắc chặt**, chỉ tính người đi bộ/đứng/dựa/cúi.

**Kết quả** (từ `evidence/results_summary.csv`):

| Cách | Vai trò | Đúng/K | precision@20 | precision@10 | Quy tắc chặt @20 |
| --- | --- | --- | --- | --- | --- |
| Lọc `person`+`car`, seed 16 | **baseline** | 0/20 | 0% | 0/10 | 0/20 |
| CLIP, trung bình 3 câu mô tả | **proposed** | 2/20 | 10% | 1/10 | 2/20 |
| Lọc `person`+`car`, seed 17 | bổ sung: nhiều lần chạy | 1/20 | 5% | 0/10 | 0/20 |
| Lọc `person`+`car`, seed 18 | bổ sung: nhiều lần chạy | 2/20 | 10% | 1/10 | 0/20 |
| Quy tắc không gian trên box | bổ sung: thêm phương pháp | **9/20** | **45%** | 4/10 | **6/20** |
| CLIP, 1 câu mô tả | bổ sung: bỏ từng thành phần | 2/20 | 10% | 2/10 | 2/20 |
| Lọc `person`+`car` rồi xếp bằng CLIP | bổ sung: kết hợp | 2/20 | 10% | 1/10 | 2/20 |

- **Baseline qua 3 seed:** 3/60 ảnh đúng (trung bình 5%; theo từng seed là 0%, 5%, 10%). Theo quy tắc chặt là 0/60.
- **Chênh lệch proposed so với baseline (seed 16):** +2 ảnh, tức +10 điểm phần trăm. So với trung bình 3 seed baseline: +5 điểm phần trăm.
- **Số nhóm cảnh:** không xác định (`group_id=unknown`). 20 ảnh của mỗi danh sách là 20 ảnh COCO khác nhau.
- Tổng cộng 12/110 ảnh được xác minh đúng. 10 ảnh được đánh dấu "ca biên" trong `evidence/verification.csv`.

**Lượt kiểm.**
- Lượt 1: trợ lý AI (Claude) xem từng tấm ghép theo mã mù và ghi lý do cho từng ảnh.
- Lượt 2: ⚠️ **TODO** — Nguyễn Minh Đức xem lại 17 ảnh (12 ảnh `true` và 5 ca biên ghi `false`). Kết quả: đồng ý __/17. Các ảnh đổi kết quả (nếu có): __.

**Trả lời giả thuyết.**
- **H1 đúng.** Có 359 ảnh chứa cả hai lớp, nhưng khi lấy ngẫu nhiên thì hầu như không ảnh nào có người sát xe (precision 0–10%).
- **H2 chỉ đúng rất ít** (+10 điểm phần trăm). Kết quả này chưa đủ để kết luận vì có lỗi cấu hình mô hình (xem phần phân tích lỗi).
- **H3 đúng.** Quy tắc không gian đạt 45% (30% theo quy tắc chặt), cao nhất trong các cách đã thử.

**Ảnh minh họa** (ảnh COCO; giấy phép ghi trong `data_manifest.csv`; nguồn Flickr ghi dưới từng ảnh):

| | |
| --- | --- |
| ![](evidence/images/coco-442456.jpg) | ![](evidence/images/coco-55150.jpg) |
| **Đúng.** `coco-442456` (proposed #5, CLIP 1 câu #6, metadata+CLIP #2): người áo đỏ đứng tựa vào bánh và thân xe bán tải. CC BY, [Flickr](http://farm9.staticflickr.com/8264/8602459939_be3c670999_z.jpg) | **Đúng.** `coco-55150` (quy tắc không gian #10): hai em bé ngồi trên xe đẩy hành lý kẹp giữa hai ô tô. Chỉ đúng theo quy tắc mở rộng. CC BY-NC-ND, [Flickr](http://farm8.staticflickr.com/7163/6638148073_a91ffcb62e_z.jpg) |
| ![](evidence/images/coco-260925.jpg) | ![](evidence/images/coco-212895.jpg) |
| **Sai.** `coco-260925` (proposed #8): mèo nằm trên nắp capo, không có người. 7/20 ảnh của proposed là mèo hoặc chim trên hay cạnh ô tô. CC BY-NC-SA, [Flickr](http://farm3.staticflickr.com/2665/4235326825_33f8a9fe8f_z.jpg) | **Sai.** `coco-212895` (CLIP 1 câu #18): hươu cao cổ trên đồng cỏ, không có người hay ô tô. CC BY-NC, [Flickr](http://farm3.staticflickr.com/2738/4151923137_1923f5db09_z.jpg) |
| ![](evidence/images/coco-407083.jpg) | ![](evidence/images/coco-58539.jpg) |
| **Sai.** `coco-407083` (quy tắc không gian #4): người ngồi **trong** xe. Box người nằm trong box xe nên vẫn qua quy tắc hình học. CC BY-NC-ND, [Flickr](http://farm5.staticflickr.com/4074/4879760560_c9db4b024a_z.jpg) | **Ca biên, ghi sai.** `coco-58539` (quy tắc không gian #3): ống kính tele làm người như dính vào xe phía sau, nhưng không xác định được khoảng cách. CC BY-NC-ND, [Flickr](http://farm8.staticflickr.com/7196/6803418024_95bb23087d_z.jpg) |

Ảnh minh họa khác trong `evidence/images/`:
- Đúng: `coco-192607` (CC BY-SA), `coco-414510` (CC BY), `coco-495146` (CC BY), `coco-278705` (CC BY, ca biên).
- Sai: `coco-333745` (người đi sát **xe buýt**, CC BY-NC), `coco-97679` (người chỉ ở trong xe, CC BY), `coco-260470` (quầy bánh, không thấy ô tô; có thể do nhiễu nhãn COCO, CC BY-NC-ND).

### Phân tích lỗi và bước tiếp theo

**1. Lỗi cấu hình CLIP (QuickGELU).**
- Khi tải mô hình, `open_clip` cảnh báo cấu hình `ViT-B-32` dùng `quick_gelu=False`, trong khi trọng số `openai` được huấn luyện với QuickGELU.
- README của `open_clip` ghi rằng dùng định nghĩa không có hậu tố `-quickgelu` với trọng số QuickGELU sẽ làm giảm độ chính xác.
- Lỗi này có thể góp phần vào việc CLIP xếp hươu cao cổ (`coco-212895`, `coco-134689`) vào top-20 của câu "a photo of a person standing next to a car".
- Vì vậy kết quả proposed **chưa tách được** hai nguyên nhân: lỗi cấu hình và giới hạn thật của CLIP.
- **Cách kiểm chứng:** đổi `MODEL_NAME` thành `"ViT-B-32-quickgelu"` ở ô 1, chạy lại, rồi kiểm mù các ảnh mới theo cùng quy tắc.

**2. CLIP xử lý câu như "túi từ".**
- 7/20 ảnh proposed là mèo hoặc chim trên hay cạnh ô tô (`coco-260925`, `coco-23272`, `coco-10363`, `coco-466156`, `coco-172330`, `coco-508602`, `coco-263594`).
- Chỉ 7/20 ảnh proposed có cả nhãn `person` và `car` (30/100 trong top-100).
- Mô hình bắt được "ô tô" và cảnh "đứng/dựa" nhưng không bắt được việc **người** đứng cạnh **xe**. Điều này khớp với nhận xét của Yuksekgonul và cộng sự (2023).
- Bỏ từ 3 câu xuống 1 câu không đổi precision@20 (2/20 → 2/20), nên trung bình nhiều câu mô tả không giúp được trong lần chạy này.
- Kết hợp lọc metadata với CLIP cũng chỉ đạt 2/20: lọc metadata loại được ảnh con vật, nhưng CLIP vẫn không xếp đúng quan hệ.

**3. Quy tắc không gian có ưu điểm nhưng cũng có lỗi.** 11/20 ảnh của quy tắc này sai:
- **Người ở trong xe** (`coco-407083`, `coco-421455`): box người nằm trong box xe vẫn thỏa điều kiện khoảng hở = 0. Cách sửa: loại cặp có box người nằm gọn trong box xe (IoU/diện tích người > 0,8).
- **Độ sâu không rõ** (`coco-58539`, `coco-147740`): ảnh 2D không cho biết khoảng cách theo chiều sâu.
- **Nhiễu nhãn hoặc box bị cắt ở mép ảnh** (`coco-242411`, `coco-260470`).
- Quy tắc này dùng **box có sẵn của COCO**, nên là giới hạn trên. Trong thực tế phải dùng detector (ví dụ YOLO) và sẽ có thêm lỗi phát hiện.
- Quy tắc cũng bỏ sót trường hợp xe được gán nhãn `truck`: `coco-192607` (người đứng đầu xe bán tải) không có cặp nhãn `person` + `car` nên baseline và quy tắc không gian đều không thể tìm ra, còn CLIP thì tìm được (proposed #20).

**4. Giới hạn của việc xác minh.**
- Lượt 1 chỉ có một người kiểm (trợ lý AI), nên cần lượt 2 của thành viên nhóm.
- Định nghĩa "ô tô con" (bỏ xe buýt, xe tải lớn) và "dưới 1 m" vẫn phải ước lượng bằng mắt.
- Ảnh tĩnh không cho biết xe đang đỗ hay đang chạy, đúng như cảnh báo của slide đề B. Tình huống của nhóm chỉ hỏi về vị trí nên không bị ảnh hưởng, nhưng không mở rộng được sang hành vi như "người đang lên xe".
- K = 20 và chỉ 12 ảnh đúng trong 110 ảnh, nên chênh lệch 1–2 ảnh chưa có ý nghĩa thống kê.

**Bước tiếp theo.**
1. Chạy lại CLIP với `ViT-B-32-quickgelu` để tách lỗi cấu hình khỏi giới hạn của mô hình.
2. Thay box COCO bằng detector và thêm điều kiện "người không nằm trong xe".
3. Thử một VLM có khả năng trả lời câu hỏi về quan hệ ("Is a person standing next to a car?") để xếp hạng lại top-100 của metadata hoặc CLIP.
4. Tăng K hoặc chạy thêm seed, và mời người kiểm thứ hai để đo mức đồng thuận.

### Demo và đóng góp

| Thành viên | Phần làm | Phần trình bày khi demo |
| --- | --- | --- |
| Lê Tuấn Anh (2A202604064), nhóm trưởng | Chạy notebook trên Colab (chuyển sang CPU khi hết GPU), quản lý repo và nộp bài, phụ trách mục *Cài đặt và chạy lại* và *Đối chứng và kết quả* | Mở notebook, giải thích baseline, proposed và quy tắc không gian khác nhau thế nào; chạy lại ô 1 và ô 3 để cho thấy seed 16 ra cùng danh sách và cùng con số 359/49 |
| Nguyễn Minh Đức (2A202604036) | Kiểm quyền dữ liệu (`rights_checked_by`): đối chiếu giấy phép từng ảnh và điều khoản COCO; lượt kiểm 2 cho 17 ảnh (12 ảnh đúng và 5 ca biên ghi sai); phụ trách mục *Dữ liệu và quyền sử dụng* và *Phân tích lỗi* | Giải thích nguồn và giấy phép dữ liệu, cách tính precision@K từ `evidence/selected.csv`; giải thích ca sai `coco-260925` (CLIP chọn ảnh mèo trên capo vì xử lý câu như "túi từ") và ca sai `coco-407083` (quy tắc không gian nhầm người ngồi trong xe) |

**Sử dụng trợ lý AI.** Nhóm dùng Claude để viết notebook, làm lượt kiểm 1 (kiểm mù) và soạn nháp báo cáo. Các thành viên đã chạy notebook, rà lại kết quả kiểm và chịu trách nhiệm về nội dung nộp.

**Thử thách bổ sung.**
- Chạy baseline nhiều lần (seed 17, 18).
- Thêm phương pháp: quy tắc không gian; lọc metadata rồi xếp bằng CLIP.
- Bỏ từng thành phần: CLIP 1 câu so với 3 câu.
- Báo thêm kết quả theo quy tắc chặt.

Minh chứng nằm trong `evidence/extra_methods.csv` và `evidence/results_summary.csv`.
