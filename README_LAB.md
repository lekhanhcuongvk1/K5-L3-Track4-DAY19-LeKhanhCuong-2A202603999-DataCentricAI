# Lab 19 — Sửa dữ liệu trước khi đổi mô hình (Track 4 · Data-Centric AI & Data Pipelines)

[![Mở bản phát hành trên Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VinUni-AI20k/Track04-Day19-data-centric-ai/blob/main/lab_day19_student.ipynb)

> Drone giám sát giao lộ phát hiện người, xe hai bánh và xe khác. Điểm phát hiện trung bình (`mAP50`) trên tập kiểm định (`val`) có vẻ đủ để triển khai, nhưng drone bỏ sót người vào ban đêm.
> Bạn có **120 phút và 60 suất gán nhãn** để sửa dữ liệu và đo lại khả năng phát hiện người trong ảnh tối.

Trong lab, bạn dùng cùng mô hình để so kết quả trước và sau khi bổ sung ảnh từ kho chưa gán nhãn (`pool`). `mAP50` đo chất lượng phát hiện trung bình qua các lớp ở ngưỡng hộp chồng khớp (IoU) 0,50. Recall người là tỷ lệ người có nhãn mà mô hình phát hiện đúng.

```
D19-thô ─▶ chẩn đoán theo lát cắt (Phần 1) ─▶ bản trùng + phiên chồng tập (2) ─▶ kiểm nhãn theo lô (3)
        ─▶ lật / làm tối đúng cách, cổng nguồn (4) ─▶ chọn khung pool trong ngân sách (5)
        ─▶ khoá giao thức, train A/B, khoảng tin cậy theo phiên (6) ─▶ manifest dựng lại được (7)
```

Toàn bộ lab nằm trong **một notebook**: [`lab_day19_student.ipynb`](lab_day19_student.ipynb). Không cần API key. Notebook tự
tải **VisDrone2019-DET** bản chính thức (train + val, khoảng 1,6 GB, từ GitHub release của Ultralytics) rồi dựng lại đúng bộ
**D19-thô** — gồm cả các lỗi mà "nhóm trước" để lại. Ai chạy cũng ra cùng một bộ dữ liệu.

---

## Bắt đầu nhanh

Bạn có thể chạy cùng một notebook trên **Google Colab** hoặc **Kaggle**. Nếu dùng Kaggle hoặc chạy thử trên Windows, xem [hướng dẫn Kaggle và Windows](GUIDE_KAGGLE_WINDOWS.md).

### Google Colab

1. Mở bản phát hành trên Colab, rồi chọn **File → Save a copy in Drive**.
2. Chọn GPU trong **Runtime → Change runtime type**. Ưu tiên T4 nếu có.
3. Chạy 5 ô của **Phần 0**. Ô 0.3 tải và dựng dữ liệu (3–5 phút), ô 0.4 train mô hình của nhóm trước (khoảng 4 phút).
   Trong lúc chờ, đọc trước Phần 1.
4. Làm từ Phần 1 đến Phần 7 theo thứ tự. Phần sau dùng kết quả của phần trước.

**Duyệt bản local.** Nút Colab ở đầu README mở notebook từ nhánh `main`. Để chạy một bản đang sửa, chọn **File → Upload notebook** trong Colab và tải lên [tệp notebook của bản đang duyệt](lab_day19_student.ipynb) từ máy.

Notebook cố định `ultralytics==8.4.171` và `yolo26n.pt` (giống Lab 18). Không có GPU thì notebook chạy thử với 3 epoch. Bản nộp cần GPU CUDA, 15 epoch và `imgsz=640`.

---

## Lộ trình 120 phút

| Phần | Việc cần làm | Phút |
|---|---|---:|
| 0 · Chuẩn bị | Tải VisDrone, dựng D19-thô, niêm phong test và train M0 | 10 |
| 1 · Chẩn đoán | Đo M0 trên val thô, test toàn bộ, test sáng và test tối | 15 |
| 2 · Rò rỉ | Tìm ảnh trùng và chia lại dữ liệu theo lần quay | 20 |
| 3 · Nhãn | Xem lỗi theo lô và quyết định sửa, gán lại hoặc cách ly | 20 |
| 4 · Tăng cường | Lật ảnh và hộp, làm tối ảnh, kiểm nguồn ảnh vào test | 10 |
| 5 · Chọn khung | So hai cách chọn ảnh và gửi gán nhãn trong ngân sách còn lại | 20 |
| 6 · A/B | Khóa ngưỡng đánh giá, train A và B rồi so kết quả | 20 |
| 7 · Phiên bản | Xuất manifest và kiểm ảnh, nhãn đã lưu trên đĩa | 5 |

---

## Cách làm việc với notebook

| Ký hiệu | Ý nghĩa |
|---|---|
| 🔮 **Dự đoán** | Ghi dự đoán *trước khi* chạy ô. Không chấm điểm. |
| 🧩 **TODO** | Điền code vào chỗ có `...` (mỗi chỗ một dòng). Chạy ô là có phản hồi ✅ / ❌. |
| 💡 **Gợi ý** | Bấm để mở. Kẹt quá 3 phút thì mở. |
| 🚦 **Chốt** | Ô `gate(...)` kiểm các hàm cần cho bước tiếp theo. Nếu còn hàm chưa đạt, notebook dừng ở ô này. |
| 🛟 **Phao** | Giữ nguyên mã phần trong ô `gate(...)` đang báo lỗi và thêm `lifeline=True`. Ví dụ `gate("2A", lifeline=True)`. Hàm mượn phao được 0 điểm. Khi làm xong, chạy lại ô TODO. |
| 📝 **Biên bản** | Mỗi quyết định sửa dữ liệu thành một dòng trong `BIEN_BAN` (đối tượng · trước · bằng chứng · hành động · kiểm sau). |
| ❓ **Câu hỏi** | Q1–Q10, trả lời 2–5 câu, **dẫn số liệu của chính bạn**. |
| ⭐ | Nâng cao, có điểm bonus. |

**Ba luật của lab:** test niêm phong (mọi phép đo kiểm lại `TEST_SHA`) · ngân sách 60 suất dùng chung cho gán lại và gán mới ·
A và B chỉ khác dữ liệu train.

---

## Hướng dẫn từng phần

Dữ liệu được dựng tất định: **số khung, số phiên, số bản trùng và số lỗi giống nhau ở mọi máy**. Số đo mAP/recall lệch đôi chút giữa các máy.

### Phần 0 — Setup (10')
Bạn đã sẵn sàng khi thấy `device = cuda`, bảng **D19-thô** (kho 827 khung có nhãn · pool 269 khung chưa gán · test niêm phong 234 khung / 24 phiên), dòng `🔒 TEST_SHA = …` và `✓ M0_nhom_truoc: train xong`.

### Phần 1 — Chẩn đoán (15')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `do_sang` (2 chỗ) | `✅ do_sang đạt`, `✅ Phần 1 xong`. |
| Đọc bảng khung/phiên theo ánh sáng | So tỷ lệ khung tối (`ty_le_khung_%`) và số phiên có ít nhất một khung tối (`so_phien_co_khung`) giữa train thô, pool và test. Một phiên có thể xuất hiện ở cả dòng sáng và tối. Phần 2 và 5 phân loại mỗi phiên theo trung vị độ sáng của các khung trong phiên. |
| Đo M0 bốn cách. Trả lời **Q1**. | Ghi bốn giá trị mAP50 từ lần chạy của bạn. Tách recall chung và recall người theo lát sáng/tối, kèm số khung, số người và số phiên có người. Xem thêm số khung tối theo từng phiên. |

### Phần 2 — Rò rỉ (20')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `dhash` (2 chỗ), `phien_chong` (2 chỗ), `chia_theo_phien` (2 chỗ) | Kiểm `✅ Phần 2A xong` trước khi tìm ảnh trùng và `✅ Phần 2 xong` trước khi chia lại dữ liệu. |
| Chạy ô tìm bản trùng | Ít nhất 6 nhóm trùng SHA-256 (cùng phiên, cùng `t`, một bản ở train một bản ở val) và 2 cặp gần trùng do nhập lại nằm dưới tên phiên `PX001`, `PX002`. dHash cũng có thể báo các cặp ảnh giống nhau của VisDrone. |
| Chạy ô sửa chia tập. Trả lời **Q2**, **Q3**. | Ba dòng `phiên chồng tập`: thô > 0, chỉ bỏ bản trùng vẫn > 0, chia lại theo phiên = 0; bảng "Sau khi sửa" có phiên tối ở cả train lẫn val. |

### Phần 3 — Nhãn (20')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `kiem_hinh_hoc` (2 chỗ), `cat_vao_anh` (2 chỗ) | Hai dòng ✅ và `✅ Phần 3 xong`. |
| Đọc ba bảng theo lô và kiểm ảnh | Tìm hộp tràn biên, phân bố lớp bất thường và dự đoán của M0 chưa khớp với nhãn. Dùng các hộp nét đứt để kiểm tra trường hợp nghi bỏ sót. |
| Điền `QUYET_DINH` + `LY_DO` cho mọi lô có lỗi. Trả lời **Q4**, **Q5**. | Xem số khung sau khi bỏ trùng và số suất cần để gán lại cả lô. Xem biên bản và số lỗi hình học còn lại. Chạy lại ô 3B để sửa lý do sẽ dùng lại nhãn đã nhận. |

### Phần 4 — Tăng cường (10')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `lat_ngang_yolo` (1 chỗ) | `✅ lat_ngang_yolo đạt`; hình giữa có hộp bám đúng vật sau khi lật; hình phải tối hẳn (độ sáng dưới 70). |
| Chạy ô cổng nguồn. Xem hai ảnh tối ở cuối ô và trả lời **Q6**. | Dòng `⛔ Cổng nguồn chặn: [('A0001', 'test', 'aug')]` và `train nhận aug có cha: True`. |

### Phần 5 — Chọn khung (20')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `chon_ket_hop` (2 chỗ) | `✅ chon_ket_hop đạt`. |
| So hai hàng chờ. Kiểm danh sách và số suất ở ô xem trước rồi chạy ô chốt. Trả lời **Q7**. | So số phiên, số khung M0 không đề xuất người và số khung tối đa mỗi phiên. Cột `khung_thuoc_phien_toi` đếm các khung từ phiên được phân loại là tối. Nếu còn 0 suất, ghi nhận pool rỗng và giải thích ảnh hưởng đến A/B. |

### Phần 6 — A/B (20')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `TIEU_CHI_DAT` **trước** khi train | Ghi ngưỡng số cho recall người trên lát tối và một chỉ số bảo vệ như mAP50 toàn tập. Kiểm dòng `🔒 Giao thức đã khóa`. |
| Chạy ô 6B để train A và B. Trong lúc chờ, đọc 6C và soạn `bootstrap_phien` | Sau khi 6B chạy xong, chạy 6C và kiểm dòng `✅ bootstrap_phien đạt`. |
| Chạy ô 6D. Sau khi có bảng, trả lời **Q8** và **Q9**. | Bảng M0/A/B dùng cùng test. Đối chiếu recall người trên lát tối, số người, số phiên có người và khoảng tin cậy 95 % với ngưỡng đã khóa. |

### Phần 7 — Phiên bản (5')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `bam_noi_dung` (1 chỗ), chạy ô manifest. Trả lời **Q10**. | Hai mã băm ở `Dựng lại từ đĩa` và `manifest` phải giống nhau. |

Ô `final_report()` tự kiểm hiện vật trước khi đóng gói. Phao được ghi riêng trong JSON. Coach chấm nội dung bằng notebook, hai JSON và rubric.

---

## Chấm điểm và nộp bài

Xem [rubric](rubric.md) (100 điểm lõi + tối đa 10 điểm bonus) và [quy cách nộp](SUBMISSION.md).
Mẫu tên repo dùng mã `L3`. Xem thông báo LMS hoặc Key Coach về hình thức cá nhân hay nhóm, tên repo, quyền truy cập và hạn nộp theo giờ Việt Nam (GMT+7).

Chạy lại notebook trên GPU CUDA và chờ ô cuối báo đã tạo ZIP. Làm theo [các bước tải và kiểm tệp trước khi nộp](SUBMISSION.md#tải-và-kiểm-tệp-trước-khi-nộp).

---

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| `⚠️ Không thấy GPU` | Bật GPU trong runtime Colab hoặc trong cài đặt Kaggle, rồi chạy lại từ Phần 0. Xem [cách kiểm GPU và lỗi Windows](GUIDE_KAGGLE_WINDOWS.md). |
| Ô 0.3 bị ngắt khi tải, giải nén hoặc dựng dữ liệu | Chạy lại ô 0.3. Notebook dùng lại ZIP đã tải và giải nén lại nếu thư mục còn thiếu tệp. |
| `⛔ Phần 2 chưa xong: …` | Ô chốt, không phải lỗi hệ thống. Đọc dòng ❌ phía trên, mở 💡. Hết giờ thì dùng phao. |
| `⛔ Danh sách cần … suất, chỉ còn …` | Giảm số ID trong `DE_XUAT_POOL`. Chạy lại ô xem trước để kiểm số suất trước khi chốt. |
| Muốn gửi lại danh sách khác ở Phần 5 | Danh sách đã gửi là quyết định cuối của phiên. Muốn chọn lại, chạy từ đầu bằng **Restart session and run all** trên Colab hoặc **Save & Run All** trên Kaggle. |
| Ô 0.3 báo D19-thô thiếu dữ liệu hoặc test lệch niêm phong | Đổi tên thư mục `d19/` thành `d19-cu/` và giữ hai ZIP trong `visdrone_goc/`. Chạy lại từ Phần 0 để dựng đủ dữ liệu và niêm phong test. |
| `⛔ Test đã bị thay đổi` khi đo | Khởi động lại phiên chạy, đổi tên `d19/` thành `d19-cu/` và chạy lại từ Phần 0. |
| `⛔ GIAO_THUC đã bị sửa sau khi khoá` | Đừng sửa `GIAO_THUC` sau ô 6A. Muốn đổi luật "đạt" thì phải làm lại từ ô 6A **và** train lại. |
| Phiên chạy bị ngắt lúc train | Kết nối lại và chạy lại notebook. Nếu phiên còn dữ liệu, notebook dùng lại checkpoint hoàn tất khi dữ liệu và cấu hình khớp. |

---

## Dữ liệu và giấy phép

VisDrone2019-DET do nhóm AISKYEYE (Đại học Thiên Tân) công bố cho nghiên cứu học thuật. Xem [nguồn bộ dữ liệu](https://github.com/VisDrone/VisDrone-Dataset) và [điều khoản sử dụng](https://aiskyeye.com/data-protection/).
Lab gộp 10 lớp VisDrone thành 3 lớp (`nguoi` = pedestrian + people · `xe_2_banh` = bicycle + motor · `xe_khac` = car, van,
truck, tricycle, awning-tricycle, bus), bỏ vùng "ignored" và lớp "others", thu nhỏ ảnh về cạnh dài 960 px.
Các lỗi của D19-thô (chia theo khung, bản trùng, ba lô nhãn lỗi) là **kịch bản dựng có chủ đích** trên nền nhãn gốc của VisDrone.

---

## Bài tập về nhà (chọn 1, có điểm bonus)

1. **Tách rò rỉ khỏi khác miền (Q3).** Train thêm một mô hình trên bản chia theo khung *nhưng* nhãn đã sửa, đo cả hai mô hình trên
   cùng test niêm phong và cùng val theo phiên. Viết một đoạn: bao nhiêu phần khoảng cách val–test là do rò rỉ?
2. **Hàng chờ khác.** Thay `bat_dinh` bằng một tín hiệu không phụ thuộc vào hộp dự đoán (độ sáng, giờ, trigger sự kiện) và so độ phủ
   phiên tối với chính sách K ở cùng ngân sách.
3. **Công cụ thật.** Chạy FiftyOne Brain *leaky splits* trên `d19/ban/tho` và so danh sách nó tìm được với kết quả Phần 2.

## Góp ý bài lab (30 giây)

Mở [form góp ý K5](https://docs.google.com/forms/d/e/1FAIpQLSd8Mh7YkGEn-hnaePgbli4KqJ8-rkzCrFOIjr3YyCcrDs1UHA/viewform), chọn **Track 4** và **L3 · Day19**.
