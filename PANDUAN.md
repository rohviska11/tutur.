# Panduan Website

Website *tutur.* dibuat dalam bentuk website statis dan di-deploy menggunakan GitHub Pages. Seluruh proses, mulai dari membaca audio, menghitung 66 fitur, hingga klasifikasi menggunakan Random Forest (RF), berjalan langsung di browser tanpa memerlukan server tambahan.

Website memiliki dua skenario klasifikasi:

| Skenario | Model | File di folder `model/` |
|---|---|---|
| 1. Status bicara | Random Forest · MFCC-Statistik (52 fitur) | `speech_status.json`, `speech_status.bin` |
| 2. Tingkat keparahan | Random Forest · MFCC + Akustik (66 fitur) | `severity.json`, `severity.bin` |

Parameter RF yang digunakan: `n_estimators=300`, `max_depth=None`, `min_samples_leaf=5`, dan `class_weight="balanced_subsample"`.

## 1. Ekspor Model dari Colab

1. Buka notebook `TORGO_Final_2Skenario_RF_ECAPA.ipynb` atau notebook Bab IX, lalu jalankan hingga Bab VII.
2. Tambahkan sel baru di bagian akhir notebook.
3. Salin isi file `colab/sel_ekspor_web.py` ke dalam sel tersebut, lalu jalankan.
4. Kedua model RF akan dilatih ulang dengan parameter terbaik dan diperiksa kesesuaiannya dengan hasil sklearn. Selisih prediksi yang diharapkan sekitar 1e-7.
5. Setelah selesai, file `tutur_web_model.zip` akan terunduh. Ekstrak file tersebut untuk mendapatkan folder `model/` dan `parity/`.

## 2. File untuk GitHub

Unggah atau timpa file berikut di repository:

```text
index.html
cek.html
.nojekyll
assets/css/style.css
assets/js/app.js
assets/js/worker.js
assets/js/forest.js
assets/js/dsp.js
assets/js/praat.js
assets/js/features.js
model/speech_status.json
model/speech_status.bin
model/severity.json
model/severity.bin
```

File model diambil dari hasil ekspor Colab.

Jika file versi WavLM/HuBERT atau SVM masih ada di repository, hapus karena sudah tidak digunakan:

```text
assets/js/svm.js
model/manifest.json
model/svm_speech_status.json
model/svm_speech_status.bin
model/svm_severity.json
model/svm_severity.bin
model/wavlm_l8.onnx.part000 ... part009
model/hubert_l12.onnx.part000 ... part012
```

Ukuran model RF relatif kecil, sekitar 2 MB per skenario. Seluruh file dapat diunggah langsung melalui **Add file → Upload files** di GitHub.

## 3. Menjalankan Website Secara Lokal

Untuk mencoba website di komputer sendiri, jalankan local server karena browser tidak mengizinkan Web Worker bekerja melalui `file://`.

Buka terminal pada folder `torgo-web`, kemudian jalankan:

```bash
python -m http.server 8000
```

Buka `http://localhost:8000` melalui browser.

Tombol **Klasifikasikan** dapat digunakan setelah audio tersedia dan model berhasil dimuat.

### Pemeriksaan Hasil

Halaman `http://localhost:8000/cek.html` digunakan untuk membandingkan hasil ekstraksi fitur dan prediksi browser dengan notebook. Folder `parity/` harus tersedia untuk menjalankan pemeriksaan ini.

Hasil yang diharapkan:
- MFCC, ZCR, RMS, dan centroid memiliki selisih relatif di bawah 0,1%.
- F0, jitter, shimmer, dan HNR memiliki selisih yang relatif kecil, meskipun dapat sedikit berbeda karena implementasi Praat di browser.
- Kolom status dan severity sebaiknya menunjukkan hasil yang sama atau hampir
