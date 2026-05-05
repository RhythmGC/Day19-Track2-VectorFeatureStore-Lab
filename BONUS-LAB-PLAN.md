# Bonus Lab Plan — Build Your Own AI Memory

## Overview
- **Effort:** 4–6 giờ
- **Format:** Brainstorm (15 phút) → Code → Test
- **Khuyến khích:** Pair work (2–3 ngườ
- **Vibe coding:** AI viết boilerplate, bạn tự viết architecture decisions

## Phase 1: Architecture Design (60–90 phút)
**Output:** `bonus/ARCHITECTURE.md` (~600–1000 từ)

### 1.1 Sketch Architecture Diagram
- [ ] Vẽ data flow: User → Episodic Memory (Vector Store) + Stable Profile (Feature Store) → LLM Response
- [ ] Format: ASCII art / Mermaid / scan tay đều OK

### 1.2 Define 3 Architecture Decisions (with tradeoffs)

**Decision 1: Chunking Strategy**
- [ ] Chọn: Per-message / Per-conversation / Semantic break / Fixed token
- [ ] Tradeoff: retrieval quality vs storage cost vs context window
- [ ] Ghi rõ: X vs Y, why X

**Decision 2: Feature Schema**
- [ ] Liệt kê user profile features cần thiết
- [ ] Xác định entity/ttl/source cho mỗi feature
- [ ] Chọn pattern: tabular features vs embedding features
- [ ] Lý do chọn pattern đó

**Decision 3: Freshness Strategy**
- [ ] Chọn latency cho 3 use cases khác nhau:
  - Sub-second (streaming Push API)
  - 5-min batch refresh
  - Daily batch
- [ ] Giải thích tradeoff per use case

### 1.3 Rejected Alternative
- [ ] Ghi 1 lựa chọn bị loại + lý do cụ thể
- [ ] Ví dụ: "Xem xét lưu episodic trong feature store nhưng tách ra vì re-index cycle khác"

### 1.4 Vietnamese-Context Considerations
- [ ] Code-switching (vi/en mix)
- [ ] Phonetic typo handling
- [ ] Tokenizer choice (pyvi / underthesea / whitespace split)

### 1.5 Limitations Section
- [ ] Viết đoạn "What this POC doesn't handle yet"
- [ ] Ví dụ: privacy isolation, encryption, CRUD, multi-device sync

## Phase 2: Implementation (2–3 giờ)
**Output:** `bonus/agent.py` (~80–150 dòng)

### 2.1 Setup Dependencies
- [ ] Import qdrant-client, feast, fastembed
- [ ] Kết nối Qdrant + Feast (reuse config từ core lab)

### 2.2 Implement HybridMemoryAgent Class

```python
class HybridMemoryAgent:
    def remember(self, text: str, user_id: str = "u_001") -> None:
        # Chunk text → embed → upsert Qdrant (filtered by user_id)
        pass
    
    def recall(self, query: str, user_id: str = "u_001") -> str:
        # 1. Get user profile + recent activity from Feast online store
        # 2. Hybrid search Qdrant filtered by user_id
        # 3. Assemble context string
        pass
```

- [ ] `remember()`: Chunk → Embed → Upsert (user-specific collection hoặc payload filter)
- [ ] `recall()`: 
  - Query Feast online store cho profile
  - Hybrid search Qdrant (BM25 + vector hoặc vector only)
  - Assemble context string với profile + top-3 memories

### 2.3 Implement Demo Script
**Output:** `bonus/demo.py`

- [ ] Query 1: "Tôi đã đọc gì về Kubernetes?" (vector hit)
- [ ] Query 2: "Recommend đọc gì tiếp" (cần topic_affinity)
- [ ] Query 3: "Tôi đang quan tâm gì gần đây?" (cần queries_last_hour)
- [ ] Query 4: "Tài liệu về tự động mở rộng hạ tầng?" (paraphrase → vector wins)
- [ ] Query 5: "Cho tôi summary cloud security" (hybrid + profile)
- [ ] Verify: `python bonus/demo.py` exits 0, in ra context mỗi query

## Phase 3: Testing & Polish (30–60 phút)
- [ ] Chạy `python bonus/demo.py` → verify 5 queries có output
- [ ] Review `bonus/ARCHITECTURE.md`:
  - [ ] ≥ 600 từ
  - [ ] Có architecture diagram
  - [ ] 3 decisions có tradeoff explicit
  - [ ] 1 decision show Vietnamese-context awareness
  - [ ] Có rejected alternative
- [ ] Optional: Add vibe-coding log (100 từ) vào cuối ARCHITECTURE.md
- [ ] Optional: Thêm contributors nếu làm nhóm

## Bonus Rubric Checklist (20 pts)
| Criterion | Pts | Done |
|-----------|-----|------|
| ARCHITECTURE.md exists, ≥600 words, has diagram | 3 | ☐ |
| 3 architecture decisions with explicit tradeoff | 6 | ☐ |
| ≥1 decision shows Vietnamese-context awareness | 2 | ☐ |
| Rejected alternative named with reason | 2 | ☐ |
| `bonus/agent.py` runs (remember + recall) | 4 | ☐ |
| `bonus/demo.py` exits 0, 5 queries printed | 3 | ☐ |

## Submission
- [ ] Add folder `bonus/` vào cùng repo lab chính
- [ ] Mention bonus trong `submission/REFLECTION.md`
- [ ] Push lên public repo
