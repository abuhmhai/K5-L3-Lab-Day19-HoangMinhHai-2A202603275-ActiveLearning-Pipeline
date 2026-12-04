# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (COCO). Mỗi vòng train lại từ cùng weight, 50 epoch, ảnh 640 px và `freeze=23`.
- **Bộ test:** 30 ảnh từ R04, R05 và R06; 87 box `car`, 9 `truck`, 9 `pedestrian`. Không dùng ảnh test để train. SHA-256 của bản dùng để đo: `cd8800ebc69a9973f86d153e57605f7627aed6a7973cc9b5e6635a87eba01d4b`.
- **Vòng 0:** chọn 20 ảnh từ nhiều đoạn ghi bằng seed 42. Các ảnh trong cùng đoạn ghi phải cách nhau ít nhất ba giây.
- **Quy ước:** box ôm phần nhìn thấy. Pickup thùng tiêu chuẩn xếp `car`. Bản dùng để đo bỏ hai box cao 15 px ở `d19_068.jpg` và `d19_145.jpg` trước khi khóa test; XML gốc được giữ nguyên.

## 2. Kết quả từng phase

Bảng lấy từ `tools/al.py summary` của lượt chạy lại. AP50 tính ở IoU 0,50; Precision, Recall và F1 tính ở ngưỡng độ tin cậy 0,25. Cả bốn pha dùng cùng một bộ đánh giá.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.681 | 0.812 | 0.743 | 0.776 | 0.861 | 0.306 | 0.876 |
| round0 | 20 | 0.744 | 0.856 | 0.790 | 0.822 | 0.925 | 0.552 | 0.756 |
| round1 | 35 | 0.702 | 0.784 | 0.762 | 0.773 | 0.871 | 0.377 | 0.857 |
| round2 | 50 | 0.727 | 0.771 | 0.800 | 0.785 | 0.853 | 0.482 | 0.845 |

## 3. Từng vòng active learning

| Vòng | Ảnh duyệt thủ công / ảnh được chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | Ảnh có điểm bất định cao |
|---|---:|---|---|
| round1 | 0/15 thủ công; 15 ảnh xử lý tự động | 15 / 41 / 4 / 21 / 8 | `d19_286.jpg`: điểm bất định 0.8940, 5 box ở ngưỡng 0,05 |
| round2 | 0/15 thủ công; 15 ảnh xử lý tự động | 15 / 21 / 6 / 8 / 5 | `d19_129.jpg`: điểm bất định 0.8346, 11 box ở ngưỡng 0,05 |

Thống kê box là chênh lệch giữa gợi ý của model vòng trước và nhãn tạo tự động bằng YOLO26m, không phải thao tác chỉnh nhãn của người học.

## 4. Phân tích

- **mAP50:** baseline 68,1%; vòng 0 74,4%; vòng 1 70,2%; vòng 2 72,7%. Pha đạt mAP50 cao nhất là `round0`. Thêm ảnh không bảo đảm mAP tăng qua mọi vòng.
- **AP50 theo lớp, từ baseline đến vòng 2:** `truck` có mức thay đổi tốt nhất; `pedestrian` có mức thay đổi thấp nhất.
- `car`: 86,1% → 85,3% (-0.8 điểm phần trăm).
- `truck`: 30,6% → 48,2% (+17.6 điểm phần trăm).
- `pedestrian`: 87,6% → 84,5% (-3.1 điểm phần trăm).
- **Bỏ sót:** `d19_037.jpg`, nhãn `car`: không có dự đoán cùng lớp đạt IoU 0,50 ở ngưỡng 0,25. Có thể model nhầm lớp hoặc bỏ qua vì độ tin cậy thấp.
- **Nhận nhầm:** `d19_184.jpg`: dự đoán `truck` (confidence 0.94), chồng lên nhãn `car` với IoU 0.96. Sai lớp dù định vị gần đúng.
- **Cách chọn ảnh:** vòng 0 trải theo đoạn ghi. Vòng sau ưu tiên ảnh model dự đoán kém chắc chắn và tránh các frame gần trùng. Chưa thể tách tác động của cách chọn ảnh khỏi số ảnh tăng thêm và chất lượng nhãn tự động.

## 5. Giới hạn

- 30 ảnh từ ba đoạn ghi chưa đại diện cho mọi điều kiện giao thông. Với 9 box mỗi lớp hiếm, một vài ca sai có thể ảnh hưởng mạnh đến AP50.
- Dừng ở vòng 2. Nếu có thêm thời gian, ưu tiên soát nhãn thủ công và chạy lại bằng bộ test được chốt độc lập trước khi xem điểm. Không sửa nhãn test đã khóa để tăng điểm sau khi đo.
