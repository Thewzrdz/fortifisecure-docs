# Security self-assessment

This is a self-assessment carried out by Sebastian Perez with an AI agent, not a third-party audit or certification.

- Date of the assessment: 2026-12-09
- Commit assessed: `556057ae8fea6ebe57094f6a6a26e61e88ece0ea` on `main` ("FortifiSecure user guide and demo")
- Scope: every file in this repository at that commit and its full git history: `README.md`, `docs/FortifiSecure-guide.pdf` and the four files in `media/` (a GIF, an MP4 video and two PNG images). The repository has no code, no package manifest, no build and no running service. The FortifiSecure application is in https://github.com/Thewzrdz/fortifisecure-lite and was assessed there. Nothing was sent to https://fortifisecure.com from this assessment of the documentation.

## Tools and versions

| Tool | Version | Where it ran |
|---|---|---|
| gitleaks | 8.30.1 | Locally (built with Go 1.27.4) and in CI (release binary, SHA-256 checked) |
| ExifTool | 13.67 | Locally, read only |
| Python | 3, standard library only | Locally, byte search of every tracked file |
| zizmor | 1.33.1 | Locally with uvx and in CI (offline mode) |
| yamllint | 1.38.0 | Locally with uvx and in CI |
| gh | 2.100.0 | Reading repository settings and enabling private vulnerability reporting |

The media files were also looked at frame by frame (contact sheets of the GIF and the video, and each PNG) for visible secrets or personal data.

## Checks run and results

| Check | Command | Result |
|---|---|---|
| Secret scan, full history, all branches | `gitleaks git --redact --log-opts="--all" -v .` | Clean. On `main`: 1 commit scanned, no leaks found. On this branch with all branches: 4 commits scanned before this file was added, no leaks found. CI repeats it on every push. |
| Env or key files ever committed | `git log --all --pretty=format: --name-only \| sort -u` and a search for `.env`, `.pem`, `.key`, `.p12`, `.pfx`, `id_rsa`, `credentials` | Clean. 8 paths in history, none of these. CI repeats the tree check on every push. |
| Dependency vulnerabilities | Looked for `package.json`, `requirements.txt`, `go.mod` and other manifests | Not applicable. There is no package manifest and no dependency. |
| Static analysis | None | Not applicable. There is no code. |
| Metadata of the PDF | `exiftool -a -G1 -s docs/FortifiSecure-guide.pdf` | 3 pages. Title `guide.html`, Producer `Skia/PDF m152`, Creator `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/152.0.0.0 Safari/537.36`, create and modify date 2026-11-16 22:39:34 UTC. No author, user name, email, path or location. The Creator string names the browser and operating system used to print it (open finding 4). No JavaScript, launch action or embedded file was found. The text holds two URLs, `http://testsafebrowsing.appspot.com/s/malware.html` (a public test page) and `https://fortifisecure.com`, and tells readers not to paste private data. |
| Metadata of the video | `exiftool -a -G1 -s media/fortifisecure-demo.mp4` | Encoder `Lavf63.1.101`, all QuickTime and track dates zero, handler names only. No author, device, location, user name or path. |
| Metadata of the GIF | `exiftool -a -G1 -s media/fortifisecure-demo.gif` | GIF89a, 960 x 540, 591 frames, 65.67 s. No comment, XMP or application text. |
| Metadata of the PNG images | `exiftool -a -G1 -s media/fortifisecure-poster.png media/social-preview.png` | Only image structure tags (size, bit depth, colour type). No text chunk, EXIF, XMP, software, author or date. |
| Byte search of every tracked file | Python regular expressions for email addresses, `C:\Users\...` and `/home/...` or `/Users/...` paths and private IPv4 ranges | Clean. 0 matches in every file. |
| Visible content of the media | Contact sheets of the GIF and the video frames, and each PNG, read by eye | Clean. The frames show the FortifiSecure console checking the public test URL above, with public provider data (public IP addresses of Google, engine names, scores). No API key, token, email, phone number, user name, local path, private IP, browser profile, other tab or notification is visible. |
| Markdown links | The CI step that resolves every relative link in the tracked `.md` files against `git ls-files` | Clean. Every relative link points to a tracked file. External links are not checked. |
| Workflow analysis | `uvx zizmor==1.33.1 --offline .github/workflows` | Clean, no findings. With `--persona=pedantic`: 1 informational (anonymous-definition) and 1 low (concurrency-limits) (open finding 5). |
| YAML lint | `uvx yamllint==1.38.0 --strict -d "{extends: relaxed, rules: {line-length: disable}}" .` | Clean. |
| Workflow token | Read the workflow and `gh api repos/Thewzrdz/fortifisecure-docs/actions/permissions/workflow` | Clean. `permissions: contents: read`, `persist-credentials: false`, no secrets used, repository default token is read. `actions/checkout` is pinned to the full commit SHA of v7.0.1 and gitleaks is checked against its release SHA-256. |
| README commands | From a fresh clone: `git clone https://github.com/Thewzrdz/fortifisecure-docs.git` and `cd fortifisecure-docs` | Both succeeded and the three files named in the README were present. |
| SECURITY.md | Looked for the file and ran `gh api repos/Thewzrdz/fortifisecure-docs/private-vulnerability-reporting` | Missing, and private vulnerability reporting was disabled. Fixed, finding A. |
| Repository settings (read only, one change) | `gh api` on the repository, branch protection, rulesets and vulnerability alerts endpoints | Secret scanning and push protection are enabled. `main` has no branch protection and no ruleset, Dependabot alerts are disabled and commits are not signed (open findings 1 to 3). Private vulnerability reporting was enabled during this assessment; it is the only setting changed. |

CI runs on every push and every pull request (`.github/workflows/ci.yml`, job `security`). The repository had no CI before this change.

## NIST SP 800-218 SSDF v1.1 practices

Practice IDs and names are quoted from NIST SP 800-218, Secure Software Development Framework (SSDF) Version 1.1, February 2022 (https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218.pdf). This repository holds documents and media from one person, with no code and no releases, so most practices are not applicable or only partly met.

| ID | Practice | Status | Evidence |
|---|---|---|---|
| PO.1 | Define Security Requirements for Software Development | Not applicable | No software is developed here. The only requirement that applies, no secrets or personal data in published files, is checked in CI and in this review. |
| PO.2 | Implement Roles and Responsibilities | Not applicable | One maintainer holds every role. |
| PO.3 | Implement Supporting Toolchains | Met | `.github/workflows/ci.yml` runs gitleaks, the tree check, the link check, yamllint, zizmor and the SECURITY.md check on every push and pull request. |
| PO.4 | Define and Use Criteria for Software Security Checks | Partly met | A leak, a tracked env or key file, a broken relative link, a yamllint or zizmor finding or a missing reporting link fails the run. `main` has no branch protection, so a red run does not block a merge (open finding 1). |
| PO.5 | Implement and Maintain Secure Environments for Software Development | Partly met | CI uses GitHub-hosted runners with a read-only token and no persisted credentials. The machine used to record the media was not assessed. |
| PS.1 | Protect All Forms of Code from Unauthorized Access and Tampering | Partly met | GitHub access control, secret scanning and push protection are enabled. `main` is not protected and commits are not signed (open findings 1 and 3). |
| PS.2 | Provide a Mechanism for Verifying Software Release Integrity | Not applicable | There are no releases. |
| PS.3 | Archive and Protect Each Software Release | Not applicable | There are no releases. The git history on GitHub is the archive. |
| PW.1 | Design Software to Meet Security Requirements and Mitigate Security Risks | Not applicable | No software is designed here. |
| PW.2 | Review the Software Design to Verify Compliance with Security Requirements and Risk Information | Not applicable | No software design. The threat model below covers the repository itself. |
| PW.4 | Reuse Existing, Well-Secured Software When Feasible Instead of Duplicating Functionality | Met | CI reuses pinned, published tools (gitleaks, yamllint, zizmor, actions/checkout) instead of custom scripts, except two short shell checks. |
| PW.5 | Create Source Code by Adhering to Secure Coding Practices | Not applicable | No source code. |
| PW.6 | Configure the Compilation, Interpreter, and Build Processes to Improve Executable Security | Not applicable | Nothing is built. |
| PW.7 | Review and/or Analyze Human-Readable Code to Identify Vulnerabilities and Verify Compliance with Security Requirements | Met | The only code is the workflow; zizmor and yamllint check it on every push, and this review read every file. |
| PW.8 | Test Executable Code to Identify Vulnerabilities and Verify Compliance with Security Requirements | Not applicable | No executable code. |
| PW.9 | Configure Software to Have Secure Settings by Default | Partly met | The workflow token is read only by default and in the file. There is no other software to configure. |
| RV.1 | Identify and Confirm Vulnerabilities on an Ongoing Basis | Partly met | gitleaks and the tree check run on every push. There is no scheduled run. Private vulnerability reporting is now enabled. |
| RV.2 | Assess, Prioritize, and Remediate Vulnerabilities | Partly met | Each finding below has a severity and is fixed with a commit or listed as open with a reason. There is no written process or time frame. |
| RV.3 | Analyze Vulnerabilities to Identify Their Root Causes | Not met | No root cause review is done beyond this assessment. |

## Threat model: MITRE ATT&CK techniques and MITRE D3FEND countermeasures

ATT&CK IDs and names were checked on attack.mitre.org on 2026-12-09 (ATT&CK content v20.1); each page loaded with HTTP 200 without a redirect and was not marked deprecated or revoked. D3FEND IDs and names were checked on d3fend.mitre.org (D3FEND 1.6.0) the same day.

| Threat | ATT&CK technique | D3FEND countermeasure in this repository |
|---|---|---|
| Someone reads the public repository, its history and the media metadata for names, paths, addresses or other details about the owner or the app | T1593.003 Search Open Websites/Domains: Code Repositories (https://attack.mitre.org/techniques/T1593/003/) | Gap. The media metadata was reviewed by hand in this assessment, but no automated metadata check runs in CI. |
| A key, token or password ends up in a document, a screenshot or a later commit | T1552.001 Unsecured Credentials: Credentials In Files (https://attack.mitre.org/techniques/T1552/001/) | D3-CS Credential Scrubbing (https://d3fend.mitre.org/technique/d3f:CredentialScrubbing/): gitleaks over the full history and the env or key file check on every push; push protection is enabled. Text inside images and video is not scanned automatically. |
| A compromised GitHub Action or a tampered gitleaks download runs in CI | T1195.001 Supply Chain Compromise: Compromise Software Dependencies and Development Tools (https://attack.mitre.org/techniques/T1195/001/) | D3-FH File Hashing (https://d3fend.mitre.org/technique/d3f:FileHashing/): the gitleaks archive is checked against its SHA-256 before it runs. `actions/checkout` is pinned to a full commit SHA and the Python tools to exact versions. |
| A pull request changes the workflow so CI runs attacker code | T1677 Poisoned Pipeline Execution (https://attack.mitre.org/techniques/T1677/) | D3-UAP User Account Permissions (https://d3fend.mitre.org/technique/d3f:UserAccountPermissions/): the workflow token is limited to `contents: read`, the workflow uses `pull_request` and not `pull_request_target`, no secrets are passed and checkout does not keep the token. `main` is not protected (open finding 1). |

## Findings fixed

| ID | Severity | Finding | Fix |
|---|---|---|---|
| A | Low | No SECURITY.md and private vulnerability reporting disabled, so there was no private way to report a problem. | Setting enabled on 2026-12-09 and confirmed with a GET. `cf03b2b`: SECURITY.md with https://github.com/Thewzrdz/fortifisecure-docs/security/advisories/new. |
| B | Low | No CI, so a secret or key file added later would not be caught. | `3c0327a`: workflow on every push and pull request with gitleaks, the env or key file check, the relative link check, yamllint, zizmor and the SECURITY.md check. |
| C | Informational | The README said the application source is private. It is public in Thewzrdz/fortifisecure-lite, so readers looking for the code to review were sent nowhere. | `fe79ea3`: the README links the application repository. |

## Findings still open

| ID | Severity | Finding | Why it is open |
|---|---|---|---|
| 1 | Medium | `main` has no branch protection or ruleset, so a failing CI run does not block a merge and history on `main` can be rewritten. | Repository setting; out of scope for this change. |
| 2 | Low | Dependabot alerts and version updates are disabled, so a new release of the pinned `actions/checkout` is not proposed automatically. | Repository setting; out of scope for this change. |
| 3 | Low | Commits are not signed. | Needs a signing key set up by the owner. |
| 4 | Informational | The PDF Creator field names the browser and operating system used to print the guide (`HeadlessChrome/152.0.0.0` on `Windows NT 10.0`). It holds no personal data. | Removing it means rewriting the PDF, and the media and documents were not to be changed in this assessment. |
| 5 | Low | zizmor in pedantic mode reports no concurrency limit and one unnamed definition in the workflow. | Style findings, not exploitable. |

## Review

Reviewer: Sebastian Perez, repository owner. The checks were run and this file was drafted with the AI agent named at the top. No third party reviewed this work.
