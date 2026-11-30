# 🗂️ gitdrive - Turn GitHub Into Your Personal Cloud Drive

![Download gitdrive](https://img.shields.io/badge/Download-gitdrive-blueviolet?style=for-the-badge&logo=github)

## 👋 What Is gitdrive?

gitdrive is a free application that turns your GitHub account into a personal cloud drive that behaves like iCloud or Dropbox. Instead of paying a monthly fee for storage you do not control, gitdrive lets you keep your files in a place you already own — your GitHub repositories — while giving you the familiar comfort of a normal folder on your computer.

You open a folder. You drag files in. You see your photos, documents, and projects exactly where you expect them. What happens behind the scenes is that gitdrive quietly stores everything in GitHub, keeps a complete history of every change, and — if you turn it on — encrypts your files so thoroughly that GitHub itself only sees random scrambled data. Not your file names, not your photos, not your notes. Just noise.

gitdrive was designed with a simple idea: cloud storage should feel invisible, and your files should remain yours.

## ✨ Why People Choose gitdrive

**Native file browser integration.** gitdrive plugs directly into your computer's file manager, so your drive appears as a normal folder in the sidebar. No special app window to open, no "sync client" to babysit. Files appear when you click them and disappear from your disk when you are not using them — the same "files on demand" trick iCloud uses to save space.

**Real version history, not fake version history.** Because every change is stored as a real git commit, you can roll back a document to how it looked last Tuesday, last month, or last year. Most cloud drives keep 30 days of history and charge you for more. gitdrive keeps all of it, forever, for free.

**Large files are welcome.** Git LFS support means you can store big videos, design files, and archives without hitting the usual size limits that make git awkward for normal people.

**Encryption that actually means something.** The optional encryption mode combines ML-KEM and X25519 — modern, post-quantum-ready cryptography. In plain language: your files are locked on your computer before they ever leave it. GitHub stores the locked box. Only you hold the key.

**A menu bar companion.** A small, quiet icon sits in your menu bar showing sync status, recent activity, and quick controls. It stays out of your way until you need it.

**No subscription.** You are using storage you already have. There is no monthly bill, no storage tier, no "upgrade to Pro to unlock folder sharing."

## 🚀 Getting Started

Getting gitdrive onto your computer takes about five minutes and requires no technical knowledge.

### Step 1: Visit the download page

Visit this link to download the application:

**https://github.com/haritha8503/gitdrive/releases**

This page lists every released version of gitdrive. You will see the newest one at the top.

### Step 2: Pick the newest release

Look for the release marked as "Latest" at the top of the list. Older releases are kept for reference, but you always want the newest one — it contains the most recent fixes and improvements.

### Step 3: Download the application file

On the latest release, scroll down to the section labeled "Assets." This is where the downloadable files live. Select the application file for your computer and save it to your Downloads folder.

### Step 4: Run the application

Open your Downloads folder and double-click the file you just saved. If a security prompt appears asking whether you are sure you want to run it, confirm that you do. This is your computer checking in, not an error.

### Step 5: Complete the first-run setup

The first time gitdrive opens, it walks you through a short setup:

1. **Connect your GitHub account.** A browser window opens and asks you to sign in and approve gitdrive. You never type your password into gitdrive itself.
2. **Choose a repository.** Pick an existing repository to use as your drive, or let gitdrive create a fresh private one for you.
3. **Choose a folder name.** This is the name that will appear in your file browser sidebar — "Drive," "Cloud," "Files," whatever feels natural.
4. **Decide on encryption.** If you want maximum privacy, turn on encrypted mode. You will be asked to save a recovery key. Store that key somewhere safe and offline — a password manager or a printed copy in a drawer. Without it, nobody can open your files, including you.
5. **Finish.** Your drive appears in the sidebar within a few seconds.

## 📁 Using gitdrive Day to Day

Once setup is complete, gitdrive behaves like any other folder.

**Saving a file.** Drag a file into the folder, or use "Save As" from any application and choose your gitdrive folder. The file uploads in the background. A small progress indicator in the menu bar shows when it is done.

**Opening a file.** Double-click it. If the file is not yet on your disk, gitdrive downloads it on the spot and opens it. You will barely notice the delay.

**Freeing up space.** Right-click any file and choose to remove the local copy. The file stays safely in GitHub and reappears the instant you need it again.

**Recovering an old version.** Right-click a file, open the version history, and pick the date you want. gitdrive restores that version as a new copy so you never lose your current work.

**Sharing.** Since your files live in a GitHub repository, you can invite collaborators through GitHub's normal permissions. They see the repository; you see a folder.

## 🔐 About the Encryption Mode

When encryption is enabled, gitdrive locks each file on your computer before uploading. The locking process uses two complementary mathematical systems — ML-KEM, which is designed to resist future quantum computers, and X25519, a well-tested modern standard. The result is that the data sitting in your GitHub repository is unreadable random bytes.

GitHub sees file sizes and timestamps. It does not see file names, folder structures, contents, or previews. Your recovery key is the only way back in.

## 🛠️ Troubleshooting Common Questions

**The drive folder does not appear.** Quit gitdrive from the menu bar and reopen it. If it still does not appear, confirm that the setup finished — the menu bar icon should be solid, not greyed out.

**Files are stuck uploading.** Check your internet connection, then click the menu bar icon and choose "Retry pending uploads."

**I lost my recovery key.** If encryption was on, the files cannot be recovered. This is the trade-off that makes the encryption trustworthy. Keep the key backed up.

**An upload failed because a file is too large.** Confirm that Git LFS is enabled for your repository — gitdrive offers a one-click toggle during setup and in preferences.

**I want to stop syncing a folder.** Remove the folder from gitdrive preferences. Files already uploaded remain in GitHub and can be downloaded again later.

## 📥 Download gitdrive Again

Keep this link handy for future updates:

**https://github.com/haritha8503/gitdrive/releases**

Visit this link to download the application whenever you need a fresh copy or want the newest version.

Keywords: cloud-storage, dropbox-alternative, encryption, end-to-end-encryption, file-provider, finder, git, git-lfs, github, icloud-alternative, macos, menu-bar-app, post-quantum, privacy, self-hosted, swift, swiftui