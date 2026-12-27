<div align="center">

<img src="https://github.com/user-attachments/assets/5c032610-0f25-4e0c-8be7-59eaae43fd32" alt="Pasto icon" width="96" />



# Pasto

### Your clipboard, remembered.

A fast, private clipboard manager for Windows. Press **Alt+V** and paste anything you copied before.

[![Download for Windows](https://img.shields.io/badge/Download-Pasto--Setup.exe-2ea44f?style=for-the-badge&logo=windows)](../../releases/latest)
[![Version](https://img.shields.io/badge/version-1.0.1-blue?style=for-the-badge)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows)](../../releases/latest)

[**Download**](../../releases/latest) · [Pro](#pasto-pro) · [Screenshots](#screenshots) · [Shortcuts](#keyboard-shortcuts) · [FAQ](#faq)

</div>

---

## Stop copying the same thing twice

You copy a link. Then a code snippet. Then a screenshot. Later, you need the link again. Most clipboard tools keep only one item, so the link is gone.

Pasto keeps your last copies in a small searchable list. It runs in the tray, opens with one hotkey, and works fully offline. Your history stays on your PC. No account. No cloud. No tracking.

## Features

- **One hotkey.** Press **`Alt+V`** to open Pasto at your cursor. Press **`Escape`** to close it.
- **Remembers text and images.** Links, code, colors, errors, and screenshots. It finds duplicates and moves them back to the top.
- **Search as you type.** Type a few words and find that link or error message from last week in a second.
- **Keyboard first.** Move with **`↑`** / **`↓`**. Press **`Enter`** to copy and paste it into the app you were using. Your hands stay on the keys.
- **Paste many items at once.** Hold **`Ctrl`** and click, or use **`Shift+↑`/`↓`**. Pasto joins the selected text with a separator you choose: new line, comma, space, or tab.
- **Pin the items you use every day.** Pinned items always stay on top. They are never removed by history cleanup.
- **History that cleans itself.** Keep items forever, 30 days, 7 days, or 24 hours. Delete all unpinned items with one click.
- **Starts with Windows.** Pasto opens hidden in the tray, so it is ready when you need it. You can turn this off in Settings.
- **Light, dark, or system theme.** A small glass popup that fits Windows 11.
- **Private by design.** Pasto has no network code for your history. It never sends your clips anywhere.

## Paste text from screenshots (Pro)

Take a screenshot. Pasto reads the text in it with Windows OCR. The text becomes searchable, so you can find a screenshot by the words in it. You can also edit the text and copy it to your clipboard.

No internet connection is needed. The text stays on your PC.

## Pasto Pro

Pasto is free for daily use. Pro unlocks two extras for **$5** on [Gumroad](https://faisalibrahim25.gumroad.com/l/pasto-pro).

| | Free | Pro · $5 |
|---|:---:|:---:|
| Text and screenshot history | ✅ | ✅ |
| Search, hotkey, multi-select paste | ✅ | ✅ |
| Start with Windows, themes, cleanup | ✅ | ✅ |
| Pinned items | 5 | Unlimited |
| Copy text from screenshots (OCR) | — | ✅ |
| Works offline after activation | ✅ | ✅ |
| Account or cloud needed | No | No |

After you enter your license key, Pro works offline. No login on each start. You can remove the key from the License panel at any time.

## Screenshots

| Main window | Text preview |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/0b80bdb4-888c-486c-8c7d-3f02d10c783e" alt="Main window" width="380" /> | <img src="https://github.com/user-attachments/assets/07286319-29a3-48ca-a569-16519a8b3510" alt="Text preview" width="380" /> |

| Screenshots and OCR (Pro) | Settings and themes |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/07b30816-9c76-4359-99f3-73d75f7e7a72" alt="Screenshots and OCR (Pro)" width="380" /> | <img src="https://github.com/user-attachments/assets/45dbe6b0-204f-42a8-ae40-f0d3ed3e56d9" alt="Settings and themes" width="380" /> |

## Install

1. Open the [latest release](../../releases/latest).
2. Download **`Pasto-Setup.exe`**.
3. Run it. Pasto installs for your Windows user and starts in the tray.
4. Press **`Alt+V`** anywhere to open it.

**Check the file first (optional).** `SHA256SUMS.txt` is in the same release. Compare it with:

```powershell
Get-FileHash .\Pasto-Setup.exe -Algorithm SHA256
```

**Requirements:** Windows 10 or Windows 11. For the glass effect, turn on transparency effects in Windows Settings.

Pasto is free to download. The first start may show a Windows SmartScreen message because the app has no paid code signing certificate yet. Click **More info → Run anyway**.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `Alt+V` | Open or close Pasto |
| Type | Search your history |
| `↑` / `↓` | Move through the list |
| `Enter` | Copy and paste the selected item |
| `Shift+Enter` | Copy plain text only |
| `Ctrl` + Click | Add or remove an item from the selection |
| `Shift` + `↑` / `↓` | Select many items in a row |
| `Ctrl` + Click *(in list)* | Multi-select |
| `Esc` | Close the popup |

## FAQ

**Does Pasto send my clips to the internet?**
No. Your history and screenshots stay in your Windows app data folder. Pasto only contacts the internet when you click **Buy Pro** or enter a license key, to check the key with Gumroad.

**What can Pasto store?**
Small text clips and screenshot images. It keeps them until you delete them or your cleanup setting removes them.

**Does it work without internet?**
Yes. All main features work offline. Pro OCR runs on your PC with Windows OCR.

**I need my license on a new PC.**
Install Pasto, open the License panel, and enter the same key again.

**How do I uninstall Pasto?**
Remove Pasto from Windows Settings → Apps. Your history is in `%APPDATA%\com.clipsnap.app` if you also want to delete it.

**Where do I report a bug or ask for a feature?**
Open an issue on this repository.

---

<div align="center">

**Pasto** keeps your clipboard ready, private, and one key away.

Built with Tauri, React, and Rust.

</div>
