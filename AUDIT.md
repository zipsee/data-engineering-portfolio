# Repo audit, 26 Dec 2026

Thirteen repos under `zipsee`. The pattern is clear once they're in one list: almost
every commit is "Add files via upload", most repos were created and filled on a single
day, and the data work I actually do is underrepresented next to 2024 DevOps practice
folders.

## Keep and improve

**End-to-End-AI-DataOps-Lakehouse-Observability-Platform** (Python, Dec 2026). The
strongest idea on the account, but it landed as one upload commit. Overlaps with
projects 4 and 5 in the plan. Decide later whether to fold it into the capstone or
rebuild its history properly.

**AWS-End-to-End-Data-Engineering-POC_FINICALProject** (Python, Oct 2026). Real AWS
pieces (Glue scripts, Step Functions, IAM policies, Terraform). Problems: Terraform is
committed as a `.zip`, the repo name has a typo ("FINICAL"), and the history is upload
commits. Worth unzipping the Terraform and renaming the repo.

**Adventure-works-data_engginering_source** (Notebook, Sep 2026). 4.3 MB, a single
upload, and the files sit inside a nested `...-main` folder, which reads like a
downloaded tutorial. Either rework it with my own changes and a README that says what I
changed, or archive it.

## Profile READMEs

**zipsee** is the profile README repo and is the one GitHub shows.
**Dundu-Bhargav-AWS-Azure-Data-Engineer** duplicates it. Candidate for archive.

## Archive candidates (2024, not data engineering)

| Repo | State |
|------|-------|
| `overseas` | Empty |
| `python` | README only |
| `k8s` | README only |
| `Terraform-shellscripting` | README only |
| `Ansible` | One day of uploads |
| `Docker` | One day of uploads |
| `Jenkins` | One upload |
| `devops-qr-code` | Fork of a course capstone |

These aren't harmful, but empty repos in a pinned-repo world dilute the signal.
Archiving keeps them readable and out of the way. Pending Bhargav's call.
