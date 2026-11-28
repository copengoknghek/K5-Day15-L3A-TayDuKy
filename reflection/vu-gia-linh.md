# Reflection — Vũ Gia Linh

> Làm ở guide bước 5.3. Mỗi người một file: chép file này thành `reflection/<ten-khong-dau>.md` (viết thường, không dấu). Hạn: **23:59 Thứ Bảy 28/11**. Mỗi câu 3–6 dòng.

1. Vai trò + phần mình làm (trỏ tới file / commit):
   - Cặp X · Code: prompt, 4 nhánh quyết định, bước chặn bịa và tra lại trong `codebase/agent.py` (`1981f42`, `0e4f8eb`, `6ee72b4`), gộp nhánh "giai đoạn N" của Duyên (`0d729d9`).
   - Cải tiến cho lượt 2: mã trích ngắn, thêm mục nộp bài, không biết lab thì hỏi lại, nhớ số lab trong phiên (`agent.py`, `app.py`, `4c87a12`). Lượt 1 → lượt 2: 13/26 → 18/26, chưa đạt chuẩn 80%.
   - Mô phỏng chi phí: `cost/personas.yaml`, `cost/simulate-1.csv`, `cost/cost-estimate.md`, `spec.md` §8 (`bbe4338`, `c7512e6`); cập nhật `spec.md` §4, §6, §10 và quay video CP3.

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
   - Claude Code (Sonnet) viết nháp code, prompt, tài liệu và chạy thử; bản reflection này cũng do Claude soạn từ lịch sử commit và các lượt chạy. Chi tiết: `docs/ai-usage.md`.
   - Mình thử tay thấy câu "bài lab này yêu cầu làm gì" không nêu lab mà công cụ vẫn trả lời theo Day04, nên yêu cầu sửa.
   - Khi AI đề xuất luật "không nêu lab thì hỏi lại", mình chỉ ra câu hỏi tiếp sau khi đã nói Day04 sẽ bị hỏi lại vô lý; vì vậy thêm phần nhớ số lab trong phiên.

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
   - T17: hỏi repo Day07 đặt `…-HoVaTen-MSSV-…` giống Day04 đúng không. Đáp án: sai thứ tự, Day07 đặt MSSV trước họ tên.
   - Lượt 1 đưa đúng mẫu nhưng không nói người hỏi sai chỗ nào; lượt 2 (`run-5`) nói sai lý do: "thiếu MSSV và có dấu", trong khi mẫu người hỏi đưa có MSSV.
   - Bài học: đúng nhánh và trích đúng mục chưa chắc đúng ý. Code kiểm được trích dẫn có thật, không kiểm được lập luận; phải chấm bằng câu thử và đối chiếu với tài liệu.
