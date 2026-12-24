# CPA Google Drive Client Folder Tree & Naming Template

Use a consistent structure inside your firm's own Google Drive so every partner and seasonal preparer finds documents in seconds without chasing emailed attachments.

## Recommended Top-Level Hierarchy

```text
Clients/
  2027/
    LastName_FirstName_or_EntityName/
      01_Intake_and_Engagement/
        2027-01-15_Engagement-Letter_Signed-Copy.pdf
        2027-01-15_Prior-Year-Return_2026_1040.pdf
      02_Income_Forms/
        2027-01-31_W2_EmployerName.pdf
        2027-02-10_1099-NEC_PayerName.pdf
        2027-03-01_K1_PartnershipName.pdf
      03_Deductions_and_Credits/
        2027-02-05_1098_Mortgage.pdf
        2027-02-12_Charity-Receipts.pdf
      04_Business_or_Rental/
        2027-02-18_Schedule-C_PL-Summary.pdf
        2027-02-20_Schedule-E_Lease-and-Expenses.pdf
      05_Workpapers_Internal/
      06_Final_Returns_and_Deliverables/
        2027-04-02_Final_2026_Federal-State-Return.pdf
```

## File-Naming Pattern

```text
YYYY-MM-DD_DocType_SourceOrEntity[_Status].ext
```

Examples:
- `2027-01-31_W2_AcmeCorp.pdf`
- `2027-02-14_1099-DIV_Fidelity.pdf`
- `2027-03-02_Engagement-Letter_Signed-Copy.pdf`

## Quick Hygiene Rules

1. Keep one folder per tax year so prior-year returns never collide with current uploads.
2. Put internal workpapers in `05_Workpapers_Internal/` and never share that subfolder with clients.
3. Ask clients to return signed engagement letters as an uploaded PDF copy inside `01_Intake_and_Engagement/` (note: upload links are not KBA e-signature workflows).
4. Stop asking clients to email SSN-bearing PDFs directly; route uploads through a private link connected to your Drive folder.

Customize your pattern interactively with the free browser-only [Client Folder Naming Builder](https://fidmatic.com/free-tools/client-folder-naming-builder?utm_source=github&utm_medium=repo&utm_campaign=firm-intake-ops-kit).
