# PAKET ARTEFAK SIMULASI KASUS AUDIT & DOKUMEN SISTEM (BAB 14)
**Topik:** Audit Sampling untuk Pengujian Pengendalian dan Pengujian Substantif atas Transaksi (Siklus Penjualan dan Penagihan)  
**Referensi Utama:** Randal J. Elder, Alvin A. Arens, Mark S. Beasley, & Amir Abadelghany (2019/2023), *Auditing and Assurance Services*, Chapter 14.  
**Modul Generator:** Universal Audit Artifact Forge (`Generator-ARTEFAK-Dokumen.md`)

---

## 1. PROFIL ENTITAS & SKENARIO KASUS (%SYM 📂 $ENTITY_CONTEXT_FABRIC)
* **Nama Perusahaan:** PT Farmasi Surya Pratama (PT FSP)
* **Bidang Usaha:** Manufaktur & Distributor Utama Alat Kesehatan dan Bahan Baku Farmasi B2B
* **Tahun Buku:** Periode yang berakhir pada 31 Desember 2023
* **Ukuran Populasi (N):** 8.500 Faktur Penjualan (#INV-10001 s.d. #INV-18500) dengan total nilai omzet Rp125.000.000.000,-.
* **Tingkat Risiko Anomali (%SYM ⚠):** Level 2 System Integration Gap & Level 3 Forensic Fraud Indication (Mengacu pada Studi Kasus *Sol Systems* Bab 14).

---

## 2. ARTEFAK FAKTUR KOMERSIAL & SURAT JALAN (%SYM 🧾 $INVOICE_BILLING_FORGE)

### A. DUPLIKAT FAKTUR PENJUALAN / COMMERCIAL INVOICE
```
========================================================================================
                         PT FARMASI SURYA PRATAMA
                  Jl. Industri Raya No. 45, Jakarta Pusat
                  Telp: (021) 555-0192 | NPWP: 01.345.678.9-011.000
========================================================================================
FAKTUR PENJUALAN (SALES INVOICE)                   NOMOR FAKTUR : INV-14210
                                                   TANGGAL      : 18 November 2023
Kepada Yth:                                        NOMOR PO     : PO-RSMB-8821
RS Medika Bersama                                  TERMS        : 2/10, n/30
Jl. Gatot Subroto No. 12, Jakarta                  FOB          : Destination
----------------------------------------------------------------------------------------
NO  KODE BARANG          DESKRIPSI BARANG         QTY    SATUAN   HARGA (RP)   TOTAL (RP)
----------------------------------------------------------------------------------------
1   MED-ALKES-09    Alat Sterilisasi Autoclave      5     Unit    80.000.000  400.000.000
2   MED-BMHP-14     Bahan Medis Habis Pakai       200     Box      900.000    180.000.000
----------------------------------------------------------------------------------------
                                                   SUBTOTAL          : Rp 580.000.000
                                                   PPN (11%)         : Rp  63.800.000
                                                   TOTAL TAGIHAN     : Rp 643.800.000
----------------------------------------------------------------------------------------
Catatan Penting (%SYM ⚠):
* Dokumen Pengiriman (Bill of Lading #BL-14210) TIDAK DITEMUKAN saat pengujian awal.
* Otorisasi Kredit: Tidak ada paraf Manajer Kredit pada berkas penjualan.
========================================================================================
```

---

## 3. ARTEFAK SURAT AUDIT & RESMI REGULASI (%SYM 📑 $REGULATORY_LETTER_BUILDER)

```
KANTOR AKUNTAN PUBLIK TARMIZI & REKAN
Gedung Menara Akuntansi Lt. 12, Jl. Jend. Sudirman Kav. 50, Jakarta
Persetujuan Izin Usaha KMK No. 482/KM.1/2018

Nomor   : 088/AUD-KAP/XII/2023                                   22 Desember 2023
Sifat   : Rahasia / Formal
Hal     : Permintaan Konfirmasi Positif Piutang Usaha

Kepada Yth.
Pimpinan / Direktur Keuangan
RS Medika Bersama
Jl. Gatot Subroto No. 12, Jakarta

Dengan hormat,

Dalam rangka pemeriksaan tahunan atas Laporan Keuangan PT Farmasi Surya Pratama per 31 Desember 2023, auditor kami sedang melakukan verifikasi independen atas saldo Piutang Usaha.

Menurut catatan PT Farmasi Surya Pratama, saldo piutang perusahaan Saudara per 31 Desember 2023 adalah sebesar Rp643.800.000,- (termasuk Faktur No. INV-14210).

Mohon bandingkan jumlah tersebut dengan catatan Saudara. Apabila sesuai atau terdapat selisih, mohon beri tanda centang (✓) dan penjelasan pada kolom di bawah ini, serta tandatangani dan kirimkan kembali surat ini langsung kepada auditor kami menggunakan amplop terlampir.

[ ] SALDO SESUAI
[ ] SALDO TIDAK SESUAI (Sebutkan alasan selisih): 
    ....................................................................................
    (Contoh tanggapan: "Barang belum pernah kami terima pada tahun 2023, pengiriman dibatalkan").

Hormat kami,
KAP Tarmizi & Rekan

Prof. Drs. Tarmizi Achmad, MBA., PhD., CPA.
Partner Utama Audit
```

---

## 4. ARTEFAK DIAGRAM ALIR SISTEM / FLOWCHART (%SYM 📐 $FLOWCHART_SWIMLANE_SYNTAX)

```mermaid
graph TD
    subgraph Pelanggan & Sales
        A[Pesanan Pelanggan / Customer Order] --> B[Input Sales Order di ERP]
    end

    subgraph Departemen Kredit
        B --> C{Cek Batas Kredit otomatis?}
        C -- Ya / Sesuai --> D[Otorisasi Sales Order]
        C -- Batal / Melebihi --> E[Persetujuan Manual Kredit Mgr]
        E -- Bypass / Anomali ⚠ --> D
    end

    subgraph Gudang & Pengiriman
        D --> F[Penerbitan Surating Jalan / Bill of Lading]
        F --> G[Fisik Barang Dikirim]
    end

    subgraph Penagihan & Akuntansi
        G --> H[Penerbitan Sales Invoice]
        H --> I[Posting Otomatis ke Sales Journal & GL]
        I --> J[Rekasifikasi Jurnal Umum ke Aset Lain ⚠]
    end
```

---

## 5. ARTEFAK DATA tabular SAMPLING AUDIT (%SYM 📈 $SPREADSHEET_CSV_MATRIX)

### Matriks Pengujian Atribut Sampling (8.500 Populasi, ARO = 10%)

```csv
No_Atribut,Deskripsi_Atribut_Pengendalian,Populasi_N,TER_Percent,EPER_Percent,Sample_Size_n,Deviasi_d,SER_Percent,CUER_Percent,Keputusan_Audit
Atribut_1,Persetujuan Kredit oleh Manajer Kredit,8500,6.0,1.0,65,2,3.08,8.2,TIDAK_DITERIMA
Atribut_2,Kuantitas Faktur Sesuai Bill of Lading,8500,5.0,0.5,75,1,1.33,5.1,TIDAK_DITERIMA
Atribut_3,Keberadaan Bill of Lading & PO Lengkap,8500,4.0,0.0,60,0,0.00,3.8,DAPAT_DITERIMA
Atribut_4,Paraf Verifikasi Internal Harga & Perkalian,8500,7.0,1.5,90,7,7.78,12.9,TIDAK_DITERIMA
```

---

## 6. KERTAS KERJA AUDIT & RUBRIK EVALUASI (%SYM 🎯 $AUDIT_EVAL_BENCHMARK)

### A. Kunci Jawaban Analitis & Pembahasan
1. **Evaluasi CUER vs TER:**
   * Atribut 1 (CUER 8,2% > TER 6,0%) dan Atribut 4 (CUER 12,9% > TER 7,0%) menunjukkan kegagalan pengendalian internal.
   * Auditor harus menaikkan *Assessed Control Risk* ke tingkat Maksimum dan memperluas pengujian substantif atas saldo piutang.
2. **Analisis Kualitatif Anomali (INV-14210):**
   * Hilangnya Bill of Lading yang kemudian direklasifikasi via jurnal umum ke aset lain merupakan indikasi kecurangan pengakuan pendapatan (*improper revenue recognition / sham sales*), identik dengan temuan kasus *Sol Systems* Bab 14.
3. **Usulan Jurnal Penyesuaian Audit (AJE):**
   * `(Dr.) Penjualan` : Rp 580.000.000,-
   * `(Dr.) Utang PPN Keluaran` : Rp 63.800.000,-
   * `(Cr.) Piutang Usaha` : Rp 643.800.000,-  
   *(Membatalkan pencatatan penjualan fiktif/prematur tanpa pengiriman barang)*.

---
*Paket Artefak Simulasi Kasus Audit ini dibuat berdasarkan standar Arens & Elder (2019) dan siap digunakan untuk bahan ajar, kuis, serta ujian mata kuliah Auditing II.*
