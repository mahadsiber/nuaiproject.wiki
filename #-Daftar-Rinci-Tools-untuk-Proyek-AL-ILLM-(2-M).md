## Hardware & Cloud Infrastructure

1. Cloud GPU Compute (800 Juta Rupiah/tahun)
   - NVIDIA H200 GPU instances di cloud (e.g., AWS EC2 P5 instances, ketika tersedia)
   - Estimasi: 2000 jam komputasi/tahun
   - Termasuk storage dan networking terkait

2. Development Servers (200 Juta Rupiah/tahun)
   - Multiple EC2 instances (e.g., c6i.4xlarge) untuk development dan testing
   - Elastic Kubernetes Service (EKS) untuk orchestration

3. Storage & Database (150 Juta Rupiah/tahun)
   - S3: 20TB untuk dataset, model checkpoints, dan artifacts
   - RDS PostgreSQL: Untuk structured data
   - DocumentDB (MongoDB compatible): Untuk unstructured data
   - ElastiCache (Redis): Untuk caching

4. Networking & Security (50 Juta Rupiah/tahun)
   - VPC, NAT Gateway, VPN
   - AWS WAF & Shield untuk keamanan
   - CloudFront untuk content delivery

## Software & Services

### Development & ML (Free/Open Source)
1. Python 3.9+
2. PyTorch 2.0+
3. Hugging Face Transformers 4.30+
4. TensorFlow 2.13+
5. JAX 0.4+
6. Scikit-learn 1.3+
7. NLTK 3.8+
8. SpaCy 3.5+
9. Gensim 4.3+
10. Pandas 2.0+
11. NumPy 1.24+
12. SciPy 1.10+

### NLP & Analisis Teks (Free/Open Source)
1. FastText 0.9.2
2. WordCloud 1.9+
3. TextBlob 0.17+
4. Stanza 1.5+

### Visualisasi (Free/Open Source)
1. Matplotlib 3.7+
2. Seaborn 0.12+
3. Plotly 5.15+
4. D3.js 7.8+

### Data Management (Included in AWS costs)
1. Amazon RDS for PostgreSQL 15+
2. Amazon DocumentDB 5.0+
3. Amazon ElastiCache for Redis 7.0+
4. Amazon Managed Streaming for Apache Kafka (MSK)

### Cloud & Deployment (Included in AWS costs)
1. Docker 24.0+
2. Kubernetes 1.27+ (Amazon EKS)
3. AWS Lambda for serverless functions
4. Amazon ECR for container registry

### Monitoring & Logging (Included in AWS costs)
1. Amazon CloudWatch
2. AWS X-Ray for distributed tracing
3. Grafana Cloud (100 Juta Rupiah/tahun) for advanced visualizations

### Kolaborasi & Project Management (200 Juta Rupiah/tahun)
1. GitLab Ultimate (SaaS) - untuk 50 pengguna
2. Jira Software (Cloud) - untuk 50 pengguna
3. Slack (Business+ plan) - untuk 50 pengguna

### IDE & Text Editors (Free/Open Source)
1. VS Code 1.80+
2. PyCharm Community Edition 2023.2+
3. JupyterLab 4.0+

### API Development (Free/Open Source)
1. FastAPI 0.100+
2. Swagger/OpenAPI 3.1+

### Testing (Free/Open Source)
1. pytest 7.4+
2. Selenium 4.10+

### Ontology & Knowledge Graph
1. Protégé 5.5+ (Free)
2. Neo4j Enterprise 5.10+ (100 Juta Rupiah/tahun)
3. Apache Jena 4.8+ (Free)

### Sistem Operasi (Included in AWS costs)
- Amazon Linux 2023

### Security (Included in AWS costs)
1. AWS Certificate Manager for SSL/TLS certificates
2. AWS IAM for access management
3. AWS KMS for encryption key management

### UI/UX (Free/Open Source)
1. React.js 18+
2. Vue.js 3+
3. TailwindCSS 3+

### Dokumentasi (Free/Open Source)
1. Sphinx 7.0+
2. MkDocs 1.5+

### Manajemen Dependensi (Free/Open Source)
1. Poetry 1.5+
2. Conda 23.5+

### Virtualisasi (Included in AWS costs)
- AWS EC2 with various instance types for different workloads

### Version Control (Included in GitLab costs)
- Git 2.41+ (via GitLab)

### Text Processing (Free/Open Source)
1. Pandoc 3.1+
2. LaTeX (TeX Live 2023)

## Anggaran Total
- Cloud Infrastructure & Services: 1.2 Miliar Rupiah/tahun
- Software & Additional Services: 400 Juta Rupiah/tahun
- Sisa anggaran (400 Juta Rupiah) untuk biaya tak terduga, konsultasi ahli, atau pelatihan tim

Total 2 Miliar Rupiah, dengan perkiraan biaya operasional tahunan 1.6 Miliar Rupiah untuk infrastruktur cloud, layanan, dan lisensi software.

Catatan: Harga NVIDIA H200 GPU di cloud masih estimasi karena belum dirilis secara umum. Anggaran mungkin perlu disesuaikan ketika informasi harga resmi tersedia.