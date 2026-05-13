# 📋 User Test Plan: Project Atlas / Private Spotlight

**Team:** 11 (Stanford CS 194)

---

# 1. Welcome & Orientation

> "Thank you for helping us test our private local search tool. We are building this for users who want the power of an AI-driven search (like Raycast or Spotlight) but want their data to remain 100% private and on-device. Today, you'll be testing our functional prototype and the speed/relevance of our backend search."

---

# 2. Setup & Environment

To simulate a long-term user experience without compromising actual privacy, we have prepared a test environment:

- **Hardware:** M-series Mac with 16GB RAM (to support the local LLM)
- **Data Seed:** Pre-populated directory containing 5,000+ technical documents, code snippets, and PDFs to simulate months of file accumulation
- **Backend:** Ollama running locally to handle reranking logic

---

# 3. Test Scenarios (Workflows)

Please perform the following tasks and think out loud while completing them.

| Task # | Scenario | Goal |
|---|---|---|
| 1 | **The Vague Search** | Search for *"that script about data cleaning."* Observe whether the reranker finds the specific `.py` file even if the word "cleaning" is not in the title. |
| 2 | **Deep File Inspection** | Trigger the Atlas Overlay on a complex PDF and attempt to extract a summary using the local backend. |
| 3 | **Performance Stress** | Rapidly fire 5 different queries in a row and check for UI lag ("jank") or backend crashes. |
| 4 | **Privacy Audit (A/B Test)** | Compare two result sets — one raw and one reranked — and evaluate which feels more human and context-aware. |

---

# 4. Feedback Mechanism: The "GitHub Issue" Hybrid

We will use live teammate observation combined with GitHub Issue templates.

## Observation Process
- One team member will observe the user's interaction flow and take notes throughout testing.
- If a bug or high-value suggestion occurs, the observer will immediately create a GitHub issue using our standardized labels.

## GitHub Issue Categories
- `[UI/UX]` — Overlay or interface feedback
- `[Backend/Latency]` — Search speed or backend performance issues
- `[Relevance]` — Cases where the reranker fails to retrieve an expected file

---

# 5. Intervention Policy

## Initial Phase
We will not intervene immediately if users get stuck. We want to observe where the UI or backend indexing fails to guide users naturally.

## Recovery Phase
If the local LLM hangs (a known risk), we will manually recover the backend so testers can continue exploring the remaining features.

---

# ⚙️ Backend-Specific Vetting

During testing, we will specifically monitor the following backend behaviors:

1. **File Descriptor Leaks**
   - Monitor whether memory usage increases significantly after opening 10+ files through the Atlas overlay.

2. **Indexing Collisions**
   - Test whether newly added files are detected by the backend without requiring a restart.

3. **Reranking Latency**
   - Track "Time-to-Result" performance.
   - If reranking exceeds 2 seconds, a performance optimization issue will be groomed for the next sprint.

---

# 📌 Actionable Results Organization (Wiki Template)

| Feedback / Issue | Category | Priority | Proposed Fix |
|---|---|---|---|
| "Search took 5 seconds for a PDF" | Performance | High | Quantize the reranking model |
| "Overlay blocked the exit button" | UI/UX | Medium | Adjust Atlas z-index layering |
| "Found the file but title was cut off" | Backend | Low | Update file descriptor metadata parser |

---

# 🧠 Early Tester Feedback Notes

- Questions arose about how Atlas handles newly added files.
- Current system requires re-scraping or manual refreshing.
- Interest was expressed in automated indexing capabilities.
- Testers asked whether iMessage search could eventually be supported.
- Strong interest in robust semantic search and NLP-based reference retrieval.
- Some users compared Atlas to tools like Open Claude.
- Privacy-first offline querying was consistently viewed as a valuable differentiator.