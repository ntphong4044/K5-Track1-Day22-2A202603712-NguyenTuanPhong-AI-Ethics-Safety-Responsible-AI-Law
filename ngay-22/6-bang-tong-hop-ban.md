# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Làm một mình (không có nhóm bàn)
- Thành viên và ngành: Nguyễn Tuấn Phong — Y tế / symptom checker / health assistant

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế / health assistant (Nguyễn Tuấn Phong) | Cao — quyết định y tế ảnh hưởng trực tiếp tới tính mạng | Opportunity loss, Dignity loss — bệnh nhân mất cơ hội điều trị đúng hoặc bị phân biệt đối xử trong tiếp cận y tế (case IBM Watson, case Optum) | Dữ liệu huấn luyện (giả thuyết, case IBM Watson: synthetic cases) và thiết kế model (có căn cứ, case Optum: chọn sai biến mục tiêu) | Rất cao — bác sĩ phải review mọi gợi ý AI trước khi áp dụng, tại thời điểm đưa ra phác đồ điều trị |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Y tế là ngành high stakes cao nhất vì quyết định sai ảnh hưởng trực tiếp tới tính mạng và sức khỏe con người, hậu quả có thể không hồi phục. | Case IBM Watson for Oncology (Nguyễn Tuấn Phong — Y tế): Watson đưa gợi ý điều trị ung thư "unsafe and incorrect", chạm trực tiếp tới sinh mạng bệnh nhân. |
| Harm nào hay lặp lại? | Opportunity loss lặp lại ở cả hai case — bệnh nhân mất cơ hội nhận điều trị đúng hoặc chăm sóc bổ sung phù hợp. | Case IBM Watson (Nguyễn Tuấn Phong — Y tế): bệnh nhân có thể nhận phác đồ sai. Case Optum (Nguyễn Tuấn Phong — Y tế): bệnh nhân da đen bị từ chối chăm sóc bổ sung dù bệnh nặng hơn. |
| Layer nào hay bắt đầu lỗi? | Dữ liệu huấn luyện và thiết kế model — cả hai case đều có lỗi bắt đầu từ cách chọn dữ liệu hoặc biến mục tiêu, không phải từ UX hay Safety layer. | Case IBM Watson (Nguyễn Tuấn Phong — Y tế): huấn luyện trên synthetic cases thay vì dữ liệu thật. Case Optum (Nguyễn Tuấn Phong — Y tế): dùng chi phí y tế làm proxy cho nhu cầu sức khỏe. |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Y tế cần human-in-the-loop ở mức cao nhất vì hậu quả sai sót là tổn hại sức khỏe hoặc tử vong, không thể phục hồi. AI chỉ nên hỗ trợ, bác sĩ phải ra quyết định cuối cùng. | Case IBM Watson (Nguyễn Tuấn Phong — Y tế): nếu bác sĩ dựa hoàn toàn vào Watson, bệnh nhân có thể nhận phác đồ không an toàn. Case Optum (Nguyễn Tuấn Phong — Y tế): thuật toán tự động phân bổ chăm sóc không có review đủ, dẫn tới thiên lệch chủng tộc. |
