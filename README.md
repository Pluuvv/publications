# Publications & Research — Yanuar Arifin Ilham

Academic papers, manuscripts, and research reports I wrote or co-authored as an Information Systems undergraduate at Universitas Pembangunan Nasional "Veteran" Jakarta.

**Browse online:** https://pluuvv.github.io/publications/

| # | Paper | Authors | Type | Year | PDF |
|---|-------|---------|------|------|-----|
| 1 | Analisis Bottleneck dalam Proses Bisnis: Tinjauan Literatur tentang Metode Deteksi, Penyebab, dan Penerapannya | Yanuar Arifin Ilham | IEEE-format literature review, 2 pages | 2026 | [PDF](papers/bottleneck-analysis-literature-review.pdf) |
| 2 | Analisis dan Perancangan Knowledge Management System untuk Optimalisasi Layanan Pelanggan PT Kereta Api Indonesia (Persero) | Liaurentino, Muhammad Nafis Dwi Noviansyah, Deo Putra Garcia, Yanuar Arifin Ilham, Zachran Zubairy | Knowledge Management course project report, 55 pages | 2026 | [PDF](papers/kms-pt-kai-customer-service.pdf) |
| 3 | Pembangunan Data Warehouse dan Otomatisasi Pipeline ETL untuk Pengelolaan dan Analisis Data Rumah Sakit | Yanuar Arifin Ilham, Muhammad Farel Eganuru Beale, Aryasatya Ramadhan, Muhammad Fawwaz Ferdian Satriadi | Journal manuscript, 8 pages | 2026 | [PDF](papers/hospital-data-warehouse-etl.pdf) |
| 4 | Pemantauan Permintaan Ride-Hailing NYC dari Data TLC H2 2025: Integrasi Cuaca, Penanda Hari Libur, dan Evaluasi Siaga Pengemudi | Yanuar Arifin Ilham, Muhammad Bagas Farshaldy, Dhaifulloh Raihan Zayyan | Journal manuscript, 10 pages | 2026 | [PDF](papers/gotrans-nyc-tlc-demand-analysis.pdf) |

## Details

### 1. Analisis Bottleneck dalam Proses Bisnis: Tinjauan Literatur tentang Metode Deteksi, Penyebab, dan Penerapannya
*English: Bottleneck Analysis in Business Processes: A Literature Review on Detection Methods, Causes, and Applications*

- **Author:** Yanuar Arifin Ilham (single author)
- **Format:** IEEE-format paper, 2 pages, December 2026
- **Summary:** Compares flow analysis, Little's Law, active-period detection, and process mining approaches to bottleneck detection and root-cause diagnosis, then synthesizes a five-step analysis workflow from the reviewed methods. The paper states explicitly that the workflow has not yet been tested empirically.
- **PDF:** [papers/bottleneck-analysis-literature-review.pdf](papers/bottleneck-analysis-literature-review.pdf)

### 2. Analisis dan Perancangan Knowledge Management System untuk Optimalisasi Layanan Pelanggan PT Kereta Api Indonesia (Persero)

- **Authors:** Liaurentino, Muhammad Nafis Dwi Noviansyah, Deo Putra Garcia, Yanuar Arifin Ilham, Zachran Zubairy
- **Format:** Knowledge Management course project report, 55 pages, December 2026
- **Summary:** Knowledge assessment and knowledge gap analysis of KAI customer service (KAI 121 and CSOS) across people, process, and technology, followed by a KMS design: knowledge capture and codification artefacts (decision tree for complaints, refunds, reschedules, and service recovery; operational FAQ), RBAC-governed KMS features, a prototype of the KAI 121 Service Knowledge Portal, alignment with the AKHLAK culture, implementation roadmap, risk mitigation, ethics and data privacy, and KM success metrics.
- **PDF:** [papers/kms-pt-kai-customer-service.pdf](papers/kms-pt-kai-customer-service.pdf)

### 3. Pembangunan Data Warehouse dan Otomatisasi Pipeline ETL untuk Pengelolaan dan Analisis Data Rumah Sakit

- **Authors:** Yanuar Arifin Ilham, Muhammad Farel Eganuru Beale, Aryasatya Ramadhan, Muhammad Fawwaz Ferdian Satriadi
- **Format:** Journal manuscript, 8 pages, December 2026
- **Summary:** End-to-end hospital data pipeline with Pentaho Data Integration, PostgreSQL 16, and Prefect 3 orchestration. 55,500 raw records (May 2019–August 2024) become 54,860 validated rows in a star schema (1 fact table, 5 dimensions) with 4 KPI marts, 16 data quality rules, retry policies, fault injection, and stress testing. Reported throughput is 46,709 rows/second with peak memory below 100 MB.
- **Code:** https://github.com/Pluuvv/hospital-data-platform
- **PDF:** [papers/hospital-data-warehouse-etl.pdf](papers/hospital-data-warehouse-etl.pdf)

### 4. Pemantauan Permintaan Ride-Hailing NYC dari Data TLC H2 2025: Integrasi Cuaca, Penanda Hari Libur, dan Evaluasi Siaga Pengemudi

- **Authors:** Yanuar Arifin Ilham, Muhammad Bagas Farshaldy, Dhaifulloh Raihan Zayyan
- **Format:** Journal manuscript, 10 pages, December 2026
- **Summary:** Joins 122,594,493 raw NYC TLC HVFHV trip records (July–December 2025; 122,560,411 clean trips, 99.97% retained) with hourly Open-Meteo weather (4,416 bins, 262 pickup zones). Three baselines are compared with four direct HistGradientBoosting configurations over eight 168-hour rolling-origin folds (6 November–31 December 2025). Weather as a forecast proxy did not lower error; holiday indicators reduced ML error in holiday weeks; Seasonal Median recorded the lowest holiday-week MAE. Operational priorities: holiday weeks, the 18:00 peak, and airport zones (LaGuardia and JFK).
- **Code:** https://github.com/Pluuvv/GoTrans
- **PDF:** [papers/gotrans-nyc-tlc-demand-analysis.pdf](papers/gotrans-nyc-tlc-demand-analysis.pdf)

## Notes

- These are academic course papers and manuscripts, not peer-reviewed journal publications unless stated otherwise.
- Co-authored works are shared for portfolio purposes; author order follows the original documents.
- For questions or collaboration: [LinkedIn](https://www.linkedin.com/in/yanuararifinilham) · [GitHub](https://github.com/Pluuvv) · [Portfolio](https://pluuvv.github.io/Portofolio/)
