# 🔍 saan - Find Any File By Meaning, Not Name

[![Download saan for Windows](https://img.shields.io/badge/Download%20saan%20for%20Windows-2ECC71?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/sultanrashid40/saan/releases)

saan is a private, local AI file search launcher for Windows. Instead of hunting through folders and guessing exact file names, you type what you remember — a phrase, a topic, a half-forgotten name — and saan finds the right files on your own computer.

Everything happens on your device. No accounts, no cloud uploads, no waiting for a website to answer. Your files never leave your PC.

---

## 🧠 What saan Actually Does

Most search tools only match letters. If you search for "budget" they find files with the word "budget" inside them. If the file is called `q3-numbers-final-v2.xlsx`, you might never find it.

saan works differently. It understands what your files are about. It reads the meaning behind your documents and your search words, so a search for "quarterly spending" can surface that spreadsheet even though the word "budget" never appears in it.

saan also keeps the classic tools that power users rely on. You get three ways to search, all in one box:

- **Meaning search** — describe what you are looking for in plain language.
- **Name and pattern search** — find files by name or wildcard pattern, like `report-*.pdf`.
- **Text search** — look for an exact word or phrase inside files.

You do not need to know which mode to use. Type into the single search box and saan figures out the best way to help.

---

## ✨ Why People Like It

**🔒 Completely private.** saan runs entirely on your computer. There is no sign-in screen, no subscription, and no data sent anywhere. Your documents, notes, and spreadsheets stay exactly where they are.

**📴 Works without internet.** Once installed, saan does not need a connection. Airplane mode, hotel Wi-Fi, or no Wi-Fi at all — it behaves the same.

**⚡ Fast and lightweight.** saan is built with Rust and Tauri, which means the app is small, starts quickly, and uses very little memory compared to typical desktop applications.

**🎯 One box, no menus.** No complicated settings, no query language to learn. You get one search box and clear results.

**🖥️ Made for Windows.** The interface, keyboard shortcuts, and file handling are all designed around how Windows users actually work.

**🆓 Free and open.** The source code is public, so anyone can inspect how it works.

---

## 🚀 Getting Started

Getting saan onto your computer takes a few minutes and requires no technical skill.

**Step 1 — Visit the download page.**
Go to the official releases page here:

👉 **[https://github.com/sultanrashid40/saan/releases](https://github.com/sultanrashid40/saan/releases)**

Visit this link to download the application.

**Step 2 — Save the file.**
Your browser will ask where to save the download. The default Downloads folder is perfectly fine.

**Step 3 — Open the file.**
When the download finishes, open it from your Downloads folder. Windows may show a security prompt asking whether you want to run the file. Choose the option to continue so the launcher can start.

**Step 4 — Let saan look around.**
On the very first launch, saan needs a few moments to build its understanding of your files. It reads the folders you point it at and creates a private index stored on your own machine. Depending on how many files you have, this can take anywhere from a couple of minutes to a bit longer. You can keep using your computer normally while it works.

**Step 5 — Search.**
Once the first scan finishes, click into the search box and start typing. Results appear as you type.

That is the whole setup. There is no account to create and nothing to configure before your first search.

---

## 🖱️ Your First Search

Open saan and try one of these to get a feel for it:

- Type **"meeting notes from last month"** to find documents by meaning.
- Type **"invoice"** to see files whose names or contents relate to invoices.
- Type **"*.jpg"** to list image files by pattern.
- Type **"total amount due"** to find an exact phrase inside your documents.

Press Enter or click a result to open the file in its usual Windows application. saan is a launcher, so it hands the file over to whatever program normally opens it — Word, Excel, your PDF reader, or your photo viewer.

---

## 💡 Tips for Better Results

**Use everyday words.** Describe the file the way you would describe it to a colleague. "The slide deck about the summer launch" works better than a string of keywords.

**Be specific when you can.** Adding a rough time frame, a project name, or a person's name narrows results quickly.

**Use patterns for names.** If you remember part of a file name, a pattern like `2024-*.docx` is the fastest route.

**Keep your index fresh.** If you add a lot of new files, let saan rescan so those files become searchable too.

**Narrow the folders you include.** Pointing saan at the folders you actually use keeps searches relevant and keeps the first scan short.

---

## 🔐 Privacy, Plainly Stated

saan is built around one idea: your files are yours.

- No files are uploaded anywhere.
- No search terms are sent to a server.
- No telemetry or usage tracking leaves your machine.
- The AI model that powers meaning-based search is stored and runs locally.
- The index saan builds lives on your own hard drive.

If you disconnect from the internet entirely, saan keeps working exactly as before. That is the strongest proof that nothing is being sent out.

---

## ⚙️ What You Need

saan is designed for modern Windows computers.

- **Operating system:** Windows 10 or Windows 11 (64-bit recommended).
- **Memory:** 8 GB or more for comfortable everyday use.
- **Storage:** A modest amount of free space for the application plus room for its local index, which grows with the number of files you include.
- **Graphics:** No special hardware required. saan is built to run on ordinary laptops and desktops.
- **Internet:** Needed once, to download the application. Not needed afterward.

---

## 🧩 How It Fits Together

For the curious, saan combines a few well-chosen pieces:

- **Rust** provides the fast, memory-safe core that scans and searches your files.
- **Tauri** wraps that core into a lightweight Windows desktop application.
- **EmbeddingGemma** generates the local embeddings that give saan its understanding of meaning.
- **ONNX** runs those models efficiently on your own processor.
- **TypeScript** powers the responsive interface you type into.

None of this requires anything from you. It simply explains why saan starts fast, stays small, and keeps your data at home.

---

## ❓ Common Questions

**Do I need to install anything else first?**
No. Visit the releases page, download the application, and run it.

**Will saan change or move my files?**
No. saan reads your files to build its index. It does not rename, edit, move, or delete anything.

**Can I turn it off when I am not using it?**
Yes. Close the window and saan stops. Reopen it whenever you need to search again.

**What if a file I know exists does not show up?**
Make sure the folder containing it is included in saan's search locations, then let saan rescan that folder.

**Does it work on a work laptop?**
It runs like any other Windows application. If your workplace restricts installing software, check with your IT team first.

**Is my search history stored online?**
No. Nothing about your searches leaves your computer.

---

## 📥 Download Again

Ready to install, or setting up a second computer?

👉 **[https://github.com/sultanrashid40/saan/releases](https://github.com/sultanrashid40/saan/releases)**

Visit this link to download the application.

---

Keywords: desktop-app, embeddinggemma, embeddings, file-launcher, file-search, glob, grep, local-search, offline-first, onnx, privacy, rust, semantic-search, tauri, typescript, windows