<p align="center">
  <img src="Screenshots/cobraspas1XSS.png" alt="psqli-max⁵" width="100%">
</p>

<h1 align="center">psqli-max⁵</h1>

<p align="center"><strong>Powerfull Automatic Sql injection Tools Pack • Cobra Edition</strong></p>

<p align="center"><em>Folder/script: <code>psqli-max</code></em></p>

Terminal UI psqli-max memakai ikon cobra dari spas1XSS (`assets/cobra.svg`, game-icons.net by delapouite, CC-BY 3.0) serta tema hijau/cyan khas spas1XSS. Proyek ini adalah nama baru dari `psqli-pro`.

> **Izin:** pakai hanya pada sistem yang kamu miliki atau punya izin tertulis untuk diuji. Tool ini otomatis menguji/mengambil data dari target; jangan dipakai pada website orang lain.

## Preview UI

```text
                    .
            .-+***#@%==%*:
           +%@@--=::==-==-
          .---.-%@#.:#-  =
           +*  ==-=-.:+
           --:.%#***#:
           -@@ .====+:
             +#:=@@#*:
              .-...=+*=
                   :#*=:.
                      +@@*.
                       ---==
                        =@@@%.
         .::--======:    #@%@%
     -*%%%##**+++======+ -@@@@+ ++=:
    :%%#*++=====++++**++ +@@@@# =**@%
    .-===+++++++++=-.  :*@@@@@=.%%@@+
   #@@@@@#**++++==++*#@@@@@@%= :+-:.
   .-+*#%%%%@@@@@@@@@@%#**=:
          ...:::::...
   ─────────────────────────────────────────────
   P S Q L I - M A X   •   C O B R A   E D I T I O N
   S Q L I   T O O L S   P A C K
   Author: by iamsky • Recode: iamsky
   ─────────────────────────────────────────────

[@]. Wellcome PSQLI-MAX
[+] PSQLI-MAX MENU
[+] PSQLI-MAX FINAL MOD NEW
[1]. singgle site injection
[2]. Mass Xploit sql-injection
[3]. aUTO DorKiNg + AutO Xploit
[4]. SQLi Base64 injection
[5]. SQLi POST method
[6]. SQLi ERROR Based method
[7]. Scan site + auto inject ( web crawler )
[8]. Reverse ip vuln sqli + auto inject
[9]. Query Email Pass dumper + auto filter mail
[10]. Hash tools
[11]. Dork generator
[12]. New Admin Finder
[13]. PSQLI-MAX Sqli/Xss/LFI/AdminFinder Scanner
[14]. sqli dork dumper
[15]. auto bypass sql login tools
[16]. dr.dork generator
[17]. sqli auto upload shell
[18]. support developer
press Enter for exit
```

Output lengkap: `preview.txt`.

## Fitur
<li> singgle site injection
<li> Mass Xploit sql-injection
<li> aUTO DorKiNg + AutO Xploit
<li> SQLi Base64 injection
<li> SQLi POST method
<li> SQLi ERROR Based method
<li> scan site + auto inject ( web crawler )
<li> Reverse ip vuln sqli + auto inject
<li> Query Email Pass dumper + auto filter mail
<li> Hash tools
<li> Dork generator
<li> New Admin Finder
<li> PSQLI-MAX Sqli/Xss/LFI/AdminFinder Scanner

### NEW Pro feature
<li> SQLi dork auto dumper + auto filter email;pass
<li> Auto Bypass SQL Login
<li> Dork generator
<li> Coming soon SQL into out file

### Methode injection
<li> Union based method
<li> Error based method

#### Di lengkapi
<li> auto detect vuln
<li> order by bisa di sesuaikan
<li> auto detect string based
<li> new bypassing waf query
<li> multiple injection method
<li> auto filtering table
<li> auto correct input db dan table
<li> local variabel method
<li> tertanam 6 dios racikan master sqli
<li> auto filter email::password
<li> auto scaning dorking
<li> skip prosess dengan ctrl+c atau ctrl+d
<li> query bisa di edit sesuai selera
<li> html injection
<li> base64 injection
<li> double query injection
<li> post method injection
<li> mencari login page dengan 2 method
<li> fast URL scraping atau crawler
<li> auto dorking edit lahh bagian .sites dan .key untuk mendapatkan hasil yang memuaskan
<li> mudahh edit input output di bagian atas script
<li> Dan masih banyak lagi

### Patch psqli-max 5 — Auto Dump + Session Support
Patch baru 08 Des 2026 untuk memperbaiki alur dump otomatis dan koneksi ke target yang butuh login.

**Fitur baru / perubahan:**
- **Auto dump otomatis:** setelah `order by` ketemu, psqli-max otomatis mengambil `database()`, `user()`, daftar tabel, kolom tabel `users`, dan data `user` + `password` (hash) tanpa prompt manual.
- **Output otomatis:** hasil disimpan di `output/<host>/autodump.txt` dan `output/<host>/dump-users.txt` (folder `output/` sudah gitignore).
- **Support cookie/session:** set `PSQLI_COOKIE` supaya tool bisa mengirim cookie login.
- **Perbaikan multi-parameter:** URL seperti `?id=1&Submit=Submit` otomatis memindahkan parameter target (`id`) ke akhir, jadi payload nempel di `id` bukan di `Submit`.
- **Fallback aman:** kalau auto dump gagal, tool tetap kembali ke alur `info()` lama.
- **Auto return menu:** setelah auto dump sukses, tool langsung kembali ke menu tanpa prompt `mau paksa inject` lagi.

**Cara pakai:**
```bash
export PSQLI_COOKIE="PHPSESSID=...; security=low"
./psqli.sh
# pilih 1 (singgle site injection), lalu masukkan:
# http://localhost:8081/vulnerabilities/sqli/?id=1&Submit=Submit
```
Tool akan otomatis menyesuaikan URL dan menjalankan dump. Kalau tidak ada cookie, tool tetap jalan tapi target yang butuh login akan dianggap tidak vuln.

**Catatan:** `dump-users.txt` berisi password hash target — simpan lokal dan jangan di-commit. Tool ini hanya untuk sistem milik sendiri / berizin tertulis.

**Kalau hasil "not vuln / NOT FOUND":**
- Pastikan DVWA sudah login (default `admin` / `password`) dan security level **low** (menu DVWA > DVWA Security).
- `PSQLI_COOKIE` harus berisi `PHPSESSID` + `security=low`, bukan cuma `PHPSESSID`.
- Cek cepat:
  ```bash
  curl -s -b "PHPSESSID=...; security=low" "http://localhost:8081/vulnerabilities/sqli/?id=1&Submit=Submit" | grep -E "First name|Submit"
  ```
  Kalau tidak muncul form SQLi, cookie/session/security masih salah.
- Cookie `PHPSESSID` adalah session live — jangan dipublikasikan atau di-commit.

### Instalasi
```bash
$ pkg install bash curl git
$ git clone https://github.com/evlskyy/psqli-max
$ cd psqli-max
$ bash psqli.sh
$ bash psqli.sh s #untuk string based injection only
```

Preview UI tanpa langsung jalanin scan:
```bash
$ printf '\n' | bash psqli.sh
```

### File penting
- `psqli.sh` — script utama.
- `output/<host>/autodump.txt` — hasil auto dump (gitignore).
- `output/<host>/dump-users.txt` — data users/hash (gitignore, sensitif).
- `.sites`, `.key`, `union.txt`, `admin_panel.txt` — konfigurasi/wordlist.
- `assets/cobra.svg` — icon cobra asli.
- `preview.txt` — contoh tampilan terminal.

### Credit
- Original: kedjaw3n / Agressiv1njector Team (`psqli-pro`, GPL v3.0)
- Recode + UI Cobra: iamsky
- Icon cobra: delapouite, game-icons.net, CC-BY 3.0

psqli* is licensed under [GPL v3.0 license](https://www.gnu.org/licenses/gpl-3.0.en.html)
