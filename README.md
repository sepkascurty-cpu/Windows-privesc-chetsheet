# Windows Privilege Escalation Cheatsheet

1. Initial Enumeration (Information Gathering)

Sebelum melakukan privilege escalation, pahami terlebih dahulu kondisi sistem target.

System Information

systeminfo

Menampilkan informasi OS, build version, arsitektur, serta patch (KB) yang terpasang.

User Privileges

whoami /priv

Memeriksa privilege yang dimiliki akun saat ini.

Network Information

ipconfig /all
arp -a

Mengumpulkan informasi jaringan dan host yang pernah berkomunikasi.

Running Services

wmic service get name,displayname,pathname,startmode | findstr /i "Auto" | findstr /i /v "C:\Windows"

Menampilkan service auto-start non-standar yang berpotensi memiliki konfigurasi lemah.

---

2. Common Privilege Escalation Techniques

A. Weak Service Permissions

Jika user biasa memiliki izin untuk memodifikasi service yang berjalan sebagai SYSTEM, executable service dapat diganti dengan payload lain.

Enumerasi

Cari service yang:

- Berjalan sebagai "LocalSystem"
- Memiliki izin "WRITE" atau "MODIFY"

Modifikasi Service

sc config <service_name> binpath= "C:\path\to\payload.exe"

Restart Service

net stop <service_name>
net start <service_name>

---

B. Unquoted Service Paths

Terjadi ketika path service mengandung spasi namun tidak dibungkus tanda kutip (""").

Enumerasi

wmic service get name,displayname,pathname,startmode

Contoh

C:\Program Files\Vulnerable App\Service.exe

Tanpa tanda kutip, Windows akan mencoba mencari executable secara berurutan:

C:\Program.exe
C:\Program Files\Vulnerable.exe
C:\Program Files\Vulnerable App\Service.exe

Validasi

Periksa apakah user memiliki izin tulis pada direktori sebelum spasi pertama.

---

C. SeImpersonatePrivilege

Privilege ini sering ditemukan pada akun service dan dapat dimanfaatkan untuk memperoleh akses SYSTEM melalui teknik token impersonation.

Cek Privilege

whoami /priv

Cari

SeImpersonatePrivilege

Jika aktif, beberapa tool yang sering digunakan oleh peneliti keamanan untuk demonstrasi atau pengujian:

PrintSpoofer
GodPotato

---

D. Credential Hunting

Mencari kredensial yang tersimpan secara tidak aman di sistem.

Registry Search

reg query HKLM /f password /t REG_SZ /s

Configuration Files

Cari file berikut:

*.xml
*.config
*.ini

Lokasi umum:

C:\Program Files\
C:\ProgramData\
C:\Users\

Saved Credentials

cmdkey /list

Menampilkan kredensial yang tersimpan pada Credential Manager.

---

3. Suggested Assessment Workflow

Step 1 — Reconnaissance

Identifikasi privilege yang tersedia:

whoami /priv

Step 2 — Automated Enumeration

Gunakan alat enumerasi untuk membantu menemukan potensi misconfiguration.

Contoh:

WinPEAS
Seatbelt
PowerUp

Selalu validasi hasil secara manual.

Step 3 — Validation

Pastikan temuan benar-benar dapat dieksploitasi:

- Service writable?
- Directory writable?
- Privilege aktif?
- Credential valid?

Step 4 — Access Expansion

Gunakan metode yang sesuai berdasarkan hasil validasi.

Contoh:

- Service misconfiguration
- Token impersonation
- Credential reuse
- Scheduled task abuse

Step 5 — Documentation

Catat seluruh temuan:

- Vulnerability
- Impact
- Evidence
- Reproduction steps
- Remediation recommendation

---

Quick Checklist

- [ ] Check OS & patch level
- [ ] Check user privileges
- [ ] Enumerate services
- [ ] Look for weak service permissions
- [ ] Check unquoted service paths
- [ ] Verify SeImpersonatePrivilege
- [ ] Search for stored credentials
- [ ] Run automated enumeration tools
- [ ] Validate findings manually
- [ ] Document everything


> **Disclaimer:** Gunakan hanya untuk lingkungan lab, CTF, audit keamanan yang memiliki izin, atau kegiatan defensive security yang sah.
