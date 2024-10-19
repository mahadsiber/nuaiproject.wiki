# Tahapan Pengembangan AL ILLM (Artificial Intelligence Islamic Large Language Model)

## Diagram

```mermaid
graph TD
    %% Main Nodes
    A[Pre-trained General LLM] --> B[Data Collection & Preparation]
    B --> C[Preprocessing & Cleaning]
    C --> D[Fine-tuning dengan Corpus Islami]
    D --> E[Penyusunan Ontologi Fondasional]
    E --> F[HRLF dengan Umpan Balik Ulama]
    F --> G[Instruction-based Learning dengan Usul al-Fiqh]
    G --> H[Transfer Learning dengan Model Spesifik Islami]
    H --> I[Penyusunan Graf Pengetahuan]
    I --> J[Knowledge Distillation dari Literatur Klasik]
    J --> K[Few-shot Learning & Meta-learning]
    K --> L[Regularisasi dan Penanganan Bias]
    L --> M[Model Ensemble & Data Augmentation]
    M --> N[Model Interpretability & Ethical Frameworks]
    N --> O[Multi-modal Learning]
    O --> P[Evaluasi & Pengujian]
    P --> Q[Crowdsourcing untuk Validasi]
    Q --> R[LLM Islami Teroptimasi]
    R --> S[Deployment & Continuous Learning]

    %% Subprocess Nodes with Different Styles
    B1(Pengumpulan Korpus Multibahasa) --> B
    B2(Validasi Sumber & Konten) --> B
    B3(Digitalisasi Naskah Kuno) --> B

    C1(Penanganan Multiaksara) --> C
    C2(Transliterasi Otomatis) --> C
    C3(Normalisasi Teks) --> C
    C4(Tokenisasi Khusus) --> C

    D1(Adaptasi Domain Spesifik) --> D
    D2(Penanganan Konteks Budaya) --> D

    E1(Integrasi Kaidah Fiqh) --> E
    F1(Penanganan Ikhtilaf Ulama) --> F
    H1(Adaptasi Model Lokal) --> H
    I1(Integrasi Sumber Lintas Mazhab) --> I
    J1(Preservasi Warisan Intelektual) --> J

    L1(Mitigasi Bias Kultural) --> L

    N1(Explainable AI untuk Fatwa) --> N
    N2(Kepatuhan Syariah dalam AI) --> N

    O1(Integrasi Audio Qiraah) --> O
    O2(Pengenalan Kaligrafi) --> O

    P1(Benchmark Multilingual) --> P
    P2(Uji Konsistensi Syariah) --> P
    P3(Evaluasi Lintas Budaya) --> P

    Q1(Validasi Ulama & Komunitas) --> Q

    S1(Monitoring Performa) --> S
    S2(Pembaruan Berkala) --> S
    S3(Umpan Balik Pengguna) --> S

    %% Ethical Considerations
    T[Pertimbangan Etis] --> A
    T1[Privasi Data] --> T
    T2[Transparansi Algoritma] --> T
    T3[Akuntabilitas AI] --> T

    %% Style Customization
    style A fill:#1f77b4,stroke:#333,stroke-width:2px;
    style B fill:#aec7e8,stroke:#333;
    style C fill:#ff7f0e,stroke:#333;
    style D fill:#ffbb78,stroke:#333;
    style E fill:#2ca02c,stroke:#333;
    style F fill:#98df8a,stroke:#333;
    style G fill:#d62728,stroke:#333;
    style H fill:#ff9896,stroke:#333;
    style I fill:#9467bd,stroke:#333;
    style J fill:#c5b0d5,stroke:#333;
    style K fill:#8c564b,stroke:#333;
    style L fill:#c49c94,stroke:#333;
    style M fill:#e377c2,stroke:#333;
    style N fill:#f7b6d2,stroke:#333;
    style O fill:#7f7f7f,stroke:#333;
    style P fill:#c7c7c7,stroke:#333;
    style Q fill:#bcbd22,stroke:#333;
    style R fill:#dbdb8d,stroke:#333;
    style S fill:#17becf,stroke:#333;
    style T fill:#9edae5,stroke:#333;
```

## Tabel 

| No | Tahap | Deskripsi | Input | Pekerjaan | Output | Indikator Capaian |
|----|-------|-----------|-------|-----------|--------|-------------------|
| 1 | Pre-trained General LLM | Tahap ini melibatkan inisialisasi proyek dengan model bahasa besar (LLM) yang telah dilatih sebelumnya sebagai dasar untuk AL ILLM. | - Model LLM umum (misalnya GPT-3, BERT, atau T5)<br>- Dokumentasi teknis model yang dipilih | - AI Engineer:<br>  - Mengunduh dan menginstal model LLM yang dipilih<br>  - Menyiapkan lingkungan komputasi yang sesuai (GPU, memori, storage)<br>  - Melakukan tes awal untuk memastikan model berfungsi dengan benar | - Model LLM dasar yang siap untuk fine-tuning<br>- Laporan performa baseline model | - Perplexity score baseline pada dataset umum<br>- Kemampuan pemahaman bahasa umum (diukur dengan benchmark standar seperti GLUE)<br>- Waktu inferensi dan kebutuhan komputasi |
| 2 | Data Collection & Preparation | Mengumpulkan dan mempersiapkan dataset komprehensif dari berbagai sumber Islam untuk melatih model. | - Sumber teks Islam (Al-Quran, Hadits, tafsir)<br>- Naskah kuno Islam<br>- Kitab-kitab ulama klasik dan kontemporer<br>- Fatwa dan keputusan hukum Islam | - Data Scientist:<br>  - Mengidentifikasi dan mengakses sumber-sumber data yang relevan<br>  - Mengorganisir data ke dalam struktur yang terkelola<br>  - Melakukan analisis awal untuk memahami karakteristik dataset<br>- Ahli Islam:<br>  - Membantu dalam pemilihan sumber yang otoritatif dan relevan<br>  - Memberikan konteks historis dan doktrinal untuk setiap sumber<br>- Ahli Bahasa:<br>  - Membantu dalam transliterasi dan terjemahan jika diperlukan | - Corpus data Islam yang terorganisir dan terdokumentasi<br>- Metadata untuk setiap sumber (termasuk otoritas, periode, dan konteks) | - Jumlah dokumen yang dikumpulkan (target: >1 juta dokumen)<br>- Keragaman sumber (mencakup minimal 5 mazhab utama)<br>- Keragaman bahasa (minimal mencakup Arab, Inggris, dan 3 bahasa Muslim lainnya)<br>- Persentase digitalisasi naskah kuno (target: >90% dari naskah yang diidentifikasi) |
| 3 | Preprocessing & Cleaning | Membersihkan dan memformat data yang telah dikumpulkan untuk memastikan kualitas input pelatihan. | - Corpus data mentah dari tahap sebelumnya<br>- Standar format dan kebersihan data yang telah ditetapkan | - Data Engineer:<br>  - Mengembangkan dan menerapkan pipeline pembersihan data<br>  - Menstandarisasi format teks (Unicode, encoding)<br>  - Menghapus duplikasi dan data yang tidak relevan<br>- Ahli Bahasa:<br>  - Memastikan akurasi transliterasi, terutama untuk teks Arab<br>  - Memeriksa konsistensi penggunaan istilah dan frasa kunci | - Dataset bersih dan terformat yang siap untuk pelatihan<br>- Dokumentasi proses pembersihan dan standarisasi | - Akurasi transliterasi (target: >99% akurat berdasarkan sampel)<br>- Konsistensi format (100% dokumen mengikuti standar yang ditetapkan)<br>- Persentase pengurangan noise data (target: <1% data yang tidak relevan)<br>- Waktu yang dibutuhkan untuk preprocessing (efisiensi proses) |
| 4 | Fine-tuning dengan Corpus Islami | Melatih model LLM dasar dengan corpus Islam yang telah disiapkan untuk menghasilkan model yang lebih spesifik terhadap konten Islami. | - Model LLM dasar dari tahap 1<br>- Corpus Islam bersih dan terformat dari tahap 3<br>- Infrastruktur komputasi untuk pelatihan (cluster GPU/TPU) | - AI Engineer:<br>  - Menyiapkan script dan konfigurasi untuk fine-tuning<br>  - Melakukan eksperimen dengan berbagai hyperparameter<br>  - Menjalankan proses fine-tuning dan monitoring<br>- Ahli Islam:<br>  - Memberikan input tentang prioritas topik dan konsep dalam pelatihan<br>  - Memastikan relevansi output model selama proses fine-tuning | - Model AL ILLM yang telah di-fine-tune<br>- Log pelatihan dan metrik performa | - Perplexity score pada domain Islam (target: 20% lebih baik dari baseline)<br>- Akurasi dalam tugas-tugas spesifik Islam (misalnya, klasifikasi hadits)<br>- Waktu konvergensi pelatihan<br>- Peningkatan performa pada benchmark Islam khusus |
| 5 | Penyusunan Ontologi Fondasional | Membangun struktur pengetahuan Islam yang komprehensif untuk memandu dan mengorganisir pemahaman model. | - Corpus Islam yang telah diproses<br>- Input dari panel ulama dan ahli Islam<br>- Ontologi Islam yang sudah ada (jika tersedia) | - Ontologist:<br>  - Mengidentifikasi konsep-konsep kunci dalam Islam<br>  - Membangun hierarki dan relasi antar konsep<br>  - Mengembangkan ontologi menggunakan tools seperti Protégé<br>- Ulama:<br>  - Memberikan validasi terhadap struktur ontologi<br>  - Memastikan keakuratan representasi konsep Islam | - Ontologi Islam yang komprehensif dalam format standar (misalnya OWL)<br>- Dokumentasi ontologi termasuk definisi dan relasi | - Cakupan konsep Islam (target: >95% konsep utama tercakup)<br>- Validasi oleh panel ulama (target: >90% persetujuan)<br>- Konsistensi internal ontologi (tidak ada kontradiksi)<br>- Kemampuan untuk menjawab pertanyaan kompetensi ontologi |
| 6 | HRLF dengan Umpan Balik Ulama | Menyempurnakan model dengan panduan langsung dari ulama menggunakan teknik Human-in-the-Loop Reinforcement Learning. | - Model fine-tuned dari tahap 4<br>- Panel ulama dari berbagai latar belakang<br>- Set pertanyaan dan skenario untuk evaluasi model | - AI Engineer:<br>  - Mengimplementasikan sistem HRLF<br>  - Mengintegrasikan feedback ulama ke dalam proses pembelajaran<br>- Ulama:<br>  - Memberikan feedback terhadap output model<br>  - Menilai keakuratan dan kesesuaian jawaban model | - Model yang dioptimalkan sesuai perspektif ulama<br>- Dataset feedback ulama untuk pembelajaran berkelanjutan | - Tingkat persetujuan ulama terhadap output model (target: >85%)<br>- Peningkatan akurasi dalam menjawab pertanyaan fiqh<br>- Konsistensi jawaban model dengan prinsip-prinsip Islam<br>- Jumlah iterasi HRLF yang diperlukan untuk mencapai konvergensi |
| 7 | Instruction-based Learning dengan Usul al-Fiqh | Mengintegrasikan prinsip-prinsip Usul al-Fiqh (metodologi hukum Islam) ke dalam proses pembelajaran model. | - Model HRLF dari tahap sebelumnya<br>- Kitab-kitab Usul al-Fiqh<br>- Set instruksi dan contoh penerapan Usul al-Fiqh | - AI Engineer:<br>  - Mengembangkan dataset instruksi berbasis Usul al-Fiqh<br>  - Melatih model untuk mengikuti metodologi Usul al-Fiqh<br>- Ahli Fiqh:<br>  - Menyusun instruksi dan contoh penerapan Usul al-Fiqh<br>  - Memvalidasi output model dari perspektif metodologi hukum Islam | - Model dengan pemahaman metodologi hukum Islam<br>- Dataset instruksi Usul al-Fiqh | - Kemampuan penalaran fiqh (diukur melalui studi kasus)<br>- Konsistensi dengan prinsip Usul al-Fiqh (validasi ahli)<br>- Peningkatan akurasi dalam derivasi hukum Islam<br>- Kemampuan model untuk menjelaskan proses penalaran |
| 8 | Transfer Learning dengan Model Spesifik Islami | Mengaplikasikan pengetahuan yang diperoleh ke domain Islam yang lebih spesifik seperti tafsir, hadits, atau fiqh tertentu. | - Model instruksi dari tahap sebelumnya<br>- Dataset domain spesifik (misalnya, koleksi tafsir atau kompendium hadits) | - AI Engineer:<br>  - Melakukan fine-tuning model untuk domain spesifik<br>  - Mengoptimalkan performa model pada tugas-tugas khusus<br>- Ahli Islam:<br>  - Menyediakan dataset spesifik dan kriteria evaluasi<br>  - Memvalidasi output model dalam konteks domain spesifik | - Suite model yang adaptif untuk berbagai konteks Islam<br>- Laporan performa untuk setiap domain spesifik | - Performa pada tugas-tugas domain spesifik (misalnya, akurasi klasifikasi hadits)<br>- Fleksibilitas adaptasi (waktu yang dibutuhkan untuk adaptasi ke domain baru)<br>- Retensi pengetahuan umum sambil mengkhususkan diri<br>- Evaluasi ahli untuk setiap domain spesifik |
| 9 | Penyusunan Graf Pengetahuan | Membangun representasi terstruktur pengetahuan Islam dalam bentuk graf untuk meningkatkan kemampuan penalaran model. | - Ontologi Islam dari tahap 5<br>- Corpus Islam yang telah diproses<br>- Model AL ILLM terbaru | - Knowledge Engineer:<br>  - Mengekstrak entitas dan relasi dari corpus menggunakan NLP<br>  - Membangun graf pengetahuan berdasarkan ontologi dan ekstraksi<br>  - Mengintegrasikan graf dengan model AL ILLM<br>- Ahli Islam:<br>  - Memvalidasi akurasi dan kelengkapan graf pengetahuan<br>  - Memberikan insight untuk memperkaya struktur graf | - Graf pengetahuan Islam yang komprehensif<br>- API untuk query graf pengetahuan | - Kompleksitas graf (jumlah node dan edge)<br>- Kedalaman pengetahuan (level hierarki dalam graf)<br>- Kemampuan menjawab pertanyaan kompleks menggunakan graf<br>- Kecepatan dan akurasi query terhadap graf |
| 10 | Knowledge Distillation dari Literatur Klasik | Mengekstrak dan mengintegrasikan pengetahuan mendalam dari literatur Islam klasik ke dalam model. | - Literatur Islam klasik (misalnya, karya-karya Ibn Taymiyyah, Al-Ghazali)<br>- Model AL ILLM terbaru<br>- Teknik knowledge distillation | - AI Engineer:<br>  - Mengimplementasikan teknik knowledge distillation<br>  - Melatih model "murid" dari model "guru" yang dilatih pada literatur klasik<br>- Ahli Sejarah Islam:<br>  - Memilih dan mengontekstualisasikan literatur klasik<br>  - Memastikan akurasi transfer pengetahuan historis | - Model yang diperkaya dengan pengetahuan klasik<br>- Corpus pengetahuan terdistilasi dari literatur klasik | - Akurasi kutipan dan referensi ke teks klasik<br>- Pemahaman konteks historis dalam output model<br>- Peningkatan performa pada tugas-tugas yang memerlukan pengetahuan klasik<br>- Evaluasi ahli tentang kedalaman pengetahuan yang ditransfer |
| 11 | Few-shot Learning & Meta-learning | Meningkatkan kemampuan adaptasi model untuk belajar dari contoh terbatas dan menerapkan pengetahuan ke situasi baru. | - Model distilasi dari tahap sebelumnya<br>- Dataset kecil dan bervariasi untuk few-shot learning<br>- Teknik meta-learning terbaru | - AI Engineer:<br>  - Mengimplementasikan algoritma few-shot learning<br>  - Melatih model dalam paradigma meta-learning<br>  - Menguji adaptabilitas model pada tugas-tugas baru | - Model yang mampu belajar cepat dari contoh terbatas<br>- Suite tes untuk evaluasi kemampuan few-shot dan meta-learning | - Performa pada tugas baru dengan data terbatas (misalnya, 5-shot accuracy)<br>- Kecepatan adaptasi ke domain baru<br>- Generalisasi lintas tugas yang berbeda<br>- Stabilitas performa setelah adaptasi |
| 12 | Regularisasi dan Penanganan Bias | Mengurangi bias dalam model dan meningkatkan kemampuan generalisasi untuk memastikan keadilan dan inklusivitas. | - Model meta-learning dari tahap sebelumnya<br>- Dataset untuk pengujian bias<br>- Teknik regularisasi dan de-biasing terbaru | - AI Engineer:<br>  - Menerapkan teknik regularisasi seperti dropout atau weight decay<br>  - Mengimplementasikan metode de-biasing seperti reweighting atau adversarial debiasing<br>- Ahli Etika:<br>  - Mengidentifikasi potensi bias dalam output model<br>  - Memberikan rekomendasi untuk praktik AI yang adil dan inklusif | - Model yang lebih adil dan kurang bias<br>- Laporan analisis bias dan strategi mitigasi | - Pengurangan bias terukur pada benchmark standar<br>- Konsistensi output lintas berbagai demografi<br>- Peningkatan generalisasi pada dataset out-of-distribution<br>- Evaluasi etis oleh panel ahli |
| 13 | Model Ensemble & Data Augmentation | Menggabungkan berbagai varian model dan memperkaya dataset untuk meningkatkan robustness dan akurasi. | - Multiple model variants dari tahap-tahap sebelumnya<br>- Teknik augmentasi data<br>- Dataset asli dan augmented | - AI Engineer:<br>  - Mengimplementasikan teknik ensemble (bagging, boosting, stacking)<br>  - Menerapkan metode augmentasi data seperti back-translation atau paraphrasing<br>  - Mengoptimalkan bobot ensemble untuk performa maksimal<br>- Data Scientist:<br>  - Merancang dan menerapkan strategi augmentasi data yang sesuai dengan domain Islam<br>  - Memvalidasi kualitas data yang diaugmentasi | - Ensemble model AL ILLM<br>- Dataset yang diperkaya melalui augmentasi<br>- Sistem voting atau aggregasi untuk output ensemble | - Peningkatan akurasi overall dibandingkan model individual (target: >5% peningkatan)<br>- Robustness terhadap variasi input (diukur melalui konsistensi output)<br>- Diversity dalam ensemble (diukur melalui disagreement antar model)<br>- Kualitas data augmentasi (dinilai oleh ahli domain) |
| 14 | Model Interpretability & Ethical Frameworks | Meningkatkan transparansi model dan memastikan kepatuhan terhadap prinsip etika Islam. | - Ensemble model dari tahap sebelumnya<br>- Prinsip AI etis berdasarkan ajaran Islam<br>- Teknik interpretability AI terkini | - AI Engineer:<br>  - Mengimplementasikan teknik interpretability seperti SHAP atau LIME<br>  - Mengembangkan dashboard untuk visualisasi keputusan model<br>- Ahli Etika Islam:<br>  - Merumuskan framework etika AI berbasis Islam<br>  - Mengevaluasi output model berdasarkan prinsip etika Islam | - Model AL ILLM yang dapat dijelaskan (interpretable)<br>- Framework etika AI Islam<br>- Laporan audit etika untuk model | - Tingkat kejelasan penjelasan model (dinilai oleh panel ahli)<br>- Kepatuhan terhadap prinsip etika Islam (100% kepatuhan pada kriteria yang ditetapkan)<br>- Kemampuan untuk mendeteksi dan menjelaskan potensi bias atau kesalahan<br>- Adopsi framework etika oleh komunitas AI Islam |
| 15 | Multi-modal Learning | Mengintegrasikan kemampuan pemahaman teks, suara, dan gambar untuk menciptakan model AI Islam yang lebih komprehensif. | - Model AL ILLM terbaik dari tahap sebelumnya<br>- Dataset multi-modal Islam (teks, audio Quran, kaligrafi, arsitektur masjid)<br>- Arsitektur multi-modal learning terkini | - AI Engineer:<br>  - Mengadaptasi model untuk input multi-modal<br>  - Melatih model pada dataset multi-modal Islam<br>- Multimedia Specialist:<br>  - Menyiapkan dan mengkurasi dataset multi-modal<br>  - Memastikan integrasi yang efektif antar modalitas | - Model AL ILLM multi-modal<br>- Benchmark untuk evaluasi performa multi-modal dalam konteks Islam | - Akurasi dalam tugas-tugas multi-modal (e.g., mencocokkan ayat dengan kaligrafi)<br>- Kemampuan transfer learning antar modalitas<br>- Kualitas generasi konten multi-modal (e.g., deskripsi gambar masjid)<br>- Evaluasi ahli tentang pemahaman konteks visual dan auditori Islam |
| 16 | Evaluasi & Pengujian | Menguji model secara komprehensif untuk memastikan kinerja, keakuratan, dan keandalan dalam berbagai skenario. | - Model AL ILLM final (multi-modal, etis, dan dapat diinterpretasi)<br>- Suite tes komprehensif mencakup berbagai aspek pengetahuan dan penalaran Islam<br>- Benchmark Islam yang telah ditetapkan | - AI Engineer:<br>  - Merancang dan menjalankan suite tes otomatis<br>  - Melakukan stress testing dan adversarial testing<br>- Ahli Islam:<br>  - Menyusun skenario pengujian yang mencakup nuansa dan kompleksitas Islam<br>  - Mengevaluasi output model dari perspektif keahlian Islam | - Laporan evaluasi menyeluruh<br>- Analisis performa model pada berbagai domain dan tugas<br>- Daftar kekuatan dan kelemahan model yang teridentifikasi | - Skor pada benchmark Islam (target: state-of-the-art pada semua benchmark)<br>- Tingkat kepuasan ulama dan pengguna (target: >90% approval rate)<br>- Performa pada edge cases dan skenario sulit<br>- Konsistensi dan keandalan output dalam penggunaan jangka panjang |
| 17 | Crowdsourcing untuk Validasi | Melibatkan komunitas Muslim global dalam proses validasi dan penyempurnaan model. | - Model AL ILLM yang telah dievaluasi<br>- Platform crowdsourcing yang aman dan inklusif<br>- Panduan partisipasi untuk komunitas | - Community Manager:<br>  - Merancang kampanye crowdsourcing yang menarik dan inklusif<br>  - Mengelola feedback dan interaksi komunitas<br>- AI Engineer:<br>  - Mengintegrasikan mekanisme feedback ke dalam pipeline pengembangan model<br>  - Menganalisis dan menerapkan insight dari crowdsourcing | - Dataset feedback komunitas skala besar<br>- Laporan analisis sentimen dan persepsi komunitas<br>- Rekomendasi perbaikan berdasarkan input komunitas | - Jumlah partisipan (target: >100,000 kontributor global)<br>- Diversity partisipan (mencakup berbagai mazhab, wilayah, dan latar belakang)<br>- Tingkat persetujuan komunitas terhadap output model (target: >85%)<br>- Kualitas dan actionability feedback yang diterima |
| 18 | LLM Islami Teroptimasi | Finalisasi model berdasarkan semua input, validasi, dan optimasi yang telah dilakukan. | - Semua feedback dan hasil optimasi dari tahap-tahap sebelumnya<br>- Resources komputasi untuk pelatihan final<br>- Kriteria performa dan etika yang telah ditetapkan | - AI Engineer:<br>  - Mengintegrasikan semua perbaikan dan optimasi ke dalam model final<br>  - Melakukan pelatihan ulang atau fine-tuning terakhir<br>- Ahli Islam:<br>  - Melakukan review final terhadap kapabilitas dan output model<br>  - Memberikan "seal of approval" dari perspektif Islam | - Model AL ILLM final yang siap untuk deployment<br>- Dokumentasi komprehensif model, termasuk kemampuan dan batasan<br>- Rekomendasi untuk penggunaan dan pengembangan lebih lanjut | - Performa overall pada tugas-tugas Islam (harus melampaui semua benchmark sebelumnya)<br>- Tingkat adopsi oleh komunitas akademik dan praktisi Islam<br>- Kepatuhan 100% terhadap standar etika yang ditetapkan<br>- Stabilitas dan konsistensi performa dalam berbagai skenario penggunaan |
| 19 | Deployment & Continuous Learning | Mengimplementasikan model ke dalam produksi dan memastikan pembelajaran berkelanjutan dari interaksi pengguna. | - Model AL ILLM final<br>- Infrastruktur deployment (cloud, on-premise, atau hybrid)<br>- Sistem monitoring dan feedback loop | - DevOps Engineer:<br>  - Menyiapkan infrastruktur untuk deployment skala besar<br>  - Mengimplementasikan sistem monitoring dan alerting<br>- AI Engineer:<br>  - Mengembangkan mekanisme untuk continuous learning<br>  - Melakukan update dan perbaikan model secara berkala | - Sistem AL ILLM yang beroperasi dan dapat diakses publik<br>- Dashboard monitoring performa real-time<br>- Mekanisme untuk update model secara reguler | - Uptime sistem (target: 99.99% availability)<br>- Latency respons (target: <500ms untuk query standar)<br>- Frekuensi update (minimal bulanan untuk perbaikan minor)<br>- Metrik kepuasan pengguna jangka panjang (Net Promoter Score >50)<br>- Peningkatan performa model over time melalui continuous learning |

## Uraian

### 1. Pre-trained General LLM

#### Deskripsi

Tahap ini melibatkan inisialisasi proyek dengan model bahasa besar (LLM) yang telah dilatih sebelumnya sebagai dasar untuk AL ILLM.

#### Input

- Model LLM umum (misalnya GPT-3, BERT, atau T5)
- Dokumentasi teknis model yang dipilih

#### Pekerjaan

- AI Engineer:
  - Mengunduh dan menginstal model LLM yang dipilih
  - Menyiapkan lingkungan komputasi yang sesuai (GPU, memori, storage)
  - Melakukan tes awal untuk memastikan model berfungsi dengan benar

#### Output

- Model LLM dasar yang siap untuk fine-tuning
- Laporan performa baseline model

#### Indikator Capaian

- Perplexity score baseline pada dataset umum
- Kemampuan pemahaman bahasa umum (diukur dengan benchmark standar seperti GLUE)
- Waktu inferensi dan kebutuhan komputasi

### 2. Data Collection & Preparation

#### Deskripsi

Mengumpulkan dan mempersiapkan dataset komprehensif dari berbagai sumber Islam untuk melatih model.

#### Input

- Sumber teks Islam (Al-Quran, Hadits, tafsir)
- Naskah kuno Islam
- Kitab-kitab ulama klasik dan kontemporer
- Fatwa dan keputusan hukum Islam

#### Pekerjaan

- Data Scientist:
  - Mengidentifikasi dan mengakses sumber-sumber data yang relevan
  - Mengorganisir data ke dalam struktur yang terkelola
  - Melakukan analisis awal untuk memahami karakteristik dataset
- Ahli Islam:
  - Membantu dalam pemilihan sumber yang otoritatif dan relevan
  - Memberikan konteks historis dan doktrinal untuk setiap sumber
- Ahli Bahasa:
  - Membantu dalam transliterasi dan terjemahan jika diperlukan

#### Output

- Corpus data Islam yang terorganisir dan terdokumentasi
- Metadata untuk setiap sumber (termasuk otoritas, periode, dan konteks)

#### Indikator Capaian

- Jumlah dokumen yang dikumpulkan (target: >1 juta dokumen)
- Keragaman sumber (mencakup minimal 5 mazhab utama)
- Keragaman bahasa (minimal mencakup Arab, Inggris, dan 3 bahasa Muslim lainnya)
- Persentase digitalisasi naskah kuno (target: >90% dari naskah yang diidentifikasi)

### 3. Preprocessing & Cleaning

#### Deskripsi

Membersihkan dan memformat data yang telah dikumpulkan untuk memastikan kualitas input pelatihan.

#### Input

- Corpus data mentah dari tahap sebelumnya
- Standar format dan kebersihan data yang telah ditetapkan

#### Pekerjaan

- Data Engineer:
  - Mengembangkan dan menerapkan pipeline pembersihan data
  - Menstandarisasi format teks (Unicode, encoding)
  - Menghapus duplikasi dan data yang tidak relevan
- Ahli Bahasa:
  - Memastikan akurasi transliterasi, terutama untuk teks Arab
  - Memeriksa konsistensi penggunaan istilah dan frasa kunci

#### Output

- Dataset bersih dan terformat yang siap untuk pelatihan
- Dokumentasi proses pembersihan dan standarisasi

#### Indikator Capaian

- Akurasi transliterasi (target: >99% akurat berdasarkan sampel)
- Konsistensi format (100% dokumen mengikuti standar yang ditetapkan)
- Persentase pengurangan noise data (target: <1% data yang tidak relevan)
- Waktu yang dibutuhkan untuk preprocessing (efisiensi proses)

### 4. Fine-tuning dengan Corpus Islami

#### Deskripsi

Melatih model LLM dasar dengan corpus Islam yang telah disiapkan untuk menghasilkan model yang lebih spesifik terhadap konten Islami.

#### Input

- Model LLM dasar dari tahap 1
- Corpus Islam bersih dan terformat dari tahap 3
- Infrastruktur komputasi untuk pelatihan (cluster GPU/TPU)

#### Pekerjaan

- AI Engineer:
  - Menyiapkan script dan konfigurasi untuk fine-tuning
  - Melakukan eksperimen dengan berbagai hyperparameter
  - Menjalankan proses fine-tuning dan monitoring
- Ahli Islam:
  - Memberikan input tentang prioritas topik dan konsep dalam pelatihan
  - Memastikan relevansi output model selama proses fine-tuning

#### Output

- Model AL ILLM yang telah di-fine-tune
- Log pelatihan dan metrik performa

#### Indikator Capaian

- Perplexity score pada domain Islam (target: 20% lebih baik dari baseline)
- Akurasi dalam tugas-tugas spesifik Islam (misalnya, klasifikasi hadits)
- Waktu konvergensi pelatihan
- Peningkatan performa pada benchmark Islam khusus

### 5. Penyusunan Ontologi Fondasional

#### Deskripsi

Membangun struktur pengetahuan Islam yang komprehensif untuk memandu dan mengorganisir pemahaman model.

#### Input

- Corpus Islam yang telah diproses
- Input dari panel ulama dan ahli Islam
- Ontologi Islam yang sudah ada (jika tersedia)

#### Pekerjaan

- Ontologist:
  - Mengidentifikasi konsep-konsep kunci dalam Islam
  - Membangun hierarki dan relasi antar konsep
  - Mengembangkan ontologi menggunakan tools seperti Protégé
- Ulama:
  - Memberikan validasi terhadap struktur ontologi
  - Memastikan keakuratan representasi konsep Islam

#### Output

- Ontologi Islam yang komprehensif dalam format standar (misalnya OWL)
- Dokumentasi ontologi termasuk definisi dan relasi

#### Indikator Capaian

- Cakupan konsep Islam (target: >95% konsep utama tercakup)
- Validasi oleh panel ulama (target: >90% persetujuan)
- Konsistensi internal ontologi (tidak ada kontradiksi)
- Kemampuan untuk menjawab pertanyaan kompetensi ontologi

### 6. HRLF dengan Umpan Balik Ulama

#### Deskripsi

Menyempurnakan model dengan panduan langsung dari ulama menggunakan teknik Human-in-the-Loop Reinforcement Learning.

#### Input

- Model fine-tuned dari tahap 4
- Panel ulama dari berbagai latar belakang
- Set pertanyaan dan skenario untuk evaluasi model

#### Pekerjaan

- AI Engineer:
  - Mengimplementasikan sistem HRLF
  - Mengintegrasikan feedback ulama ke dalam proses pembelajaran
- Ulama:
  - Memberikan feedback terhadap output model
  - Menilai keakuratan dan kesesuaian jawaban model

#### Output

- Model yang dioptimalkan sesuai perspektif ulama
- Dataset feedback ulama untuk pembelajaran berkelanjutan

#### Indikator Capaian

- Tingkat persetujuan ulama terhadap output model (target: >85%)
- Peningkatan akurasi dalam menjawab pertanyaan fiqh
- Konsistensi jawaban model dengan prinsip-prinsip Islam
- Jumlah iterasi HRLF yang diperlukan untuk mencapai konvergensi

### 7. Instruction-based Learning dengan Usul al-Fiqh

#### Deskripsi

Mengintegrasikan prinsip-prinsip Usul al-Fiqh (metodologi hukum Islam) ke dalam proses pembelajaran model.

#### Input

- Model HRLF dari tahap sebelumnya
- Kitab-kitab Usul al-Fiqh
- Set instruksi dan contoh penerapan Usul al-Fiqh

#### Pekerjaan

- AI Engineer:
  - Mengembangkan dataset instruksi berbasis Usul al-Fiqh
  - Melatih model untuk mengikuti metodologi Usul al-Fiqh
- Ahli Fiqh:
  - Menyusun instruksi dan contoh penerapan Usul al-Fiqh
  - Memvalidasi output model dari perspektif metodologi hukum Islam

#### Output

- Model dengan pemahaman metodologi hukum Islam
- Dataset instruksi Usul al-Fiqh

#### Indikator Capaian

- Kemampuan penalaran fiqh (diukur melalui studi kasus)
- Konsistensi dengan prinsip Usul al-Fiqh (validasi ahli)
- Peningkatan akurasi dalam derivasi hukum Islam
- Kemampuan model untuk menjelaskan proses penalaran

### 8. Transfer Learning dengan Model Spesifik Islami

#### Deskripsi

Mengaplikasikan pengetahuan yang diperoleh ke domain Islam yang lebih spesifik seperti tafsir, hadits, atau fiqh tertentu.

#### Input

- Model instruksi dari tahap sebelumnya
- Dataset domain spesifik (misalnya, koleksi tafsir atau kompendium hadits)

#### Pekerjaan

- AI Engineer:
  - Melakukan fine-tuning model untuk domain spesifik
  - Mengoptimalkan performa model pada tugas-tugas khusus
- Ahli Islam:
  - Menyediakan dataset spesifik dan kriteria evaluasi
  - Memvalidasi output model dalam konteks domain spesifik

#### Output

- Suite model yang adaptif untuk berbagai konteks Islam
- Laporan performa untuk setiap domain spesifik

#### Indikator Capaian

- Performa pada tugas-tugas domain spesifik (misalnya, akurasi klasifikasi hadits)
- Fleksibilitas adaptasi (waktu yang dibutuhkan untuk adaptasi ke domain baru)
- Retensi pengetahuan umum sambil mengkhususkan diri
- Evaluasi ahli untuk setiap domain spesifik

### 9. Penyusunan Graf Pengetahuan

#### Deskripsi

Membangun representasi terstruktur pengetahuan Islam dalam bentuk graf untuk meningkatkan kemampuan penalaran model.

#### Input

- Ontologi Islam dari tahap 5
- Corpus Islam yang telah diproses
- Model AL ILLM terbaru

#### Pekerjaan

- Knowledge Engineer:
  - Mengekstrak entitas dan relasi dari corpus menggunakan NLP
  - Membangun graf pengetahuan berdasarkan ontologi dan ekstraksi
  - Mengintegrasikan graf dengan model AL ILLM
- Ahli Islam:
  - Memvalidasi akurasi dan kelengkapan graf pengetahuan
  - Memberikan insight untuk memperkaya struktur graf

#### Output

- Graf pengetahuan Islam yang komprehensif
- API untuk query graf pengetahuan

#### Indikator Capaian

- Kompleksitas graf (jumlah node dan edge)
- Kedalaman pengetahuan (level hierarki dalam graf)
- Kemampuan menjawab pertanyaan kompleks menggunakan graf
- Kecepatan dan akurasi query terhadap graf

### 10. Knowledge Distillation dari Literatur Klasik

#### Deskripsi

Mengekstrak dan mengintegrasikan pengetahuan mendalam dari literatur Islam klasik ke dalam model.

#### Input

- Literatur Islam klasik (misalnya, karya-karya Ibn Taymiyyah, Al-Ghazali)
- Model AL ILLM terbaru
- Teknik knowledge distillation

#### Pekerjaan

- AI Engineer:
  - Mengimplementasikan teknik knowledge distillation
  - Melatih model "murid" dari model "guru" yang dilatih pada literatur klasik
- Ahli Sejarah Islam:
  - Memilih dan mengontekstualisasikan literatur klasik
  - Memastikan akurasi transfer pengetahuan historis

#### Output

- Model yang diperkaya dengan pengetahuan klasik
- Corpus pengetahuan terdistilasi dari literatur klasik

#### Indikator Capaian

- Akurasi kutipan dan referensi ke teks klasik
- Pemahaman konteks historis dalam output model
- Peningkatan performa pada tugas-tugas yang memerlukan pengetahuan klasik
- Evaluasi ahli tentang kedalaman pengetahuan yang ditransfer

### 11. Few-shot Learning & Meta-learning

#### Deskripsi

Meningkatkan kemampuan adaptasi model untuk belajar dari contoh terbatas dan menerapkan pengetahuan ke situasi baru.

#### Input

- Model distilasi dari tahap sebelumnya
- Dataset kecil dan bervariasi untuk few-shot learning
- Teknik meta-learning terbaru

#### Pekerjaan

- AI Engineer:
  - Mengimplementasikan algoritma few-shot learning
  - Melatih model dalam paradigma meta-learning
  - Menguji adaptabilitas model pada tugas-tugas baru

#### Output

- Model yang mampu belajar cepat dari contoh terbatas
- Suite tes untuk evaluasi kemampuan few-shot dan meta-learning

#### Indikator Capaian

- Performa pada tugas baru dengan data terbatas (misalnya, 5-shot accuracy)
- Kecepatan adaptasi ke domain baru
- Generalisasi lintas tugas yang berbeda
- Stabilitas performa setelah adaptasi

### 12. Regularisasi dan Penanganan Bias

#### Deskripsi

Mengurangi bias dalam model dan meningkatkan kemampuan generalisasi untuk memastikan keadilan dan inklusivitas.

#### Input

- Model meta-learning dari tahap sebelumnya
- Dataset untuk pengujian bias
- Teknik regularisasi dan de-biasing terbaru

#### Pekerjaan

- AI Engineer:
  - Menerapkan teknik regularisasi seperti dropout atau weight decay
  - Mengimplementasikan metode de-biasing seperti reweighting atau adversarial debiasing
- Ahli Etika:
  - Mengidentifikasi potensi bias dalam output model
  - Memberikan rekomendasi untuk praktik AI yang adil dan inklusif

#### Output

- Model yang lebih adil dan kurang bias
- Laporan analisis bias dan strategi mitigasi

#### Indikator Capaian

- Pengurangan bias terukur pada benchmark standar
- Konsistensi output lintas berbagai demografi
- Peningkatan generalisasi pada dataset out-of-distribution
- Evaluasi etis oleh panel ahli

### 13. Model Ensemble & Data Augmentation

#### Deskripsi

Menggabungkan berbagai varian model dan memperkaya dataset untuk meningkatkan robustness dan akurasi.

#### Input

- Multiple model variants dari tahap-tahap sebelumnya
- Teknik augmentasi data
- Dataset asli dan augmented

#### Pekerjaan

- AI Engineer:
  - Mengimplementasikan teknik ensemble (bagging, boosting, stacking)
  - Menerapkan metode augmentasi data seperti back-translation atau paraphrasing
  - Mengoptimalkan bobot ensemble untuk performa maksimal
- Data Scientist:
  - Merancang dan menerapkan strategi augmentasi data yang sesuai dengan domain Islam
  - Memvalidasi kualitas data yang diaugmentasi

#### Output

- Ensemble model AL ILLM
- Dataset yang diperkaya melalui augmentasi
- Sistem voting atau aggregasi untuk output ensemble

#### Indikator Capaian

- Peningkatan akurasi overall dibandingkan model individual (target: >5% peningkatan)
- Robustness terhadap variasi input (diukur melalui konsistensi output)
- Diversity dalam ensemble (diukur melalui disagreement antar model)
- Kualitas data augmentasi (dinilai oleh ahli domain)

### 14. Model Interpretability & Ethical Frameworks

#### Deskripsi

Meningkatkan transparansi model dan memastikan kepatuhan terhadap prinsip etika Islam.

#### Input

- Ensemble model dari tahap sebelumnya
- Prinsip AI etis berdasarkan ajaran Islam
- Teknik interpretability AI terkini

#### Pekerjaan

- AI Engineer:
  - Mengimplementasikan teknik interpretability seperti SHAP atau LIME
  - Mengembangkan dashboard untuk visualisasi keputusan model
- Ahli Etika Islam:
  - Merumuskan framework etika AI berbasis Islam
  - Mengevaluasi output model berdasarkan prinsip etika Islam

#### Output

- Model AL ILLM yang dapat dijelaskan (interpretable)
- Framework etika AI Islam
- Laporan audit etika untuk model

#### Indikator Capaian

- Tingkat kejelasan penjelasan model (dinilai oleh panel ahli)
- Kepatuhan terhadap prinsip etika Islam (100% kepatuhan pada kriteria yang ditetapkan)
- Kemampuan untuk mendeteksi dan menjelaskan potensi bias atau kesalahan
- Adopsi framework etika oleh komunitas AI Islam

### 15. Multi-modal Learning

#### Deskripsi

Mengintegrasikan kemampuan pemahaman teks, suara, dan gambar untuk menciptakan model AI Islam yang lebih komprehensif.

#### Input

- Model AL ILLM terbaik dari tahap sebelumnya
- Dataset multi-modal Islam (teks, audio Quran, kaligrafi, arsitektur masjid)
- Arsitektur multi-modal learning terkini

#### Pekerjaan

- AI Engineer:
  - Mengadaptasi model untuk input multi-modal
  - Melatih model pada dataset multi-modal Islam
- Multimedia Specialist:
  - Menyiapkan dan mengkurasi dataset multi-modal
  - Memastikan integrasi yang efektif antar modalitas

#### Output

- Model AL ILLM multi-modal
- Benchmark untuk evaluasi performa multi-modal dalam konteks Islam

#### Indikator Capaian

- Akurasi dalam tugas-tugas multi-modal (e.g., mencocokkan ayat dengan kaligrafi)
- Kemampuan transfer learning antar modalitas
- Kualitas generasi konten multi-modal (e.g., deskripsi gambar masjid)
- Evaluasi ahli tentang pemahaman konteks visual dan auditori Islam

### 16. Evaluasi & Pengujian

#### Deskripsi

Menguji model secara komprehensif untuk memastikan kinerja, keakuratan, dan keandalan dalam berbagai skenario.

#### Input

- Model AL ILLM final (multi-modal, etis, dan dapat diinterpretasi)
- Suite tes komprehensif mencakup berbagai aspek pengetahuan dan penalaran Islam
- Benchmark Islam yang telah ditetapkan

#### Pekerjaan

- AI Engineer:
  - Merancang dan menjalankan suite tes otomatis
  - Melakukan stress testing dan adversarial testing
- Ahli Islam:
  - Menyusun skenario pengujian yang mencakup nuansa dan kompleksitas Islam
  - Mengevaluasi output model dari perspektif keahlian Islam

#### Output

- Laporan evaluasi menyeluruh
- Analisis performa model pada berbagai domain dan tugas
- Daftar kekuatan dan kelemahan model yang teridentifikasi

#### Indikator Capaian

- Skor pada benchmark Islam (target: state-of-the-art pada semua benchmark)
- Tingkat kepuasan ulama dan pengguna (target: >90% approval rate)
- Performa pada edge cases dan skenario sulit
- Konsistensi dan keandalan output dalam penggunaan jangka panjang

### 17. Crowdsourcing untuk Validasi

#### Deskripsi

Melibatkan komunitas Muslim global dalam proses validasi dan penyempurnaan model.

#### Input

- Model AL ILLM yang telah dievaluasi
- Platform crowdsourcing yang aman dan inklusif
- Panduan partisipasi untuk komunitas

#### Pekerjaan

- Community Manager:
  - Merancang kampanye crowdsourcing yang menarik dan inklusif
  - Mengelola feedback dan interaksi komunitas
- AI Engineer:
  - Mengintegrasikan mekanisme feedback ke dalam pipeline pengembangan model
  - Menganalisis dan menerapkan insight dari crowdsourcing

#### Output

- Dataset feedback komunitas skala besar
- Laporan analisis sentimen dan persepsi komunitas
- Rekomendasi perbaikan berdasarkan input komunitas

#### Indikator Capaian

- Jumlah partisipan (target: >100,000 kontributor global)
- Diversity partisipan (mencakup berbagai mazhab, wilayah, dan latar belakang)
- Tingkat persetujuan komunitas terhadap output model (target: >85%)
- Kualitas dan actionability feedback yang diterima

### 18. LLM Islami Teroptimasi

#### Deskripsi

Finalisasi model berdasarkan semua input, validasi, dan optimasi yang telah dilakukan.

#### Input

- Semua feedback dan hasil optimasi dari tahap-tahap sebelumnya
- Resources komputasi untuk pelatihan final
- Kriteria performa dan etika yang telah ditetapkan

#### Pekerjaan

- AI Engineer:
  - Mengintegrasikan semua perbaikan dan optimasi ke dalam model final
  - Melakukan pelatihan ulang atau fine-tuning terakhir
- Ahli Islam:
  - Melakukan review final terhadap kapabilitas dan output model
  - Memberikan "seal of approval" dari perspektif Islam

#### Output

- Model AL ILLM final yang siap untuk deployment
- Dokumentasi komprehensif model, termasuk kemampuan dan batasan
- Rekomendasi untuk penggunaan dan pengembangan lebih lanjut

#### Indikator Capaian

- Performa overall pada tugas-tugas Islam (harus melampaui semua benchmark sebelumnya)
- Tingkat adopsi oleh komunitas akademik dan praktisi Islam
- Kepatuhan 100% terhadap standar etika yang ditetapkan
- Stabilitas dan konsistensi performa dalam berbagai skenario penggunaan

### 19. Deployment & Continuous Learning

#### Deskripsi

Mengimplementasikan model ke dalam produksi dan memastikan pembelajaran berkelanjutan dari interaksi pengguna.

#### Input

- Model AL ILLM final
- Infrastruktur deployment (cloud, on-premise, atau hybrid)
- Sistem monitoring dan feedback loop

#### Pekerjaan

- DevOps Engineer:
  - Menyiapkan infrastruktur untuk deployment skala besar
  - Mengimplementasikan sistem monitoring dan alerting
- AI Engineer:
  - Mengembangkan mekanisme untuk continuous learning
  - Melakukan update dan perbaikan model secara berkala

#### Output

- Sistem AL ILLM yang beroperasi dan dapat diakses publik
- Dashboard monitoring performa real-time
- Mekanisme untuk update model secara reguler

#### Indikator Capaian

- Uptime sistem (target: 99.99% availability)
- Latency respons (target: <500ms untuk query standar)
- Frekuensi update (minimal bulanan untuk perbaikan minor)
- Metrik kepuasan pengguna jangka panjang (Net Promoter Score >50)
- Peningkatan performa model over time melalui continuous learning

<html>
<body>
<!--StartFragment-->
  | <svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="4 4 1949.3046875 2109" style="max-width: 3840px; background-color: white; max-height: 3840px;" class="flowchart" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="my-svg"><style>#my-svg{font-family:"trebuchet ms",verdana,arial,sans-serif;font-size:14px;fill:#333;}#my-svg .error-icon{fill:#ffffff;}#my-svg .error-text{fill:#000000;stroke:#000000;}#my-svg .edge-thickness-normal{stroke-width:1px;}#my-svg .edge-thickness-thick{stroke-width:3.5px;}#my-svg .edge-pattern-solid{stroke-dasharray:0;}#my-svg .edge-thickness-invisible{stroke-width:0;fill:none;}#my-svg .edge-pattern-dashed{stroke-dasharray:3;}#my-svg .edge-pattern-dotted{stroke-dasharray:2;}#my-svg .marker{fill:#000000;stroke:#000000;}#my-svg .marker.cross{stroke:#000000;}#my-svg svg{font-family:"trebuchet ms",verdana,arial,sans-serif;font-size:14px;}#my-svg p{margin:0;}#my-svg .label{font-family:"trebuchet ms",verdana,arial,sans-serif;color:#333;}#my-svg .cluster-label text{fill:#000000;}#my-svg .cluster-label span{color:#000000;}#my-svg .cluster-label span p{background-color:transparent;}#my-svg .label text,#my-svg span{fill:#333;color:#333;}#my-svg .node rect,#my-svg .node circle,#my-svg .node ellipse,#my-svg .node polygon,#my-svg .node path{fill:#ffffff;stroke:#000000;stroke-width:1px;}#my-svg .rough-node .label text,#my-svg .node .label text,#my-svg .image-shape .label,#my-svg .icon-shape .label{text-anchor:middle;}#my-svg .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#my-svg .rough-node .label,#my-svg .node .label,#my-svg .image-shape .label,#my-svg .icon-shape .label{text-align:center;}#my-svg .node.clickable{cursor:pointer;}#my-svg .root .anchor path{fill:#000000!important;stroke-width:0;stroke:#000000;}#my-svg .arrowheadPath{fill:#000000;}#my-svg .edgePath .path{stroke:#000000;stroke-width:2.0px;}#my-svg .flowchart-link{stroke:#000000;fill:none;}#my-svg .edgeLabel{background-color:hsl(-120, 0%, 80%);text-align:center;}#my-svg .edgeLabel p{background-color:hsl(-120, 0%, 80%);}#my-svg .edgeLabel rect{opacity:0.5;background-color:hsl(-120, 0%, 80%);fill:hsl(-120, 0%, 80%);}#my-svg .labelBkg{background-color:rgba(204, 204, 204, 0.5);}#my-svg .cluster rect{fill:#ffffff;stroke:hsl(0, 0%, 90%);stroke-width:1px;}#my-svg .cluster text{fill:#000000;}#my-svg .cluster span{color:#000000;}#my-svg div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:"trebuchet ms",verdana,arial,sans-serif;font-size:12px;background:#ffffff;border:1px solid hsl(0, 0%, 90%);border-radius:2px;pointer-events:none;z-index:100;}#my-svg .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#my-svg rect.text{fill:none;stroke-width:0;}#my-svg .icon-shape,#my-svg .image-shape{background-color:hsl(-120, 0%, 80%);text-align:center;}#my-svg .icon-shape p,#my-svg .image-shape p{background-color:hsl(-120, 0%, 80%);padding:2px;}#my-svg .icon-shape rect,#my-svg .image-shape rect{opacity:0.5;background-color:hsl(-120, 0%, 80%);fill:hsl(-120, 0%, 80%);}#my-svg .node .neo-node{stroke:#000000;}#my-svg [data-look="neo"].node rect,#my-svg [data-look="neo"].cluster rect,#my-svg [data-look="neo"].node polygon{stroke:url(#my-svg-gradient);filter:drop-shadow( 0px 1px 2px rgba(0, 0, 0, 0.25));}#my-svg [data-look="neo"].node rect,#my-svg [data-look="neo"].node polygon,#my-svg [data-look="neo"].node path{stroke:url(#my-svg-gradient);filter:drop-shadow( 0px 1px 2px rgba(0, 0, 0, 0.25));}#my-svg [data-look="neo"].node .neo-line path{stroke:hsl(0, 0%, 70%);filter:none;}#my-svg [data-look="neo"].node circle{stroke:url(#my-svg-gradient);filter:drop-shadow( 0px 1px 2px rgba(0, 0, 0, 0.25));}#my-svg [data-look="neo"].node circle .state-start{fill:#000000;}#my-svg [data-look="neo"].statediagram-cluster rect{fill:#ffffff;stroke:url(#my-svg-gradient);stroke-width:1px;}#my-svg [data-look="neo"].icon-shape .icon{fill:url(#my-svg-gradient);filter:drop-shadow( 0px 1px 2px rgba(0, 0, 0, 0.25));}#my-svg [data-look="neo"].icon-shape .icon-neo path{stroke:url(#my-svg-gradient);filter:drop-shadow( 0px 1px 2px rgba(0, 0, 0, 0.25));}#my-svg :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}</style><g><marker orient="auto" markerHeight="8" markerWidth="8" markerUnits="userSpaceOnUse" refY="5" refX="5" viewBox="0 0 10 10" class="marker flowchart-v2" id="my-svg_flowchart-v2-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" class="arrowMarkerPath" d="M 0 0 L 10 5 L 0 10 z"/></marker><marker orient="auto" markerHeight="8" markerWidth="8" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" class="marker flowchart-v2" id="my-svg_flowchart-v2-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" class="arrowMarkerPath" d="M 0 5 L 10 10 L 10 0 z"/></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" class="marker flowchart-v2" id="my-svg_flowchart-v2-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" class="arrowMarkerPath" r="5" cy="5" cx="5"/></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" class="marker flowchart-v2" id="my-svg_flowchart-v2-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" class="arrowMarkerPath" r="5" cy="5" cx="5"/></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" class="marker cross flowchart-v2" id="my-svg_flowchart-v2-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9"/></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" class="marker cross flowchart-v2" id="my-svg_flowchart-v2-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9"/></marker></g><linearGradient y2="0%" x2="100%" y1="0%" x1="0%" gradientUnits="objectBoundingBox" id="my-svg-gradient"><stop stop-opacity="1" stop-color="#0042eb" offset="0%"/><stop stop-opacity="1" stop-color="#eb0042" offset="100%"/></linearGradient><g class="subgraphs"/><g class="nodes"><g transform="translate(894.4281249999999, 220)" data-look="neo" data-et="node" data-node="true" data-id="A" id="flowchart-A-0" class="node default"><rect stroke="url(#gradient)" height="51" width="214.078125" y="-25.5" x="-107.0390625" data-id="A" style="fill:#1f77b4 !important;stroke:#333 !important;stroke-width:2px !important" class="basic label-container"/><g transform="translate(-77.0390625, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="154.078125"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Pre-trained General LLM</p></span></div></foreignObject></g></g><g transform="translate(1142.0234375, 334)" data-look="neo" data-et="node" data-node="true" data-id="B" id="flowchart-B-1" class="node default"><rect stroke="url(#gradient)" height="51" width="244.4375" y="-25.5" x="-122.21875" data-id="B" style="fill:#aec7e8 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-92.21875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="184.4375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Data Collection &amp; Preparation</p></span></div></foreignObject></g></g><g transform="translate(1406.6875, 437.5)" data-look="neo" data-et="node" data-node="true" data-id="C" id="flowchart-C-3" class="node default"><rect stroke="url(#gradient)" height="51" width="221.875" y="-25.5" x="-110.9375" data-id="C" style="fill:#ff7f0e !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-80.9375, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="161.875"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Preprocessing &amp; Cleaning</p></span></div></foreignObject></g></g><g transform="translate(1150.984375, 534)" data-look="neo" data-et="node" data-node="true" data-id="D" id="flowchart-D-5" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="D" style="fill:#ffbb78 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Fine-tuning dengan Corpus Islami</p></span></div></foreignObject></g></g><g transform="translate(1107.6510416666665, 641)" data-look="neo" data-et="node" data-node="true" data-id="E" id="flowchart-E-7" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="E" style="fill:#2ca02c !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Penyusunan Ontologi Fondasional</p></span></div></foreignObject></g></g><g transform="translate(1064.3177083333333, 748)" data-look="neo" data-et="node" data-node="true" data-id="F" id="flowchart-F-9" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="F" style="fill:#98df8a !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>HRLF dengan Umpan Balik Ulama</p></span></div></foreignObject></g></g><g transform="translate(1064.3177083333333, 855)" data-look="neo" data-et="node" data-node="true" data-id="G" id="flowchart-G-11" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="G" style="fill:#d62728 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Instruction-based Learning dengan Usul al-Fiqh</p></span></div></foreignObject></g></g><g transform="translate(1020.9843749999999, 962)" data-look="neo" data-et="node" data-node="true" data-id="H" id="flowchart-H-13" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="H" style="fill:#ff9896 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Transfer Learning dengan Model Spesifik Islami</p></span></div></foreignObject></g></g><g transform="translate(978.2916666666665, 1058.5)" data-look="neo" data-et="node" data-node="true" data-id="I" id="flowchart-I-15" class="node default"><rect stroke="url(#gradient)" height="51" width="256.15625" y="-25.5" x="-128.078125" data-id="I" style="fill:#9467bd !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-98.078125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="196.15625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Penyusunan Graf Pengetahuan</p></span></div></foreignObject></g></g><g transform="translate(934.9583333333333, 1155)" data-look="neo" data-et="node" data-node="true" data-id="J" id="flowchart-J-17" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="J" style="fill:#c5b0d5 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Knowledge Distillation dari Literatur Klasik</p></span></div></foreignObject></g></g><g transform="translate(934.9583333333333, 1262)" data-look="neo" data-et="node" data-node="true" data-id="K" id="flowchart-K-19" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="K" style="fill:#8c564b !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Few-shot Learning &amp; Meta-learning</p></span></div></foreignObject></g></g><g transform="translate(891.6249999999999, 1369)" data-look="neo" data-et="node" data-node="true" data-id="L" id="flowchart-L-21" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="L" style="fill:#c49c94 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Regularisasi dan Penanganan Bias</p></span></div></foreignObject></g></g><g transform="translate(891.6249999999999, 1476)" data-look="neo" data-et="node" data-node="true" data-id="M" id="flowchart-M-23" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="M" style="fill:#e377c2 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Model Ensemble &amp; Data Augmentation</p></span></div></foreignObject></g></g><g transform="translate(612.1796874999999, 1583)" data-look="neo" data-et="node" data-node="true" data-id="N" id="flowchart-N-25" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="N" style="fill:#f7b6d2 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Model Interpretability &amp; Ethical Frameworks</p></span></div></foreignObject></g></g><g transform="translate(347.9140624999999, 1679.5)" data-look="neo" data-et="node" data-node="true" data-id="O" id="flowchart-O-27" class="node default"><rect stroke="url(#gradient)" height="51" width="190.734375" y="-25.5" x="-95.3671875" data-id="O" style="fill:#7f7f7f !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-65.3671875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="130.734375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Multi-modal Learning</p></span></div></foreignObject></g></g><g transform="translate(561.4171875, 1783)" data-look="neo" data-et="node" data-node="true" data-id="P" id="flowchart-P-29" class="node default"><rect stroke="url(#gradient)" height="51" width="192.3125" y="-25.5" x="-96.15625" data-id="P" style="fill:#c7c7c7 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-66.15625, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="132.3125"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Evaluasi &amp; Pengujian</p></span></div></foreignObject></g></g><g transform="translate(520.8520833333332, 1869)" data-look="neo" data-et="node" data-node="true" data-id="Q" id="flowchart-Q-31" class="node default"><rect stroke="url(#gradient)" height="51" width="243.390625" y="-25.5" x="-121.6953125" data-id="Q" style="fill:#bcbd22 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-91.6953125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="183.390625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Crowdsourcing untuk Validasi</p></span></div></foreignObject></g></g><g transform="translate(520.8520833333332, 1955)" data-look="neo" data-et="node" data-node="true" data-id="R" id="flowchart-R-33" class="node default"><rect stroke="url(#gradient)" height="51" width="202.90625" y="-25.5" x="-101.453125" data-id="R" style="fill:#dbdb8d !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-71.453125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="142.90625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>LLM Islami Teroptimasi</p></span></div></foreignObject></g></g><g transform="translate(724.7192708333332, 2069)" data-look="neo" data-et="node" data-node="true" data-id="S" id="flowchart-S-35" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" data-id="S" style="fill:#17becf !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Deployment &amp; Continuous Learning</p></span></div></foreignObject></g></g><g transform="translate(1166.4671875, 220)" data-look="neo" data-et="node" data-node="true" data-id="B1" id="flowchart-B1-36" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" ry="3" data-id="B1" rx="3" style="" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Pengumpulan Korpus Multibahasa</p></span></div></foreignObject></g></g><g transform="translate(1442.6625, 230.5)" data-look="neo" data-et="node" data-node="true" data-id="B2" id="flowchart-B2-38" class="node default"><rect stroke="url(#gradient)" height="51" width="222.390625" y="-25.5" x="-111.1953125" ry="3" data-id="B2" rx="3" style="" class="basic label-container"/><g transform="translate(-81.1953125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="162.390625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Validasi Sumber &amp; Konten</p></span></div></foreignObject></g></g><g transform="translate(644.9593749999999, 230.5)" data-look="neo" data-et="node" data-node="true" data-id="B3" id="flowchart-B3-40" class="node default"><rect stroke="url(#gradient)" height="51" width="214.859375" y="-25.5" x="-107.4296875" ry="3" data-id="B3" rx="3" style="" class="basic label-container"/><g transform="translate(-77.4296875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="154.859375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Digitalisasi Naskah Kuno</p></span></div></foreignObject></g></g><g transform="translate(1406.6875, 334)" data-look="neo" data-et="node" data-node="true" data-id="C1" id="flowchart-C1-42" class="node default"><rect stroke="url(#gradient)" height="51" width="214.890625" y="-25.5" x="-107.4453125" ry="3" data-id="C1" rx="3" style="" class="basic label-container"/><g transform="translate(-77.4453125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="154.890625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Penanganan Multiaksara</p></span></div></foreignObject></g></g><g transform="translate(1646.9453125, 334)" data-look="neo" data-et="node" data-node="true" data-id="C2" id="flowchart-C2-44" class="node default"><rect stroke="url(#gradient)" height="51" width="195.625" y="-25.5" x="-97.8125" ry="3" data-id="C2" rx="3" style="" class="basic label-container"/><g transform="translate(-67.8125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="135.625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Transliterasi Otomatis</p></span></div></foreignObject></g></g><g transform="translate(1862.53125, 334)" data-look="neo" data-et="node" data-node="true" data-id="C3" id="flowchart-C3-46" class="node default"><rect stroke="url(#gradient)" height="51" width="165.546875" y="-25.5" x="-82.7734375" ry="3" data-id="C3" rx="3" style="" class="basic label-container"/><g transform="translate(-52.7734375, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="105.546875"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Normalisasi Teks</p></span></div></foreignObject></g></g><g transform="translate(884.4385416666667, 334)" data-look="neo" data-et="node" data-node="true" data-id="C4" id="flowchart-C4-48" class="node default"><rect stroke="url(#gradient)" height="51" width="175.953125" y="-25.5" x="-87.9765625" ry="3" data-id="C4" rx="3" style="" class="basic label-container"/><g transform="translate(-57.9765625, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="115.953125"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Tokenisasi Khusus</p></span></div></foreignObject></g></g><g transform="translate(1150.984375, 437.5)" data-look="neo" data-et="node" data-node="true" data-id="D1" id="flowchart-D1-50" class="node default"><rect stroke="url(#gradient)" height="51" width="219.53125" y="-25.5" x="-109.765625" ry="3" data-id="D1" rx="3" style="" class="basic label-container"/><g transform="translate(-79.765625, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="159.53125"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Adaptasi Domain Spesifik</p></span></div></foreignObject></g></g><g transform="translate(883.5859374999999, 437.5)" data-look="neo" data-et="node" data-node="true" data-id="D2" id="flowchart-D2-52" class="node default"><rect stroke="url(#gradient)" height="51" width="245.265625" y="-25.5" x="-122.6328125" ry="3" data-id="D2" rx="3" style="" class="basic label-container"/><g transform="translate(-92.6328125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="185.265625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Penanganan Konteks Budaya</p></span></div></foreignObject></g></g><g transform="translate(889.8281249999999, 544.5)" data-look="neo" data-et="node" data-node="true" data-id="E1" id="flowchart-E1-54" class="node default"><rect stroke="url(#gradient)" height="51" width="192.3125" y="-25.5" x="-96.15625" ry="3" data-id="E1" rx="3" style="" class="basic label-container"/><g transform="translate(-66.15625, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="132.3125"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Integrasi Kaidah Fiqh</p></span></div></foreignObject></g></g><g transform="translate(828.5963541666666, 651.5)" data-look="neo" data-et="node" data-node="true" data-id="F1" id="flowchart-F1-56" class="node default"><rect stroke="url(#gradient)" height="51" width="228.109375" y="-25.5" x="-114.0546875" ry="3" data-id="F1" rx="3" style="" class="basic label-container"/><g transform="translate(-84.0546875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="168.109375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Penanganan Ikhtilaf Ulama</p></span></div></foreignObject></g></g><g transform="translate(802.3802083333334, 865.5)" data-look="neo" data-et="node" data-node="true" data-id="H1" id="flowchart-H1-58" class="node default"><rect stroke="url(#gradient)" height="51" width="193.875" y="-25.5" x="-96.9375" ry="3" data-id="H1" rx="3" style="" class="basic label-container"/><g transform="translate(-66.9375, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="133.875"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Adaptasi Model Lokal</p></span></div></foreignObject></g></g><g transform="translate(725.9843749999999, 962)" data-look="neo" data-et="node" data-node="true" data-id="I1" id="flowchart-I1-60" class="node default"><rect stroke="url(#gradient)" height="72" width="260" y="-36" x="-130" ry="3" data-id="I1" rx="3" style="" class="basic label-container"/><g transform="translate(-100, -21)" style="" class="label"><rect/><foreignObject height="42" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Integrasi Sumber Lintas Mazhab</p></span></div></foreignObject></g></g><g transform="translate(690.9322916666666, 1058.5)" data-look="neo" data-et="node" data-node="true" data-id="J1" id="flowchart-J1-62" class="node default"><rect stroke="url(#gradient)" height="51" width="248.5625" y="-25.5" x="-124.28125" ry="3" data-id="J1" rx="3" style="" class="basic label-container"/><g transform="translate(-94.28125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="188.5625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Preservasi Warisan Intelektual</p></span></div></foreignObject></g></g><g transform="translate(674.9895833333334, 1272.5)" data-look="neo" data-et="node" data-node="true" data-id="L1" id="flowchart-L1-64" class="node default"><rect stroke="url(#gradient)" height="51" width="189.9375" y="-25.5" x="-94.96875" ry="3" data-id="L1" rx="3" style="" class="basic label-container"/><g transform="translate(-64.96875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="129.9375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Mitigasi Bias Kultural</p></span></div></foreignObject></g></g><g transform="translate(612.1796874999999, 1486.5)" data-look="neo" data-et="node" data-node="true" data-id="N1" id="flowchart-N1-66" class="node default"><rect stroke="url(#gradient)" height="51" width="228.890625" y="-25.5" x="-114.4453125" ry="3" data-id="N1" rx="3" style="" class="basic label-container"/><g transform="translate(-84.4453125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="168.890625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Explainable AI untuk Fatwa</p></span></div></foreignObject></g></g><g transform="translate(343.9999999999999, 1486.5)" data-look="neo" data-et="node" data-node="true" data-id="N2" id="flowchart-N2-68" class="node default"><rect stroke="url(#gradient)" height="51" width="237.46875" y="-25.5" x="-118.734375" ry="3" data-id="N2" rx="3" style="" class="basic label-container"/><g transform="translate(-88.734375, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="177.46875"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Kepatuhan Syariah dalam AI</p></span></div></foreignObject></g></g><g transform="translate(347.9140624999999, 1593.5)" data-look="neo" data-et="node" data-node="true" data-id="O1" id="flowchart-O1-70" class="node default"><rect stroke="url(#gradient)" height="51" width="198.53125" y="-25.5" x="-99.265625" ry="3" data-id="O1" rx="3" style="" class="basic label-container"/><g transform="translate(-69.265625, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="138.53125"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Integrasi Audio Qiraah</p></span></div></foreignObject></g></g><g transform="translate(119.03906249999989, 1593.5)" data-look="neo" data-et="node" data-node="true" data-id="O2" id="flowchart-O2-72" class="node default"><rect stroke="url(#gradient)" height="51" width="189.21875" y="-25.5" x="-94.609375" ry="3" data-id="O2" rx="3" style="" class="basic label-container"/><g transform="translate(-64.609375, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="129.21875"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Pengenalan Kaligrafi</p></span></div></foreignObject></g></g><g transform="translate(580.6484374999999, 1679.5)" data-look="neo" data-et="node" data-node="true" data-id="P1" id="flowchart-P1-74" class="node default"><rect stroke="url(#gradient)" height="51" width="204.734375" y="-25.5" x="-102.3671875" ry="3" data-id="P1" rx="3" style="" class="basic label-container"/><g transform="translate(-72.3671875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="144.734375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Benchmark Multilingual</p></span></div></foreignObject></g></g><g transform="translate(819.6015624999999, 1679.5)" data-look="neo" data-et="node" data-node="true" data-id="P2" id="flowchart-P2-76" class="node default"><rect stroke="url(#gradient)" height="51" width="203.171875" y="-25.5" x="-101.5859375" ry="3" data-id="P2" rx="3" style="" class="basic label-container"/><g transform="translate(-71.5859375, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="143.171875"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Uji Konsistensi Syariah</p></span></div></foreignObject></g></g><g transform="translate(114.77343749999989, 1679.5)" data-look="neo" data-et="node" data-node="true" data-id="P3" id="flowchart-P3-78" class="node default"><rect stroke="url(#gradient)" height="51" width="205.546875" y="-25.5" x="-102.7734375" ry="3" data-id="P3" rx="3" style="" class="basic label-container"/><g transform="translate(-72.7734375, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="145.546875"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Evaluasi Lintas Budaya</p></span></div></foreignObject></g></g><g transform="translate(312.45624999999984, 1783)" data-look="neo" data-et="node" data-node="true" data-id="Q1" id="flowchart-Q1-80" class="node default"><rect stroke="url(#gradient)" height="51" width="235.609375" y="-25.5" x="-117.8046875" ry="3" data-id="Q1" rx="3" style="" class="basic label-container"/><g transform="translate(-87.8046875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="175.609375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Validasi Ulama &amp; Komunitas</p></span></div></foreignObject></g></g><g transform="translate(750.7192708333332, 1955)" data-look="neo" data-et="node" data-node="true" data-id="S1" id="flowchart-S1-82" class="node default"><rect stroke="url(#gradient)" height="51" width="186.828125" y="-25.5" x="-93.4140625" ry="3" data-id="S1" rx="3" style="" class="basic label-container"/><g transform="translate(-63.4140625, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="126.828125"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Monitoring Performa</p></span></div></foreignObject></g></g><g transform="translate(971.0083333333332, 1955)" data-look="neo" data-et="node" data-node="true" data-id="S2" id="flowchart-S2-84" class="node default"><rect stroke="url(#gradient)" height="51" width="183.75" y="-25.5" x="-91.875" ry="3" data-id="S2" rx="3" style="" class="basic label-container"/><g transform="translate(-61.875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="123.75"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Pembaruan Berkala</p></span></div></foreignObject></g></g><g transform="translate(280.8442708333332, 1955)" data-look="neo" data-et="node" data-node="true" data-id="S3" id="flowchart-S3-86" class="node default"><rect stroke="url(#gradient)" height="51" width="207.109375" y="-25.5" x="-103.5546875" ry="3" data-id="S3" rx="3" style="" class="basic label-container"/><g transform="translate(-73.5546875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="147.109375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Umpan Balik Pengguna</p></span></div></foreignObject></g></g><g transform="translate(894.4281249999999, 123.5)" data-look="neo" data-et="node" data-node="true" data-id="T" id="flowchart-T-88" class="node default"><rect stroke="url(#gradient)" height="51" width="174.40625" y="-25.5" x="-87.203125" data-id="T" style="fill:#9edae5 !important;stroke:#333 !important" class="basic label-container"/><g transform="translate(-57.203125, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="114.40625"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Pertimbangan Etis</p></span></div></foreignObject></g></g><g transform="translate(1098.88125, 37.5)" data-look="neo" data-et="node" data-node="true" data-id="T1" id="flowchart-T1-90" class="node default"><rect stroke="url(#gradient)" height="51" width="135.46875" y="-25.5" x="-67.734375" data-id="T1" style="" class="basic label-container"/><g transform="translate(-37.734375, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="75.46875"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Privasi Data</p></span></div></foreignObject></g></g><g transform="translate(894.4281249999999, 37.5)" data-look="neo" data-et="node" data-node="true" data-id="T2" id="flowchart-T2-92" class="node default"><rect stroke="url(#gradient)" height="51" width="203.4375" y="-25.5" x="-101.71875" data-id="T2" style="" class="basic label-container"/><g transform="translate(-71.71875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="143.4375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Transparansi Algoritma</p></span></div></foreignObject></g></g><g transform="translate(679.8421874999999, 37.5)" data-look="neo" data-et="node" data-node="true" data-id="T3" id="flowchart-T3-94" class="node default"><rect stroke="url(#gradient)" height="51" width="155.734375" y="-25.5" x="-77.8671875" data-id="T3" style="" class="basic label-container"/><g transform="translate(-47.8671875, -10.5)" style="" class="label"><rect/><foreignObject height="21" width="95.734375"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Akuntabilitas AI</p></span></div></foreignObject></g></g></g><g class="edges edgePaths"><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODk0LjQyODEyNDk5OTk5OTksInkiOjI0NS41fSx7IngiOjg5NC40MjgxMjQ5OTk5OTk5LCJ5IjoyNzMuNX0seyJ4IjoxMTE3LjU3OTY4NzQ5OTk5OTksInkiOjI3My41fSx7IngiOjExMTcuNTc5Njg3NDk5OTk5OSwieSI6MzA4LjV9XQ==" data-id="L_A_B_0_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_A_B_0_0" d="M894.4281249999999,245.5L894.4281249999999,266.4289321881345Q894.4281249999999,273.5 901.4991928118654,273.5L1110.5086196881343,273.5Q1117.5796874999999,273.5 1117.5796874999999,280.5710678118655L1117.5796874999999,291L1117.5796874999999,304.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTE0Mi4wMjM0Mzc1LCJ5IjozNTkuNX0seyJ4IjoxMTQyLjAyMzQzNzUsInkiOjM3N30seyJ4IjoxMzY5LjcwODMzMzMzMzMzMzMsInkiOjM3N30seyJ4IjoxMzY5LjcwODMzMzMzMzMzMzMsInkiOjQxMn1d" data-id="L_B_C_1_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_B_C_1_0" d="M1142.0234375,359.5L1142.0234375,369.9289321881345Q1142.0234375,377 1149.0945053118655,377L1362.6372655214677,377Q1369.7083333333333,377 1369.7083333333333,384.0710678118655L1369.7083333333333,394.5L1369.7083333333333,408"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTQwNi42ODc1LCJ5Ijo0NjN9LHsieCI6MTQwNi42ODc1LCJ5Ijo0ODAuNX0seyJ4IjoxMjE1Ljk4NDM3NSwieSI6NDgwLjV9LHsieCI6MTIxNS45ODQzNzUsInkiOjQ5OH1d" data-id="L_C_D_2_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_C_D_2_0" d="M1406.6875,463L1406.6875,473.4289321881345Q1406.6875,480.5 1399.6164321881345,480.5L1220.359375,480.5Q1215.984375,480.5 1215.984375,484.875L1215.984375,489.25L1215.984375,494"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTE1MC45ODQzNzUsInkiOjU3MH0seyJ4IjoxMTUwLjk4NDM3NSwieSI6NjA1fV0=" data-id="L_D_E_3_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_D_E_3_0" d="M1150.984375,570L1150.984375,587.5L1150.984375,601"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTEwNy42NTEwNDE2NjY2NjY1LCJ5Ijo2Nzd9LHsieCI6MTEwNy42NTEwNDE2NjY2NjY1LCJ5Ijo3MTJ9XQ==" data-id="L_E_F_4_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_E_F_4_0" d="M1107.6510416666665,677L1107.6510416666665,694.5L1107.6510416666665,708"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTA2NC4zMTc3MDgzMzMzMzMzLCJ5Ijo3ODR9LHsieCI6MTA2NC4zMTc3MDgzMzMzMzMzLCJ5Ijo4MTl9XQ==" data-id="L_F_G_5_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_F_G_5_0" d="M1064.3177083333333,784L1064.3177083333333,801.5L1064.3177083333333,815"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTA2NC4zMTc3MDgzMzMzMzMzLCJ5Ijo4OTF9LHsieCI6MTA2NC4zMTc3MDgzMzMzMzMzLCJ5Ijo5MjZ9XQ==" data-id="L_G_H_6_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_G_H_6_0" d="M1064.3177083333333,891L1064.3177083333333,908.5L1064.3177083333333,922"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTAyMC45ODQzNzQ5OTk5OTk5LCJ5Ijo5OTh9LHsieCI6MTAyMC45ODQzNzQ5OTk5OTk5LCJ5IjoxMDMzfV0=" data-id="L_H_I_7_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_H_I_7_0" d="M1020.9843749999999,998L1020.9843749999999,1015.5L1020.9843749999999,1029"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6OTc4LjI5MTY2NjY2NjY2NjUsInkiOjEwODR9LHsieCI6OTc4LjI5MTY2NjY2NjY2NjUsInkiOjExMTl9XQ==" data-id="L_I_J_8_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_I_J_8_0" d="M978.2916666666665,1084L978.2916666666665,1101.5L978.2916666666665,1115"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6OTM0Ljk1ODMzMzMzMzMzMzMsInkiOjExOTF9LHsieCI6OTM0Ljk1ODMzMzMzMzMzMzMsInkiOjEyMjZ9XQ==" data-id="L_J_K_9_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_J_K_9_0" d="M934.9583333333333,1191L934.9583333333333,1208.5L934.9583333333333,1222"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6OTM0Ljk1ODMzMzMzMzMzMzMsInkiOjEyOTh9LHsieCI6OTM0Ljk1ODMzMzMzMzMzMzMsInkiOjEzMzN9XQ==" data-id="L_K_L_10_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_K_L_10_0" d="M934.9583333333333,1298L934.9583333333333,1315.5L934.9583333333333,1329"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODkxLjYyNDk5OTk5OTk5OTksInkiOjE0MDV9LHsieCI6ODkxLjYyNDk5OTk5OTk5OTksInkiOjE0NDB9XQ==" data-id="L_L_M_11_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_L_M_11_0" d="M891.6249999999999,1405L891.6249999999999,1422.5L891.6249999999999,1436"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODkxLjYyNDk5OTk5OTk5OTksInkiOjE1MTJ9LHsieCI6ODkxLjYyNDk5OTk5OTk5OTksInkiOjE1MjkuNX0seyJ4Ijo2NzcuMTc5Njg3NDk5OTk5OSwieSI6MTUyOS41fSx7IngiOjY3Ny4xNzk2ODc0OTk5OTk5LCJ5IjoxNTQ3fV0=" data-id="L_M_N_12_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_M_N_12_0" d="M891.6249999999999,1512L891.6249999999999,1522.4289321881345Q891.6249999999999,1529.5 884.5539321881345,1529.5L681.5546874999999,1529.5Q677.1796874999999,1529.5 677.1796874999999,1533.875L677.1796874999999,1538.25L677.1796874999999,1543"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NjEyLjE3OTY4NzQ5OTk5OTksInkiOjE2MTl9LHsieCI6NjEyLjE3OTY4NzQ5OTk5OTksInkiOjE2MzYuNX0seyJ4IjozOTUuNTk3NjU2MjQ5OTk5OSwieSI6MTYzNi41fSx7IngiOjM5NS41OTc2NTYyNDk5OTk5LCJ5IjoxNjU0fV0=" data-id="L_N_O_13_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_N_O_13_0" d="M612.1796874999999,1619L612.1796874999999,1629.4289321881345Q612.1796874999999,1636.5 605.1086196881345,1636.5L399.9726562499999,1636.5Q395.5976562499999,1636.5 395.5976562499999,1640.875L395.5976562499999,1645.25L395.5976562499999,1650"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MzQ3LjkxNDA2MjQ5OTk5OTksInkiOjE3MDV9LHsieCI6MzQ3LjkxNDA2MjQ5OTk5OTksInkiOjE3MjIuNX0seyJ4Ijo1NDIuMTg1OTM3NDk5OTk5OSwieSI6MTcyMi41fSx7IngiOjU0Mi4xODU5Mzc0OTk5OTk5LCJ5IjoxNzU3LjV9XQ==" data-id="L_O_P_14_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_O_P_14_0" d="M347.9140624999999,1705L347.9140624999999,1715.4289321881345Q347.9140624999999,1722.5 354.98513031186536,1722.5L535.1148696881344,1722.5Q542.1859374999999,1722.5 542.1859374999999,1729.5710678118655L542.1859374999999,1740L542.1859374999999,1753.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NTYxLjQxNzE4NzUsInkiOjE4MDguNX0seyJ4Ijo1NjEuNDE3MTg3NSwieSI6MTg0My41fV0=" data-id="L_P_Q_15_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_P_Q_15_0" d="M561.4171875,1808.5L561.4171875,1826L561.4171875,1839.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NTIwLjg1MjA4MzMzMzMzMzIsInkiOjE4OTQuNX0seyJ4Ijo1MjAuODUyMDgzMzMzMzMzMiwieSI6MTkyOS41fV0=" data-id="L_Q_R_16_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_Q_R_16_0" d="M520.8520833333332,1894.5L520.8520833333332,1912L520.8520833333332,1925.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NTIwLjg1MjA4MzMzMzMzMzIsInkiOjE5ODAuNX0seyJ4Ijo1MjAuODUyMDgzMzMzMzMzMiwieSI6MTk5OH0seyJ4Ijo2OTguNzE5MjcwODMzMzMzMiwieSI6MTk5OH0seyJ4Ijo2OTguNzE5MjcwODMzMzMzMiwieSI6MjAzM31d" data-id="L_R_S_17_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_R_S_17_0" d="M520.8520833333332,1980.5L520.8520833333332,1990.9289321881345Q520.8520833333332,1998 527.9231511451987,1998L691.6482030214677,1998Q698.7192708333332,1998 698.7192708333332,2005.0710678118655L698.7192708333332,2015.5L698.7192708333332,2029"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTE2Ni40NjcxODc1LCJ5IjoyNTZ9LHsieCI6MTE2Ni40NjcxODc1LCJ5IjozMDguNX1d" data-id="L_B1_B_18_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_B1_B_18_0" d="M1166.4671875,256L1166.4671875,282.25L1166.4671875,304.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTQ0Mi42NjI1LCJ5IjoyNTZ9LHsieCI6MTQ0Mi42NjI1LCJ5IjoyNzMuNX0seyJ4IjoxMjE1LjM1NDY4NzUsInkiOjI3My41fSx7IngiOjEyMTUuMzU0Njg3NSwieSI6MzA4LjV9XQ==" data-id="L_B2_B_19_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_B2_B_19_0" d="M1442.6625,256L1442.6625,266.4289321881345Q1442.6625,273.5 1435.5914321881344,273.5L1222.4257553118655,273.5Q1215.3546875,273.5 1215.3546875,280.5710678118655L1215.3546875,291L1215.3546875,304.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NjQ0Ljk1OTM3NDk5OTk5OTksInkiOjI1Nn0seyJ4Ijo2NDQuOTU5Mzc0OTk5OTk5OSwieSI6MjkxfSx7IngiOjEwNjguNjkyMTg3NDk5OTk5OCwieSI6MjkxfSx7IngiOjEwNjguNjkyMTg3NDk5OTk5OCwieSI6MzA4LjV9XQ==" data-id="L_B3_B_20_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_B3_B_20_0" d="M644.9593749999999,256L644.9593749999999,283.9289321881345Q644.9593749999999,291 652.0304428118654,291L1064.3171874999998,291Q1068.6921874999998,291 1068.6921874999998,295.375L1068.6921874999998,299.75L1068.6921874999998,304.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTQwNi42ODc1LCJ5IjozNTkuNX0seyJ4IjoxNDA2LjY4NzUsInkiOjQxMn1d" data-id="L_C1_C_21_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_C1_C_21_0" d="M1406.6875,359.5L1406.6875,385.75L1406.6875,408"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTY0Ni45NDUzMTI1LCJ5IjozNTkuNX0seyJ4IjoxNjQ2Ljk0NTMxMjUsInkiOjM3N30seyJ4IjoxNDQzLjY2NjY2NjY2NjY2NjUsInkiOjM3N30seyJ4IjoxNDQzLjY2NjY2NjY2NjY2NjUsInkiOjQxMn1d" data-id="L_C2_C_22_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_C2_C_22_0" d="M1646.9453125,359.5L1646.9453125,369.9289321881345Q1646.9453125,377 1639.8742446881345,377L1450.737734478532,377Q1443.6666666666665,377 1443.6666666666665,384.0710678118655L1443.6666666666665,394.5L1443.6666666666665,408"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTg2Mi41MzEyNSwieSI6MzU5LjV9LHsieCI6MTg2Mi41MzEyNSwieSI6Mzk0LjV9LHsieCI6MTQ4MC42NDU4MzMzMzMzMzMzLCJ5IjozOTQuNX0seyJ4IjoxNDgwLjY0NTgzMzMzMzMzMzMsInkiOjQxMn1d" data-id="L_C3_C_23_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_C3_C_23_0" d="M1862.53125,359.5L1862.53125,387.4289321881345Q1862.53125,394.5 1855.4601821881345,394.5L1485.0208333333333,394.5Q1480.6458333333333,394.5 1480.6458333333333,398.875L1480.6458333333333,403.25L1480.6458333333333,408"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODg0LjQzODU0MTY2NjY2NjcsInkiOjM1OS41fSx7IngiOjg4NC40Mzg1NDE2NjY2NjY3LCJ5IjozOTQuNX0seyJ4IjoxMzMyLjcyOTE2NjY2NjY2NjUsInkiOjM5NC41fSx7IngiOjEzMzIuNzI5MTY2NjY2NjY2NSwieSI6NDEyfV0=" data-id="L_C4_C_24_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_C4_C_24_0" d="M884.4385416666667,359.5L884.4385416666667,387.4289321881345Q884.4385416666667,394.5 891.5096094785322,394.5L1328.3541666666665,394.5Q1332.7291666666665,394.5 1332.7291666666665,398.875L1332.7291666666665,403.25L1332.7291666666665,408"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTE1MC45ODQzNzUsInkiOjQ2M30seyJ4IjoxMTUwLjk4NDM3NSwieSI6NDk4fV0=" data-id="L_D1_D_25_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_D1_D_25_0" d="M1150.984375,463L1150.984375,480.5L1150.984375,494"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODgzLjU4NTkzNzQ5OTk5OTksInkiOjQ2M30seyJ4Ijo4ODMuNTg1OTM3NDk5OTk5OSwieSI6NDgwLjV9LHsieCI6MTA4NS45ODQzNzUsInkiOjQ4MC41fSx7IngiOjEwODUuOTg0Mzc1LCJ5Ijo0OTh9XQ==" data-id="L_D2_D_26_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_D2_D_26_0" d="M883.5859374999999,463L883.5859374999999,473.4289321881345Q883.5859374999999,480.5 890.6570053118653,480.5L1081.609375,480.5Q1085.984375,480.5 1085.984375,484.875L1085.984375,489.25L1085.984375,494"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODg5LjgyODEyNDk5OTk5OTksInkiOjU3MH0seyJ4Ijo4ODkuODI4MTI0OTk5OTk5OSwieSI6NTg3LjV9LHsieCI6MTA2NC4zMTc3MDgzMzMzMzMzLCJ5Ijo1ODcuNX0seyJ4IjoxMDY0LjMxNzcwODMzMzMzMzMsInkiOjYwNX1d" data-id="L_E1_E_27_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_E1_E_27_0" d="M889.8281249999999,570L889.8281249999999,580.4289321881345Q889.8281249999999,587.5 896.8991928118653,587.5L1059.9427083333333,587.5Q1064.3177083333333,587.5 1064.3177083333333,591.875L1064.3177083333333,596.25L1064.3177083333333,601"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODI4LjU5NjM1NDE2NjY2NjYsInkiOjY3N30seyJ4Ijo4MjguNTk2MzU0MTY2NjY2NiwieSI6Njk0LjV9LHsieCI6MTAyMC45ODQzNzQ5OTk5OTk5LCJ5Ijo2OTQuNX0seyJ4IjoxMDIwLjk4NDM3NDk5OTk5OTksInkiOjcxMn1d" data-id="L_F1_F_28_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_F1_F_28_0" d="M828.5963541666666,677L828.5963541666666,687.4289321881345Q828.5963541666666,694.5 835.667421978532,694.5L1016.6093749999999,694.5Q1020.9843749999999,694.5 1020.9843749999999,698.875L1020.9843749999999,703.25L1020.9843749999999,708"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODAyLjM4MDIwODMzMzMzMzQsInkiOjg5MX0seyJ4Ijo4MDIuMzgwMjA4MzMzMzMzNCwieSI6OTA4LjV9LHsieCI6OTc3LjY1MTA0MTY2NjY2NjYsInkiOjkwOC41fSx7IngiOjk3Ny42NTEwNDE2NjY2NjY2LCJ5Ijo5MjZ9XQ==" data-id="L_H1_H_29_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_H1_H_29_0" d="M802.3802083333334,891L802.3802083333334,901.4289321881345Q802.3802083333334,908.5 809.4512761451988,908.5L973.2760416666666,908.5Q977.6510416666666,908.5 977.6510416666666,912.875L977.6510416666666,917.25L977.6510416666666,922"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NzI1Ljk4NDM3NDk5OTk5OTksInkiOjk5OH0seyJ4Ijo3MjUuOTg0Mzc0OTk5OTk5OSwieSI6MTAxNS41fSx7IngiOjkzNS41OTg5NTgzMzMzMzMzLCJ5IjoxMDE1LjV9LHsieCI6OTM1LjU5ODk1ODMzMzMzMzMsInkiOjEwMzN9XQ==" data-id="L_I1_I_30_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_I1_I_30_0" d="M725.9843749999999,998L725.9843749999999,1008.4289321881345Q725.9843749999999,1015.5 733.0554428118653,1015.5L931.2239583333333,1015.5Q935.5989583333333,1015.5 935.5989583333333,1019.875L935.5989583333333,1024.25L935.5989583333333,1029"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NjkwLjkzMjI5MTY2NjY2NjYsInkiOjEwODR9LHsieCI6NjkwLjkzMjI5MTY2NjY2NjYsInkiOjExMDEuNX0seyJ4Ijo4OTEuNjI0OTk5OTk5OTk5OSwieSI6MTEwMS41fSx7IngiOjg5MS42MjQ5OTk5OTk5OTk5LCJ5IjoxMTE5fV0=" data-id="L_J1_J_31_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_J1_J_31_0" d="M690.9322916666666,1084L690.9322916666666,1094.4289321881345Q690.9322916666666,1101.5 698.003359478532,1101.5L887.2499999999999,1101.5Q891.6249999999999,1101.5 891.6249999999999,1105.875L891.6249999999999,1110.25L891.6249999999999,1115"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6Njc0Ljk4OTU4MzMzMzMzMzQsInkiOjEyOTh9LHsieCI6Njc0Ljk4OTU4MzMzMzMzMzQsInkiOjEzMTUuNX0seyJ4Ijo4NDguMjkxNjY2NjY2NjY2NSwieSI6MTMxNS41fSx7IngiOjg0OC4yOTE2NjY2NjY2NjY1LCJ5IjoxMzMzfV0=" data-id="L_L1_L_32_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_L1_L_32_0" d="M674.9895833333334,1298L674.9895833333334,1308.4289321881345Q674.9895833333334,1315.5 682.0606511451988,1315.5L843.9166666666665,1315.5Q848.2916666666665,1315.5 848.2916666666665,1319.875L848.2916666666665,1324.25L848.2916666666665,1329"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NjEyLjE3OTY4NzQ5OTk5OTksInkiOjE1MTJ9LHsieCI6NjEyLjE3OTY4NzQ5OTk5OTksInkiOjE1NDd9XQ==" data-id="L_N1_N_33_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_N1_N_33_0" d="M612.1796874999999,1512L612.1796874999999,1529.5L612.1796874999999,1543"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MzQzLjk5OTk5OTk5OTk5OTksInkiOjE1MTJ9LHsieCI6MzQzLjk5OTk5OTk5OTk5OTksInkiOjE1MjkuNX0seyJ4Ijo1NDcuMTc5Njg3NDk5OTk5OSwieSI6MTUyOS41fSx7IngiOjU0Ny4xNzk2ODc0OTk5OTk5LCJ5IjoxNTQ3fV0=" data-id="L_N2_N_34_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_N2_N_34_0" d="M343.9999999999999,1512L343.9999999999999,1522.4289321881345Q343.9999999999999,1529.5 351.07106781186536,1529.5L542.8046874999999,1529.5Q547.1796874999999,1529.5 547.1796874999999,1533.875L547.1796874999999,1538.25L547.1796874999999,1543"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MzQ3LjkxNDA2MjQ5OTk5OTksInkiOjE2MTl9LHsieCI6MzQ3LjkxNDA2MjQ5OTk5OTksInkiOjE2NTR9XQ==" data-id="L_O1_O_35_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_O1_O_35_0" d="M347.9140624999999,1619L347.9140624999999,1636.5L347.9140624999999,1650"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTE5LjAzOTA2MjQ5OTk5OTg5LCJ5IjoxNjE5fSx7IngiOjExOS4wMzkwNjI0OTk5OTk4OSwieSI6MTYzNi41fSx7IngiOjMwMC4yMzA0Njg3NDk5OTk5LCJ5IjoxNjM2LjV9LHsieCI6MzAwLjIzMDQ2ODc0OTk5OTksInkiOjE2NTR9XQ==" data-id="L_O2_O_36_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_O2_O_36_0" d="M119.03906249999989,1619L119.03906249999989,1629.4289321881345Q119.03906249999989,1636.5 126.11013031186536,1636.5L295.8554687499999,1636.5Q300.2304687499999,1636.5 300.2304687499999,1640.875L300.2304687499999,1645.25L300.2304687499999,1650"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NTgwLjY0ODQzNzQ5OTk5OTksInkiOjE3MDV9LHsieCI6NTgwLjY0ODQzNzUsInkiOjE3NTcuNX1d" data-id="L_P1_P_37_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_P1_P_37_0" d="M580.6484374999999,1705L580.6484375,1731.25L580.6484375,1753.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODE5LjYwMTU2MjQ5OTk5OTksInkiOjE3MDV9LHsieCI6ODE5LjYwMTU2MjQ5OTk5OTksInkiOjE3MjIuNX0seyJ4Ijo2MTkuMTEwOTM3NSwieSI6MTcyMi41fSx7IngiOjYxOS4xMTA5Mzc1LCJ5IjoxNzU3LjV9XQ==" data-id="L_P2_P_38_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_P2_P_38_0" d="M819.6015624999999,1705L819.6015624999999,1715.4289321881345Q819.6015624999999,1722.5 812.5304946881345,1722.5L626.1820053118654,1722.5Q619.1109375,1722.5 619.1109375,1729.5710678118655L619.1109375,1740L619.1109375,1753.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTE0Ljc3MzQzNzQ5OTk5OTg5LCJ5IjoxNzA1fSx7IngiOjExNC43NzM0Mzc0OTk5OTk4OSwieSI6MTc0MH0seyJ4Ijo1MDMuNzIzNDM3NDk5OTk5OTMsInkiOjE3NDB9LHsieCI6NTAzLjcyMzQzNzQ5OTk5OTkzLCJ5IjoxNzU3LjV9XQ==" data-id="L_P3_P_39_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_P3_P_39_0" d="M114.77343749999989,1705L114.77343749999989,1732.9289321881345Q114.77343749999989,1740 121.84450531186536,1740L499.34843749999993,1740Q503.72343749999993,1740 503.72343749999993,1744.375L503.72343749999993,1748.75L503.72343749999993,1753.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MzEyLjQ1NjI0OTk5OTk5OTg0LCJ5IjoxODA4LjV9LHsieCI6MzEyLjQ1NjI0OTk5OTk5OTg0LCJ5IjoxODI2fSx7IngiOjQ4MC4yODY5NzkxNjY2NjY2LCJ5IjoxODI2fSx7IngiOjQ4MC4yODY5NzkxNjY2NjY2LCJ5IjoxODQzLjV9XQ==" data-id="L_Q1_Q_40_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_Q1_Q_40_0" d="M312.45624999999984,1808.5L312.45624999999984,1818.9289321881345Q312.45624999999984,1826 319.5273178118653,1826L475.9119791666666,1826Q480.2869791666666,1826 480.2869791666666,1830.375L480.2869791666666,1834.75L480.2869791666666,1839.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6NzUwLjcxOTI3MDgzMzMzMzIsInkiOjE5ODAuNX0seyJ4Ijo3NTAuNzE5MjcwODMzMzMzMiwieSI6MjAzM31d" data-id="L_S1_S_41_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_S1_S_41_0" d="M750.7192708333332,1980.5L750.7192708333332,2006.75L750.7192708333332,2029"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6OTcxLjAwODMzMzMzMzMzMzIsInkiOjE5ODAuNX0seyJ4Ijo5NzEuMDA4MzMzMzMzMzMzMiwieSI6MTk5OH0seyJ4Ijo4MDIuNzE5MjcwODMzMzMzMiwieSI6MTk5OH0seyJ4Ijo4MDIuNzE5MjcwODMzMzMzMiwieSI6MjAzM31d" data-id="L_S2_S_42_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_S2_S_42_0" d="M971.0083333333332,1980.5L971.0083333333332,1990.9289321881345Q971.0083333333332,1998 963.9372655214677,1998L809.7903386451987,1998Q802.7192708333332,1998 802.7192708333332,2005.0710678118655L802.7192708333332,2015.5L802.7192708333332,2029"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MjgwLjg0NDI3MDgzMzMzMzIsInkiOjE5ODAuNX0seyJ4IjoyODAuODQ0MjcwODMzMzMzMiwieSI6MjAxNS41fSx7IngiOjY0Ni43MTkyNzA4MzMzMzMyLCJ5IjoyMDE1LjV9LHsieCI6NjQ2LjcxOTI3MDgzMzMzMzIsInkiOjIwMzN9XQ==" data-id="L_S3_S_43_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_S3_S_43_0" d="M280.8442708333332,1980.5L280.8442708333332,2008.4289321881345Q280.8442708333332,2015.5 287.9153386451987,2015.5L642.3442708333332,2015.5Q646.7192708333332,2015.5 646.7192708333332,2019.875L646.7192708333332,2024.25L646.7192708333332,2029"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODk0LjQyODEyNDk5OTk5OTksInkiOjE0OX0seyJ4Ijo4OTQuNDI4MTI0OTk5OTk5OSwieSI6MTk0LjV9XQ==" data-id="L_T_A_44_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_T_A_44_0" d="M894.4281249999999,149L894.4281249999999,171.75L894.4281249999999,190.5"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6MTA5OC44ODEyNSwieSI6NjN9LHsieCI6MTA5OC44ODEyNSwieSI6ODAuNX0seyJ4Ijo5MzguMDI5Njg3NDk5OTk5OSwieSI6ODAuNX0seyJ4Ijo5MzguMDI5Njg3NDk5OTk5OSwieSI6OTh9XQ==" data-id="L_T1_T_45_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_T1_T_45_0" d="M1098.88125,63L1098.88125,73.42893218813452Q1098.88125,80.5 1091.8101821881344,80.5L942.4046874999999,80.5Q938.0296874999999,80.5 938.0296874999999,84.875L938.0296874999999,89.25L938.0296874999999,94"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6ODk0LjQyODEyNDk5OTk5OTksInkiOjYzfSx7IngiOjg5NC40MjgxMjQ5OTk5OTk5LCJ5Ijo5OH1d" data-id="L_T2_T_46_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_T2_T_46_0" d="M894.4281249999999,63L894.4281249999999,80.5L894.4281249999999,94"/><path marker-end="url(#my-svg_flowchart-v2-pointEnd)" data-points="W3sieCI6Njc5Ljg0MjE4NzQ5OTk5OTksInkiOjYzfSx7IngiOjY3OS44NDIxODc0OTk5OTk5LCJ5Ijo4MC41fSx7IngiOjg1MC44MjY1NjI0OTk5OTk5LCJ5Ijo4MC41fSx7IngiOjg1MC44MjY1NjI0OTk5OTk5LCJ5Ijo5OH1d" data-id="L_T3_T_47_0" data-et="edge" data-edge="true" style="" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" id="L_T3_T_47_0" d="M679.8421874999999,63L679.8421874999999,73.42893218813452Q679.8421874999999,80.5 686.9132553118654,80.5L846.4515624999999,80.5Q850.8265624999999,80.5 850.8265624999999,84.875L850.8265624999999,89.25L850.8265624999999,94"/></g><g class="edgeLabels"><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_A_B_0_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_B_C_1_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_C_D_2_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_D_E_3_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_E_F_4_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_F_G_5_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_G_H_6_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_H_I_7_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_I_J_8_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_J_K_9_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_K_L_10_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_L_M_11_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_M_N_12_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_N_O_13_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_O_P_14_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_P_Q_15_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_Q_R_16_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_R_S_17_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_B1_B_18_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_B2_B_19_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_B3_B_20_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_C1_C_21_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_C2_C_22_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_C3_C_23_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_C4_C_24_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_D1_D_25_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_D2_D_26_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_E1_E_27_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_F1_F_28_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_H1_H_29_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_I1_I_30_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_J1_J_31_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_L1_L_32_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_N1_N_33_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_N2_N_34_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_O1_O_35_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_O2_O_36_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_P1_P_37_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_P2_P_38_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_P3_P_39_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_Q1_Q_40_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_S1_S_41_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_S2_S_42_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_S3_S_43_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_T_A_44_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_T1_T_45_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_T2_T_46_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g><g class="edgeLabel"><g transform="translate(0, 0)" data-id="L_T3_T_47_0" class="label"><foreignObject height="0" width="0"><div style="display: table-cell; white-space: normal; line-height: 1.5; max-width: 200px; text-align: center;" class="labelBkg" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignObject></g></g></g><style>svg span {
-- | --
  | font-family: 'Arial' !important;
  | }
  |  
  | svg {
  | font-family: 'Arial' !important;
  | -webkit-user-select: none;
  | -moz-user-select: none;
  | -ms-user-select: none;
  | user-select: none;
  | }
  | </style></svg>

<!--EndFragment-->
</body>
</html>
