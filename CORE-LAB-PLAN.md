# Core Lab Plan — Day 19 Vector + Feature Store

## Phase 0: Environment Setup (15 phút)

- [x] Chọn path: **Lite** (khuyến nghị, ~700MB RAM) hoặc Docker (full stack)
- [x] Chạy `bash setup-lite.sh` hoặc `bash setup-docker.sh`
- [x] Verify: `make verify-lite` hoặc `make verify-docker`
- [ ] Chạy `make seed` để generate corpus + golden queries
- [ ] Start Jupyter: `make lab` → mở <http://localhost:8888>

## Phase 1: Notebook 01 — Embeddings & Index (30 phút)

**Mục tiêu:** Index 1000 vectors vào Qdrant + similarity search

- [ ] Embed corpus 1000 docs bằng `fastembed`
- [ ] Upsert vào Qdrant collection `lab19`
- [ ] Verify: `client.count("lab19").count == 1000` → screenshot
- [ ] Chạy top-5 keyword query (tiếng Việt) → screenshot kết quả
- [ ] Chạy paraphrase query (không có literal "cloud") → verify top-5 dominated by `cloud` topic
- [ ] Đọc vibe-coding callout ở cuối notebook

**Deliverable:** Screenshot indexed 1000 vectors + paraphrase query result

## Phase 2: Notebook 02 — Hybrid Search RRF (45 phút)

**Mục tiêu:** Implement BM25 + vector + RRF, đánh giá Precision@10

- [ ] Implement `search_hybrid` với công thức RRF: `1/(k + rank)`, rank 1-based
- [ ] Chạy benchmark trên 50 golden queries
- [ ] Tạo bảng Precision@10: 3 mode (keyword/semantic/hybrid)
- [ ] Verify: hybrid > keyword AND hybrid > semantic (avg)
- [ ] Tạo slice table theo query type: `exact`/`paraphrase`/`mixed`
- [ ] Verify: hybrid wins on `mixed`, vector on `paraphrase`, BM25 on `exact`

**Deliverable:** Screenshot bảng Precision@10 + slice table

## Phase 3: Notebook 03 — Search API & Benchmark (45 phút)

**Mục tiêu:** FastAPI endpoint + đo P50/P95/P99 latency

- [ ] Start API: `make api` (port 8000)
- [ ] Test endpoint `/search?q=...&mode=...` → verify `SearchResponse` có `latency_ms`
- [ ] Chạy benchmark script để đo latency 3 mode
- [ ] Warm-up: chạy 10 query trước khi đo
- [ ] Verify: Hybrid P99 server-side < 50ms
- [ ] Screenshot API response + bảng latency

**Deliverable:** Screenshot API response + P50/P95/P99 table

## Phase 4: Notebook 04 — Feast Feature Store (60 phút)

**Mục tiêu:** 3 feature views + materialize + online lookup + PIT join

- [ ] Định nghĩa 3 feature views trong `app/feast_repo/feature_views.py`
- [ ] Chạy `feast apply` → verify 3 views registered (`feast feature-views list`)
- [ ] Chạy `materialize-incremental` → verify log có rows materialized
- [ ] Test `get_online_features(user_id="u_001")` → screenshot result
- [ ] Benchmark 100 online lookups → report P99 (target < 10ms)
- [ ] Thực hiện PIT join via `get_historical_features()` → verify 3 rows × N features
- [ ] Nếu lỗi: xoá `app/feast_repo/registry.db` và chạy lại

**Deliverable:**

- Screenshot `feast apply` stdout
- Screenshot online lookup result
- Screenshot PIT join DataFrame

## Phase 5: Submission Prep (15 phút)

- [ ] Đảm bảo 4 notebooks đã chạy xong (giữ output cells)
- [ ] Chụp screenshots cho từng notebook → lưu vào `submission/screenshots/`
- [ ] Viết `submission/REFLECTION.md` (≤ 200 từ):
  - Mode nào thắng khi nào và tại sao?
  - Khi nào KHÔNG nên dùng hybrid search?
- [ ] Verify reproducible: `make clean-lite` → `bash setup-lite.sh` → `make benchmark`
- [ ] Push lên GitHub repo **public**

## Rubric Checklist (100 pts)

| # | Criterion | Done |
|---|-----------|------|
| 1 | 1000 vectors indexed | ☐ |
| 1 | Top-5 keyword query visible | ☐ |
| 1 | Paraphrase query correct cluster | ☐ |
| 2 | RRF implemented correctly | ☐ |
| 2 | Hybrid avg Precision@10 > kw/sem | ☐ |
| 2 | Slice table by query type | ☐ |
| 3 | `/search` returns valid response | ☐ |
| 3 | P50/P95/P99 table printed | ☐ |
| 3 | Hybrid P99 < 50ms | ☐ |
| 4 | `feast apply` 3 views success | ☐ |
| 4 | `materialize-incremental` success | ☐ |
| 4 | Online lookup valid | ☐ |
| 4 | 100-call P99 reported | ☐ |
| 4 | PIT join 3 rows returned | ☐ |
| — | Reproducible from clean setup | ☐ |
