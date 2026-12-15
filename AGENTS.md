# AGENTS.md - Project Context & Architecture

## System Overview
This project is an automated financial ingestion engine that processes emails and PDFs across 28 company entities (Real Estate and Dialysis divisions), generates standardized file names by analyzing document content, structures metadata into JSON payloads, and prepares `qbXML` imports for QuickBooks Desktop.

## Directory Paths
- Real Estate Root (Dropbox): `C:\Users\user\Dropbox\Company Documentation & Financial Backups — Real Estate`
- Dialysis Root (Google Drive): `G:\My Drive\Abdeen & Griffith\Company Documentation & Financial Backups — Dialysis`

## Target Workflow
1. Ingest email text and PDF attachments.
2. Index historical subfolder PDFs to infer user naming conventions (date logic, vendor abbreviations, unit tags, memo phrasing).
3. Extract metadata using Vertex AI / Gemini (Structured Output via Pydantic).
4. Stage renamed PDFs in target company subfolders.
5. Generate validated `qbXML` payloads for Checks, Bills, and Class/Unit assignments.

---

## Agent Guidance: Efficient Historical Naming Conventions & Resource Usage

To avoid excessive token burn, context bloat, and costly filesystem scans when determining file renames, agents **MUST** follow these resource-conserving procedures:

### 1. Zero-Token & Low-Cost Reference Layers (Lookup Order)
Do **NOT** walk entire Dropbox / Google Drive trees or dump hundreds of file paths into conversation context. Reference naming history using the following tiered hierarchy:

1. **`data/company_profiles.json` (Primary / Zero-Token Reference):**
   - Contains pre-computed profiles for entities: canonical tags (`tags_seen`), frequent document phrases (`doc_phrases`), vendor names (`vendors_seen`), unit patterns (`units_seen`), and vetted `sample_names`.
   - Read or query targeted entity keys from this file first instead of scanning directories.
2. **`data/historical_index.json` (Targeted Few-Shot Examples):**
   - Contains indexed historical files with extracted excerpts and amounts.
   - Use `qb_automation.services.pdf_indexer.relevant_examples(company_key, k=5)` or search by `company_key` rather than reading raw PDFs.
3. **`data/vendors.json`, `data/chart_of_accounts.json`, `data/classes.json`:**
   - Pre-harvested exact QuickBooks lists for vendor naming and account mapping.
4. **Targeted Directory Lookups (Fallback Only):**
   - If an entity is new or ambiguous, restrict filesystem listing to the single relevant property folder, filtering for the most recent 3–5 files (e.g. `sorted(os.listdir(entity_path))[-5:]`). Never perform global recursive walks across the entire repository or storage root.

### 2. Canonical Naming Grammar Reference
Filenames follow the strict canonical grammar defined in `qb_automation/services/convention.py` and `naming.py`:

```text
DATE DocPhrase [ref/detail] — [PayMethod] — Vendor — [Unit] — [detail] — [amount] — EntityTag.pdf
```

- **Separator:** Em dash flanked by single spaces (`' — '` / ` \u2014 `). Never hyphens `-` or en dashes `–` as primary separators.
- **Date:** `YYYY-MM-DD` for discrete bills/invoices/receipts; `YYYY-MM` for recurring monthly statements (Owner Statements, Bank Statements, GLs).
- **DocPhrase:** Vetted head phrases: `Bill`, `Invoice <num>`, `Payment Confirmation`, `Check <num>`, `Owner Statement`, `HOA Statement`, `Bank Statement`, `Mortgage Statement`, `Adjusted Secured Property Tax Bill`.
- **Amount:** Two decimal places (`89.40`, `432.49`). **Omitted** for recurring monthly statements (Owner Statements, Bank Statements).
- **Entity Tag:** Exact canonical tail matching the property folder (e.g. `Seco`, `Masters Cup Way`, `Granada Circle`, `Lebon Drive`, `Singing Wind`, `Sondrio Drive`, `Lenox Crest`, `Pompei Place`, `Ivy Point`).

### 3. Page Orientation & Check Rotation Normalization (Planned Feature)
- Scanned checks, remittance stubs, and receipts frequently arrive inverted (180°) or sideways (90°/270°).
- When processing and staging documents, run automated Orientation & Script Detection (OSD) via Tesseract/PyMuPDF to detect misaligned pages and apply lossless rotation metadata adjustments before filing.
- Detailed architecture and implementation specification: see `docs/features/CHECK_ROTATION_AUTODETECT.md`.

### 4. Execution & Context Hygiene
- Use python one-liners or targeted scripts to inspect text layouts rather than pulling multi-megabyte binary dumps or whole PDF pages into context.
- Once file inspection outputs are used, immediately drop spent outputs using context reduction (`ctx_reduce`) to keep conversation context compact and fast.


### 5. QuickBooks Desktop Integration (qbXML)
Agents are expected to bridge the extracted metadata directly into QuickBooks using the qbXML API via the Windows COM interface (win32com.client.Dispatch('QBXMLRP2.RequestProcessor')).

**Insertion Rules:**
- **App Name:** Always use the consistent connection string 'ARC Automated Bookkeeping' to avoid repeatedly triggering QuickBooks Administrator permission prompts.
- **Transaction Types:**
  - CheckAddRq: Used for standard bank withdrawals (e.g., F&M 6486, BofA 2265). CRITICAL: We must be careful not to accept the default check number when creating checks. NEVER omit <RefNumber> as it causes QB to auto-sequence. It must be either 'Online' or an intentional, explicit check number.
  - DepositAddRq: Used for incoming transfers (e.g., Management Fees). Omit <EntityRef> if the vendor/customer isn't strictly mapped to avoid rejection.
  - CreditCardChargeAddRq: Used for credit card registers (e.g., Visa 4267). Do not use CCChargeAddRq for creation, as the API requires CreditCardChargeAddRq.
- **Memo Formatting:** Memos strictly follow the word; word separator pattern (no space before the semicolon, one space after). Date ranges must use hyphens (e.g., 6/7/26 - 7/6/26). Avoid XML entity artifacts by using clean strings.
- **Ambiguity Fallback:** If a document lacks an explicit payment method (e.g., image-based scans missing a 'Paid by Visa' stamp), agents must perform a **Vendor History Consensus Check** (querying the last 5 transactions for that vendor) to determine the correct bank/credit account rather than blindly falling back to the default operating account.

### Core Bookkeeping & QBXML Constraints (Added from Session Learnings)
1. **App Name:** Always use 
p.OpenConnection2('', 'ARC Automated Bookkeeping', 1) to avoid triggering redundant permission modals.
2. **Memo Formatting:** 
   - Use strictly spaced semicolons for segments: attached to the preceding word, followed by one space (e.g., R&M payment; Invoice 622).
   - Preserve date-range hyphens exactly (e.g., 6/7/26 - 7/6/26).
   - Never use HTML encoded dashes (&#x2014;) as QBXML renders them literally.
   - Use lowercase nd in filenames/memos, never And. Never append .pdf to memos.
3. **Check Numbers (<RefNumber>):** NEVER omit <RefNumber> in a CheckAddRq. If omitted, QuickBooks auto-sequences the next physical check. Always pass an explicit physical check number or Online for ACH/EFT.
4. **No Accounts Payable (Bills):** Do not use BillAddRq for processing cash-basis workbench folders unless explicitly instructed. Treat them as paid transactions (CheckAddRq or CreditCardChargeAddRq).
5. **Vendor Consensus Check (Bank Routing):** If a PDF lacks explicit payment proof, query QB history for the last 5 payments to that vendor. 
   - *Crucial:* Group this check by Expense Account. A vendor may have split routing (e.g., AT&T Elevator hits BofA 2265, but AT&T TV/Internet hits Visa 4267).
6. **Historical Line Splits:** Always check historical transactions for line-item splits. 
   - Property taxes are split into 2 equal installments with Assessor IDs in the memo.
   - Bundled utilities (like AT&T) are often split into specific sub-accounts (TV, Internet, Phone).


### CRITICAL EXECUTION RULES FOR AI AGENTS

#### 1. No Silent Failures in QBXML
Agents must NEVER wrap win32com QBXML requests in a lazy try/except: pass block. You must explicitly parse the XML response.
* Check for statusCode="0".
* If it is not 0, you MUST extract the statusMessage from the response and print it.
* Do not assume a transaction was successfully inserted without verifying the statusCode.

#### 2. Windows Path Encoding Traps (Em-Dashes)
The user's filesystem heavily uses em-dashes in directory names (e.g., — Stephen's Workbench —). 
* The encoding bridge between Python, PowerShell, and Windows will mangle these characters if hardcoded.
* Agents must NEVER hardcode paths containing em-dashes.
* Always use glob or pathlib with wildcards (e.g., *Stephen*Workbench*/*Seco Canyon*) to let the OS dynamically resolve the true path before performing file operations.

#### 3. Pre-Flight Entity Checks (Dynamic Mapping)
Do not assume Vendor names, Account names, or Bank names are identical across the different company files. 
* Before injecting any AddRq, the agent MUST run an AccountQueryRq and/or VendorQueryRq to pull the exact Chart of Accounts and Name List for that specific file.
* Fuzzy-match your target names against the actual QB database to ensure perfect syntax before sending the payload.


## CRITICAL ARCHITECTURAL DIRECTIVE: ZERO-TOLERANCE VERIFICATION & NO BULLSHITTING

1. **NEVER ASSUME SUCCESS OR BULLSHIT**: Claiming an injection, modification, or file operation was successful without parsing and confirming return data is a critical violation. Blindly wrapping calls in 	ry/except: pass or trusting a generic success status code is strictly banned.
2. **MANDATORY POST-MODIFICATION QUERY**: When executing CheckModRq or any transaction modification, agents are **strictly forbidden** from trusting the modification response. You *must* issue a subsequent query (CheckQueryRq) and read back the physical amount/fields from the register to mathematically prove the database state changed.
3. **FILE SYSTEM CONFIRMATION**: Never claim a file has been renamed, moved, or processed without checking the target directory to verify the file physically exists at the expected path.

### Multi-Unit Class Aliasing and Strict Verification
- **Class Aliasing Danger:** When injecting transactions into a multi-unit company file (e.g., Del Monte 239 & 10), do not assume the QuickBooks Class name exactly matches the visual unit tag (e.g., assuming "Unit 10" when the class is simply "10"). Agents must perform a pre-flight ClassQueryRq to retrieve the exact internal class names before injecting ClassRef.
- **Strict Isolated Verification:** When verifying new transactions (CheckAddRq, CheckModRq), agents are forbidden from using blanket date/vendor queries (which can accidentally return historical data and cause false positives). Agents must capture the unique TxnID returned in the insertion/modification response, and execute a follow-up query filtering strictly by those specific TxnIDs to prove the physical database state matches the expected outcome.

### Never Trust Filenames for Invoice Splits or Convenience Fees
- **The Danger of Aggregation:** Agents must never rely solely on a PDF filename to construct QBXML. Filenames often omit convenience fees (e.g., a .75 fee making a .65 invoice a .40 payment) or aggregate multiple distinct payments into a single total (e.g., a ,263 invoice paid across three distinct Venmo drops on different dates). 
- **The Requirement:** Before constructing CheckAddRq or CreditCardChargeAddRq, agents MUST extract and parse the raw text of the PDF to verify exact payment dates, distinct splits, and final clearing amounts (including fees).
- **Payment Method Override:** If a user specifies a payment method in a prompt (e.g., "Paid by Visa 0722") or it is explicitly stated in the PDF text, this overrides any historical bank account defaults (like defaulting Las Vegas properties to Chase 1630).

### Generic Filename Resolution & Company Key Trap
- **The Danger of Generic Names:** Agents must not blindly run the extraction pipeline on generic filenames (e.g., Owner Packet.pdf, Invoice.pdf) without providing a company_key. If the filename lacks an entity hint, the pipeline will fail.
- **The Requirement:** The agent must first read the raw PDF text to locate the property address or entity name, dynamically map it to the correct backend company_key (e.g., egas_lenox_crest_series_4), and pass that key explicitly into the pipeline.
- **Tag Cleanup:** After extraction, agents must ensure the final filename uses the clean visual tag (e.g., Lenox Crest) and surgically strip out any leaked backend keys from the output.


### 4. Dialysis Division Invariant Naming Rules (ARC / GlobalCare / Clinics)
All GlobalCare billing consultancy invoices and ARC management fee invoices belong to entity **ARC** (ARC — American Renal Care) and must end in — ARC.pdf:
1. **GlobalCare Dialysis Consultancy Invoices:**
   - Format: YYYY-MM-DD Invoice <num> & Collection Backup for <Spelled Out Facility Name> — GlobalCare Dialysis Consultancy — <Month Year> collections — <amount> — ARC.pdf
   - Facilities must ALWAYS be spelled out:
     - LCD -> Laurel Canyon Dialysis
     - NKC -> Northridge Kidney Center
     - SCD -> Santa Clarita Dialysis
   - Amount: The actual invoice fee due to GlobalCare (not gross collections).
2. **American Renal Care Management Fee Invoices (10% Dues to Manager):**
   - Format: YYYY-MM-DD Invoice <num> to <Spelled Out Facility Name> — <Month> collections — <amount> — ARC.pdf
   - Facility names must be spelled out (Laurel Canyon Dialysis, Northridge Kidney Center, Santa Clarita Dialysis).
   - Suffix must always be — ARC.pdf (not the clinic initials).
