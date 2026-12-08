# Chapter III — Methodology: System Architecture

## 3.1 System Architecture

The **MediSecure** architecture follows a modular microservices model, consisting of:

- **Frontend SPA** (`React 19`, `Vite 8`, `Tailwind CSS`) — Role-specific portals for Patient, Doctor, Nurse, Lab Technician, Pharmacist, Emergency Staff, and Hospital Admin, with multilingual support (English, Hindi, Marathi).
- **Backend API & Rule Services** (`Node.js`, `Express.js`, `MongoDB / Mongoose`) — Unified REST API (`/api/*`) handling JWT/OTP authentication, RBAC & Consent enforcement, FHIR R4 clinical records, zero-PII QR tokens, and the Government Scheme Eligibility & Autofill Engine (MJPJAY 2.0, PM-JAY, SGNAY, SBSNY, JSY, Divyang).
- **AI Document Verification Microservice** (`Python`, `FastAPI`, `Uvicorn`) — Computer vision and OCR pipeline powered by **YOLO11 Nano** document/field detection, **PaddleOCR** (with OpenCV fallback), **UIDAI Secure QR / PKI RSA-2048** validation, **Maharashtra RCMS** checks, and anti-tampering analysis (Laplacian blur & perceptual `dHash` duplicate detection).
- **Inter-Service Communication & Storage** — Authenticated HTTP/REST communication via Multer multipart uploads between the Express gateway and FastAPI AI service, backed by MongoDB collections with immutable audit logging.

The architecture supports scalability, modular development, privacy-preserving PII masking, and fault isolation.

---

## System Architecture Diagram

![Fig 1.1: System Architecture Diagram](./system_architecture_diagram.png)
