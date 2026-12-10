# FortifiSecure

Free threat intelligence triage in one paste. No account. https://fortifisecure.com

![FortifiSecure demo](media/fortifisecure-demo.gif)

[Watch the full 66-second video](media/fortifisecure-demo.mp4) | [PDF guide](docs/FortifiSecure-guide.pdf)

## What it is

FortifiSecure is a free web console for quick threat intelligence checks. You paste one indicator. It asks three outside services about it and shows one combined result. There is no account and no sign-in. It lives at https://fortifisecure.com.

The three services are VirusTotal, urlscan and AbuseIPDB. The console was built by Sebastian Perez, a certified SOC analyst.

## How to read it

Read this page on GitHub, watch the demo above, or open the 3-page PDF guide. To keep a local copy:

    git clone https://github.com/Thewzrdz/fortifisecure-docs.git
    cd fortifisecure-docs

Then open `README.md`, `docs/FortifiSecure-guide.pdf` or `media/fortifisecure-demo.mp4` in any viewer. The application source is in https://github.com/Thewzrdz/fortifisecure-lite.

## Not built yet

- No accounts, and no scan history shared between devices.
- One target per lookup. No bulk lookup and no file upload: files are checked by hash.

The security self-assessment of this repository is in [SECURITY-AUDIT.md](SECURITY-AUDIT.md).

## What you can paste

- An IP address (the console labels IPv4 input)
- A domain, such as example.com
- A URL, such as a full http link
- A file hash: MD5, SHA-1 or SHA-256

The page works out the type in your browser before it sends anything. While you type, a small label shows what it detected. If the input is not one of these types, you see "Not a supported IP, domain, URL, or hash." and nothing is submitted.

Not every service takes every type:

| You paste | VirusTotal | urlscan | AbuseIPDB |
|---|---|---|---|
| IP | yes | not applicable | yes |
| Domain | yes | yes | yes |
| URL | yes | yes | yes |
| Hash | yes | not applicable | not applicable |

For a domain or URL, AbuseIPDB checks the address the site resolved to.

## How to read the result page

Press Run triage. The page moves to a result address and shows a pending state. The three provider cards fill in as each service answers. A domain or URL scan took about 19 to 23 seconds in testing. An IP or hash that VirusTotal had already seen came back in under two seconds.

**Overall verdict.** One label for the whole target. We saw "No threats detected", "Suspicious" and "Malicious".

**Threat confidence.** A percentage next to the verdict.

**Evidence line.** One sentence that says why. It names the VirusTotal engine count, the AbuseIPDB result and the urlscan result, with a few engine names.

**Contributing.** Small tags show which providers fed the verdict.

**Provider cards.**

- VirusTotal: counts of malicious, suspicious, undetected and harmless engines, the list of engines that flagged the target, and any categories.
- urlscan: a browser capture of the page, a score, a malicious yes or no, resolved IPs and domains.
- AbuseIPDB: confidence, ISP, usage type, country, total reports, recent categories and recent report text.

Each card ends with a link that opens that provider's own report. There are also "copy summary" and "copy link" buttons. The button shows a check mark after you press it.

## Worked example

We scanned http://testsafebrowsing.appspot.com/s/malware.html. Google publishes it as a test page for browser warnings.

- The console returned Malicious with 100% confidence after about 23 seconds.
- Evidence: 11 of 93 VirusTotal engines flagged it. The cards show 9 malicious and 2 suspicious. Kaspersky, G-Data and Google Safe Browsing were among them.
- urlscan scored it 0 and did not mark it malicious. The capture was a nearly blank page.
- AbuseIPDB listed the two server addresses as whitelisted, with 0 reports.

The verdict followed VirusTotal. The other two cards did not disagree loudly, but they did not confirm it either. Read all three cards, not only the verdict.

## In a SOC shift

- One paste replaces opening three provider sites for the same indicator.
- The result is one combined view. A "copy summary" button is on the page (we did not check what text it copies).
- "Copy link" gives a result address you can share. It stays valid for 30 minutes on the server.
- There is no account, so it works on any workstation with a browser.
- Your own scan history stays on your device and does not depend on the 30-minute window. Click a history entry to reopen the saved result.

## Limits

- It reports what three providers say. It does not replace an investigation.
- Server results expire after 30 minutes. After that, only the copy saved in your own browser remains. An unknown or expired result address shows "Scan was not found or has expired."
- History is stored in your browser. Clearing it or using another device removes it.
- Provider quotas are small. Avoid repeated scans of the same target.
- What you submit can be visible to urlscan and VirusTotal. Never paste internal, private or sensitive URLs, hostnames or hashes.
- Known quirks we saw:
  - 1.1.1.1 came back Suspicious at 60% because one of 92 VirusTotal engines flagged it, while AbuseIPDB listed it as whitelisted. A well-known public resolver should not read as suspicious. Check the evidence line before you act.
  - The EICAR test file hash came back Malicious at 100%. Antivirus engines do flag it, but the console does not say it is a harmless test file.
  - A URL can be Malicious while the evidence line says "urlscan clean".
  - The same file gave 65 of 74 engines for its MD5 and 61 of 74 for its SHA-256. Each lookup used a VirusTotal report from a different time.
  - On a phone-width screen the input hint is cut off, and on a wide screen two statistic labels on the VirusTotal card overlap.

## About

Built by Sebastian Perez, a SOC analyst who holds CompTIA Security+ and CySA+. The application source is in https://github.com/Thewzrdz/fortifisecure-lite. This repository holds the user guide and demo.

Documentation and media in this repository are copyright Sebastian Perez.

- https://fortifisecure.com
- https://eugeniosebastianperez.com
