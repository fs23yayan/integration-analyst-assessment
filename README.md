# Technical Assessment: Integration Analyst

Studi kasus PT. XYZ, perusahaan fintech yang ingin mengembangkan aplikasi mobile pinjaman online (pinjol).

## Daftar Isi

- [Soal 1: Deskripsi Diagram](#soal-1-deskripsi-diagram)
- [Soal 2: Rancangan API Specification](#soal-2-rancangan-api-specification)
- [Struktur Repository](#struktur-repository)
- [Cara Melihat Spesifikasi API](#cara-melihat-spesifikasi-api)

---

## Soal 1: Deskripsi Diagram

![Diagram soal](docs/images/diagram.png)


### Gambaran Umum

Diagram menggambarkan **arsitektur platform pinjol berbasis microservices/SOA**, lengkap dengan integrasi ke core banking, standar dokumentasi API, monitoring, dan CI/CD. Diagram asli tidak memiliki garis alur, sehingga hubungan antarkomponen di bawah adalah interpretasi saya.

### Komponen

| Komponen | Peran dalam arsitektur |
|---|---|
| **Spring Boot (3 instance dalam satu kotak)** | Lapisan service backend, misalnya Auth/User, Loan, dan Payment. Tiga kotak menunjukkan beberapa service atau replika yang berjalan paralel sehingga dapat di-scale horizontal dan fault-tolerant. Ikon merah di sampingnya kemungkinan Spring Cloud (service discovery, config, gateway). |
| **SOA (Service Oriented Architecture)** | Prinsip arsitektur: fungsi bisnis dipecah menjadi service yang *loosely coupled* dan berkomunikasi lewat kontrak antarmuka yang jelas (REST/messaging), sehingga mudah dikembangkan dan di-reuse. |
| **Service Worker** | Proses background/asynchronous: scheduler, queue consumer, notifikasi, perhitungan bunga atau denda, dan retry saat integrasi gagal. Menjaga API utama tetap responsif. |
| **Core Banking System** | Sistem inti bank/lembaga keuangan: rekening, ledger, pencairan, dan pencatatan cicilan. Aplikasi pinjol terhubung ke sini lewat API integrasi. |
| **OpenAPI 3.1** | Standar spesifikasi kontrak API (YAML/JSON) untuk dokumentasi, validasi, generate client/server stub, dan mock. Mendukung pendekatan *contract-first*. |
| **Kibana** | Visualisasi log dan monitoring (stack ELK) untuk tracing error, audit transaksi, dan analisis performa. |
| **Jenkins** | Server CI/CD: build, test, dan deploy otomatis service Spring Boot ke berbagai environment. |

### Arsitektur (interpretasi)

```mermaid
flowchart LR
    MA["Mobile App"] -->|"REST (OpenAPI 3.1)"| GW["API Gateway"]

    subgraph SVC["Spring Boot Services (SOA)"]
        direction TB
        S1["User / Auth Service"]
        S2["Loan Service"]
        S3["Payment Service"]
    end

    GW --> S1
    GW --> S2
    GW --> S3

    S2 -->|"event / queue"| SW["Service Worker"]
    SW -->|"disbursement, repayment"| CBS["Core Banking System"]
    S3 --> CBS
    CBS -.->|"callback"| S2

    S1 -.->|"logs"| KB["Kibana (ELK)"]
    S2 -.->|"logs"| KB
    S3 -.->|"logs"| KB
    SW -.->|"logs"| KB

    JK["Jenkins CI/CD"] -.->|"build and deploy"| SVC
```

### Alur Umum

1. Mobile app memanggil API (kontraknya didefinisikan lewat OpenAPI) ke service Spring Boot.
2. Service memproses logika bisnis (pengajuan, scoring, persetujuan) dan memanggil **Core Banking** untuk transaksi keuangan.
3. Tugas berat atau tertunda (notifikasi, reminder jatuh tempo, rekonsiliasi) ditangani **Service Worker**.
4. Seluruh log dikirim ke **Kibana** untuk monitoring dan audit.
5. **Jenkins** mengotomatiskan build dan deployment setiap ada perubahan kode.

### Nilai Arsitektur

Scalable, modular, terdokumentasi (contract-first), observable, dan memiliki delivery pipeline otomatis. Semua itu penting di fintech karena transaksi harus aman, teraudit, dan andal.

---

## Soal 2: Rancangan API Specification

**Fitur yang dipilih: Pengajuan Pinjaman (Loan Application)**, mencakup simulasi cicilan, pengajuan, cek status, pembatalan, dan callback pencairan dari core banking.

Spesifikasi lengkap (OpenAPI 3.1): [`api/loan-application-api.yaml`](api/loan-application-api.yaml)

### Daftar Endpoint

| Method | Path | Fungsi |
|---|---|---|
| POST | `/v1/loans/simulations` | Hitung simulasi cicilan (pokok, tenor, bunga) |
| POST | `/v1/loans/applications` | Submit pengajuan pinjaman (wajib `Idempotency-Key`) |
| GET | `/v1/loans/applications/{applicationId}` | Cek status pengajuan |
| POST | `/v1/loans/applications/{applicationId}/cancel` | Batalkan pengajuan (hanya saat status `SUBMITTED`) |
| POST | `/v1/callbacks/disbursement` | Callback dari core banking setelah dana dicairkan atau gagal |

### Contoh Request dan Response

**POST `/v1/loans/applications`**

```http
POST /v1/loans/applications
Authorization: Bearer <jwt>
Idempotency-Key: 3f1c2b9e-6a41-4d1b-9a53-0c7d2e8f1a10
X-Request-Id: 8b1d6c52-91a0-4f0e-a7f4-2d9e3b5c7a11
Content-Type: application/json
```

```json
{
  "principalAmount": 5000000,
  "tenorMonths": 6,
  "purpose": "PRODUCTIVE",
  "monthlyIncome": 8000000,
  "disbursementAccount": {
    "bankCode": "014",
    "accountNumber": "1234567890",
    "accountName": "Budi Santoso"
  },
  "consent": true
}
```

**Response `202 Accepted`**

```json
{
  "applicationId": "b7e1c0a4-5d3f-4a62-8c1e-9f2a6d4b3e70",
  "status": "SUBMITTED",
  "principalAmount": 5000000,
  "tenorMonths": 6,
  "monthlyInstallment": 925000,
  "rejectionReason": null,
  "disbursementAccountMasked": "******7890",
  "createdAt": "2026-12-01T09:30:00Z",
  "updatedAt": "2026-12-01T09:30:00Z"
}
```

**Response error `422 Unprocessable Entity`**

```json
{
  "code": "AMOUNT_OUT_OF_RANGE",
  "message": "Nominal pinjaman di luar batas yang diizinkan",
  "requestId": "8b1d6c52-91a0-4f0e-a7f4-2d9e3b5c7a11",
  "details": [
    { "field": "principalAmount", "issue": "must be between 500000 and 50000000" }
  ]
}
```

### Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant App as Mobile App
    participant API as Loan Service (Spring Boot)
    participant W as Service Worker
    participant CBS as Core Banking

    App->>API: POST /v1/loans/simulations
    API-->>App: 200 OK (cicilan per bulan, total bayar)

    App->>API: POST /v1/loans/applications (Idempotency-Key)
    API-->>App: 202 Accepted (status SUBMITTED)
    API->>W: Publish event pengajuan

    W->>W: Credit scoring dan validasi
    alt Disetujui
        W->>CBS: Request pencairan dana
        CBS-->>API: POST /v1/callbacks/disbursement (SUCCESS, X-Signature)
        API-->>CBS: 200 OK
    else Ditolak
        W->>API: Update status REJECTED
    end

    App->>API: GET /v1/loans/applications/{id}
    API-->>App: 200 OK (status terkini)
```

### Alur Status Pengajuan

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED
    SUBMITTED --> CANCELLED: cancel oleh user
    SUBMITTED --> UNDER_REVIEW
    UNDER_REVIEW --> APPROVED
    UNDER_REVIEW --> REJECTED
    APPROVED --> DISBURSED: callback SUCCESS
    APPROVED --> DISBURSEMENT_FAILED: callback FAILED
    REJECTED --> [*]
    CANCELLED --> [*]
    DISBURSED --> [*]
    DISBURSEMENT_FAILED --> [*]
```

### Pertimbangan Desain

| Aspek | Keputusan |
|---|---|
| **Keamanan** | OAuth2/JWT Bearer pada endpoint mobile; HMAC signature (`X-Signature`) pada callback core banking. |
| **Idempotency** | Header `Idempotency-Key` mencegah pengajuan ganda saat mobile melakukan retry. |
| **Traceability** | Header `X-Request-Id` dibawa end-to-end sampai ke log Kibana. |
| **Pemrosesan asinkron** | Submit mengembalikan `202 Accepted`. Scoring dan pencairan berjalan di service worker; status diperbarui lewat polling atau callback. |
| **Format error** | Seragam (`code`, `message`, `requestId`, `details`) dengan status 400, 401, 403, 404, 409, 422, 429, dan 500. |
| **Data sensitif** | NIK dan nomor rekening di-mask pada response dan log. |
| **Tipe data uang** | Nominal berupa integer (satuan Rupiah) untuk menghindari masalah floating point. |
| **Versioning** | Versi API pada path (`/v1`). |
| **Rate limiting** | Respons `429 Too Many Requests` untuk menahan penyalahgunaan. |

---

## Struktur Repository

```
integration-analyst-assessment/
├── README.md
├── api/
│   └── loan-application-api.yaml
└── docs/
    └── images/
        └── diagram.png
```

## Cara Melihat Spesifikasi API

1. Buka [Swagger Editor](https://editor.swagger.io/).
2. Pilih **File → Import file**, lalu pilih `api/loan-application-api.yaml`.
3. Dokumentasi interaktif akan tampil di panel kanan.

> Semua data pada contoh adalah data dummy.