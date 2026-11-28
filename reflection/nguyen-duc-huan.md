# Reflection — Nguyễn Đức Huân

> Làm ở guide bước 5.3. Mỗi người một file: chép file này thành `reflection/<ten-khong-dau>.md` (viết thường, không dấu). Hạn: **23:59 Thứ Bảy 28/11**. Mỗi câu 3–6 dòng.

1. Vai trò + phần mình làm (trỏ tới file / commit):
   - Cặp Y · Đánh giá: bộ câu thử, metric, data card, phỏng vấn, chấm điểm.
   - CP2: chốt chuẩn "đạt" ≥80% + điều kiện cứng, `eval/metric_spec.yaml` 5 metric, 16 câu T01–T16 (`793fe6a`); `data/DATA_CARD.md`, `eval/README.md` mục 1–4 (`21f1fa5`); chấm thử độc lập cùng Duyên, khớp 5/5 (`b9023a4`).
   - CP3: thêm T17–T26 — 10 câu `nguoi_dung` viết lại từ khảo sát và phỏng vấn P1, nâng nguồn người dùng từ 0/16 lên 10/26 (`5435182`); phỏng vấn P1 (`evidence/interviews/P1.md`); chấm lượt 1 `run-1`: 13/26 (`8ce1e65`).
   - CP4: soạn kế hoạch người dùng thử và chấm lượt 2, rồi bàn giao cho nhóm; lượt 2 (`run-5`) được chấm cùng cách: 18/26 (`ada126b`).

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
   - Claude Code (Sonnet) soạn nháp câu thử T17–T26, bộ câu hỏi phỏng vấn, data card, `eval/README.md`, và đề xuất `pass` từng câu (chạy `tools.py --verify`, đọc dòng `QUYẾT ĐỊNH:`); bản reflection này cũng do Claude soạn nháp từ lịch sử commit. Chi tiết: `docs/ai-usage.md`.
   - Câu `nguoi_dung` phải giữ đúng vấn đề người dùng nêu, chỉ viết lại thành câu hỏi và bỏ tên; đáp án câu mới do Duyên đối chiếu với tài liệu lab trước khi khoá — T22 phải bổ sung `TEAM.md`.
   - AI không được tự quyết `pass`: mình quyết từng câu; chỗ `expected` và `pass_criterion` lệch nhau phải chọn một cách chấm và ghi rõ.

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
   - T03 (hạn nộp Day08 lab chiều) và T10 (hạn nộp Day04 ca tối): cả `run-1` và `run-5` đều nêu đúng giờ hạn nộp nhưng thiếu ý phụ có trong `expected` — coach có thể gia hạn tối đa 48h (T03), "trừ khi key coach thông báo khác trong 48 giờ" (T10).
   - Theo `pass_criterion` hai câu này qua (lượt 1 sẽ là 15/26), nhưng `tra_loi_dung` trong `metric_spec.yaml` đã khoá yêu cầu đủ mọi ý trong `expected`, nên chấm trượt và ghi cả hai con số.
   - Bài học: lỗi nằm ở chính bộ câu thử mình viết — `pass_criterion` hẹp hơn `expected`. Lần sau viết `pass_criterion` liệt kê đủ các ý chính của `expected` và cho người thứ hai đọc cả hai cột trước khi khoá, vì sau CP2 không còn sửa được.
