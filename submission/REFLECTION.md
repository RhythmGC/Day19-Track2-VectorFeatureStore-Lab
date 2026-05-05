# Reflection — Lab 19

**Tên:** Nguyễn Tri Nhân
**Cohort:** A20-K1-2A202600224
**Path đã chạy:** lite

---

## Câu hỏi (≤ 200 chữ)

> Trên golden set 50 queries, mode nào thắng ở loại query nào (`exact` /
> `paraphrase` / `mixed`), và tại sao? Khi nào bạn **không** dùng hybrid
> (i.e. khi nào pure BM25 hoặc pure vector là lựa chọn đúng)?

Tren golden set, exact queries (chua tu khoa ky thuat verbatim) thi BM25 thang vi match tu khoa truc tiep. Paraphrase queries thi vector tot hon BM25 vi hieu y nghia, du model English-leaning nen semantic chi o muc vua phai. Mixed queries thi hybrid thang ro vi ket hop duoc ca exact term va semantic. Toi khong dung hybrid khi: (1) yeu cau latency rat thap va query la exact-term (BM25 du); (2) query thuan semantic, it tu khoa ro rang, de muon dung embedding-only; (3) chi muon he thong don gian, chi phi tinh toan thap. Luu y: NB3 P99 cao do may yeu va tai nguyen han che, du da warm-up; vi vay ket qua latency khong the so sanh voi may manh hon.

---

## Điều ngạc nhiên nhất khi làm lab này

Latency giam ro sau khi warm-up, cho thay cold start anh huong manh den P99.

---

## Bonus challenge

- [ ] Đã làm bonus (xem `bonus/`)
- [ ] Pair work với: không có
