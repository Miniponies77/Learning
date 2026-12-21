# Review Paper dan GitHub: Benchmark & Resources IndoNLU

**Nama:** Aldika Herold Saki  
**NPM:** (isi NPM Anda)  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Meskipun bahasa Indonesia merupakan salah satu bahasa yang paling banyak digunakan di internet, riset *Natural Language Processing* (NLP) untuk bahasa Indonesia relatif tertinggal dibandingkan bahasa berdaya tinggi (seperti Inggris atau Mandarin). Dataset yang tersedia masih tersebar, dokumentasi minim, pembagian *train/valid/test* belum seragam, serta ketersediaan *starter code* dan model pralatih monolingual berskala besar untuk ragam bahasa formal maupun kolokial masih terbatas.

**Jenis data:** teks (kalimat tunggal dan pasangan kalimat, formal serta kolokial)

## 2. Referensi

| | |
|---|---|
| **Judul paper** | IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding |
| **Penulis & tahun** | Bryan Wilie, Karissa Vincentio, Genta Indra Winata, Samuel Cahyawijaya, Xiaohong Li, Zhi Yuan Lim, Sidik Soleman, Rahmad Mahendra, Pascale Fung, Syafri Bahar, Ayu Purwarianti (2020) |
| **Jurnal / konferensi** | AACL-IJCNLP 2020 (ACL Anthology: `2020.aacl-main.85`) |
| **DOI / link paper** | https://arxiv.org/abs/2009.05387 |
| **Repositori GitHub** | https://github.com/IndoNLP/indonlu |

## 3. Metode

Makalah ini menggunakan pendekatan **Machine Learning / Deep Learning** berbasis *word embeddings* (**fastText-CC-ID**, **fastText-Indo4B**) dan *contextual pre-trained language models* monolingual (**IndoBERT** dan **IndoBERT-lite** berbasis ALBERT, ukuran *base* dan *large*), lalu membandingkannya dengan model multilinguil (**mBERT** dan **XLM-R**) di atas 12 *downstream tasks* (klasifikasi kalimat tunggal, klasifikasi pasangan kalimat, *sequence labeling* kalimat tunggal, dan *sequence labeling* pasangan kalimat). Pendekatan *transformer* kontekstual dipilih karena mampu menangkap konteks kata dan nuansa bahasa lebih baik dibanding representasi statis.

## 4. Alur Proses

1. **Pra-pemrosesan:** Mengumpulkan dan membersihkan korpus **Indo4B** (~4 miliar kata, ≈23 GB teks ter-preprocess dari berita, media sosial, Wikipedia, artikel daring, *subtitle*, dan data paralel), melakukan *resplitting* dataset tugas ke pembagian *train*, *valid*, dan *test* yang seragam, serta menyamarkan label *test* untuk menjaga integritas evaluasi.
2. **Pemodelan:** Melatih model *self-supervised* (IndoBERT dan IndoBERT-lite) pada Indo4B (termasuk pelatihan bertahap/fase), kemudian melakukan *fine-tuning* pada masing-masing tugas hilir menggunakan skrip dan *notebook* pada repositori (`main.py`, `examples/`, `tutorial/`).
3. **Evaluasi:** Menstandarkan metrik per tugas dan menghitung skor *test set* melalui portal submisi/leaderboard publik (CodaLab), sekaligus membandingkan performa *embedding* statis (FastText) dengan model kontekstual monolingual dan multilinguil.

## 5. Kelebihan

- Mencakup 12 tugas dan beragam domain/gaya bahasa (formal dan kolokial, termasuk sentimen, ABSA, emosi, POS, NER, QA/span extraction, dan *entailment*).
- Menyediakan korpus besar (Indo4B), model pralatih monolingual (IndoBERT & IndoBERT-lite), serta *starter code* yang mendukung reproduksibilitas.
- Memudahkan perbandingan yang adil antar-arsitektur berkat *split* dan portal evaluasi terstandar.

## 6. Keterbatasan

- Biaya komputasi dan memori untuk prapelatihan maupun *fine-tuning* cukup tinggi, terutama pada varian *large* atau pemrosesan korpus berukuran puluhan gigabyte.
- Beberapa tugas memiliki jumlah sampel yang relatif kecil (seperti WReTE) sehingga sensitif terhadap varians *split* dan anotasi.
- Bahasa daerah, *code-mixing*, serta istilah slang baru di media sosial tetap menantang dan membutuhkan pembaruan data secara berkala.

## 7. Insight

Representasi kontekstual monolingual memberi keunggulan jelas untuk memahami nuansa bahasa Indonesia dibanding *embedding* statis. Namun, untuk praktik maupun tugas akhir dengan data terbatas, memulai dari *baseline* klasik (seperti TF-IDF + Logistic Regression) atau model sekuensial ringan (seperti Embedding + BiLSTM) tetap berguna untuk validasi cepat sebelum beralih ke *fine-tuning* IndoBERT sesuai anggaran komputasi.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** (isi nama/tautan *notebook* praktikum atau *starter notebook* dari `examples/` / `tutorial/` yang Anda jalankan di Google Colab)
<img width="2304" height="1440" alt="Screenshot_20261221_185827_Chrome" src="https://github.com/user-attachments/assets/bf4229fa-0768-49d4-9f7d-e40533c7400a" />

*(Tempelkan screenshot hasil eksperimen di sini, misalnya metrik evaluasi, grafik loss/akurasi, atau contoh prediksi.)*

Catatan kendala teknis (jika ada):
> Jika muncul error dependensi atau gagal memuat file pendamping saat membuka `.ipynb` dari GitHub, pasang paket yang dibutuhkan (`!pip install ...`), pastikan *branch* dan path file sesuai, lalu jalankan ulang sel dari awal.

## 9. Sumber

1. Wilie, B., Vincentio, K., Winata, G. I., Cahyawijaya, S., Li, X., Lim, Z. Y., Soleman, S., Mahendra, R., Fung, P., Bahar, S., & Purwarianti, A. (2020). *IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding*. AACL-IJCNLP 2020. https://arxiv.org/abs/2009.05387
2. Repositori IndoNLU: https://github.com/IndoNLP/indonlu
