# BurpSuite HTML Report Parser

Tools untuk parsing laporan hasil scanning dari BurpSuite dalam format HTML menjadi dokumen yang lebih terstruktur seperti Excel (`.xlsx`) dan Word (`.docx`).

Parser ini akan mengekstrak informasi penting dari hasil scanning, seperti:

- Nama vulnerability
- Severity
- URL endpoint terdampak
- Deskripsi vulnerability
- Remediation / solusi

Selain itu, deskripsi dan remediation berbahasa Inggris akan diterjemahkan otomatis ke Bahasa Indonesia.

---

# Fitur

- Parsing laporan HTML BurpSuite
- Export hasil parsing ke Excel
- Export hasil parsing ke Word
- Translasi otomatis Inggris → Indonesia
- Penamaan file output otomatis mengikuti nama file HTML
- Dapat dijalankan di:
  - Jupyter Notebook
  - Google Colab
  - VSCode dengan ekstensi Jupyter Notebook

---

# Cara Penggunaan

## 1. Install Library

Jalankan tahap instalasi dependency terlebih dahulu.

```bash
pip install beautifulsoup4 pandas deep-translator python-docx openpyxl lxml
```

---

## 2. Jalankan Import Library

Jalankan cell import library pada notebook.

---

## 3. Upload File HTML Hasil Scan BurpSuite

Upload file laporan hasil scanning BurpSuite dalam format `.html`.

Contoh:

```text
report.html
```

---

## 4. Jalankan Proses Parsing

Notebook akan:

- Membaca struktur HTML
- Mengekstrak data vulnerability
- Melakukan translasi otomatis
- Membentuk tabel hasil parsing

---

## 5. Export Otomatis

Setelah proses selesai, file hasil akan otomatis dibuat dan diunduh:

- Excel (`.xlsx`)
- Word (`.docx`)

Nama file output akan mengikuti nama file HTML yang diupload.

Contoh:

```text
report.html
↓
report.xlsx
report.docx
```

---

# Output Data

Hasil parsing akan menghasilkan data seperti:

| Nama Vulnerability | Severity | URL | Deskripsi | Remediation |
|---|---|---|---|---|
| Cross-site scripting | High | https://target.com | ... | ... |

---

# Catatan

- Struktur parser dibuat khusus untuk format default HTML report BurpSuite.
- Beberapa template report BurpSuite yang dimodifikasi kemungkinan memerlukan penyesuaian parser.
- Translasi menggunakan Google Translator API melalui library `deep-translator`.

