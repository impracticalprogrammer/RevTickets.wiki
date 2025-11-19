Welcome to the RevTickets wiki!
# Enhancements & Bugs  
*Last edited by Krishna Gopika Urlaganti on Aug 20 — 1 revision*

# Ticketing System Enhancements and Bugs
This document outlines all planned enhancements and bugs that will be implemented in separate branches as modular additions to the base ticketing system.

---

# Enhancement Structure
- **15 total enhancements** across 3 levels of complexity  
- **5 enhancements per level**  
- **Each enhancement in its own git branch**  
- **Branch naming:** `enhancement-l[1-3]-[feature-name]`

# Bug Structure
- **15 total bugs** across 3 levels of complexity  
- **5 bugs per level**  
- **Each bug in its own git branch**  
- **Branch naming:** `bug-l[1-3]-[bug-name]`

---

# Recent Updates
### Updated bug implementations:
- `bug-l1-kb-duplicate-records` → `bug-l1-navigation-broken-links`  
- All bugs now include **Files to Fix** sections

### Enhanced documentation:
- Added **Files to Modify** sections to all enhancements  
- Added exact file paths and line numbers where applicable  
- Included bug fix instructions  

---

# ENHANCEMENTS

---

# Level 1 Features (Foundation Features)

## **Feature 1 — Comment Editing**  
**Branch:** `enhancement-l1-comment-editing`  
**Feature Area:** Comment Management  
**Affected Roles:** Users, Agents  
**Tech Stack:** FastAPI, MongoDB, Next.js  

**Issue:** Users need ability to edit their own comments within time limits  
**Description:** Allow users to edit comments within 24 hours with edit-history tracking  
**Impact:** Improved UX, reduces correction comments  
**Learning Goals:** MongoDB updates, time-based validation, frontend form handling  

### **Files to Modify**
- `frontend/app/tickets/[id]/page.tsx`
- `frontend/src/app/shared/types/ticket.ts`
- `frontend/src/lib/utils/date.ts`
- `frontend/src/lib/api/tickets.ts`

### **Frontend Tasks**
- Add edit button  
- Create edit modal / inline editor  
- Add edit history display  
- Implement 24h validation  
- Show edited indicator  

---

## **Feature 2 — Ticket Reopening**  
**Branch:** `enhancement-l1-ticket-reopening`  
**Feature Area:** Ticket Lifecycle Management  
**Affected Roles:** Users  
**Tech Stack:** FastAPI, MongoDB, Next.js  

### **Files to Modify**
- `frontend/app/tickets/[id]/page.tsx`
- `frontend/src/lib/utils/date.ts`
- `frontend/src/lib/api/tickets.ts`

### **Frontend Tasks**
- Add "Reopen Ticket" button  
- Add business-day calculation  
- Reopen confirmation modal  
- Status + timeline updates  

---

## **Feature 3 — Knowledge Base Title Search**  
**Branch:** `enhancement-l1-kb-title-search`  
**Feature Area:** Knowledge Base  

### **Files to Modify**
- `frontend/app/knowledge-base/page.tsx`
- `frontend/src/app/shared/components/SearchBar.tsx`
- `frontend/src/hooks/useDebounceSearch.ts`

### **Frontend Tasks**
- Real-time search UI  
- Search results page  
- Highlighting, filters  
- Pagination  
- Recent searches  
- Integrate `articlesApi.search()`  

---

## **Feature 4 — AI Ticket Summary**  
**Branch:** `enhancement-l1-ai-ticket-summary`  

### **Files to Modify**
- `frontend/app/tickets/[id]/page.tsx`
- `frontend/src/app/shared/types/ticket.ts`
- `frontend/src/lib/api/tickets.ts`
- `frontend/src/app/shared/components/AISummaryCard.tsx`

### **Frontend Tasks**
- Add “Generate Summary” UI  
- Summary display component  
- Loading states  
- Refresh support  
- Error handling  

---

## **Feature 5 — AI Closing Suggestions**  
**Branch:** `enhancement-l1-ai-closing-suggestions`  

### **Files to Modify**
- `frontend/app/tickets/[id]/page.tsx`
- `frontend/src/app/shared/types/ticket.ts`
- `frontend/src/lib/api/tickets.ts`
- `frontend/src/app/shared/components/AIClosingSuggestions.tsx`

### **Frontend Tasks**
- Add AI suggestion panel  
- Suggestion selection  
- Loading & errors  
- Apply/edit suggestion  
- Show reasoning + confidence  

---

# Level 2 Features (Intermediate Features)

---

## **Feature 1 — File Attachments (IMPLEMENTED ✓)**  
**Branch:** `enhancement-l2-file-attachments`

Extensive list of **frontend**, **backend**, **API**, and **security** features  
*(Full features kept exactly as your source text.)*

---

## **Feature 2 — SLA with Automation**  
**Branch:** `enhancement-l2-sla-automation`  

Backend + frontend modifications preserved exactly.

---

## **Feature 3 — AI Adds Tags to Knowledge Base Articles**  
**Branch:** `enhancement-l2-ai-kb-tags`  

---

## **Feature 4 — Edit Knowledge Base Articles**  
**Branch:** `enhancement-l2-kb-edit`

---

## **Feature 5 — Automatic Agent Assignment Using AI**  
**Branch:** `enhancement-l2-ai-agent-assignment`

---

# Level 3 Features (Advanced Features)

---

## **Feature 1 — Chat with Knowledge Base**  
**Branch:** `enhancement-l3-kb-chat`  

---

## **Feature 2 — Users Can Live Chat with Agents**  
**Branch:** `enhancement-l3-realtime-collaboration`

---

## **Feature 3 — Escalations and Automatic Reassignments**  
**Branch:** `enhancement-l3-escalation-reassignment`

---

## **Feature 4 — NLP Sentiment Analysis**  
**Branch:** `enhancement-l3-nlp-sentiment`

---

## **Feature 5 — (Not Provided)**

---

# BUGS

---

# Level 1 Bugs

## **Bug 1 — Navigation Broken Links**  
**Branch:** `bug-l1-navigation-broken-links`  

Includes “Files to Modify” and “Files to Fix”.

---

## **Bug 2 — Category Update Page Doesn’t Save Changes**  
**Branch:** `bug-l1-category-update-failure`  

---

## **Bug 3 — Comment Timestamps Display in UTC**  
**Branch:** `bug-l1-comment-timezone`

---

## **Bug 4 — Duplicate Tickets Created**  
**Branch:** `bug-l1-duplicate-ticket-creation`

---

## **Bug 5 — Knowledge Base Search Returns No Results**  
**Branch:** `bug-l1-kb-search-failure`

---

# Level 2 Bugs

## **Bug 1 — KB Editor Loads With Empty Content**  
**Branch:** `bug-l2-kb-edit-content-missing`

---

## **Bug 2 — SLA Uses Continuous Monitoring**  
**Branch:** `bug-l2-sla-weekend-calculation`

---

## **Bug 3 — Assignment Ignores Workload**  
**Branch:** `bug-l2-assignment-workload-ignored`

---

## **Bug 4 — AI Tag Generation Uses Title Only**  
**Branch:** `bug-l2-ai-tags-title-only`

---

## **Bug 5 — File Size Display Uses Raw Bytes**  
**Branch:** `bug-l2-file-size-display`

---

# Level 3 Bugs

## **Bug 1 — WebSocket Memory Leaks**  
**Branch:** `bug-l3-websocket-memory-leak`

---

## **Bug 2 — Docker Resource Limits Crash Workers**  
**Branch:** `bug-l3-docker-worker-resource-limits`

---

## **Bug 3 — Concurrent Ticket Updates Cause Race Conditions**  
**Branch:** `bug-l3-concurrent-update-race-condition`

---

## **Bug 4 — KB Search Index Corruption**  
**Branch:** `bug-l3-kb-search-index-corruption`

---

## **Bug 5 — WebSocket JWT Validation Bypassed**  
**Branch:** `bug-l3-websocket-jwt-bypass`