# Void_pro
```markdown
# X-VOID Bruteforce Engine

Alat cracking hash profesional untuk keperluan security testing dan password recovery yang sah.

## Fitur Utama

- Support 20+ algoritma hash (MD5, SHA family, bcrypt, NTLM, dll)
- Multiple attack mode: dictionary, brute force, hybrid, mask
- Multi-threading dengan optimasi CPU
- Progress monitoring real-time
- Save/load state untuk operasi jangka panjang
- Report generation lengkap

## Instalasi

### Requirements
- Java 17 atau lebih baru
- 4GB RAM minimum (8GB recommended)
- Sistem operasi: Windows/Linux/macOS

### Cara Install
```bash
# Clone repository
git clone https://github.com/username/x-void.git
cd x-void

# Compile
javac X_Void_Pro.java

# Run
java X_Void_Pro
```

Penggunaan Dasar

Dictionary Attack

```bash
java X_Void_Pro --mode dict --hash 5f4dcc3b5aa765d61d8327deb882cf99 --dict wordlist.txt
```

Brute Force Attack

```bash
java X_Void_Pro --mode brute --hash e10adc3949ba59abbe56e057f20f883e --charset ?l?d --min 6 --max 8
```

Hybrid Attack

```bash
java X_Void_Pro --mode hybrid --hash target_hash --dict base_words.txt --append ?d?d?d
```

Konfigurasi

File Config (config.properties)

```properties
# Performance settings
thread.count=8
batch.size=1000
memory.limit=4096

# Attack settings
default.charset=abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789
max.length=10
min.length=1

# Output settings
save.results=true
report.format=txt
log.level=INFO
```

Parameter Command Line

```
--hash <target_hash>       : Hash target yang akan di-crack
--mode <attack_mode>       : Mode attack (dict, brute, hybrid, mask)
--dict <file>             : File dictionary untuk dictionary attack
--charset <chars>         : Karakter set untuk brute force
--min <length>            : Panjang minimum password
--max <length>            : Panjang maksimum password
--threads <num>           : Jumlah thread (0=auto)
--salt <salt_value>       : Salt value jika ada
--output <file>           : File output untuk hasil
```

Mode Attack

1. Dictionary Attack

Menggunakan wordlist yang disediakan. Support mangling rules:

· Case variations (lower/upper/mixed)
· Append/prepend numbers/symbols
· Leet speak transformation
· Reverse words

2. Brute Force Attack

Menghasilkan semua kombinasi dari karakter set:

· Support custom charset
· Rentang panjang bisa ditentukan
· Optimasi memory untuk kombinasi besar

3. Hybrid Attack

Kombinasi dictionary + brute force:

· Base words dari dictionary
· Append/prepend brute force section
· Custom patterns

4. Mask Attack

Pattern-based attack seperti Hashcat:

· Contoh: pass?d?d?d (pass123)
· ?l = lowercase, ?u = uppercase, ?d = digit, ?s = symbol

Algoritma Hash yang Didukung

Algoritma Contoh Hash Notes
MD5 5f4dcc3b5aa765d61d8327deb882cf99 32 chars
SHA-1 5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8 40 chars
SHA-256 5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8 64 chars
SHA-512 b109f3bbbc244eb82441917ed06d618b9008dd09b3befd1b5e07394c706a8bb9... 128 chars
NTLM 8846f7eaee8fb117ad06bdd830b7586c 32 chars
bcrypt $2a$12$R9h/cIPz0gi.URNNX3kh2OPST9/PgBk... Variable
MySQL *4ACFE3202A5FF5CF467898FC58AAB1D615029441 40 chars

Performa

Berikut estimasi kecepatan pada hardware berbeda:

CPU Only

· Intel i7-12700K (8 cores): ~5-8 juta hash/detik (MD5)
· AMD Ryzen 9 5900X (12 cores): ~7-10 juta hash/detik (MD5)
· SHA-256: ~30-50% dari kecepatan MD5
· bcrypt (cost 12): ~300-500 hash/detik

Dengan GPU (NVIDIA)

· RTX 3060: ~200-300 juta hash/detik (MD5)
· RTX 4090: ~500-800 juta hash/detik (MD5)
· Perlu driver CUDA dan library tambahan

Contoh Lengkap

Contoh 1: Crack MD5 Hash

```bash
java X_Void_Pro \
  --hash 5f4dcc3b5aa765d61d8327deb882cf99 \
  --mode brute \
  --charset ?l?d \
  --min 6 \
  --max 8 \
  --threads 12 \
  --output result.txt
```

Contoh 2: Dictionary Attack dengan Rules

```bash
java X_Void_Pro \
  --hash e99a18c428cb38d5f260853678922e03 \
  --mode dict \
  --dict rockyou.txt \
  --rules "leet,append123,capitalize" \
  --report-format html
```

Contoh 3: Resume Interrupted Session

```bash
java X_Void_Pro \
  --resume session_12345.state \
  --continue
```

Monitoring & Reporting

Live Statistics

```
[14:30:25] Attempts: 45,678,123 | Speed: 825,450/s | Time: 55
