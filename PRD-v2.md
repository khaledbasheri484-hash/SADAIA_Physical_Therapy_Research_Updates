# Product Requirements Document (PRD)
**Project Name:** Physical Therapy Research Updates Tracker  
**Prepared By:** Physical Therapist (Government Employee)  
**Document Status:** Initial Draft (Version 1.0)  

---

## 1. Objective
Provide a simple, reliable internal tool to display the latest published scientific research and studies across all physical therapy specialties. This enables the physical therapist and interested colleagues to stay up to date with new scientific findings in one place, with direct access to the original source to verify each study.

---

## 2. Users & Permissions
* **Target Users:**
  1. Tool Owner (Physical Therapist).
  2. Interested Colleagues (Physical therapy practitioners accessing via a shared private link).
* **Permissions:**
  * **Unified Read-Only Access:** All users (the tool owner and colleagues) have view-and-read-only permissions to browse studies and open their links. No user has permissions to manually add, edit, or delete content within the tool's interface.

---

## 3. Core Features
1. **Automated Weekly Fetch & Update:**
   * Automatically retrieve the latest physical therapy research studies exclusively from the specified sources **once a week every Saturday**.
2. **Study Browsing & Display:**
   * Display a clean, easy-to-browse list of new studies containing the following five fields for each entry:
     * Study Title.
     * Publication Date.
     * Journal or Source Name.
     * Study Abstract.
     * Direct Source Link (to the original webpage for verification).

---

## 4. Data & Sources
* **Approved Data Sources (Exclusively):**
  * **PubMed**
  * **PEDro**
  * **APTA** (American Physical Therapy Association)
  * **JOSPT.ORG** (Journal of Orthopaedic & Sports Physical Therapy)
  * *Note:* Fetching or displaying studies from any source outside these four databases is strictly prohibited.
* **Data Language:**
  * All research metadata (Title, Abstract, Journal Name) is stored and displayed **in English as published** in the original source without translation.
* **Stored Data & Visibility:**
  * Study metadata (Title, Date, Source, Abstract, Direct Link) is saved in the tool's database and is visible to all users who have access to the tool's link.

---

## 5. Constraints
1. **Technical Constraint (Non-Technical Owner):** The tool must be simple to operate and maintain, requiring no ongoing coding intervention or complex administration by the owner.
2. **Language Constraint:** Full reliance on English-language content as provided by the original sources, without providing Arabic translations for scientific texts.
3. **Access & Source Fragmentation Constraint:** Difficulty in manually tracking new publications across multiple platforms; therefore, the tool must aggregate updates strictly from the four designated sources and refresh automatically every Saturday.

---

## 6. Acceptance Criteria
The tool is considered successful and ready for use when the following criteria are verified through inspection and auditing:
1. **Source Accuracy:** All displayed studies originate exclusively from (PubMed, PEDro, APTA, JOSPT.ORG), with zero external sources included.
2. **Link Validity (Verification):** Every listed study includes a working direct link that navigates the user to the original study webpage for verification.
3. **Data Completeness:** All five required fields (Title, Publication Date, Journal/Source Name, Abstract, Direct Link) are displayed accurately in English without missing or corrupted text.
4. **Update Schedule Reliability:** The automated weekly update runs reliably every Saturday and surfaces newly published studies.
5. **Permission Enforcement:** The interface strictly enforces read-only access for all users, preventing any editing or deletion.

---

## 7. Out of Scope
* Searching or fetching data from any databases or websites outside the four specified sources.
* Translating study titles or abstracts into Arabic.
* Downloading or hosting full-text PDF files inside the tool (abstracts and direct links only).
* Manual addition, editing, or deletion of studies by users.
* Complex login systems or multi-tier user permission management.

---

## 8. Future Ideas
*(Note: These suggestions are outside the scope of the current version and may be considered for future iterations)*
* **Specialty Filtering:** Add filter buttons to categorize studies by physical therapy sub-specialties (e.g., Orthopaedics, Neurology, Pediatrics, Cardiopulmonary, Sports).
* **Keyword Search Bar:** Enable quick searching within saved studies by medical condition or therapeutic technique.
* **Weekly Notifications:** Send an email alert or digest every Saturday once the weekly update is complete.
* **Personal Bookmarks:** Allow individual users to star or bookmark studies of interest for later reference.
