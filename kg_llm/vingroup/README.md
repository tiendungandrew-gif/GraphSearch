# vingroup — Mở rộng graph Vingroup (cùng quy trình với cụm FPT) + giao diện duyệt

Thư mục này lặp lại quy trình đã làm với FPT (xem `../../docs/kg_llm/09_quy_trinh_mo_rong_graph_fpt.md`) cho cụm **Vingroup**, và thêm **giao diện web để duyệt** các bước cần người quyết định. Thư mục anh em với `fpt/` nên dùng chung `../kg-gen/.env` (LLM) và `../data/gazetteer` (địa danh).

## Chạy

```bash
cd kg_llm/vingroup
python review_server.py            # mở http://127.0.0.1:8780
```

Giao diện có 5 bước; bước sau mở khi đã bấm "Áp dụng" ở bước trước:

| Bước | Người duyệt? | Việc |
|---|---|---|
| 1 Mở rộng graph nền | không | `merge_expand.py` + `dedup_review.py propose` |
| 2 Duyệt gộp node | **có** (`y` / `n` / `s`) | gộp node đề xuất bởi rule viết tắt / cùng bộ từ |
| 3 Duyệt cạnh mới | **có** (`y` hoặc `n` + lý do) | cạnh kg-gen mới: đúng / trùng / sai thuộc tính / sai nội dung |
| 4 Duyệt trùng lặp | **có** (`y` / `n` / `s`) | `dup_check.py`: node trùng và tên quan hệ trùng |
| 5 Xem graph | không | `make_viz.py` → HTML có nút 1/2/3 hop |

`y` = làm như đề xuất, `n` = giữ nguyên, `s` = làm ngược chiều (đổi bên giữ / bên bỏ). Dòng chưa quyết được giữ nguyên. Quyết định ghi thẳng vào file mà script đọc (`merge_review.csv`, `output/review_decisions.json`, `output/dup_check/*.csv`), sửa nhiều lần được; nếu sửa sau khi đã áp dụng, bước hiện "đã sửa sau khi áp dụng" và bấm áp dụng lại (các bước sau bị đặt lại).

## Dựng dữ liệu từ đầu (dòng lệnh)

```bash
python build_vingroup_cluster.py        # graph nền từ export_ner  -> data/vingroup_nodes.json, vingroup_relationships.json
python fetch_articles.py                # 10 bài Wikipedia         -> data/vingroup_wikidata_articles.json
# LLM (tốn token, cần ../kg-gen/.env); mỗi bài một lần, rồi gộp:
for k in vingroup vingroup_en vinfast vinhomes vinhomes_times_city vinhomes_ocean_park landmark_81 vincom_dong_khoi vinuni pham_nhat_vuong; do
  ../fpt/.venv/bin/python typed_extract.py $k --wide; done
python combine_typed.py typedwide       # -> output/typedwide_all
python -m unittest test_review_server test_dup_check test_spec_tools test_filter_kggen test_merge
```

## Khác với cụm FPT
- **Graph nền** `build_vingroup_cluster.py`: 16 brand lõi (Vingroup, VinFast, Vinhomes, Vincom, Vinmec, Vinpearl, Vinschool, VinUni, VinWonders, VinAI, VinES, VinBigData, VinID/One Mount, VinCommerce, VinFa, WinMart) + tổ chức/dự án chưa nối mà **tên bắt đầu** bằng tên một brand Vin (cửa hàng chỉ nhắc "Vincom" trong tên là khách thuê, bị loại). Vinamilk không thuộc Vingroup.
- **Bài nguồn:** Wikipedia không có bài riêng cho Vinmec, Vincom Retail, Vinpearl, Vinschool, VinWonders, WinCommerce (cả vi lẫn en); các công ty này chỉ được nhắc trong bài Vingroup (vi và en), VinFast, Vinhomes. Bài dài bị cắt ở 14.000 ký tự.
- `filter_kggen.ORG_START` thêm các tên Vin để suy kiểu node là Organization. `relation_spec.json` và các ví dụ trong prompt vẫn là ví dụ FPT (chỉ minh họa cho mô hình).
- `dup_check.py` ở đây luôn ghi đủ tiêu đề cột kể cả khi danh sách rỗng (bản trong `fpt/` chưa có sửa này).
