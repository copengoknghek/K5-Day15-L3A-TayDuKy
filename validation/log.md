# Người dùng thử *(bonus)*

> Điền ở guide bước 4.3 — 2–3 người ngoài nhóm, ~10 phút / người, theo 5 nhịp: làm quen · bối cảnh · giao việc · quan sát · hỏi sau. Ôn lại: ngày 5, ngày 13. Chấm ở rubric Bonus.
> Không ghi tên: ghi vai. Hành vi quan sát được nặng hơn lời nói; toàn lời khen = phiên chưa đạt, giao việc khó hơn.
> Người dùng thử **không thay được** bằng chứng pain ở `evidence/`.

*(Thực hiện tại phòng H210 · Zone 1 ngày 28/11/2026 trên giao diện web bản đã khoá. Ghi chú: với U1, người thực hiện có giới thiệu sơ qua web trước khi thử; rút kinh nghiệm ở U2 đã để người thử tự thao tác hoàn toàn ngay từ đầu.)*

| Người thử (vai) | Việc giao (theo kết quả, không theo nút) | Quan sát (làm gì đầu tiên, chỗ do dự, chỗ hiểu sai) | Trích nguyên văn | Mức nghiêm trọng (cao / vừa / thấp) |
|---|---|---|---|---|
| **U1** · Học viên L3A ngoài nhóm (thành viên đội khác, cùng Zone 1) | Dùng web để kiểm tra lab Day04 cần nộp những gì | Do đã được giới thiệu sơ qua web trước nên thao tác khá mượt, gõ ngay: `"trong lab4 này cần nộp những gì"`. Sau khi nhận câu trả lời, quay sang trao đổi với thành viên cùng nhóm rồi đặt câu hỏi về lý do phải chuyển từ ChatGPT sang dùng bot này; đồng thời thấy thời gian chờ bot trả lời chậm hơn các chatbot quen dùng | Câu hỏi thử: *"trong lab4 này cần nộp những gì"*. Nhận xét (ghi lại sát lời): *"tại sao phải dùng con bot này thay vì ChatGPT?"*; *"bot trả lời hơi chậm so với các chatbot khác"*; *"nếu nó free thì có thể xài, nhưng nếu không có thì vẫn sẽ tiếp tục xài ChatGPT"* | **Cao** (chưa thấy rõ lợi ích vượt ChatGPT để chuyển thói quen + độ trễ phản hồi) |
| **U2** · Học viên L3A ngoài nhóm (thành viên đội khác, cùng Zone 1) | Để tự khám phá và dùng web hỏi về bài lab đang làm (không giới thiệu trước) | Không quá lúng túng, nhưng mất khoảng **5 giây đầu** để tìm chỗ mở khung chat. Khi mở được, gõ câu mở đầu `"hi, bạn có thể làm gì"` để dò phạm vi; sau khi đọc câu giới thiệu mới gõ tiếp `"trong bài lab này, tôi sẽ phải làm gì"` (không nêu tên lab). Nhận xét rào cản lớn nhất là phải chuyển tab sang web riêng trong lúc đang code | Câu hỏi thử: *"hi, bạn có thể làm gì"* → *"trong bài lab này, tôi sẽ phải làm gì"*. Nhận xét (ghi lại sát lời): *"muốn sử dụng con chat này nhưng chỉ khi nó có thể cùng hoạt động trên VS Code, không muốn chuyển tab quá nhiều"* | **Cao** (ma sát chuyển ngữ cảnh ngoài VS Code) · **Thấp** (~5 giây tìm nút mở khung chat) |

Câu hỏi sau: *"Nếu mai không được dùng nữa, bạn thấy: rất tiếc / hơi tiếc / không sao?"* → **0** rất tiếc / **0** hơi tiếc / **1** không sao *(U1 chọn hướng không sao — vẫn dùng tiếp ChatGPT; U2 chưa hỏi trực tiếp chọn 1 trong 3 mức, chỉ nêu điều kiện dùng nếu tích hợp được trên VS Code)*.

## Tổng hợp

- **Chủ đề lặp nhiều nhất:** Cả 2/2 người thử đều chỉ ra **rào cản chuyển đổi thói quen (switching cost)** so với công cụ đang dùng sẵn: U1 đặt câu hỏi vì sao phải bỏ ChatGPT để dùng bot chậm hơn; U2 chỉ muốn dùng nếu tích hợp trực tiếp trong VS Code để không phải chuyển tab (khớp với khảo sát `20/23` học viên đã quen dán vào ChatGPT/Claude/Gemini).
- **Sửa gì trước demo / sau thử nghiệm (ghi `spec.md` §10):** **Giữ nguyên bản chạy thử hiện tại** (không sửa code/UI sau buổi demo và trước hạn 23:59) vì: (1) giữ nguyên đúng phiên bản đã đo trên `eval/run-5.csv` và đã demo; (2) 2 vấn đề mức cao nhất (tốc độ phản hồi và tích hợp VS Code) đòi hỏi thay đổi kiến trúc streaming / extension nằm ngoài lát cắt 10 giờ của hackathon. Các phát hiện này củng cố trực tiếp kết luận **Iterate** của nhóm và đã ghi nhận vào `spec.md` §10.
- **Giữ gì và vì sao:** Giữ cơ chế tra cứu tài liệu gốc kèm trích dẫn `[repo/file.md#mục]` và nhánh `ask_back` khi người dùng không nêu số lab — hành vi thật của U2 (`"trong bài lab này, tôi sẽ phải làm gì"`) xác nhận người dùng thực tế hay hỏi thiếu tên lab đúng như tình huống nhóm thiết kế ở `spec.md` §4–§5.
- **Để dành sau (nếu có thêm 1 tuần):**
  1. Đóng gói trợ lý thành tiện ích hoặc công cụ tích hợp ngay trong **VS Code** để bỏ bước chuyển tab khi đang làm lab (theo phản hồi U2).
  2. Tối ưu độ trễ cảm nhận bằng **streaming** câu trả lời và tinh gọn ngữ cảnh nạp vào model (theo phản hồi U1).
  3. Làm nổi bật nút mở khung chat trên trang chủ (giảm 5 giây tìm kiếm của U2) và đặt sẵn 1 dòng giá trị cốt lõi ngay đầu khung chat (*"Tra trực tiếp file hướng dẫn lab, có trích nguồn từng mục, không bịa yêu cầu — khác ChatGPT phải tự dán file"*) kèm 2–3 câu hỏi mẫu (theo phản hồi U1 & U2).
