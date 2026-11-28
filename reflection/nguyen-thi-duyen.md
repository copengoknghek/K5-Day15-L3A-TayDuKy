# Reflection — Nguyễn Thị Duyên

1. Vai trò + phần mình làm (trỏ tới file / commit):
   - Mình phụ trách code lõi: tải và cắt tài liệu lab, `search_guides`, `verify_citations` (`codebase/fetch_labs.py`, `codebase/tools.py`; commit `ea49e0f`, `7cdc184`, `9dcf5bb`).
   - Nối model thật trong `codebase/ai.py` (`58ded4d`, `206bb86`) và thêm nhánh hỏi lại "giai đoạn N" (`9aceba7`).
   - Chạy lượt 1 và lượt 2, viết báo cáo (`6f6486d`, `1140ecb`, `57add23`, `a1663e5`, `b3657c1`), làm bản web (`467f446`, `7d864f5`, `c49fb85`).

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
   - Mình dùng Claude Code để viết nháp công cụ tra cứu, nối model, làm web, nháp báo cáo và đối chiếu đáp án câu thử với tài liệu lab.
   - Bản nháp đầu của công cụ phải sửa tiếp: tra theo checkpoint và tách mục con trùng tên (`7cdc184`), bỏ công cụ ví dụ, ghi cách xử lý khi thiếu dữ liệu (`9dcf5bb`).

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
   - T09 (Day08, xong CP1 tự kiểm bằng lệnh gì). Lượt 1 trả `not_found` vì model trích mã mục không có thật nên code chặn; lượt 2 trả `answer` nhưng vẫn thiếu lệnh `pytest -q -m student -o addopts=` và kết quả 186 failed, 62 passed.
   - Tra cứu đã đưa đúng mục chứa các ý này, nhưng model bỏ sót khi trả lời. `verify_citations` chỉ kiểm mục có tồn tại, không kiểm câu trả lời đủ ý.
   - Bài học: trích dẫn đúng chưa có nghĩa là trả lời đủ; cần đo riêng độ đầy đủ và kiểm cả bước model, không chỉ bước tra.
