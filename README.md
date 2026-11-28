<p align="center">
  <img src="assets/readwing.png" alt="Readwing" width="112" height="112">
</p>

<h1 align="center">Readwing</h1>
<p align="center">A quiet home for your books. An offline EPUB and PDF reader for Android.</p>
<p align="center">
  <a href="https://github.com/ka2le/Readwing/releases/latest/download/Readwing.apk"><strong>Download the APK</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ka2le/Readwing/releases/latest">Release notes</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ka2le/Readwing/issues">Report a problem</a>
</p>

Readwing puts your own books on a browsable shelf and opens them in a full-screen reader. Pick up where you left off, adjust the page to suit your eyes, and read without an account or internet connection.

**Android 9 or newer · EPUB & PDF · No account · Works offline**

## Download and install

1. On your Android phone or tablet, [download **Readwing.apk**](https://github.com/ka2le/Readwing/releases/latest/download/Readwing.apk).
2. Open the downloaded file from your browser or the **Downloads** folder.
3. If Android asks, allow **Install unknown apps** for the browser or file manager opening the APK. The wording varies by device.
4. Tap **Install**, then **Open**. You can turn that installation permission off again afterward.

Download the **APK** under the release's **Assets**. GitHub's **Source code (zip)** and **Source code (tar.gz)** downloads are not Android installers. Google Play and Android Studio are not needed.

To update, install the latest APK over your existing Readwing installation. An update signed with the same app identity keeps your library, reading positions, and settings. Readwing does not automatically download updates.

Each release includes **SHA256SUMS.txt** if you want to verify your download. On Windows, run `Get-FileHash .\Readwing.apk -Algorithm SHA256` and compare the result with the checksum in that release.

## Your first book

1. Open Readwing and choose **Find EPUBs on this phone** to discover locally stored EPUB files. If requested, grant **All files access** in Android settings and return to the app.
2. To choose a specific collection or add PDFs, use **Settings → Add a folder**. Readwing includes books in its subfolders.
3. Tap a book to start reading. Drag left or right to turn pages; tap the page to open the reading wheel.

Readwing starts with an empty library. Bring your own DRM-free books; no books, accounts, or personal library data are bundled with the app. Cloud-only files must be downloaded to your device first.

## Made for reading

- **A shelf for your collection.** Browse book spines and covers, search titles and authors, or switch to a list. Organize with shelves, tags, series, favourites, and pins.
- **Pages that follow your hand.** Choose Instant, Slide, Hinge, Side fold, or Corner curl, with adjustable turn duration and vibration.
- **Your page, your settings.** Day and night modes, text and screen brightness, EPUB text size, and publisher or default fonts. Each book remembers its reading position and preferences.
- **Find your place.** Jump by chapter, page, or percentage. EPUB page numbers adapt to your text size and screen; PDFs retain their original pages.
- **Keep track of your collection.** Mark books read or unread, review possible duplicate editions, and export or import collection organization.
- **Notes beside the passage.** Select EPUB text to copy or annotate it. PDF text selection and annotations require Android 15 or newer and a PDF with embedded selectable text.

For PDFs, pinch to zoom and drag to pan. Return to **Fit page** to turn pages. Night mode inverts PDF colours, including illustrations.

## Optional Sir Knote connection

Readwing reads books independently. A compatible **Sir Knote Android app**, installed on the same device, adds a shared **Books to get** checklist and linked **Book notes**.

- Edit your reading wishlist in Readwing's Settings or in Sir Knote.
- Save comments attached to selected passages, and open the corresponding note in Sir Knote.
- Return from a passage reference in Sir Knote to the book in Readwing.

The connection stays on the device and needs no account or server. If Sir Knote is unavailable, Readwing keeps local comments and queued edits so they can reconnect later. Sir Knote holds the connected notes once synchronized.

Sir Knote is a separate app and is not included in this APK. Its browser version cannot provide the Android connection; use compatible Android versions of both apps.

## Permissions and privacy

Readwing has **no internet permission**. Books, reading positions, settings, and local annotation caches stay on your device. The app contains no sign-in, advertising, or analytics service.

| Access | What it is used for |
| --- | --- |
| Selected folders | Read books from folders you choose in Android's file picker. |
| All files access | Optional phone-wide EPUB discovery, including accessible shared storage and SD cards. You can use selected folders instead. |
| Storage access on older Android versions | Read local books. |
| Modify system settings | Optional phone-wide brightness control. Without it, brightness changes affect only the reading window. |
| Vibration | Optional page-turn and shelf feedback, following Android's touch-feedback setting. |

Android still protects other apps' private storage. Readwing cannot search books held only inside another app's private library.

Normal reading and library organization leave your book files in place. **Gather books into one folder** is a separate, explicitly chosen action that moves files to your selected destination after verifying each copy.

Clearing Readwing's app data or uninstalling it removes its saved library state, reading progress, settings, and unsynchronized local notes. Clearing or uninstalling Sir Knote removes its own saved notes. Exporting collection organization is not a complete backup of reading progress or notes.

## Supported books and troubleshooting

- **Formats:** unencrypted, reflowable EPUBs and ordinary PDFs. DRM-protected books, fixed-layout EPUB fidelity, EPUB scripts and media overlays, interactive PDF forms, and PDF reflow are not supported.
- **No books found?** Confirm the files are stored locally. Phone-wide discovery looks for EPUBs; add a folder to include PDFs. Use **Refresh folders** after adding files.
- **A folder stopped opening?** Select the original folder again to restore Android's access permission.
- **Cannot select PDF text?** Text selection needs Android 15+ and embedded text. Scanned pages need OCR before their text can be selected.
- **Android refuses an update?** Check that the installed app and downloaded APK use the same signing identity. Removing the installed app also removes its saved state.

Found a problem? [Open an issue](https://github.com/ka2le/Readwing/issues) with your Android version, Readwing version, book format, and the steps that reproduce it. Avoid posting private books, notes, or device information.

---

This repository provides Readwing downloads and user documentation. The installable app is in [Releases](https://github.com/ka2le/Readwing/releases).
