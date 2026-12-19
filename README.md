# Brankas Catatan (Notes Vault)

**An offline, encrypted notebook in a single HTML file.** No installation, no account, no server. Open it in any modern browser on a computer or phone, write your notes, and save them as an encrypted vault file that you keep wherever you like.

*Bahasa Indonesia: lihat bagian [di bawah](#bahasa-indonesia).*

![Brankas Catatan screenshot](docs/brankas-catatan-layar-en.webp)

- **Website:** https://kriyakarsa.rajabanner.com/en/brankas-catatan
- **Guide:** https://kriyakarsa.rajabanner.com/en/brankas-catatan/guide
- **Made by:** [Kriya Karsa](https://kriyakarsa.rajabanner.com/), Indonesia

## Features

- Rich notes with images and tables
- Encrypted with a password, plus an optional key file (two-factor style)
- Optional password hint, protected against silent tampering
- Bilingual interface: Indonesian and English
- Works fully offline: the page itself is forbidden from making any network connection
- One file, about 55 KB, nothing to install

## How to use

1. Download `Brankas-Catatan-1.1.html` from this repository or from the website.
2. Open it in a browser (Chrome, Edge, Firefox, Safari, or a phone browser).
3. Create a new vault, choose a strong password, and optionally create a key file.
4. Save the vault file. Keep the vault file, the key file, and the app file in places you control (for example, keep the key file separate from the vault).

If you forget the password or lose the key file, the notes **cannot be recovered**. There is no reset and no backdoor.

## Security design

Everything runs in the browser using the standard Web Crypto API.

| Part | Method |
|---|---|
| Password stretching | PBKDF2-HMAC-SHA256, 1,000,000 iterations, random salt |
| Key file | SHA-256 of the key file, combined with the stretched password |
| Key combination | HKDF-SHA256 over (password bits ‖ key-file hash) |
| Encryption | AES-256-GCM with a fresh random 96-bit IV on every save |
| Password hint | Stored unencrypted (it must be readable before unlocking) but bound to the ciphertext as additional authenticated data, so it cannot be changed without detection |
| Page isolation | Content-Security-Policy with `connect-src 'none'`, a hash-pinned script, no external resources |
| Pasted content | Sanitized; scripts and event handlers are removed |

The vault file is JSON containing the format name, KDF parameters, salt, IV, ciphertext, and the optional hint.

### What it does not protect against

- A weak or reused password (the app rejects common weak passwords, but cannot judge everything)
- Malware, keyloggers, or someone with control of your device while the vault is open
- A modified copy of the app: download it only from this repository or the official website, and check the SHA-256 checksum in `SHA256SUMS`
- Losing your password or key file

No encryption tool is perfectly secure. This app has been tested by its author, but has not had an independent professional audit. Security reports are welcome: see [SECURITY.md](SECURITY.md).

## Source code

The HTML file **is** the source code: the styles and script are inline and readable, with no build step and no minification. If you change the script, the `sha256-...` value in the Content-Security-Policy must be recomputed, otherwise the browser will block the script.

## Support the project

Brankas Catatan is free. If it is useful to you, you can support its development through the links on the [project website](https://kriyakarsa.rajabanner.com/en/brankas-catatan).

## License

Code: [GNU General Public License v3.0](LICENSE). You may use, study, share, and modify it. If you distribute a modified version, it must stay under the same license with its source available.

The names "Brankas Catatan" and "Kriya Karsa" and their logos are not covered by the license. If you publish a modified version, please give it a different name so users are not confused about which copy is official.

---

## Bahasa Indonesia

**Buku catatan terenkripsi yang bekerja tanpa internet, dalam satu file HTML.** Tidak perlu instal, tidak perlu akun, tidak ada server. Buka di browser komputer atau HP, tulis catatan, lalu simpan sebagai file brankas terenkripsi di tempat pilihan Anda.

- **Situs:** https://kriyakarsa.rajabanner.com/brankas-catatan
- **Panduan:** https://kriyakarsa.rajabanner.com/brankas-catatan/panduan

**Fitur:** catatan dengan gambar dan tabel, kata sandi plus file kunci (opsional), petunjuk kata sandi, dua bahasa, sepenuhnya offline.

**Cara pakai:** unduh `Brankas-Catatan-1.1.html`, buka di browser, buat brankas baru, pilih kata sandi yang kuat, lalu simpan file brankasnya. Kalau kata sandi lupa atau file kunci hilang, catatan **tidak bisa dipulihkan**.

**Keamanan:** PBKDF2-SHA256 (1.000.000 kali), HKDF, dan AES-256-GCM dari Web Crypto bawaan browser. Halaman dilarang menghubungi internet. Aplikasi ini sudah diuji oleh pembuatnya, tetapi belum diaudit oleh pihak independen. Laporan celah keamanan: lihat [SECURITY.md](SECURITY.md).

**Lisensi:** kode berlisensi GPL v3.0. Nama "Brankas Catatan" dan "Kriya Karsa" tidak termasuk lisensi; versi ubahan harap memakai nama lain.
