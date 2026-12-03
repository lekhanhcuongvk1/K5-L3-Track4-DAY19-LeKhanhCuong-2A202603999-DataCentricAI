# Lab 19 — Sửa dữ liệu trước khi đổi mô hình

**Học viên:** Lê Khánh Cường
**MSSV:** 2A202603999
**Lớp:** K5 · L3 · Track 4 — Data-Centric AI & Data Pipelines

## Kết quả chính

Việc bổ sung 27 ảnh đã gán nhãn giúp recall người trong ảnh tối tăng từ **29,40% lên 29,87%**. Mức tăng **0,47 điểm phần trăm** thấp hơn mục tiêu 2 điểm phần trăm đã đặt trước khi huấn luyện. mAP50 toàn tập tăng từ **0,2967 lên 0,3036**, nên tiêu chí bảo vệ được đáp ứng, nhưng mô hình B **chưa đạt đồng thời cả hai tiêu chí**.

Đây là kết quả của một thí nghiệm có kiểm soát trên cùng test niêm phong. Kết quả chưa đủ để khẳng định dữ liệu bổ sung giúp cải thiện ổn định trong mọi điều kiện ban đêm.

## Bài toán và dữ liệu

Bài thực hành kiểm tra khả năng phát hiện người, xe hai bánh và xe khác từ ảnh drone. Điểm đánh giá chung có thể che khuất lỗi bỏ sót người ở một số điều kiện ánh sáng, vì vậy việc chẩn đoán được thực hiện theo cả lớp đối tượng và lát sáng/tối.

Dữ liệu nền là VisDrone2019-DET, được notebook chuyển thành bộ D19-thô với các lỗi chia tập và nhãn được dựng sẵn cho bài thực hành.

| Thành phần | Số khung | Số phiên |
|---|---:|---:|
| Kho có nhãn ban đầu | 827 | 73 |
| Pool chưa gán nhãn | 269 | 24 |
| Test niêm phong | 234 | 24 |

Khung tối được xác định bằng trung bình kênh V của ảnh HSV thu nhỏ về 160×90, với ngưỡng dưới 70. Khi chia tập và chọn pool, phiên được phân loại theo trung vị độ sáng. Hai cách đếm này phục vụ những mục đích khác nhau và không được thay thế cho nhau.

## Chẩn đoán mô hình ban đầu

| Phép đo M0 | mAP50 |
|---|---:|
| Val thô | 0,3051 |
| Test toàn bộ | 0,3056 |
| Test sáng | 0,3055 |
| Test tối | 0,3030 |

Recall người của M0 trên lát sáng là 18,95%, còn trên lát tối là 24,56%. Vì vậy, lần đo này chưa ủng hộ nhận định rằng recall người ban đêm thấp hơn ban ngày. Tuy nhiên, recall tối vẫn thấp và phản ánh tình trạng bỏ sót đáng kể ở ngưỡng đánh giá đã chọn.

Train thô chỉ có 22/656 khung tối, tương đương 3,4%, trong khi tỷ lệ này ở test là 17,9%. Ngoài thiếu độ phủ dữ liệu, nhãn không nhất quán và cách đánh giá gộp lớp cũng cần được xem xét. Test tối gồm 42 khung với 847 người thuộc 10 phiên có người; riêng P9953 và P9948 chiếm 22 khung, nên số ảnh không phản ánh đầy đủ số điều kiện ghi hình độc lập.

## Xử lý dữ liệu

### Bản trùng và rò rỉ giữa các tập

SHA-256 tìm được 6 nhóm trùng chính xác. dHash tìm thêm 4 cặp gần trùng khác SHA, trong đó có hai bản nhập lại mang mã phiên PX001/PX002. Các ứng viên dHash cần được phân biệt với những khung chỉ giống nhau về cảnh; khoảng cách băm nhỏ không tự chứng minh hai ảnh là cùng một bản sao.

Theo quy tắc xử lý của notebook, 10 khung được loại khỏi bản dẫn xuất. Số phiên chồng train/val vẫn là 58 sau khi chỉ bỏ trùng, rồi giảm về 0 khi chia lại theo phiên. Điều này cho thấy loại bản sao và ngăn rò rỉ theo lần quay là hai bước riêng biệt.

### Quyết định về nhãn

| Lô | Bằng chứng | Xử lý và đánh đổi |
|---|---|---|
| L03 | 91 khung, 6.694 hộp; tỷ lệ xe hai bánh bằng 0% | Cách ly cả lô, mất 91 khung nhưng tránh học nhãn sai lớp và không tiêu suất gán lại |
| L05 | 400 lỗi hộp tràn biên trên lô 140 khung | Cắt hộp về biên ảnh; kiểm lại còn 0 lỗi hình học |
| L07 | 40 dự đoán chưa khớp trên 33 khung; ảnh K0583/K0048 có đối tượng giống người chưa thấy nhãn đỏ tương ứng | Gán lại 33 khung, dùng 33 suất và giữ 2 phiên được phân loại tối |

Một số hộp nét đứt ở K0449/K0144 nằm quanh xe hoặc vùng khó xác định. Vì vậy, số dự đoán chưa khớp không được dùng làm số người thiếu nhãn. Gán lại L07 giúp rà soát nhãn trong các phiên đã có, không bổ sung phiên ghi hình mới.

### Chọn ảnh từ pool

27 suất còn lại được dùng cho chính sách kết hợp K: lấy một phần ngẫu nhiên từ toàn pool, sau đó ưu tiên bất định và giới hạn tối đa 4 khung mỗi phiên.

| Chính sách | Số khung | Số phiên | Phiên tối | Khung thuộc phiên tối | Khung không có đề xuất người |
|---|---:|---:|---:|---:|---:|
| H — Chỉ bất định | 27 | 11 | 3 | 6 | 0 |
| K — Kết hợp | 27 | 13 | 4 | 8 | 1 |

Khung không có đề xuất người trong danh sách K được trả về nhãn có 2 người. Đây là một ví dụ về điểm mù của cách chọn chỉ dựa trên bất định của các hộp đã được phát hiện. Tổng ngân sách sử dụng là **33 suất gán lại + 27 suất gán mới = 60 suất**.

## Thiết kế và kết quả A/B

Mô hình A dùng D19-v1 sau khi xử lý trùng, chia tập và nhãn. Mô hình B dùng cùng dữ liệu đó, bổ sung 27 khung pool vào train. Val được giữ nguyên.

Cả hai được huấn luyện từ YOLO26n với Ultralytics 8.4.171, CUDA, 15 epoch, imgsz=640, batch=16 và seed=0. Recall được đo tại conf=0,25 với IoU ghép hộp 0,50. Tiêu chí được khóa lúc **11:13:30 ngày 03/12/2026 (GMT+7)**, trước khi train A lúc **11:13:35**.

| Tiêu chí đã khóa | Kết quả | Đánh giá |
|---|---|---|
| Recall người tối tăng ít nhất 0,02 | B − A = 0,00472 | Chưa đạt |
| mAP50 toàn test giảm tối đa 0,01 | A − B = −0,00688, tức mAP tăng | Đạt |

| Chỉ số trên cùng test | A — D19-v1 | B — D19-v2 |
|---|---:|---:|
| mAP50 toàn test | 0,2967 | 0,3036 |
| mAP50 lát tối | 0,2956 | 0,3130 |
| Recall người lát tối | 29,40% | 29,87% |
| CI 95% recall người tối | 16,63%–40,89% | 16,79%–42,73% |
| FP người mỗi khung tối | 8,67 | 8,98 |

Khoảng tin cậy được bootstrap theo phiên, không theo khung. Hai khoảng còn rộng và là khoảng riêng cho từng mô hình, không phải khoảng tin cậy của chênh lệch. Việc chúng chồng nhau không thay thế cho một kiểm định chênh lệch hoặc chứng minh hai mô hình tương đương.

B vẫn bỏ sót khoảng 70,1% người ở lát tối tại ngưỡng đã chọn, trong khi FP người mỗi khung tối tăng nhẹ. Vì vậy, chưa có cơ sở xem kết quả này là đủ cho triển khai. So sánh M0 với A cũng không cô lập được tác động sửa nhãn, bởi nhiều thành phần dữ liệu đã thay đổi cùng lúc; phép A/B chỉ đo tác động của gói pool đã chọn trong lần thử này.

## Khả năng tái lập và giới hạn

D19-v2 gồm 599 khung train thuộc 62 phiên và 154 khung val thuộc 12 phiên. Manifest ghi lại danh sách khung, phiên bản cha, ngân sách và nhật ký quyết định. Băm nội dung dựng lại từ ảnh/nhãn trên đĩa khớp manifest trong output notebook.

| Thành phần truy vết | SHA-256 |
|---|---|
| Test niêm phong | `85e9b4cdf96ce75e9e0e6f5239948e64212eb5ab91a491a5a683ef5fd8235e60` |
| Giao thức A/B | `78aac9594f49ac45551915f1d85d8302345abc34277e6a61bfe4f4c8f4faa62b` |
| Nội dung D19-v2 | `579dbf17199cf5cec4933e8aced373a410941a8346e46c265c25134af052b7af` |

Output huấn luyện và đánh giá được giữ từ lượt chạy Colab. Phần thảo luận được cập nhật sau khi đọc kết quả và xem ảnh; việc cập nhật văn bản không thay đổi số đo, checkpoint, tập test hoặc tiêu chí đã khóa.

Hướng tiếp theo là thu thập thêm các phiên đêm độc lập có người, đa dạng về địa điểm và điều kiện chiếu sáng, đồng thời theo dõi cả recall lẫn FP. Ảnh làm tối nhân tạo chỉ mô phỏng một phần điều kiện ban đêm; thí nghiệm C chưa được thực hiện nên chưa có kết quả để kết luận khả năng thay thế dữ liệu đêm thật.

## Hồ sơ bài nộp

- [Notebook có mã nguồn, ảnh và output thực nghiệm](lab_day19_student.ipynb).
- [Kết quả, giao thức, câu trả lời Q1–Q10 và nhật ký](submission/ket_qua.json).
- [Manifest dữ liệu D19-v2](submission/manifest_D19-v2.json).

Tài liệu gốc của bài thực hành: [README lab](README_LAB.md), [rubric](rubric.md), [quy cách nộp](SUBMISSION.md) và [hướng dẫn môi trường](GUIDE_KAGGLE_WINDOWS.md). Phần nộp hiện tại bao gồm nội dung cốt lõi; chưa thực hiện các thí nghiệm bonus.
