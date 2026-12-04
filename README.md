# People & Phone OSINT Toolkit – 20 Tools

An automated **Open Source Intelligence (OSINT)** toolkit for **people and phone intelligence**, built as a Google Colab notebook. It installs and runs **20 OSINT tools** against a phone number, email address, username, full name and (optionally) a domain, saves every tool's output, and builds a **tool comparison sheet** automatically.

> **Course:** Open Source Intelligence (OSINT) – Individual Practical Assignment
> **Author:** _your name_

---

## ⚠️ Ethics & Legal Disclaimer

This project is for **educational purposes only**.

- Investigate **only your own** details, or those of a person who has given **written consent**.
- **Passive OSINT only:** no hacking, no logging in to other people's accounts, no contacting the target.
- Results may contain personal data. **Never publish the `results/` folder, the results ZIP, or notebook outputs.**
- Comply with the terms of service of every website and API used, and with local data-protection laws.

The notebook includes a mandatory **consent checkbox** and will not run without it.

---

## 📁 Repository Structure

```
├── OSINT_People_Phone_20_Tools.ipynb   # Main Google Colab notebook (run this)
├── people_phone_intelligence.py        # Exported copy of the notebook code (for reference)
├── comparison_sheet.csv                # Tool comparison results
└── README.md
```

> The `.py` file is an export of the Colab notebook. Lines starting with `!` are Colab shell commands, so it is meant to be **read**, not run with plain `python`. Use the notebook in Google Colab to run the project.

---

## 🧰 The 20 Tools

| # | Tool | Category | Input | What it does | API key |
|---|------|----------|-------|--------------|---------|
| 1 | phonenumbers | Phone | Phone | Offline validation: country, original carrier, line type, time zone | No |
| 2 | PhoneInfoga | Phone | Phone | Phone scan + generated search-engine footprint queries | Optional |
| 3 | Ignorant | Phone | Phone | Checks if the number is linked to Instagram / Snapchat / Amazon | No |
| 4 | NumVerify | Phone | Phone | API validation: carrier, line type, location | Yes (free) |
| 5 | Veriphone | Phone | Phone | Second validation API to cross-check Tool 4 | Yes (free) |
| 6 | Holehe | Email | Email | Checks which websites the email is registered on | No |
| 7 | h8mail | Email | Email | Email breach hunting | Optional |
| 8 | XposedOrNot | Email | Email | Free data-breach lookup (alternative to Have I Been Pwned) | No |
| 9 | Email DNS recon (dnspython) | Email | Email | MX/TXT records → identifies the mail provider | No |
| 10 | Gravatar | Email | Email | Public avatar / profile linked to the email | No |
| 11 | Sherlock | Username | Username | Username search across ~400 sites | No |
| 12 | Maigret | Username | Username | Username search + profile data extraction | No |
| 13 | Socialscan | Username / Email | Both | Checks if username / email is taken on major platforms | No |
| 14 | Blackbird | Username / Email | Both | Username and email account enumeration | No |
| 15 | Social-Analyzer | Username | Username | Profile detection with metadata and confidence rating | No |
| 16 | WhatsMyName | Username | Username | Checks ~650 sites using the WhatsMyName dataset | No |
| 17 | theHarvester | People / Domain | Domain | Emails, names, hosts and IPs linked to a domain | Optional |
| 18 | ExifTool | Image | Photo | Extracts photo metadata (camera, dates, GPS, author) | No |
| 19 | Google Dorks | Search engine | All | Generates targeted Google search queries (manual review) | No |
| 20 | Epieos + web tools | Email / Phone | Email, Phone | Generates links for Epieos, WhatsApp, Truecaller, HIBP, WhatsMyName | No |

---

## 🚀 How to Run (Google Colab)

1. Open [Google Colab](https://colab.research.google.com) → **File → Upload notebook** → select `OSINT_People_Phone_20_Tools.ipynb`.
2. *(Optional)* Add free API keys for Tools 4 and 5: click the 🔑 **Secrets** icon in the left sidebar and add:
   - `NUMVERIFY_KEY`: from [numverify.com](https://numverify.com)
   - `VERIPHONE_KEY`: from [veriphone.io](https://veriphone.io) (verify your email address first)

   Switch **Notebook access** on for both. Without keys, Tools 4 and 5 are marked *Skipped*.
3. Run the cells **top to bottom** (▶ or **Shift + Enter**):
   - **Step 1:** installs all tools (5–10 minutes). Red *dependency conflict* messages are warnings and can be ignored.
   - **Step 1b:** installs theHarvester with its own Python 3.14 using `uv`.
   - **Step 2:** loads helper functions and shows an install check (✅ / ❌ per tool).
   - **Step 3:** enter the target details in international phone format (e.g. `+92…`) and tick **CONSENT_CONFIRMED**.
   - **Tools 1–20:** run one by one. Username tools (11–16) take a few minutes each.
   - **Final step:** builds `comparison_sheet.csv` and downloads all results as a ZIP.

**Tip:** Colab disconnects after a period of inactivity, and the installed tools and results are lost when it does. Mount Google Drive and save results there to keep them, and re-run Steps 1–3 after reconnecting.

---

## 📤 Output

| Output | Description |
|--------|-------------|
| `results/NN_ToolName.txt` | Raw output of each tool (colour codes removed) |
| `results/comparison_sheet.csv` | Per-tool category, install method, cost, API requirement, status, run time and output size, plus columns to fill in for findings, accuracy, ease of use and limitations |
| `osint_results.zip` | Everything above, downloaded automatically |

---

## 🔍 Key Observations from Testing

- **Cross-validation is essential.** Username tools disagreed widely. An account should only be treated as confirmed when **several independent tools** (and a manual check) agree.
- **False positives are common.** Sherlock and Social-Analyzer flagged login walls and "page not found" pages as profiles. Unique usernames gave reliable results; short, generic usernames returned hundreds of accounts belonging to **different people**.
- **OSINT confirms that an identifier exists, not who owns it.** Attribution needs corroborating evidence.
- **Phone validation tools agreed** on validity, country and line type, but differed on carrier detail (some APIs return blanks for Pakistani numbers).
- **Cloud IP limitations.** Colab runs on Google datacenter IPs, so some sites rate-limit or block requests (bot protection, access denied), which reduces coverage.
- **theHarvester is strong for domain/infrastructure recon** (subdomains, IPs) but weak for people intelligence without API keys.
- **Metadata depends on the source.** Social-media images are usually stripped of EXIF/GPS. Original files can reveal the author, the creating software and the location.

---

## ⚙️ Known Issues & Workarounds

| Issue | Workaround |
|-------|-----------|
| `theHarvester requires Python >=3.14` | Installed separately with `uv tool install --python 3.14` (Step 1b) |
| Tools 4 / 5 show *Skipped* after adding keys | Keys are read fresh from Colab Secrets each run. Check the secret names match exactly and notebook access is on |
| Veriphone returns `403 – Email address not verified` | Verify your Veriphone account email, then re-run Tool 5 |
| `NameError: name 'run_cmd' is not defined` | The runtime was restarted. Re-run Step 2 and Step 3 |
| `await connected: disconnected` | Colab runtime timed out. Reconnect and re-run Steps 1–3 |
| Pip *dependency conflict* warnings | Harmless; they affect preinstalled Colab libraries this project does not use |

---

## 🛠️ Technologies

Python 3 · Google Colab · `subprocess` · `requests` · `phonenumbers` · `dnspython` · `pandas` · `uv` · ExifTool · Go-based PhoneInfoga binary

---

## 📚 Credits

All tools belong to their respective authors and are used under their own licences: [PhoneInfoga](https://github.com/sundowndev/phoneinfoga), [Ignorant](https://github.com/megadose/ignorant), [Holehe](https://github.com/megadose/holehe), [h8mail](https://github.com/khast3x/h8mail), [Sherlock](https://github.com/sherlock-project/sherlock), [Maigret](https://github.com/soxoj/maigret), [Socialscan](https://github.com/iojw/socialscan), [Blackbird](https://github.com/p1ngul1n0/blackbird), [Social-Analyzer](https://github.com/qeeqbox/social-analyzer), [WhatsMyName](https://github.com/WebBreacher/WhatsMyName), [theHarvester](https://github.com/laramies/theHarvester), [ExifTool](https://exiftool.org), [XposedOrNot](https://xposedornot.com), [Gravatar](https://gravatar.com), [NumVerify](https://numverify.com), [Veriphone](https://veriphone.io), [Epieos](https://epieos.com).

This repository only automates and compares these tools for educational purposes.
