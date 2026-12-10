# Analisis Permasalahan Human Resources – Jaya Jaya Maju

## 1. Latar Belakang

Jaya Jaya Maju merupakan perusahaan yang menghadapi permasalahan terkait *employee attrition*, yaitu karyawan yang meninggalkan perusahaan. Proyek ini bertujuan menganalisis data karyawan untuk memahami tingkat attrition, melihat karakteristik kelompok karyawan yang memiliki tingkat attrition relatif tinggi, serta menyusun rekomendasi yang dapat membantu tim Human Resources (HR) meningkatkan retensi karyawan.

Analisis dilakukan menggunakan Python di Google Colab, sedangkan visualisasi dashboard dibuat menggunakan Google Looker Studio.

## 2. Tujuan Analisis

1. Mengukur tingkat *employee attrition* berdasarkan data yang memiliki label.
2. Mengidentifikasi karakteristik karyawan dan kelompok yang memiliki attrition rate relatif tinggi.
3. Menyajikan hasil analisis dalam dashboard yang mudah dipahami.
4. Memberikan rekomendasi berbasis data sebagai bahan pertimbangan bagi tim HR.

## 3. Dataset

**Sumber data:** [Dicoding – Employee Dataset](https://github.com/dicodingacademy/dicoding_dataset/tree/main/employee)

Dataset berisi informasi demografi, pekerjaan, kompensasi, kepuasan kerja, dan status attrition karyawan.

Dalam proses analisis, data dibedakan berdasarkan ketersediaan label `Attrition`:
- **1.058 baris** memiliki label `Attrition` dan digunakan untuk analisis attrition serta pemodelan.
- **412 baris** tidak memiliki label `Attrition`. Baris ini dipisahkan dan tidak dianggap sebagai karyawan yang bertahan (`Attrition = No`).

Pemisahan tersebut penting agar perhitungan attrition rate tidak bias akibat menganggap data tanpa label sebagai karyawan yang tidak mengalami attrition.

## 4. Tools

- Python
- Pandas dan NumPy
- Matplotlib dan Seaborn
- Scikit-learn
- Google Colab
- Google Looker Studio

## 5. Hasil Analisis

### 5.1 Gambaran Umum Attrition

Dari 1.058 karyawan yang memiliki label attrition, terdapat 179 karyawan dengan status `Yes`.

| Indikator | Jumlah |
|---|---:|
| Karyawan dengan label attrition | 1.058 |
| Karyawan keluar (`Attrition = Yes`) | 179 |
| Karyawan bertahan (`Attrition = No`) | 879 |
| Attrition rate | **16,9%** |

Rumus attrition rate:

`Attrition Rate = (Jumlah karyawan Attrition Yes / Jumlah karyawan dengan label) × 100%`

Dengan demikian, attrition rate pada data berlabel adalah 179 / 1.058 × 100% = 16,9%.

### 5.2 Kelompok dengan Attrition Rate Relatif Tinggi

Hasil analisis per kelompok menunjukkan beberapa karakteristik yang perlu mendapat perhatian:

| Faktor | Kelompok | Attrition rate |
|---|---|---:|
| Overtime | Yes | 31,9% |
| Overtime | No | 10,8% |
| Marital Status | Single | 26,7% |
| Job Level | Level 1 | 27,4% |
| Business Travel | Travel Frequently | 24,9% |
| Department | Sales | 20,7% |

Angka tersebut merupakan persentase karyawan yang keluar di dalam masing-masing kelompok, bukan persentase kelompok terhadap seluruh karyawan. Temuan ini menunjukkan adanya kelompok dengan attrition rate lebih tinggi dibandingkan tingkat keseluruhan perusahaan. Namun, hasil tersebut merupakan hubungan atau pola pada data dan tidak membuktikan hubungan sebab-akibat.

## 6. Dashboard Visualization

Dashboard dibuat menggunakan **Google Looker Studio** untuk menyajikan ringkasan data karyawan dan membantu manajemen mengeksplorasi karakteristik tenaga kerja.

- **Dashboard:** Jaya Jaya Maju Employees
- **Tools:** Google Looker Studio
- **Link dashboard:** [Buka Jaya Jaya Maju Employees Dashboard](https://datastudio.google.com/reporting/4c090acc-024a-4304-b7ce-b8948b4aaa61)

Materi pendukung:
- [Video Dashboard](https://youtu.be/Pza6HdpIZos)
- [Screenshot Dashboard](https://drive.google.com/file/d/1Fx47wHOGo3xcjuROgnlwU9j39v6gYEPk/view?usp=sharing)

Dashboard menyajikan ringkasan karakteristik karyawan, antara lain:
- Distribusi demografi berdasarkan gender, marital status, dan education.
- Distribusi karyawan berdasarkan job role dan job involvement.
- Distribusi karyawan berdasarkan usia dan status attrition.
- Indikator ringkasan seperti total employee records, rata-rata masa kerja, dan rata-rata pendapatan bulanan.

**Catatan interpretasi:** `Total Employee Records` sebesar 1.058 merupakan jumlah catatan karyawan yang ditampilkan, bukan attrition rate. Attrition rate harus dibaca sebagai persentase karyawan berstatus `Yes` dibandingkan seluruh karyawan yang memiliki label attrition.

## 7. Business Insights

Berdasarkan hasil analisis data:

1. **Overtime:** Kelompok karyawan yang melakukan lembur memiliki attrition rate 31,9%, lebih tinggi dibandingkan kelompok yang tidak lembur (10,8%). Pola ini menunjukkan bahwa pengaturan beban kerja dan evaluasi kebutuhan lembur layak menjadi perhatian HR.
2. **Marital Status:** Karyawan dengan status Single memiliki attrition rate 26,7%. Temuan ini dapat digunakan sebagai salah satu dasar untuk mengevaluasi kebutuhan dan pengalaman kerja karyawan pada kelompok tersebut, tanpa mengasumsikan status pernikahan sebagai penyebab langsung.
3. **Job Level:** Karyawan pada Job Level 1 memiliki attrition rate 27,4%. HR dapat meninjau pengalaman karyawan pada tahap awal jenjang jabatan, termasuk dukungan, pembinaan, dan peluang pengembangan karier.
4. **Business Travel:** Kelompok karyawan yang sering melakukan perjalanan dinas memiliki attrition rate 24,9%. Frekuensi perjalanan dan dampaknya terhadap beban kerja serta keseimbangan kehidupan kerja dapat dievaluasi.
5. **Department:** Departemen Sales memiliki attrition rate 20,7%. HR bersama pimpinan departemen dapat meninjau kondisi kerja, target, dan dukungan yang tersedia bagi karyawan.

## 8. Business Recommendations

Berdasarkan temuan tersebut, beberapa rekomendasi yang dapat dipertimbangkan oleh perusahaan adalah:

1. **Evaluasi kebijakan lembur.** Tinjau frekuensi lembur, distribusi beban kerja, dan kecukupan sumber daya agar beban kerja lebih terkendali.
2. **Perkuat dukungan bagi karyawan pada Job Level 1.** Sediakan program onboarding, mentoring, umpan balik berkala, dan jalur pengembangan karier yang lebih jelas.
3. **Evaluasi perjalanan dinas.** Tinjau frekuensi perjalanan, pengaturan jadwal, serta dukungan bagi karyawan yang sering melakukan perjalanan dinas.
4. **Lakukan evaluasi khusus pada departemen Sales.** Diskusikan target kerja, beban kerja, sistem dukungan, dan kebutuhan pengembangan bersama pimpinan departemen.
5. **Lakukan pemantauan attrition secara berkala.** Pantau attrition rate secara konsisten berdasarkan departemen, job level, overtime, dan karakteristik pekerjaan lainnya.

Rekomendasi ini merupakan bahan pertimbangan untuk evaluasi HR. Keputusan terkait karyawan sebaiknya tidak didasarkan pada satu indikator atau hasil analisis secara otomatis, tetapi perlu mempertimbangkan konteks dan evaluasi lebih lanjut.

## 9. Menjalankan Notebook

Notebook analisis dapat dijalankan melalui Google Colab:

1. Unduh atau buka file notebook proyek (`.ipynb`) di Google Colab.
2. Siapkan dataset sesuai sumber yang dicantumkan pada bagian Dataset.
3. Sesuaikan lokasi/path file dataset pada bagian konfigurasi input apabila diperlukan.
4. Jalankan seluruh cell secara berurutan melalui menu **Runtime → Run all**.
5. Periksa hasil analisis, evaluasi model, dan file output yang dihasilkan notebook.

Pastikan seluruh cell berhasil dijalankan dan hasil yang digunakan pada laporan maupun dashboard berasal dari versi analisis yang sama.

## 10. Struktur Repository

Struktur repository dapat disesuaikan dengan file yang benar-benar disertakan. Contoh susunan:

1. Clone this Repository
   ```bash
   git clone https://github.com/Annisa123791/Employee-Human-Resource-Problem.git
   ```

2. Create Python Virtual Environment
   ```bash
   virtualenv venv
   ```

2. Activate the Environment
   ```bash
   venv\Scripts\activate
   ```

4. Install All the Requirements Inside "requirements.txt"
   ```bash
   pip install -r requirements.txt
   ```

## 11. Kesimpulan

Berdasarkan 1.058 data karyawan yang memiliki label attrition, terdapat 179 karyawan yang keluar sehingga attrition rate tercatat sebesar 16,9%. Analisis per kelompok menunjukkan tingkat attrition yang relatif tinggi pada karyawan yang melakukan overtime, karyawan dengan Job Level 1, karyawan yang sering melakukan perjalanan dinas, kelompok berstatus Single, serta departemen Sales.

Temuan tersebut dapat membantu HR menentukan area yang perlu ditinjau lebih lanjut, khususnya terkait beban kerja, dukungan bagi karyawan, perjalanan dinas, dan kondisi kerja di departemen tertentu. Dashboard Looker Studio melengkapi analisis dengan menyajikan gambaran data karyawan secara visual. Secara keseluruhan, hasil proyek ini diharapkan dapat mendukung pengambilan keputusan HR yang lebih terarah dan berbasis data.
