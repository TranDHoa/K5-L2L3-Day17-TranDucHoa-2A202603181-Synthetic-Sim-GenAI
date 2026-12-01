# Ảnh sinh bằng AI

- **Model / công cụ:**
  - Google Gemini: Sinh ảnh giao thông Việt Nam.
  - ChatGPT: Hỗ trợ xây dựng prompt, phân tích và kiểm tra chất lượng ảnh (QC).

- **Prompt (ghi các prompt đã dùng):**

  **G1 – Trẻ em xuất hiện sau xe buýt:**

  `Generate a photorealistic 16:9 automotive dashcam photograph of a Vietnamese residential street. A child is partially obscured by a parked city bus. Include realistic traffic, natural human anatomy, accurate vehicle geometry and authentic Vietnamese urban architecture. No bounding boxes.`

  **G2 – Người đi bộ qua đường trong đêm mưa:**

  `Generate a photorealistic 16:9 automotive dashcam photograph of a Vietnamese street at night during heavy rain. Include pedestrians crossing the road, passenger cars, buses, wet asphalt, headlight reflections and reduced visibility.`

  **G3 – Ngõ hẹp ban ngày:**

  `Generate a photorealistic 16:9 automotive dashcam photograph inside a narrow Vietnamese residential alley during daytime. Multiple pedestrians walk between parked passenger cars and vans. Include partially occluded people, realistic buildings and road geometry.`

  **G4 – Sương mù và ngược sáng:**

  `Generate a photorealistic 16:9 automotive dashcam photograph of a Vietnamese urban road in dense fog or strong backlighting. Include buses, passenger cars and pedestrians at different distances, reduced contrast and limited visibility.`

  **G5 – Giao thông giờ cao điểm:**

  `Generate a photorealistic 16:9 automotive dashcam photograph of a crowded Vietnamese city street at rush hour. Include buses, passenger cars, trucks, motorcycles with riders and pedestrians at different distances. Multiple partially occluded objects, realistic traffic behavior, accurate vehicle geometry, natural human anatomy and authentic Vietnamese urban environment.`

  Các prompt được thay đổi về vị trí đối tượng, khoảng cách, mật độ giao thông, ánh sáng và mức độ che khuất để tăng tính đa dạng của dữ liệu.

- **Số ảnh sinh ra:** 30 ảnh Gemini được đưa vào QC.

- **Số ảnh giữ lại:** 24 ảnh (80%).

  | Nhóm | Số ảnh sinh | Giữ lại | Không chọn |
  |---|---:|---:|---:|
  | G1 – Trẻ em xuất hiện sau xe buýt | 6 | 4 | 2 |
  | G2 – Đêm mưa | 6 | 5 | 1 |
  | G3 – Ngõ hẹp | 7 | 5 | 2 |
  | G4 – Sương mù, ngược sáng | 6 | 5 | 1 |
  | G5 – Giờ cao điểm | 5 | 5 | 0 |
  | **Tổng** | **30** | **24** | **6** |

- **Lỗi thường gặp ở ảnh AI:**
  - Một số ảnh trùng lặp hoặc có bố cục quá giống nhau.
  - Chữ trên biển hiệu và biển số xe thiếu chính xác.
  - Một số chi tiết hình học của người và phương tiện chưa tự nhiên.
  - Góc nhìn camera ở một số ảnh giao thông đông đúc hơi cao.
  - Mức độ che khuất của trẻ em bởi xe buýt chưa đa dạng.
  - Khó kiểm soát chính xác số lượng, vị trí và kích thước đối tượng.
  - Có watermark của công cụ sinh ảnh.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**

  | Tiêu chí | Ảnh AI (Gemini) | Ảnh CARLA |
  |---|---|---|
  | Tính chân thực | Gần với giao thông Việt Nam | Mang đặc trưng đồ họa mô phỏng |
  | Đa dạng bối cảnh | Cao, dễ thay đổi bằng prompt | Phụ thuộc bản đồ và cấu hình |
  | Điều kiện thời tiết | Mưa, sương mù và ngược sáng thể hiện rõ | Kiểm soát được bằng tham số |
  | Tính vật lý | Có thể xuất hiện chi tiết bất hợp lý | Có hệ thống mô phỏng vật lý |
  | Gán nhãn | Cần gán nhãn thủ công | Có ground truth tự động |
  | Khả năng tái lập | Khó tái tạo chính xác ảnh | Có thể tái lập theo cấu hình và seed |
  | Kiểm soát kịch bản | Phụ thuộc khả năng hiểu prompt | Kiểm soát tốt vị trí và thông số đối tượng |

  **Kết luận:** Ảnh Gemini giúp bổ sung tính chân thực, đa dạng bối cảnh giao thông Việt Nam và các tình huống khó còn thiếu trong bộ dữ liệu CARLA. Tuy nhiên, ảnh AI khó kiểm soát chính xác tính vật lý và không có nhãn tự động. Vì vậy, cần thực hiện QC và gán nhãn thủ công trước khi sử dụng cho bài toán ADAS. Kết hợp hai nguồn dữ liệu giúp tăng độ bao phủ kịch bản.

## Quy trình gán nhãn ảnh AI

- **Công cụ:** YOLO26m và CVAT.
- **Phương pháp:** Sử dụng mô hình YOLO pretrained để tự động sinh bounding box, sau đó import nhãn vào CVAT và review thủ công toàn bộ 24 ảnh.
- **Danh mục nhãn:** `person`, `car`, `bus`.
- **Kiểm soát chất lượng:** Kiểm tra class, bổ sung các đối tượng bị bỏ sót, loại bỏ nhãn sai và điều chỉnh bounding box.
- **Định dạng xuất:** CVAT for images 1.1 (XML).
- **File kết quả:** `ai_images/boxes.xml`.

### Thống kê kết quả gán nhãn

| Class | Số bounding box | Tỷ lệ |
|---|---:|---:|
| person | 390 | 66,67% |
| car | 159 | 27,18% |
| bus | 36 | 6,15% |
| **Tổng** | **585** | **100%** |

- Số ảnh đã gán nhãn và review: 24/24.
- Số ảnh không có nhãn: 0.
- Trung bình số bounding box trên mỗi ảnh: 24,38.
- Số box được đánh dấu occluded tại lần kiểm tra hiện tại: 0.
- Kiểm tra tương thích XML bằng `scripts/label_ai.py --resume ai_images/boxes.xml`: PASS.

### Nhận xét

Việc kết hợp auto-label bằng YOLO và review thủ công trên CVAT giúp giảm khối lượng công việc gán nhãn từ đầu. Bộ dữ liệu cuối cùng gồm 24 ảnh Gemini với 585 bounding box, bao phủ đầy đủ năm nhóm kịch bản G1–G5. Class person chiếm tỷ lệ cao nhất do nhiều ảnh có mật độ người đi bộ và người đi xe máy lớn.

Cần chú ý kiểm tra thuộc tính occluded đối với các đối tượng bị che khuất, đặc biệt trong những cảnh ngõ hẹp và giao thông đông đúc.