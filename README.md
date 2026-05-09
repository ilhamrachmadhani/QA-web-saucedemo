Web Automation Testing - SauceDemo E-Commerce

📌 Project Overview

Project ini adalah End-to-End (E2E) Web Automation Testing untuk website demo E-Commerce SauceDemo. Automation ini dibangun sepenuhnya menggunakan Katalon Studio dengan mode Manual Scripting (tanpa fitur Record/Playback) dan menerapkan pendekatan Page Object Model (POM) untuk memudahkan maintenance kode.

🛠️ Tools & Technologies Used

Automation Tool: Katalon Studio

Language: Groovy / Java

Design Pattern: Page Object Model (POM)

Locator Strategy: XPath & CSS Selectors

🧪 Testing Scope (Scenarios Covered)

Berikut adalah skenario pengujian yang dicakup dalam automation ini:

Authentication:

✅ Login dengan credential valid (Standard User).

✅ Login dengan password salah / user terkunci (Negative Test).

✅ Logout dari sistem.

End-to-End Shopping Flow:

✅ Memilih dan memasukkan produk ke keranjang (Add to Cart).

✅ Validasi item di keranjang.

✅ Mengisi form checkout (First Name, Last Name, Zip Code).

✅ Validasi total harga dan menyelesaikan pesanan (Finish).

✅ Kembali ke halaman beranda (Back Home).

📁 Project Structure

Object Repository/: Berisi semua lokator UI elemen yang dikelompokkan berdasarkan halaman (misal: LoginPage, InventoryPage, CheckoutPage).

Test Cases/: Berisi script automasi logika bisnis untuk setiap skenario.

Profiles/: Menyimpan Global Variables seperti URL, Username, dan Password untuk environment QA.

Test Suites/: Gabungan seluruh Test Case untuk dijalankan secara berurutan (Regression Suite).

🚀 How to Run the Test

Clone repository ini:

git clone https://github.com/ilhamrachmadhani/QA-web-saucedemo.git


Buka aplikasi Katalon Studio.

Klik File > Open Project dan pilih folder yang baru saja di-clone.

Buka folder Test Suites dan jalankan TS_EndToEnd_SauceDemo.

Pilih browser yang diinginkan (Chrome / Firefox) lalu klik Run.
