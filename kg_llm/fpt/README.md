# fpt — Cụm Graph FPT (nguyên bản từ `export_ner/`)

Thư mục này chứa cụm Knowledge Graph của **FPT** trích xuất nguyên bản từ [export_ner/](../export_ner) (chưa gộp các entity bị lọt và không tạo thêm cạnh hay sub-brand mới) để dùng làm đầu vào kiểm thử trên `kg-gen` và UI đồ thị.

## Cấu trúc thư mục

- [build_fpt_cluster.py](build_fpt_cluster.py): Trích xuất cụm FPT nguyên bản từ `export_ner/` (6 Brand FPT + 2,539 `Organization` đã nối `belong_to` + 100 entity có chữ `FPT` chưa nối `belong_to` giữ nguyên trạng thái gốc) và xuất dữ liệu sang chuẩn `export_ner` lẫn `kg_gen.models.Graph`.
- [link_wikidata.py](link_wikidata.py): Liên kết các node thuộc hệ sinh thái FPT sang **Wikidata** & **Wikipedia** (tải labels, descriptions, structured claims và toàn văn/intro text), gắn trực tiếp vào thuộc tính của `nodes.json` và xuất thêm `fpt_wikidata_texts.json` + `fpt_wikidata_corpus.txt`.
- [run_kg_gen_on_fpt.py](run_kg_gen_on_fpt.py): Script chạy thử `kg-gen` trên cụm graph FPT (mặc định tạo HTML tương tác bằng `kg-gen` visualizer; hỗ trợ thêm `--mode dedup`, `--mode retrieve`, `--mode generate_aggregate` khi cài đủ `kg-gen`).
- [data/](data):
  - [nodes.json](data/nodes.json) & [relationships.json](data/relationships.json) (cũng như `fpt_nodes.json` / `fpt_relationships.json`): Subgraph nguyên bản theo schema `export_ner` (**7,348 nodes**, **14,637 relationships**).
  - [fpt_kggen_graph.json](data/fpt_kggen_graph.json): Graph đầy đủ theo schema `kg_gen.models.Graph` (**7,026 entities**, **14,637 relations**).
  - [fpt_kggen_core_graph.json](data/fpt_kggen_core_graph.json): Bản rút gọn tối ưu cho visualize (**274 entities**, **344 relations**).
  - [fpt_unlinked_report.json](data/fpt_unlinked_report.json): Danh sách **100 entity** có chữ `FPT` trong `export_ner` chưa có cạnh `belong_to`.
- [output/fpt_cluster_viz.html](output/fpt_cluster_viz.html): Bản đồ thị tương tác tạo bởi `kg-gen`.

## Thống kê cụm FPT nguyên bản

- **6 Brand FPT gốc**:
  - `FPT Long Châu`: `2,450`
  - `FPT`: `47`
  - `FPT Software`: `19`
  - `FPT Telecom`: `14`
  - `FPT Play`: `6`
  - `FPT Shop`: `3`
- **Tổng `Organization` đã nối `belong_to`**: `2,539`
- **Entity có chữ `FPT` chưa nối `belong_to`** (giữ nguyên không gộp): `100` (`98 Organization` + `2 Event`)

## Cách chạy

```bash
# 1. Trích xuất lại dữ liệu cụm FPT nguyên bản (từ thư mục gốc workspace)
python fpt/build_fpt_cluster.py

# 2. Mở bằng UI đồ thị có sẵn trong folder ui/ (ui/graph.html qua src/graph_ui.py)
python src/graph_ui.py fpt/data --port 8765
# Sau đó mở trình duyệt: http://127.0.0.1:8765/?q=FPT

# 3. Sinh visualization HTML độc lập bằng kg-gen (không cần API key)
python fpt/run_kg_gen_on_fpt.py --mode viz
```
