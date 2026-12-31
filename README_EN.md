<p align="center">
  <img src="assets/icon.png" width="128" alt="Xerife TeleDisco logo">
</p>

<h1 align="center">Xerife TeleDisco</h1>

<p align="center">
  <b>Turn Telegram into unlimited storage on Windows.</b><br>
  A drive letter in File Explorer (e.g. <code>T:</code>), with everything stored in a private channel of your own Telegram account.
</p>

<p align="center">
  🌐 <a href="README.md">Português (Brasil)</a> · <b>English</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.10.0%20beta-22E1FF?style=for-the-badge" alt="Version 0.10.0 beta">
  <img src="https://img.shields.io/badge/status-in%20testing-FF4D7D?style=for-the-badge" alt="In testing">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2B2B2B?style=for-the-badge&logo=windows" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/ui%20language-pt--BR-3DFF9A?style=for-the-badge" alt="Portuguese (Brazil)">
  <img src="https://img.shields.io/badge/price-free-FFD34D?style=for-the-badge" alt="Free">
</p>

<p align="center">
  <a href="../../releases/latest/download/Xerife-TeleDisco-Instalador.exe"><b>⬇ Download the installer</b></a> &nbsp;·&nbsp;
  <a href="../../releases/latest/download/Xerife-TeleDisco-Portatil.exe"><b>⬇ Download the portable version</b></a> &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@xerifetech">▶ Xerife Tech channel</a>
</p>

> [!WARNING]
> ### ⚠️ Beta version: test with files you can afford to lose
> TeleDisco is still taking its first steps. This is one of the **earliest versions** and it is **still in testing**, so it may have bugs nobody has found yet.
>
> **Golden rule: only put here what you would be brave enough to lose.** No family photos, personal documents, work projects or the only copy of anything. Test with copies and unimportant files, and keep anything important somewhere else too.
>
> Use it, test it, tell us what you think and help us get it ready for everyday use. Once it leaves beta, this notice goes away.

![Xerife TeleDisco: Telegram becomes unlimited storage on your PC](docs/imagens/00-capa.png)

---

## Table of contents
- [What is it](#what-is-it)
- [Download and installation](#download-and-installation)
- [Features](#features)
- [Screenshot tour](#screenshot-tour)
- [How it works inside](#how-it-works-inside)
- [Official Telegram API key](#official-telegram-api-key)
- [Frequently asked questions](#frequently-asked-questions)
- [Building from source](#building-from-source)
- [Project structure](#project-structure)
- [Security and privacy](#security-and-privacy)
- [License and credits](#license-and-credits)

---

## What is it

**Xerife TeleDisco** mounts Telegram as a **disk drive** on Windows. After signing in, the **TeleDisco (T:)** drive appears in File Explorer just like a USB stick: you copy, open, rename and delete files normally. Behind the scenes, each file becomes a message in the private **Xerife TeleDisco** channel, created automatically in your account.

Telegram does not limit the total space you store, only the size of each file (2 GB). TeleDisco automatically splits larger files into parts, so for you it is **unlimited space, with no size limit**.

![Main screen with the T: drive mounted, 7,085 files, 45 folders and transfers in progress](docs/imagens/01-unidade-montada.png)

## Download and installation

| File | Who it's for |
|---|---|
| [**Xerife-TeleDisco-Instalador.exe**](../../releases/latest/download/Xerife-TeleDisco-Instalador.exe) | Installs with a shortcut, starts with Windows and also installs WinFsp |
| [**Xerife-TeleDisco-Portatil.exe**](../../releases/latest/download/Xerife-TeleDisco-Portatil.exe) | Runs without installing; keeps data in the `TeleDisco-dados` folder next to the .exe |

1. Download one of the files above (or see all versions under [Releases](../../releases)).
2. If "Windows protected your PC" appears, click **More info › Run anyway** (the program has no paid digital signature).
3. If Windows asks permission to install **WinFsp** (the driver that creates the drive letter), click **Yes**.
4. Scan the QR code with Telegram on your phone. Done: the drive appears on its own.

**Requirements:** Windows 10 or 11 (64-bit) and a Telegram account.

## Features

- **Easy login:** QR code (default) or phone number, with two-step verification support. No sign-up or key to configure.
- **Saved login:** signs in automatically on launch and after rebooting the PC; without internet it keeps retrying without losing the login.
- **Drive in Explorer:** drive letter of your choice, mounted automatically.
- **Direct upload, no filling up the C: drive (new):** when you copy to the drive, the file goes straight to Telegram, with no temporary copy or cache on your disk. It may take longer, but it uses no space. If you prefer, you can enable **With disk cache** mode (fast copy and direct file editing) and choose the cache size and folder, including on another drive.
- **Optional encryption (new):** enabled in Options, each file is encrypted on your PC (AES-256) before going to Telegram. There it stays as a scrambled file with a random name: nobody can open it, not even Telegram itself. It only opens through TeleDisco, with your account and your password.
- **Sync schedule (new):** sync every 5 minutes up to once a day, or every day at the time you choose.
- **Files of any size:** split into chunks of up to 2 GB without you noticing.
- **Move, rename and copy without re-uploading anything:** only the index changes.
- **Sync what's already on Telegram:** brings in files from Saved Messages, groups and channels, organized into Photos, Videos, Music, Documents, Programs, Archives and Others, without using extra space.
- **Folders = private channels:** every folder created on the drive becomes a private channel, and every private channel created on your phone becomes a folder. Works both ways, including renaming.
- **Multiple computers:** sign in with the same account on another PC and the drive appears the same; changes are merged, with no PC overwriting the other's work.
- **Fast icons and thumbnails:** loading cache (you choose the size, from off to 10 GB) and background preloading of thumbnails for photos, videos, PDFs, documents and program icons.
- **System tray:** closing the window does not unmount it; the app keeps running quietly.
- **File logging** (`registro.log`) for diagnostics.

## Screenshot tour

| | |
|---|---|
| ![QR code login](docs/imagens/02-login-qr-code.png) | ![Phone login](docs/imagens/03-login-telefone.png) |
| **QR code login:** Telegram › Settings › Devices › Connect device. | **Phone login:** code via the Telegram app or SMS. |
| ![Signing in with saved login](docs/imagens/04-login-salvo.png) | ![Conversations to sync](docs/imagens/05-sincronizar-conversas.png) |
| **Saved login:** signs in automatically next time. | **Sync:** choose where to bring your files from. |
| ![Folders that become private channels](docs/imagens/06-pastas-canais.png) | ![Cache and thumbnail options](docs/imagens/07-opcoes-miniaturas.png) |
| **Folders = private channels**, with "Bring back". | **Options:** cache size, cache folder and thumbnails. |
| ![Direct or cached upload](docs/imagens/10-opcoes-envio-direto.png) | ![Optional encryption](docs/imagens/11-opcoes-criptografia.png) |
| **Direct upload:** the copy goes straight to Telegram, with no cache on C:. | **Optional encryption:** only opens with your password. |
| ![Sync schedule](docs/imagens/12-sincronizar-agenda.png) | ![Log of what the program is doing](docs/imagens/08-registro.png) |
| **Schedule:** at an interval or every day at the chosen time. | **Log:** everything the program is doing. |

> The screenshots use sample data.

## How it works inside

![Diagram: Explorer, local drive with rclone and WinFsp, TeleDisco engine and private channel on Telegram](docs/imagens/09-como-funciona.png)

```
Windows Explorer ──► T: (WinFsp + rclone; direct upload, no disk cache)
                          │ WebDAV on 127.0.0.1 (random port + token)
                          ▼
                 own server (src/webdav.js)
                   │ index: folders/files → messages   (src/index-store.js)
                   ▼
                 Telegram — private channel "Xerife TeleDisco"   (src/telegram.js, GramJS/MTProto)
```

- Each file becomes one message (document) in the private channel; above 1.9 GB it is split into parts.
- **Streaming upload:** the bytes Windows copies are sent to Telegram in 512 KB chunks, several at a time, with no temporary file. Only after Telegram confirms does the file enter the index.
- **Encryption (optional):** AES-256-CTR per file, with a random master key. The index only holds the key "wrapped" by your password (scrypt + AES-256-GCM); on the PC it is protected by Windows (DPAPI). CTR mode allows opening any portion (video, thumbnail) without downloading the whole file.
- The **index** is stored in `dados\indice.json` and also in the channel (pinned message). On a new PC, the app finds the channel and restores the index; with two PCs, the indexes are three-way merged.
- On-demand reading: opening a video does not download the whole file. For icons and thumbnails, only the beginning of the file is read (and the icon portion in `.exe` files).
- The local server only accepts connections from `127.0.0.1` with a random token on each mount.

## Official Telegram API key

Xerife TeleDisco is built on the **official Telegram API**, the same one Telegram itself makes publicly available to developers for building applications (that is how alternative clients, bots and backup tools exist).

To use this API, Telegram requires every application to be **registered** on its official developer portal, [my.telegram.org](https://my.telegram.org) (*API development tools*). During registration, Telegram gives the application its own key, made up of two values:

| Value | What it is |
|---|---|
| `api_id` | number that identifies the application to Telegram |
| `api_hash` | secret code that goes with the `api_id` |

Xerife TeleDisco has its **own official key**, registered on my.telegram.org in the name of the "Xerife TeleDisco" application. In practice, this means:

- **The connection is direct and official:** the program talks to Telegram's servers through the official protocol (MTProto, via the [GramJS](https://github.com/gram-js/gramjs) library), with no intermediary server.
- **It does not impersonate another application:** it does not use official Telegram app keys (Android, iPhone, Desktop), which is prohibited by the terms and can lead to account bans.
- **The key identifies the program, not you:** it does not give access to any account. Each person signs in with their own account (QR code or Telegram code), and the session created stays only on their computer. On your phone, under **Settings › Devices**, the login appears as a connected device and can be ended at any time.
- **It is embedded in the `.exe` files on the Releases page**, so people who download the program only need to sign in, with nothing to configure.

**Why isn't the key in this repository?** The API terms require each developer to keep their application's `api_hash` secret. If the key were public, anyone could use it in other programs, and abuse could make Telegram block it, leaving everyone's TeleDisco broken. That is why `src/chave-api.dat` is kept out of git: anyone building from source registers their own application on my.telegram.org and writes their own key (see [Building from source](#building-from-source)).

> Xerife TeleDisco uses the official API, but it is not an app made by Telegram nor affiliated with it.

## Frequently asked questions

**Is it official? Is it safe for my account?** The program uses the official Telegram API with its own key, registered on Telegram's developer portal (see [Official Telegram key](#official-telegram-api-key)). It is not a Telegram app, but it connects the way Telegram allows and documents.

**Is it free?** Yes. The space comes from your Telegram account, which is free too. Premium is not required.

**Does anyone besides me see my files?** No. They stay in private channels of your own account, with no public link. The program has no server of its own.

**If I uninstall it, do I lose my files?** No. Everything stays in your Telegram; install it again, sign in with the same account and the drive comes back the same.

**What is it not for?** Files that change all the time (databases, an installed game). Use it to store and browse: photos, videos, documents, installers, courses and backups.

**Why did copying to the drive get slower?** Since version 0.10, copying goes **directly** to Telegram, without going through a cache on the C: drive. The Windows copy bar shows the real upload speed. If you prefer fast copying (with disk cache), choose **Options › With disk cache**.

**What if I forget the encryption password?** Encrypted files cannot be recovered by anyone, not even Xerife Tech. That is why encryption is optional and off by default. Write the password down somewhere safe.

**Does it need WinFsp?** It comes bundled. Without it the app uses Windows' native mode, limited to 50 MB per file.

## Building from source

Requires **Node.js 20+** and Windows.

```powershell
git clone https://github.com/XerifeTech-code/xerife-teledisco.git
cd xerife-teledisco
npm install
```

1. **Telegram app key:** create an app at [my.telegram.org](https://my.telegram.org) → *API development tools* and save your `api_id`/`api_hash` (stored encrypted in `src/chave-api.dat`, which is not in the repository):
   ```powershell
   node build/definir-chave.js <api_id> <api_hash>
   ```
   Do not use official Telegram app keys (against the terms and may get accounts blocked).
2. **Supporting programs** in `vendor/` (not in the repository because they are binaries):
   - `vendor/rclone.exe` — [rclone for Windows 64-bit](https://rclone.org/downloads/) (MIT)
   - `vendor/winfsp.msi` — [WinFsp 2.x](https://github.com/winfsp/winfsp/releases) (GPLv3 with FLOSS exception)
3. Running and building:
   - `rodar.bat` — opens in development mode
   - `npm test` — tests (the real-drive unit test requires WinFsp)
   - `build.bat` — builds the installer and portable version into `dist\`

## Project structure

| Folder / file | What it is |
|---|---|
| `main.js`, `preload.js` | Electron main process, tray and secure bridge to the screen |
| `renderer/` | interface (HTML, CSS, JS) |
| `src/engine.js` | ties everything together: login, index, server, mount, sync |
| `src/telegram.js` | Telegram connection (GramJS), chunked upload and reading, preview cache |
| `src/webdav.js` | local WebDAV server that the drive uses |
| `src/index-store.js` | folder and file index |
| `src/mount.js` | mounting with rclone + WinFsp (or `net use`) |
| `src/sync.js`, `src/pastas.js` | conversation sync and folders = private channels |
| `src/previas.js`, `src/miniaturas.js` | loading cache and icon/thumbnail preloader |
| `src/cifra.js` | optional file encryption (password-protected key vault, AES-256) |
| `test/` | automated tests (`npm test`) |
| `build/` | icon, installer script (WinFsp) and key writer |
| `docs/imagens/` | images used in this README |

Important code rule: never use `fs.*Sync` on drive letters in the main process. It itself serves the drive's files and a synchronous call locks everything up. Use `fs.promises`.

## Security and privacy

- **Each person uses their own account.** Channel, index and session stay only on the computer and in the account of whoever is using it.
- **Session encrypted by Windows** (DPAPI, via Electron's `safeStorage`), with a backup copy of the configuration file. Lost your PC? End the session on your phone under Settings › Devices.
- **Optional file encryption** with your own password: not even Telegram can open the content.
- **The program never asks for your account password**, only the Telegram code or the two-step password, if you have one.
- **No telemetry** and no Xerife Tech server in the middle: the PC talks directly to Telegram.
- **Beta version:** TeleDisco is still in testing. Do not use it as the only place for your important files. Telegram was also not created as a backup service: keep a copy of irreplaceable things in more than one place.

## License and credits

Free for personal and work use; see [LICENCA.txt](LICENCA.txt). Not affiliated with Telegram.

Uses: [Electron](https://www.electronjs.org/), [GramJS](https://github.com/gram-js/gramjs) (MIT), [rclone](https://rclone.org/) (MIT) and [WinFsp](https://winfsp.dev/) (GPLv3 with FLOSS exception; license in `vendor/LICENSE-winfsp.txt`).

Created by **Xerife Tech** · [youtube.com/@xerifetech](https://www.youtube.com/@xerifetech)
