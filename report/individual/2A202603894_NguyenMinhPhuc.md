# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- **Họ và tên:** Nguyễn Minh Phúc (Nguyen Minh Phuc)
- **MSSV:** `2A202603894`
- **Lớp:** K5-L3L4-Track2 (Day 19)
- **Repo bài nộp:** `K5-L3L4-Track2-Day19-NguyenMinhPhuc-2A202603894-Lakehouse-AI-Data` (nhánh `NgMinPhuc/dev`)
- **Commit gốc trước khi chỉnh sửa bài làm:** `928a42e5b4e957af73319e24a3b80dc112491c88` (`928a42e`) — các thay đổi bài làm (`lab/src/template.py`), log (`lab/results/*`) và báo cáo hiện nằm trên working tree để kiểm tra trước khi commit/push.
- **Python, hệ điều hành và phiên bản dependency thực tế:**
  - Python: `3.11.9`
  - Hệ điều hành: macOS (`Darwin 24.6.0 x86_64`)
  - Dependency thực tế khi chạy test: `numpy==1.26.4`, `pytest==9.2.0` (so với `lab/config/requirements.txt` ghim `pytest==8.4.2`, `numpy==2.0.2`).

## 2. Tóm tắt cách làm

Bài làm hoàn thiện đầy đủ 7 hàm TODO trong [`lab/src/template.py`](../../lab/src/template.py) cho **5 milestone core (M1–M5)** và **1 phần stretch (S1)** trên kiến trúc local Iceberg-style lakehouse (`lab/src/lakehouse_engine.py`):

1. **M1 — Time Travel & Run Manifest (`build_run_manifest`, `run_time_travel_proof`):** Tạo hợp đồng tái lập JSON (`run_manifest.json`) ghim `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`; cập nhật corpus v1 → v2 qua `replace_rows_by_key`, sau đó đọc ngược `run_manifest.json` để truy vấn lại đúng snapshot v1 mà không làm thay đổi con trỏ `current-snapshot-id` đang ở v2.
2. **M2 — Direct Path vs. Catalog (`run_direct_vs_catalog_drill`):** So sánh `DirectPathTableReader` (chỉ đọc qua đường dẫn file `metadata.json`, ném `PermissionError` khi ghi) với `LocalIcebergCatalog` (quản lý commit nguyên tử qua lock + compare-and-swap, ghi được dòng thứ 9 và tăng snapshot).
3. **M3 — Delete-But-Still-There (`run_delete_but_still_there_drill`):** Chứng minh `logical_delete` chỉ ẩn chunk khỏi snapshot mới nhất; snapshot cũ và file dữ liệu vật lý trên đĩa chỉ biến mất hoàn toàn sau khi chạy đủ cả `expire_snapshots(keep_last=1)` và `remove_orphan_files()`.
4. **M4 — Hash-Keyed Incremental Re-Embed (`reembed_incremental`, `run_hash_keyed_reembed_drill`):** Dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` để bỏ qua chunk không đổi, chỉ re-embed các chunk thay đổi, đồng thời giữ nguyên các vector cũ khi cutover kích thước MRL từ `64` lên `128`.
5. **M5 — Partition Pruning (`run_partition_pruning_drill`):** Tạo bảng phân vùng theo `bucket(4, depot_id)` và `truncate(2, region)`, ghi tách 4 nhóm depot/region thành 4 file dữ liệu riêng và chạy `explain_pruning(region_prefix="HN", depot_id="HN-CG")` để cắt tỉa ngay ở tầng manifest.
6. **Stretch S1 — Nâng cấp Iceberg v2 → v3 (`run_v2_to_v3_upgrade_drill`):** Nâng `format-version` từ `2` lên `3` (`upgrade_to_v3()`), bật `_row_id` lineage, thực hiện `logical_delete` sinh sidecar JSON mô phỏng Puffin Deletion Vector (`puffin/dv-*.json`), và kiểm tra Time Travel xuyên cả snapshot v2 (8 dòng) lẫn v3 (7 dòng).

**Giới hạn của engine mô phỏng và embedder trong lab:**
- `LocalIcebergCatalog` / `LocalIcebergTable` lưu dữ liệu bằng NDJSON (`data/part-*.jsonl`), metadata/manifest bằng JSON và đồng bộ ghi bằng khóa tệp (`fcntl.flock` trên POSIX / `msvcrt.locking` trên Windows) thay cho Apache Parquet, Avro manifest và REST Catalog phân tán. Sidecar `puffin/dv-*.json` chỉ mô phỏng cấu trúc deletion vector bằng JSON, không phải định dạng nhị phân Puffin / Roaring bitmap thực tế.
- `DeterministicMrlEmbedder` là test double xác định dùng SHA-256 của từng token làm seed sinh vector chuẩn hóa L2 (1024 chiều cắt prefix theo tham số `dimension`), không nạp mô hình `Qwen3-Embedding-0.6B` và không biểu diễn ngữ nghĩa thực.

## 3. Kết quả và bằng chứng

- **Mã nguồn bài làm:** [`lab/src/template.py`](../../lab/src/template.py)
- **Manifest M1 lưu giữ:** [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json)
- **Log kiểm thử core (8 passed, 2 deselected):** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)
- **Log kiểm thử biên & FROZEN (20 passed):** [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt)
- **Log kiểm thử stretch (2 passed, 8 deselected):** [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt)

Kiểm tra tính toàn vẹn file khóa trước khi chạy và nộp bằng `python3 lab/tools/check_frozen.py` cho kết quả `FROZEN OK: 17/17 protected files match.` (exit code `0`).

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:**
  - `python3 lab/tools/test_lab.py lab/tests/autograder -v -m "not stretch"` (2 test M1 PASSED trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt))
  - Sinh và lưu [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json) từ `run_time_travel_proof` trong thư mục tạm.
- **Kết quả thực chạy quan sát được:**
  - `snap_v1 = 1001`, `snap_v2 = 1002`, `current_snapshot_after_time_travel = 1002`, `read_did_not_rollback = True`.
  - `run_manifest.json` ghim `run_id = "run-v1-repro"`, `table_name = "logix.policy_chunks"`, `snapshot_id = 1001`, `model_id = "Qwen3-Embedding-0.6B-LocalZeroKey"`, `dimension = 64`, `prompt_version = "ops-assistant-v2.3"`, `index_version = "cosine-mrl64-v1"`.
  - `historical_cod_text` (snapshot `1001`): `"Chinh sach thu ho COD LogiX-VN v1: Phi dich vu COD ap dung la 1.5% gia tri don hang tai 12 buu cuc Ha Noi."` (`1.5%`).
  - `latest_cod_text` (snapshot `1002`): `"Chinh sach thu ho COD LogiX-VN v2: Phi dich vu COD cap nhat thanh 2.0% gia tri don hang ap dung tu thang 12/2026."` (`2.0%`).
  - `len(historical_chunk_hashes) == 8`.
- **Giải thích kỹ thuật:** `table.read_rows(snapshot_id=...)` chỉ đọc manifest-list gắn với `snapshot_id` trong `run_manifest.json` (ở đây là `1001`) mà không gọi `_commit_metadata` để thay đổi `current-snapshot-id`. Do đó ta tái hiện chính xác toàn bộ 8 chunk (và mức phí `1.5%`) tại thời điểm v1 trong khi bảng live vẫn phục vụ v2 (`2.0%`) ở snapshot `1002`.

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -v -m "not stretch"` (`test_m2_direct_path_blocks_writes_and_catalog_commits_atomically` PASSED trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Kết quả thực chạy quan sát được:**
  - `direct_read_count = 8`
  - `direct_write_blocked = True`
  - `catalog_count_after_write = 9`
  - `catalog_snapshot_advanced = True`
- **Giải thích kỹ thuật:** `DirectPathTableReader(table.metadata_path)` đọc thẳng snapshot từ file metadata bất biến nên đọc được đủ 8 dòng v1, nhưng `write_rows()` luôn ném `PermissionError` vì đường dẫn file thuần không có cơ chế điều phối đồng thời. Ngược lại, `LocalIcebergCatalog` đóng vai trò Control Plane: giữ khóa `catalog.lock`, kiểm tra `expected_version` qua `compare_and_swap` rồi mới trỏ `metadata_path` sang phiên bản metadata mới cùng snapshot chứa dòng thứ 9 (`CHUNK-RECALL-01`).

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -v -m "not stretch"` (2 test M3 PASSED trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Kết quả thực chạy quan sát được:**
  - Sau `logical_delete(["CHUNK-RECALL-01"])`: `present_in_latest = False`, `present_in_prior_snapshot = True`, `physical_file_exists_after_delete = True`.
  - Sau `expire_snapshots(keep_last=1)`: `prior_snapshot_readable_after_expire = False` (truy vấn `snap_before_delete` ném `KeyError`), `physical_file_exists_after_expire_before_orphan = True`.
  - Sau `remove_orphan_files()`: `physical_file_exists_after_orphan_cleanup = False`, `removed_orphan_files` chứa file data của `CHUNK-RECALL-01` (ví dụ `["data/part-4278feeccd.jsonl"]`).
- **Giải thích kỹ thuật:** Ở Iceberg v2, `logical_delete` chỉ tạo snapshot mới loại bỏ manifest (hoặc ghi positional delete file) khỏi manifest-list mới nhất chứ không xóa file data cũ trên đĩa, nên snapshot cũ vẫn đọc được `CHUNK-RECALL-01` (hỗ trợ Time Travel). `expire_snapshots(keep_last=1)` chỉ cắt danh sách `snapshots` trong metadata nên không thể gọi Time Travel qua catalog vào snapshot đã hết hạn, nhưng file vật lý chưa bị xóa cho đến khi `remove_orphan_files()` quét tất cả snapshot còn sống và `unlink()` các file không còn được tham chiếu.

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -v -m "not stretch"` (2 test M4 PASSED trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Kết quả thực chạy quan sát được:**
  - `initial_embed_calls = 8` (lần đầu embed 8 chunk v1 ở `dimension=64`)
  - `incremental_embed_calls = 2` (khi cập nhật sang v2, chỉ `CHUNK-COD-01A` và `CHUNK-COD-01B` của `POL-COD-01` đổi `chunk_hash`)
  - `cutover_dim128_calls = 8` (nâng cấp MRL từ `64` lên `128` chiều trên 8 chunk v2)
  - `total_embedding_rows = 18` (`8 + 2 + 8`)
  - `has_both_dim64_and_dim128 = True`
- **Giải thích kỹ thuật:** `reembed_incremental` lập `existing_keys` theo khóa 3 thành phần `(chunk_hash, model_id, int(dimension))` và sao chép toàn bộ `existing_embeddings` vào `result`. Nhờ có `chunk_hash` (SHA-256 nội dung chuẩn hóa), 6 chunk không đổi ở v2 có khóa khớp trong `existing_keys` nên được bỏ qua, chỉ gọi `embedder.embed()` đúng 2 lần. Khi đổi `dimension` sang `128`, khóa mới khác thành phần `dimension` nên 8 vector `128d` được sinh mới và append song song cùng 10 vector `64d` hiện có (tổng 18 hàng).

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -v -m "not stretch"` (`test_m5_partition_pruning_skips_non_matching_depot_and_region_files` PASSED trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Kết quả thực chạy quan sát được:**
  - `total_files = 4`
  - `files_scanned = 1`
  - `files_pruned = 3`
  - `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`
- **Giải thích kỹ thuật:** 8 chunk v1 được nhóm theo `(depot_id, region)` thành 4 file dữ liệu riêng ứng với 4 bưu cục:
  - `HN-CG` / `HN-NORTH`: `bucket(4, "HN-CG") = 1`, `truncate(2, "HN-NORTH") = "HN"`
  - `HN-DD` / `HN-CENTRAL`: `bucket(4, "HN-DD") = 0`, `truncate(2, "HN-CENTRAL") = "HN"`
  - `SG-Q1` / `SG-SOUTH`: `bucket(4, "SG-Q1") = 0`, `truncate(2, "SG-SOUTH") = "SG"`
  - `DN-HC` / `DN-CENTRAL`: `bucket(4, "DN-HC") = 3`, `truncate(2, "DN-CENTRAL") = "DN"`
  Khi truy vấn `explain_pruning(region_prefix="HN", depot_id="HN-CG")`, tầng manifest tính `target_bucket = 1` và `target_prefix = "HN"`. Nhờ thống kê phân vùng lưu trong manifest, 3/4 file bị bỏ qua ngay (kể cả `HN-DD` tuy có prefix `"HN"` nhưng khác bucket `0 != 1`), chỉ đọc 1 file duy nhất và trả về đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Lệnh kiểm tra:** `python3 lab/tools/test_lab.py lab/tests/autograder -v -m stretch` (2 test S1 PASSED trong [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt)).
- **Kết quả thực chạy quan sát được:**
  - `format_version_after_upgrade = 3`
  - `v2_snapshot_count = 8`
  - `v3_snapshot_count = 7`
  - `puffin_dv_created = True`
  - `row_ids_present = True`
- **Giải thích kỹ thuật:** Khi `upgrade_to_v3()` nâng `format-version` lên `3` và bật `row-lineage-enabled`, các dòng dữ liệu đã gắn sẵn `_row_id` tăng dần từ `append_rows`. Ở v3, `logical_delete(["CHUNK-SLA-04B"])` không tạo `pos-delete-*.jsonl` theo vị trí dòng như v2 mà tra `_row_id` của dòng bị xóa và ghi file sidecar JSON `puffin/dv-*.json` (mô phỏng Puffin Deletion Vector) cùng manifest `deletion_vector`. Khi đọc Time Travel, `snap_v2` chưa gắn DV nên trả đủ `8` dòng, còn `snap_v3` lọc theo `deleted_row_ids` trong DV nên trả `7` dòng, mọi dòng đều giữ nguyên `_row_id`.

## 4. Quyết định kỹ thuật

- **Quyết định trọng tâm — Chiến lược copy-and-append trong `reembed_incremental`:**
  - *Đầu vào / đầu ra:* Nhận `chunks`, `existing_embeddings`, `embedder`, `model_id`, `dimension`; trả về danh sách mới gồm toàn bộ các hàng trong `existing_embeddings` (được shallow-copy bằng `dict(row)` để tránh mutate list đầu vào) cộng thêm các bản ghi vector mới cho những khóa `(chunk_hash, model_id, int(dimension))` chưa tồn tại.
  - *Đánh đổi:* Việc giữ lại đồng thời vector cũ (`64d`) và mới (`128d`) làm tăng tạm thời dung lượng lưu trữ (`18` hàng cho `8` chunk hiện hành), nhưng đổi lại đảm bảo **zero-downtime cutover** và khả năng **rollback tức thì** về `index_version` cũ nếu chất lượng retrieval ở dimension mới chưa đạt, đồng thời tiết kiệm chi phí embed cho các chunk không đổi nội dung.
- **Phân biệt mô phỏng trong lab và môi trường production:**
  - Trong production (Apache Iceberg trên object storage + DuckDB/Spark + Qdrant/pgvector), dữ liệu lưu dạng cột Parquet, manifest là Avro có min/max column stats, xóa ở v3 dùng binary Puffin Roaring bitmap kết hợp Iceberg REST Catalog CAS qua HTTP/DB, và embedding do model thật (`Qwen3-Embedding-0.6B`) sinh ra để truy vấn tương đồng ngữ nghĩa.
  - Trong lab, `lakehouse_engine.py` rút gọn lớp lưu trữ thành JSON/JSONL + `fcntl.flock` trên local filesystem và dùng `DeterministicMrlEmbedder` để đảm bảo chạy hoàn toàn offline, không phụ thuộc GPU/API key nhưng vẫn kiểm chứng chính xác cơ chế metadata, snapshot, deletion lifecycle, cache key và partition pruning.

## 5. Khó khăn và cách xử lý

1. **Sai khác phiên bản dependency trên máy chạy thực tế:** Môi trường Python `3.11.9` có sẵn `pytest==9.2.0` và `numpy==1.26.4` (trong khi `lab/config/requirements.txt` ghi `pytest==8.4.2`, `numpy==2.0.2`), dẫn tới cảnh báo `PytestDeprecationWarning` / `PytestRemovedIn10Warning` từ plugin `pytest_asyncio`/`anyio`. **Cách xử lý:** Giữ nguyên `lab/config/requirements.txt` và `lab/config/FROZEN.sha256` (không chỉnh sửa file khóa), chạy xác minh toàn bộ bộ test core (`8 passed`), edge + frozen (`20 passed`), stretch (`2 passed`) và `check_frozen.py` (`17/17 match`) đều đạt ổn định.
2. **Quản lý thư mục warehouse tạm khi xuất `run_manifest.json`:** Nếu chạy `run_time_travel_proof` trực tiếp vào thư mục trong repo sẽ phát sinh file warehouse rác dễ commit nhầm. **Cách xử lý:** Chạy `run_time_travel_proof` bên trong `tempfile.TemporaryDirectory(prefix='lab19_')`, sao chép duy nhất `run_manifest.json` ra `lab/results/run_manifest.json` rồi gọi `tmp.cleanup()` để repo sạch hoàn toàn.
3. **Đảm bảo tính chuẩn hóa khóa trong `reembed_incremental`:** Nếu `dimension` truyền vào hoặc đọc từ JSON có kiểu không đồng nhất hoặc `chunk` chưa gắn sẵn `chunk_hash`, việc tra tập khóa có thể miss cache. **Cách xử lý:** Ép kiểu `int(dimension)` ở cả `existing_keys` lẫn `key` tra cứu, đồng thời dùng fallback `chunk.get("chunk_hash") or compute_chunk_hash(chunk["text"])`.

## 6. Tự đánh giá và sử dụng AI

### Đối chiếu với `docs/RUBRIC.md`

| Tiêu chí | Điểm tối đa | Tự đánh giá | Bằng chứng đối chiếu |
|---|---:|---:|---|
| CP1 / M1 — Time Travel và Run Manifest | 25 | 25 | `build_run_manifest`, `run_time_travel_proof` trong `lab/src/template.py`; [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json); 2/2 test M1 pass trong [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt) (`1.5%` ở `1001`, `2.0%` ở `1002`, `read_did_not_rollback=True`). |
| CP2 / M2 — Direct Path và Catalog | 10 | 10 | `run_direct_vs_catalog_drill` trong `lab/src/template.py`; 1/1 test M2 pass (`direct_read_count=8`, `direct_write_blocked=True`, `catalog_count_after_write=9`, `catalog_snapshot_advanced=True`). |
| CP3 / M3 — Delete-But-Still-There | 25 | 25 | `run_delete_but_still_there_drill` trong `lab/src/template.py`; 2/2 test M3 pass (xóa logic còn snapshot cũ + file vật lý; `expire_snapshots` khóa đọc qua catalog; `remove_orphan_files` xóa file trên đĩa). |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed | 25 | 25 | `reembed_incremental`, `run_hash_keyed_reembed_drill` trong `lab/src/template.py`; 2/2 test M4 pass (số lần gọi `8`, `2`, `8`; tổng `18` hàng; song song `64d` và `128d`). |
| CP5 / M5 — Partition Pruning | 15 | 15 | `run_partition_pruning_drill` trong `lab/src/template.py`; 1/1 test M5 pass (`total_files=4`, `files_pruned=3 >= 2`, `files_scanned=1`, trả đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`). |
| **Tổng điểm chính (Core)** | **100** | **100** | Đạt đầy đủ điều kiện bắt buộc (≥ 75/100 và đạt trọn M1, M3, M4); edge + frozen `20/20 passed`. |
| **Stretch S1 — Iceberg v2 → v3** | **+5** | **+5** | `run_v2_to_v3_upgrade_drill` trong `lab/src/template.py`; 2/2 test S1 pass trong [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`format_version=3`, v2 `8` dòng / v3 `7` dòng, `puffin/dv-*.json`, `_row_id`). |

- **Tự đánh giá tổng hợp:** **100/100 điểm chính + 5/5 điểm stretch**. Không có mục core/stretch nào bị lỗi hoặc bỏ qua.
- **Sử dụng AI và tự kiểm chứng:** Có sử dụng trợ lý lập trình AI (LLM agent trong môi trường CLI/IDE) để hỗ trợ rà soát yêu cầu từ `docs/SUBMISSION.md`, `docs/RUBRIC.md`, chạy lệnh pytest xuất log thật, tạo `run_manifest.json` trong thư mục tạm và tổng hợp cấu trúc báo cáo. Toàn bộ kết quả, con số trong báo cáo đều được đối chiếu trực tiếp với output chạy thật của `python3 lab/tools/check_frozen.py`, `python3 lab/tools/test_lab.py` và `python3 lab/src/template.py`, không sửa tay bất kỳ dòng log nào và giữ nguyên toàn bộ file khóa trong `lab/config/FROZEN.sha256`.

## 7. Tài liệu tham khảo

- Tài liệu hướng dẫn và quy định của môn học trong repository:
  - [`docs/SUBMISSION.md`](../../docs/SUBMISSION.md)
  - [`docs/RUBRIC.md`](../../docs/RUBRIC.md)
  - [`docs/RULES.md`](../../docs/RULES.md)
  - [`docs/student_guide.md`](../../docs/student_guide.md)
  - [`docs/references/duckdb/iceberg_duckdb_reference.sql`](../../docs/references/duckdb/iceberg_duckdb_reference.sql)
- Mã nguồn engine mô phỏng và bộ test được cấp: [`lab/src/lakehouse_engine.py`](../../lab/src/lakehouse_engine.py), [`lab/tests/autograder/test_lab.py`](../../lab/tests/autograder/test_lab.py).
