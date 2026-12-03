# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Vũ Tiến Hùng
- MSSV: 2A202603882
- Lớp: L3B — Track 2
- Repo bài nộp: https://github.com/hungvueducation-hash/K5-L3L4-Track2-DAY19-VuTienHung-2A202603882-Lakehouse-AI-Data
- Commit kỹ thuật được kiểm thử: `435d07e6c1f624188e6ce2de45766d3425e2c71b`
- Môi trường chạy: Windows, Python 3.13.17, pytest 8.4.2, NumPy 2.5.5

## 2. Tóm tắt cách làm

Bài làm hoàn thành năm checkpoint core và phần stretch S1 trong [`../../lab/src/template.py`](../../lab/src/template.py). M1 ghi snapshot cùng cấu hình model, dimension, prompt và index vào run manifest rồi dùng snapshot đã ghim để đọc lại dữ liệu v1. M2 so sánh direct-path chỉ đọc với catalog có atomic commit. M3 theo dõi một chunk qua ba trạng thái: logical delete, expire snapshot và orphan cleanup. M4 dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` để chỉ tính vector còn thiếu và vẫn giữ các vector cũ. M5 tạo bốn file theo depot để kiểm tra partition pruning.

Engine của bài chỉ mô phỏng một phần Iceberg bằng JSON/JSONL. Embedder tạo vector xác định từ hash để kiểm tra luồng xử lý và số lần gọi; nó không phải embedding ngữ nghĩa của Qwen.

## 3. Kết quả và bằng chứng

### M1 — Time Travel và Run Manifest

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"`
- Kết quả: test core đạt 8/8; log tại [`../../lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt).
- Manifest chạy thật: [`../../lab/results/run_manifest.json`](../../lab/results/run_manifest.json).
- Quan sát: snapshot v1 đọc được chính sách COD `1.5%`; latest đọc được `2.0%`. Sau time travel, `current_snapshot_id` vẫn trỏ tới snapshot v2, nên thao tác đọc lịch sử không rollback bảng.

### M2 — Direct Path và Catalog

- `DirectPathTableReader` đọc được 8 dòng và ném `PermissionError` khi thử ghi.
- Ghi qua `LocalIcebergCatalog` tạo snapshot mới và số dòng tăng từ 8 lên 9.
- Bằng chứng nằm trong test core và commit kỹ thuật nêu trên.

### M3 — Delete-But-Still-There

- Ngay sau logical delete, chunk thu hồi không còn ở latest nhưng vẫn đọc được từ snapshot trước và file vật lý vẫn tồn tại.
- Sau `expire_snapshots(keep_last=1)`, snapshot cũ không còn đọc được qua catalog, nhưng file vẫn còn trên đĩa.
- Sau `remove_orphan_files()`, file không còn được snapshot sống tham chiếu mới bị xóa vật lý.
- Edge/FROZEN log: [`../../lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt), đạt 20/20.

### M4 — Hash-Keyed Incremental Re-Embed

- Lượt đầu ở 64 chiều gọi embedder 8 lần.
- Khi chuyển corpus v1 sang v2, chỉ hai chunk COD đổi nội dung nên chỉ gọi thêm 2 lần.
- Khi cutover từ 64 sang 128 chiều, khóa tổng hợp thay đổi theo dimension nên cả 8 chunk được tính ở 128 chiều.
- Kết quả cuối có 18 hàng vector và đồng thời giữ cả vector 64d lẫn 128d.

### M5 — Partition Pruning

- Bảng có bốn data file, mỗi depot một file.
- Với bộ lọc `region_prefix="HN"` và `depot_id="HN-CG"`, plan quét 1/4 file, prune 3/4 file và trả đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`.

### Stretch S1 — v2 → v3 (+5)

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -q -m stretch`
- Kết quả: 2/2 test stretch đạt; log tại [`../../lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt).
- Snapshot v2 có 8 dòng; snapshot v3 sau logical delete có 7 dòng. Các dòng có `_row_id`, và engine tạo sidecar `puffin/dv-*.json` mô phỏng deletion vector.

Ngoài các nhóm test bắt buộc, toàn bộ `lab/tests` đã chạy đạt 35/35.

## 4. Quyết định kỹ thuật

Quyết định quan trọng nhất là dùng khóa `(chunk_hash, model_id, dimension)` và sao chép toàn bộ danh sách embedding cũ sang đầu ra trước khi bổ sung vector mới. `chunk_hash` giúp nhận ra nội dung không đổi; `model_id` và `dimension` ngăn tái sử dụng nhầm vector được tạo bởi cấu hình khác. Đánh đổi là kho vector giữ nhiều phiên bản và tốn thêm dung lượng, nhưng đổi lại quá trình cutover an toàn, có thể đối chiếu hoặc rollback mà không phải tính lại mọi thứ.

Trong production, cần vector store, transaction, schema evolution và cơ chế garbage collection thực. Lab chỉ dùng danh sách Python và embedder xác định để minh họa chính xác quyết định tái sử dụng vector.

## 5. Khó khăn và cách xử lý

Máy dùng Python 3.13.17, trong khi `requirements.txt` khóa NumPy 2.0.2. Phiên bản NumPy này không có wheel tương thích với Python 3.13 trên máy và quá trình cài từ source thất bại vì thiếu compiler. Tôi không sửa dependency/FROZEN; thay vào đó dùng NumPy 2.5.5 đã có sẵn và cài đúng pytest 8.4.2. Sau đó tôi chạy smoke, FROZEN checker, core, stretch, edge và toàn bộ test suite để xác nhận hành vi.

## 6. Tự đánh giá và sử dụng AI

- CP1–CP5: hoàn thành; core đạt 8/8 test.
- Stretch S1: hoàn thành; đạt 2/2 test.
- FROZEN: 17/17 file khóa khớp bản phát hành.
- Toàn bộ test suite: 35/35 đạt.

Tôi sử dụng OpenAI Codex để đọc đề, triển khai các TODO, chạy test, phân tích lỗi môi trường và soạn báo cáo theo kết quả chạy thật. Việc dùng AI cho toàn bộ bài đã được tôi và giáo viên cho phép. Kết quả được tự kiểm chứng bằng FROZEN checker, smoke run, autograder, edge tests và full test suite; không sửa engine, dữ liệu hoặc test để làm thay đổi cách chấm.

## 7. Tài liệu tham khảo

- Tài liệu đi kèm repo: `README.md`, `docs/student_guide.md`, `docs/exercises.md`, `docs/RUBRIC.md`, `docs/RULES.md`.
- Không dùng nguồn code hoặc dữ liệu ngoài repo.
