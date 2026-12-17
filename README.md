# e-HostelFix — Software Design Document (SDD)

**BIK20303 Software Design | Section 2 | Group 7 | Semester 1, Session 2026/2027**
Faculty of Computer Science and Information Technology (FSKTM), UTHM
**Lecturer:** Dr Nur Liyana binti Sulaiman

> Smart Hostel Maintenance & Work Order Ticketing System — one system that records, routes, tracks and pays for hostel maintenance work in UTHM residential colleges.

---

## 📌 Project Status

**Current status:** `[PLACEHOLDER: e.g. SDD complete, PDL modules in progress]`
**Last updated:** `17/12/2026`

---

## 👥 Team

| Name | Matric No. | GitHub | PDL Module / Branch |
|---|---|---|---|
| Aideed Iqmal bin Ismail | CI250014 | `@[PLACEHOLDER]` | `[PLACEHOLDER: module]` / `[PLACEHOLDER]-pdl` |
| Ibrahim bin Bib Azman | CI250095 | `@[PLACEHOLDER]` | `[PLACEHOLDER: module]` / `[PLACEHOLDER]-pdl` |
| Mohamad Najmi bin Kamis | CI250091 | `@[PLACEHOLDER]` | `[PLACEHOLDER: module]` / `[PLACEHOLDER]-pdl` |
| Aliff Soufi bin Yahaya | CI250061 | `@[PLACEHOLDER]` | `[PLACEHOLDER: module]` / `[PLACEHOLDER]-pdl` |

---

## 🎯 About the System

e-HostelFix replaces manual complaints and unverified contractor claims with a full audit trail from **complaint → approval → work order → verification → payment**.

**Users**

| Role | What they do |
|---|---|
| Resident Student (mobile) | Report faults with a photo, track ticket status, give feedback |
| Admin (desktop) | Approve tickets, assign contractors, verify work, view KPI dashboard |
| Contractor (mobile) | Accept jobs, submit completion with proof of purchase |

**Upgraded features**

| # | Feature | Summary |
|---|---|---|
| 1 | Rule-Based Fault Triage & Priority Suggestion | Keyword rules suggest category and severity during approval; admin can override |
| 2 | Contractor SLA Scoring & Vendor Payment Gateway | Weighted contractor score; payment calculated from fixed rate schedule and released via sandbox gateway |

**Out of scope:** real payment gateway deployment, live UTHM database integration (mocked), ML/LLM features.

---

## 📁 Repository Structure

```
BIK20303-Group7-SDD/
├── README.md          ← You are here
├── SDD.md             ← Living SDD + PDL pseudocode for each module
├── archive/           ← Original submitted report (PDF)
│   └── s2-group-7-final-project-report.pdf
└── [PLACEHOLDER: extra folders, e.g. diagrams/, prototype/]
```

---

## 📖 SDD Contents (IEEE Std 1016, adapted)

| Section | Content |
|---|---|
| 1.0 Introduction | Purpose, scope, references, definitions |
| 2.0 System Overview | Description, users, functions, flow, assumptions, constraints |
| 3.0 System Architecture | Subsystem DFDs, package diagram, class / sequence / state diagrams, design rationale |
| 4.0 Data Design | ERD and data dictionary |
| 5.0 Component Design | Function index and per-function design (Auth, Ticket, Work Order, Contractor, Payment & SLA, Notification) |
| 6.0 Human Interface Design | Student, Contractor and Admin screens |
| 7.0 Requirements Matrix | Requirement-to-design traceability |
| 8.0 Appendices | Supporting material |

---

## 🧩 PDL Modules (Phase C)

| Module | Author | Branch | PR |
|---|---|---|---|
| `[PLACEHOLDER: e.g. Authentication & Resident Verification]` | `[PLACEHOLDER]` | `[PLACEHOLDER]-pdl` | `#[PLACEHOLDER]` |
| `[PLACEHOLDER: e.g. Ticket Management]` | `[PLACEHOLDER]` | `[PLACEHOLDER]-pdl` | `#[PLACEHOLDER]` |
| `[PLACEHOLDER: e.g. Work Order Management]` | `[PLACEHOLDER]` | `[PLACEHOLDER]-pdl` | `#[PLACEHOLDER]` |
| `[PLACEHOLDER: e.g. Payment & SLA Scoring]` | `[PLACEHOLDER]` | `[PLACEHOLDER]-pdl` | `#[PLACEHOLDER]` |

---

## 🔗 Links

| Resource | Link |
|---|---|
| Figma prototype | `[PLACEHOLDER: URL]` |
| Visual Paradigm diagrams | `[PLACEHOLDER: URL or path]` |
| Final report (PDF) | [`archive/s2-group-7-final-project-report.pdf`](archive/s2-group-7-final-project-report.pdf) |

---

## 🔀 Git Workflow Used

1. Leader creates repo, invites all members
2. Each member clones and works on their own branch (`name-pdl`)
3. Push branch → open Pull Request
4. Peer review with ≥ 2 SQA comments per PR
5. Merge into `main`

```bash
git clone https://github.com/[PLACEHOLDER: LEADER-USERNAME]/BIK20303-Group7-SDD.git
cd BIK20303-Group7-SDD
git checkout -b yourname-pdl
git add SDD.md
git commit -m "Added PDL pseudocode for assigned module"
git push -u origin yourname-pdl
```

---

## ✅ Lab Checklist

- [ ] Structured repository (README.md, SDD.md, /archive)
- [ ] PDL contributions from every member merged into `main`
- [ ] Merge conflict resolved (visible in PR history)
- [ ] ≥ 2 SQA review comments on each PR
- [ ] Contributors graph shows all members; URL submitted on LMS

---

## 📜 Reference

- BIK20303 / BIE20203 Software Design, Group Project Instruction Manual, FSKTM, UTHM
- IEEE Std 1016, Software Design Descriptions
- Budgen, D., *Software Design*, 2nd ed., Addison-Wesley
