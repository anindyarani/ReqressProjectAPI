# User API Testing Project

## Deskripsi
Project ini bertujuan untuk melakukan **pengujian API** pada fitur **User Management** menggunakan dua pendekatan, 
yaitu **manual API testing** dan **automation API testing**. 
Pengujian difokuskan pada endpoint CRUD User untuk memastikan API berfungsi dengan baik dan konsisten sesuai dengan skenario penggunaan normal.

---

## Scope Pengujian
Pengujian API mencakup fitur-fitur berikut:
- Create User
- View User
- Update User
- Delete User

---

## Testing Approach

### 1. Manual API Testing
Manual API testing dilakukan menggunakan **Postman** untuk memverifikasi respons API secara langsung.

- Pengujian dilakukan dengan mengirim request API melalui Postman
- Validasi mencakup:
  - Status code
  - Response body
  - Struktur data response
- Digunakan sebagai baseline untuk membandingkan hasil automation testing

---

### 2. Automation API Testing
Automation testing dilakukan untuk menguji API secara otomatis dan berulang menggunakan script.

- Fokus pengujian: **Happy Path Scenario**
- Automation digunakan untuk memastikan endpoint API dapat berjalan secara konsisten dan stabil

**Detail teknis automation:**
- Bahasa Pemrograman: **Java 17**
- Framework API Testing: **REST API Automation Testing**
- Test Framework: **TestNG 7**
- Build Tool: **Gradle (Groovy DSL)**
- Reporting: **TestNG Report**

---

## API Documentation
Pengujian API mengacu pada dokumentasi resmi yang tersedia pada:

**User API Documentation (App Strip User):**  
https://reqres.in/api-docs/?utm_source=chatgpt.com#/Authentication/logoutUser

Dokumentasi ini digunakan sebagai referensi untuk:
- Endpoint API
- Request & response structure
- Expected behavior API

---

## Tools & Technology
- **Java 17**
- **REST API Automation Testing**
- **TestNG 7**
- **Gradle (Groovy DSL)**
- **Postman** (Manual API Testing)

---

## Test Environment
- Platform: API / Backend
- Java Version: Java 17
- Build Tool: Gradle (Groovy DSL)
- Test Framework: TestNG 7

---

## Cara Menjalankan Automation Test
1. Clone repository ini
2. Pastikan **Java 17** dan **Gradle** sudah ter-install
3. Buka project menggunakan IDE (IntelliJ IDEA disarankan)
4. Jalankan automation test dengan perintah:
