# 4 · Case study 2 — Optum algorithm racial bias

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Optum (thuộc UnitedHealth Group) · thuật toán dự đoán nhu cầu chăm sóc sức khỏe để phân bổ bệnh nhân vào chương trình quản lý bệnh mạn tính |
| 2. Thời gian, địa điểm / bối cảnh | Thuật toán được sử dụng rộng rãi tại các bệnh viện và tổ chức bảo hiểm y tế ở Mỹ. Nghiên cứu phát hiện thiên lệch được công bố tháng 10/2019. |
| 3. AI được dùng để làm gì | Dự đoán mức rủi ro sức khỏe của bệnh nhân để xác định ai cần được đưa vào chương trình chăm sóc bổ sung (high-risk care management programs). |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Thuật toán sử dụng chi phí y tế (health care costs) làm biến đại diện cho nhu cầu sức khỏe. Do bất bình đẳng trong tiếp cận y tế, bệnh nhân da đen có chi phí y tế thấp hơn dù bệnh nặng hơn, khiến thuật toán đánh giá thấp nhu cầu chăm sóc của họ. |
| 5. Số liệu có nguồn | Tại cùng mức điểm rủi ro, bệnh nhân da đen có tình trạng bệnh nặng hơn đáng kể so với bệnh nhân da trắng [1]. Nếu sửa thiên lệch, tỷ lệ bệnh nhân da đen được nhận chăm sóc bổ sung sẽ tăng từ 17,7% lên 46,5% [1]. |
| 6. Nguồn | [1] Obermeyer Z., Powers B., Vogeli C., Mullainathan S. · "Dissecting racial bias in an algorithm used to manage the health of populations" · Science · Vol 366, Issue 6464, pp. 447–453 · 25/10/2019 · https://www.science.org/doi/10.1126/science.aax2342 |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo nghiên cứu trên Science): thuật toán có thiên lệch chủng tộc, bệnh nhân da đen cần bệnh nặng hơn bệnh nhân da trắng để được cùng mức điểm rủi ro; nguyên nhân là thuật toán dùng chi phí y tế làm proxy cho nhu cầu sức khỏe. **Nhận định của tôi:** Sử dụng chi phí y tế làm biến đại diện cho sức khỏe là lựa chọn thiết kế phổ biến vì dữ liệu chi phí dễ thu thập, nhưng nó mã hóa bất bình đẳng lịch sử vào thuật toán; đây là suy luận, không phải kết luận trong bài báo. **Chưa có bằng chứng:** Số bệnh nhân da đen cụ thể bị từ chối chăm sóc bổ sung do thuật toán; nghiên cứu ước tính tỷ lệ nhưng không nêu số ca cá nhân. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc thuật toán chấm điểm rủi ro cho bệnh nhân và hệ thống quyết định ai được đưa vào chương trình chăm sóc bổ sung |
| 2. Stakeholder bị ảnh hưởng | Bệnh nhân da đen (bị đánh giá thấp nhu cầu chăm sóc, không được nhận chăm sóc bổ sung dù bệnh nặng); bệnh nhân da trắng (được ưu tiên quá mức so với nhu cầu thật); bác sĩ và nhân viên y tế (dựa vào điểm rủi ro sai lệch); tổ chức bảo hiểm và bệnh viện (phân bổ nguồn lực không công bằng) |
| 3. Failure mode | Thiên lệch (bias / fairness) — có căn cứ: nghiên cứu trên Science chứng minh thuật toán phân biệt chủng tộc do dùng chi phí y tế làm proxy [1] |
| 4. Layer bắt đầu lỗi | Dữ liệu và thiết kế model (có căn cứ trong nghiên cứu: Obermeyer et al. xác định nguyên nhân là việc chọn biến mục tiêu — chi phí y tế thay vì tình trạng sức khỏe thực tế [1]) |
| 5. Harm xảy ra là gì? | Bệnh nhân da đen: bị đánh giá sai nhu cầu sức khỏe, không được nhận chăm sóc bổ sung dù bệnh nặng hơn (đã xảy ra; nghiên cứu xác nhận ở cùng mức điểm rủi ro, bệnh nhân da đen bệnh nặng hơn). Bệnh nhân da trắng: nhận nguồn lực nhiều hơn nhu cầu thật (đã xảy ra). Hệ thống y tế: phân bổ nguồn lực không công bằng, khoét sâu bất bình đẳng y tế (đã xảy ra). |
| 6. Harm lens | Opportunity loss · Dignity loss |
| 7. Severity | Cao: nghiên cứu cho thấy tại cùng mức điểm rủi ro, bệnh nhân da đen bệnh nặng hơn đáng kể; nếu sửa thiên lệch, tỷ lệ bệnh nhân da đen nhận chăm sóc bổ sung tăng từ 17,7% lên 46,5% [1] |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Nghiên cứu xác nhận rõ thiên lệch (Severity cao), nhưng không công bố tổng số bệnh nhân cụ thể bị ảnh hưởng, xác suất xảy ra thiên lệch cho từng ca, hay tần suất thuật toán chạy sai. Con số 17,7% → 46,5% cho thấy ảnh hưởng lớn nhưng là ước tính tỷ lệ trên nhóm mẫu, không phải số bệnh nhân tuyệt đối toàn hệ thống. |
