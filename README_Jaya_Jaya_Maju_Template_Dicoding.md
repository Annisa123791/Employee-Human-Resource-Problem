# Proyek Akhir: Menyelesaikan Permasalahan Human Resources Perusahaan Jaya Jaya Maju

## Business Understanding

Jaya Jaya Maju merupakan perusahaan yang menghadapi permasalahan *employee attrition*, yaitu karyawan yang meninggalkan perusahaan. Tingginya attrition dapat memengaruhi keberlangsungan operasional, kebutuhan rekrutmen, serta biaya dan waktu yang diperlukan untuk mencari dan melatih karyawan pengganti.

Proyek ini menggunakan data karyawan untuk memahami tingkat attrition, mengidentifikasi karakteristik kelompok karyawan dengan attrition rate relatif tinggi, serta membangun model klasifikasi sebagai alat bantu untuk memperkirakan kemungkinan attrition. Hasil analisis diharapkan dapat membantu tim Human Resources (HR) menentukan area yang perlu ditinjau dalam upaya meningkatkan retensi karyawan.

### Permasalahan Bisnis

Permasalahan bisnis yang dibahas dalam proyek ini adalah:

1. Perusahaan perlu mengetahui tingkat *employee attrition* berdasarkan data karyawan yang memiliki label.
2. Perusahaan belum memiliki ringkasan yang mudah dieksplorasi untuk melihat kelompok karyawan dengan attrition rate relatif tinggi berdasarkan karakteristik demografi maupun pekerjaan.
3. HR membutuhkan informasi berbasis data untuk membantu menentukan area yang perlu dievaluasi, seperti beban lembur, jenjang jabatan, perjalanan dinas, dan departemen.
4. Diperlukan model klasifikasi sebagai alat bantu untuk mengidentifikasi pola pada data karyawan dan memperkirakan status attrition, dengan tetap mempertimbangkan keterbatasan model.

### Cakupan Proyek

Cakupan pekerjaan dalam proyek ini meliputi:

1. Memuat dan memahami dataset karyawan dari repositori resmi Dicoding.
2. Memeriksa struktur data, tipe fitur, nilai kosong, duplikasi, dan kolom konstan.
3. Memisahkan data yang memiliki label `Attrition` dan data yang tidak memiliki label. Data tanpa label tidak diasumsikan sebagai karyawan yang bertahan.
4. Melakukan analisis eksploratif untuk menghitung attrition rate secara keseluruhan dan berdasarkan kelompok demografi maupun pekerjaan.
5. Menyiapkan dataset untuk dashboard dan membuat visualisasi menggunakan Google Looker Studio.
6. Membangun dan membandingkan model klasifikasi Logistic Regression dan Random Forest dengan validasi silang terstratifikasi. Dummy Classifier digunakan sebagai baseline.
7. Mengevaluasi model terpilih pada data uji menggunakan accuracy, precision, recall, F1-score, ROC-AUC, dan PR-AUC.
8. Menyusun business insights dan rekomendasi yang dapat dipertimbangkan oleh tim HR.

**Batasan interpretasi:** Hasil analisis kelompok dan *permutation importance* menunjukkan pola atau asosiasi pada data, bukan bukti hubungan sebab-akibat. Prediksi model tidak boleh digunakan sebagai dasar keputusan otomatis terhadap karyawan.

### Persiapan

**Sumber data:**

Dataset Employee dari repositori resmi Dicoding:

- [Dicoding – Employee Dataset](https://github.com/dicodingacademy/dicoding_dataset/tree/main/employee)
- URL CSV yang digunakan notebook dan script: [employee_data.csv](https://raw.githubusercontent.com/dicodingacademy/dicoding_dataset/main/employee/employee_data.csv)

**Tools dan library:**

- Python
- Pandas dan NumPy
- Matplotlib dan Seaborn
- Scikit-learn
- Joblib
- Google Colab / Jupyter Notebook
- Google Looker Studio

**Setup environment:**

1. Clone atau unduh repository proyek.
2. Buat virtual environment (opsional).
3. Pasang dependensi:

```bash
pip install -r requirements.txt
```

4. Jalankan notebook `Revisi_Submission_1.ipynb` menggunakan Google Colab atau Jupyter Notebook untuk melihat proses analisis secara lengkap.
5. Untuk melatih model dan menyimpan artefak model secara lokal, jalankan:

```bash
python train_model.py
```

Script akan mengambil dataset dari URL sumber, menjalankan preprocessing dan pelatihan model, mengevaluasi model pada data uji, lalu menyimpan model ke folder `submission_output/models/`.

6. Untuk melakukan prediksi pada data baru yang memiliki kolom fitur sesuai dataset, jalankan:

```bash
python predict.py --input data_karyawan_baru.csv
```

Hasil prediksi akan disimpan sebagai `predictions.csv`. Kolom `EmployeeId` dan `Attrition` (jika tersedia) tidak digunakan sebagai fitur prediksi.

**Catatan dataset:** Dataset berisi 1.470 baris. Sebanyak 1.058 baris memiliki label `Attrition` dan digunakan untuk analisis attrition serta pemodelan; 412 baris tanpa label dipisahkan dan tidak dianggap sebagai `Attrition = No`.

## Business Dashboard

Dashboard dibuat menggunakan **Google Looker Studio** untuk menyajikan ringkasan karakteristik karyawan dan membantu manajemen mengeksplorasi data tenaga kerja.

- **Nama dashboard:** Jaya Jaya Maju Employees
- **Tools:** Google Looker Studio
- **Link dashboard:** [Buka Jaya Jaya Maju Employees Dashboard](https://datastudio.google.com/reporting/4c090acc-024a-4304-b7ce-b8948b4aaa61)
- **Video dashboard:** [Lihat video dashboard](https://drive.google.com/file/d/1oB0i14fbXVvkO7wpWGdS6aOE3K9hGWKy/view?usp=sharing)
- **Screenshot dashboard:** [Lihat screenshot dashboard](https://drive.google.com/file/d/1XO7s6gq3LR-mPPqopOppgNjMSgpblqTi/view?usp=sharing)

Dashboard menyajikan informasi mengenai:

- Distribusi demografi berdasarkan gender, marital status, dan education.
- Distribusi karyawan berdasarkan job role dan job involvement.
- Distribusi karyawan berdasarkan usia dan status attrition.
- Indikator ringkasan seperti jumlah catatan karyawan, rata-rata masa kerja, dan rata-rata pendapatan bulanan.

**Interpretasi metrik:** `Total Employee Records` sebesar 1.058 merupakan jumlah catatan karyawan berlabel yang digunakan pada analisis, bukan attrition rate. Attrition rate dihitung sebagai jumlah karyawan dengan `Attrition = Yes` dibagi seluruh karyawan yang memiliki label.

## Conclusion

Berdasarkan 1.058 data karyawan yang memiliki label, terdapat 179 karyawan dengan status `Attrition = Yes` dan 879 karyawan dengan status `Attrition = No`. Dengan demikian, attrition rate pada data berlabel adalah **16,92%**. Sebanyak 412 baris lainnya tidak memiliki label attrition sehingga tidak dimasukkan sebagai karyawan bertahan maupun keluar.

Analisis per kelompok menunjukkan attrition rate relatif tinggi pada beberapa kategori, antara lain:

| Faktor | Kelompok | Attrition rate |
|---|---|---:|
| OverTime | Yes | 31,92% |
| Marital Status | Single | 26,70% |
| Job Level | Level 1 | 27,41% |
| Business Travel | Travel Frequently | 24,88% |
| Department | Sales | 20,69% |
| Job Role | Sales Representative | 43,10% |

Dalam pemodelan, Logistic Regression memperoleh nilai F1 cross-validation terbaik sebesar **0,534** dan terpilih dibandingkan Random Forest. Pada data uji, model memperoleh accuracy **0,717**, precision untuk kelas `Attrition = Yes` **0,346**, recall **0,750**, F1-score **0,474**, ROC-AUC **0,822**, dan PR-AUC **0,586**.

Hasil tersebut menunjukkan bahwa model dapat menangkap sebagian besar karyawan yang berstatus attrition pada data uji (recall 0,750), tetapi precision 0,346 menunjukkan bahwa prediksi positif masih mencakup cukup banyak karyawan yang sebenarnya tidak attrition. Oleh karena itu, hasil prediksi sebaiknya digunakan sebagai sinyal awal untuk evaluasi dan percakapan retensi, bukan sebagai keputusan otomatis.

Secara keseluruhan, analisis dan dashboard dapat membantu HR memantau pola attrition serta menentukan area yang perlu ditinjau lebih lanjut. Temuan ini bersifat asosiasi dan tidak membuktikan penyebab langsung karyawan meninggalkan perusahaan.

### Rekomendasi Action Items (Optional)

1. **Evaluasi kebijakan lembur.** Tinjau frekuensi overtime, distribusi beban kerja, dan kecukupan sumber daya, mengingat kelompok yang melakukan overtime memiliki attrition rate lebih tinggi pada data.
2. **Perkuat dukungan bagi karyawan pada Job Level 1.** Pertimbangkan onboarding, mentoring, umpan balik berkala, dan jalur pengembangan karier yang lebih jelas.
3. **Evaluasi perjalanan dinas.** Tinjau frekuensi perjalanan, pengaturan jadwal, dan dukungan bagi karyawan yang sering melakukan perjalanan dinas.
4. **Lakukan evaluasi pada departemen Sales dan peran Sales Representative.** Tinjau target, beban kerja, dukungan manajerial, dan kebutuhan pengembangan berdasarkan konteks operasional.
5. **Pantau attrition secara berkala.** Gunakan definisi dan periode pengukuran yang konsisten serta bandingkan attrition rate berdasarkan departemen, job level, overtime, dan karakteristik pekerjaan lainnya.
6. **Gunakan model secara bertanggung jawab.** Prediksi hanya menjadi masukan untuk peninjauan lebih lanjut. HR perlu memvalidasi konteks secara langsung dan tidak mengambil keputusan ketenagakerjaan hanya berdasarkan skor model.
