# 3 · Case study 1 — IBM Watson for Oncology

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | IBM · Watson for Oncology (hệ thống hỗ trợ ra quyết định điều trị ung thư) |
| 2. Thời gian, địa điểm / bối cảnh | Phát triển từ 2013, triển khai tại nhiều bệnh viện trên thế giới (Mỹ, Hàn Quốc, Ấn Độ, Trung Quốc). Vấn đề được phát hiện và công bố năm 2018. |
| 3. AI được dùng để làm gì | Phân tích hồ sơ bệnh nhân ung thư và đưa ra gợi ý phác đồ điều trị cho bác sĩ, xếp hạng các lựa chọn điều trị theo mức độ phù hợp. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Tài liệu nội bộ IBM cho thấy Watson đưa ra gợi ý điều trị "unsafe and incorrect" (không an toàn và không chính xác). Hệ thống được huấn luyện trên các ca bệnh giả định (synthetic cases) thay vì dữ liệu bệnh nhân thật, và gợi ý dựa trên ý kiến của một số ít bác sĩ chuyên khoa tại Memorial Sloan Kettering chứ không dựa trên hướng dẫn điều trị hoặc bằng chứng lâm sàng. |
| 5. Số liệu có nguồn | Gợi ý điều trị của Watson dựa trên các ca bệnh giả định (synthetic cases) thay vì dữ liệu bệnh nhân thật [1]. Nghiên cứu tại Gachon University Gil Medical Center (Hàn Quốc) trên 65 bệnh nhân ung thư dạ dày giai đoạn tiến triển cho thấy tỷ lệ đồng thuận giữa Watson và hội đồng bác sĩ chỉ đạt 41,5% (27/65) ở mức "recommended" [2]. |
| 6. Nguồn | [1] "IBM's Watson supercomputer recommended 'unsafe and incorrect' cancer treatments, internal documents show" · STAT News · Casey Ross và Ike Swetlitz · 25/07/2018 · https://www.statnews.com/2018/07/25/ibm-watson-recommended-unsafe-incorrect-treatments/ [2] "Concordance Rate between Clinicians and Watson for Oncology among Patients with Advanced Gastric Cancer: Early, Real-World Experience in Korea" · Journal of Gastric Cancer · 2019 · https://pmc.ncbi.nlm.nih.gov/articles/PMC6377977 |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo tài liệu nội bộ IBM được STAT News trích dẫn): Watson đưa ra gợi ý điều trị không an toàn và không chính xác; hệ thống được huấn luyện trên ca bệnh giả định, không phải dữ liệu thật. **Nhận định của tôi:** Việc huấn luyện trên ca giả định thay vì dữ liệu thật khiến Watson không phản ánh được sự đa dạng của bệnh nhân thực tế, dẫn tới gợi ý không phù hợp với hoàn cảnh lâm sàng cụ thể; đây là suy luận dựa trên cách huấn luyện được mô tả trong nguồn. **Chưa có bằng chứng:** Không có bệnh nhân cụ thể nào được xác nhận tử vong do làm theo gợi ý của Watson; STAT News ghi nhận chưa có trường hợp tử vong nào được báo cáo. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc bác sĩ nhận gợi ý phác đồ điều trị từ Watson và cân nhắc áp dụng cho bệnh nhân |
| 2. Stakeholder bị ảnh hưởng | Bệnh nhân ung thư (người chịu hại trực tiếp nếu gợi ý sai); bác sĩ điều trị (bị dẫn sai bởi gợi ý AI); bệnh viện sử dụng Watson (rủi ro pháp lý và uy tín); IBM (mất uy tín sản phẩm) |
| 3. Failure mode | Over reliance (phụ thuộc quá mức) — có căn cứ: Watson đưa ra gợi ý dựa trên ý kiến của một số ít chuyên gia thay vì hướng dẫn điều trị hoặc bằng chứng lâm sàng, và hệ thống được huấn luyện trên ca giả định [1] |
| 4. Layer bắt đầu lỗi | Dữ liệu huấn luyện (giả thuyết, dựa trên mô tả của STAT News: hệ thống được huấn luyện trên synthetic cases thay vì dữ liệu bệnh nhân thật tại Memorial Sloan Kettering) |
| 5. Harm xảy ra là gì? | Bệnh nhân: có thể nhận phác đồ điều trị không an toàn hoặc không chính xác (nguy cơ; nguồn ghi nhận chưa có trường hợp tử vong). Bác sĩ: nhận gợi ý sai, có thể ảnh hưởng tới phán đoán lâm sàng (nguy cơ). Bệnh viện: chi phí mua hệ thống không hiệu quả, rủi ro pháp lý nếu áp dụng gợi ý sai (nguy cơ). IBM: mất uy tín, nhiều bệnh viện ngừng sử dụng Watson (đã xảy ra). |
| 6. Harm lens | Physical harm · Opportunity loss |
| 7. Severity | Cao: STAT News mô tả Watson đưa ra gợi ý "unsafe and incorrect" trong điều trị ung thư, chạm trực tiếp tới tính mạng bệnh nhân [1] |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Nguồn mô tả rõ Watson đưa gợi ý không an toàn, nhưng không công bố số bệnh nhân đã nhận gợi ý sai, tỷ lệ gợi ý sai trên tổng số ca, hay tần suất xảy ra lỗi. STAT News chỉ trích dẫn tài liệu nội bộ IBM mà không có số liệu thống kê cụ thể về quy mô ảnh hưởng. |
