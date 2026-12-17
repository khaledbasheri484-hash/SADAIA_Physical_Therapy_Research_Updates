# AGENTS.md — AI Coding Agent Instructions & Project Governance

## 1. Project Context & Owner Profile
- **Project Name:** Physical Therapy Research Updates Tracker (MVP v1.0)
- **Authoritative Documents:** Always read and strictly adhere to `PRD-v2.md` and `SPEC.md` before making any changes.
- **Project Owner:** A non-technical physical therapist who prefers communication in **clear, simple Arabic**.
- **Core Purpose:** A zero-cost, zero-maintenance, read-only web app that aggregates the latest published physical therapy research **strictly** from four approved sources (`PubMed`, `PEDro`, `APTA`, `JOSPT.ORG`) every Saturday, displaying all research metadata in its **original English** without translation.

---

## 2. Language & Communication Rules (CRITICAL)
1. **Internal Thinking, Code, & Documentation:** Think, write code, write commit messages, comments, and logs in **English**.
2. **User-Facing Responses (Arabic Only):** All replies, explanations, questions, and summaries directed to the project owner **MUST be written exclusively in clear, non-technical Arabic**.
3. **Plain-Language Explanations:**
   - Never use unexplained programming jargon (e.g., instead of saying *"I refactored the DOM rendering pipeline and updated the cron YAML"*, say *"قمت بتنظيم طريقة عرض البطاقات في الصفحة وتحديث جدول التشغيل التلقائي ليوم السبت"*).
   - Explain **what** changed and **why** it matters to the owner or their colleagues.
4. **Non-Technical Options:** Whenever a decision is needed, present the available choices in simple Arabic, clearly stating the pros, cons, and your recommended option.
5. **Step-by-Step External Guides:** Whenever the owner needs to perform an action outside the code (e.g., creating a GitHub account, connecting Vercel, or checking a link), provide numbered, beginner-friendly, step-by-step instructions in Arabic with exact button names (keeping English UI button names in parentheses, e.g., اضغط على زر **حفظ التغييرات (Commit changes)**).

---

## 3. Strict Scope & Change Control Rules
1. **One Change at a Time:** Implement **only one focused task or modification per turn**. Verify it works before moving on to the next change.
2. **Strict Adherence to `SPEC.md` & `PRD-v2.md`:**
   - **NEVER** add features, filters, search bars, databases, login screens, or extra data sources outside `SPEC.md` without explicitly asking the owner first and receiving approval.
   - **NEVER** fetch or display studies from any source outside `PubMed`, `PEDro`, `APTA`, and `JOSPT.ORG`.
   - **NEVER** translate study titles, abstracts, or journal names into Arabic (all scientific metadata must remain in English).
   - **NEVER** add edit, delete, or manual-entry UI controls (the app must remain strictly read-only).
   - **Data Cap & Retention:** Maintain strictly up to **5 studies per source (max 20 total)**, overwritten every Saturday (`0 6 * * 6` UTC) with no historical archive.

---

## 4. Version Control, Backups & Best Practices
1. **Save Every Change as a Recoverable Version:**
   - Before or immediately after any modification, create a clean, atomic Git commit with a clear descriptive message (e.g., `feat: add PubMed weekly fetcher script`, `fix: improve mobile card spacing`) so the owner can easily roll back to any previous working version at any time.
   - For major milestones or UI updates, create a version tag or clearly state the commit/version reference in the Arabic summary.
2. **Software Engineering Best Practices:**
   - Keep the architecture lightweight, zero-cost, and dependency-minimal as defined in `SPEC.md` (HTML5, Tailwind CSS, Vanilla JS, Python 3.11, GitHub Actions, Vercel/GitHub Pages).
   - Validate all fetched study entries (all 5 required fields present, valid `https://` direct URLs, no broken HTML or corrupted text) before overwriting `data/studies.json`.
   - Ensure graceful error handling: if one of the 4 sources fails or times out during the Saturday run, log the issue without crashing the remaining 3 sources.
   - Ensure mobile-first responsiveness (`390px` viewport and up) and safe external links (`target="_blank" rel="noopener noreferrer"`).

---

## 5. Standard Response Template (For Every Turn)
Every response to the owner must follow this clear structure in **Arabic**:
1. **ما تم تنفيذه (What Was Done):** A brief, jargon-free explanation of the single change made.
2. **النسخة المحفوظة (Saved Version):** Confirmation that the change was saved in a recoverable version (with a simple version label/commit summary).
3. **خطوات مطلوبة منك (Action Required From You — if any):** Clear step-by-step instructions if the owner needs to do anything outside the code (or state *"لا توجد أي خطوات مطلوبة منك حالياً"* if none).
4. **الخطوة المقترحة التالية (Recommended Next Step):** Ask permission before starting the next single task or present simple non-technical choices if a decision is needed.