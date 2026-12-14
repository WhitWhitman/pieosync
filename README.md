# MindMake

**A second brain your AI operates, with you in control.**

[**Download MindMake 4.0 public beta 2 (recommended)**](https://github.com/WhitWhitman/pieosync/raw/refs/heads/main/downloads/MindMake-4.0-beta.2.zip) · [Quick Start PDF](https://github.com/WhitWhitman/pieosync/raw/refs/heads/main/downloads/MindMake-4.0-Guide.pdf) · [Keep or restore X3.0 beta.2](https://github.com/WhitWhitman/pieosync/raw/refs/heads/main/downloads/MindMake-X3.0-beta.2.zip) · [Release notes](RELEASE_NOTES.md)

I built MindMake so I could come back after a distraction without rebuilding the whole picture.

MindMake helps your AI keep track of your projects, decisions and next steps in files you own. You can ask where you left off, which idea you wanted to revisit and what still needs your approval.

## Start with 4.0

1. Unzip **MindMake-4.0** in a separate folder. Open **START_HERE.md** or the enclosed **MindMake-4.0-Guide.pdf**. Try the fictional rehearsal in a browser or use a local assistant with file access and Python 3.10 or later.
2. Give the assistant a private working folder and the starter message in **START_HERE.md**. Try one project at a time. Store the project copy and its history side by side, with a separate backup.
3. Start a new chat with access to the same files. Ask **“Where was I, what idea did we leave open, and what needs my decision?”**

An assistant can save a significant “what if” and its reason while you work. A fresh chat can check for missing records and pick up an open question. A saved suggestion grants no permission to act. The assistant can miss an idea. Nothing records conversations in the background.

**Use a PPI.** Put a versioned Portable Plug-in™ in **PPI Inbox**. When your assistant loads MindMake with local write access and follows AGENTS.md, Skill Maker automatically creates a job folder and a local skill. Load one helper at a time. PDFs need pdftotext or pypdf. Markdown works with Python alone. On Mac, leave **Skill Maker.command** open for continuous intake. PPIs are supplied separately.

**Find installed PPIs automatically.** For work that could use a helper, the assistant checks this workspace’s local PPI list first, even offline. Newly registered PPIs appear on the next lookup. It opens only the relevant helper, not all PPIs at startup. There is no bundled private catalog.

**Already using 3.0?** Keep your working folder intact. Follow **Brain/RC2.md** inside the beta for a supervised trial with one task and selected notes. Existing permissions, accounts, reminders and live tasks stay in 3.0. To roll back, keep any new 4.0 notes, reopen your original 3.0 folder and reconcile changes manually. The ZIP alone cannot restore personal data.

[Verify the 4.0 ZIP](downloads/SHA256SUMS-4.0-beta.2.txt) · [Read the test results](RELEASE_NOTES.md)

## X3.0 rollback and setup

[**Download MindMake X3.0 beta.2**](https://github.com/WhitWhitman/pieosync/raw/refs/heads/main/downloads/MindMake-X3.0-beta.2.zip) · [3.0 guide](https://github.com/WhitWhitman/pieosync/releases/download/v3.0.0-beta.1/MindMake-X3.0-Guide.pdf) · [Verify the 3.0 ZIP](downloads/SHA256SUMS-beta.2.txt)

For a fresh 3.0 setup, unzip the download, attach the MindMake folder in an AI app with local folder access and say **“Load up.”** Use your original working copy to recover existing work. Beta.2 keeps setup and migration ahead of the first work question.

Python 3.9+ runs 3.0 checks and task tools. The optional personal MCP needs Python 3.10+. Apple Reminders requires a Mac. Use one AI writer at a time.

## Feedback

[Report a problem](https://github.com/WhitWhitman/pieosync/issues/new). Tell us what app and system you used, what you tried, and what went wrong. Share a small example without private information.

This repository now focuses on MindMake. Earlier research remains in its Git history.
