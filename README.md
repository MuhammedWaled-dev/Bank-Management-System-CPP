# 🏦 Bank Management System / Banka Yönetim Sistemi

### 🇹🇷 Proje Özeti (TR)
Bu proje, bir bankanın temel operasyonlarını dijital ortamda yönetmek için geliştirilmiş kapsamlı bir sistemdir. Kullanıcı yönetimi, yetkilendirme sistemi (Permissions), müşteri kayıtları ve finansal işlemler (Para yatırma/çekme) gibi modülleri içerir. Veriler dosya sisteminde (File System) kalıcı olarak saklanır.

---

### 🇬🇧 Project Overview (EN)
A robust and feature-rich Banking System developed in **C++**. This project simulates a real-world application where different users have specific permissions to perform administrative or financial tasks.

#### 🚀 Key Features
- **User Authentication:** Secure login system for employees and admins.
- **Permission System:** Granular access control for each user (Add, Delete, Update, etc.).
- **Transaction Module:** Handle deposits, withdrawals, and total balance reports.
- **Data Persistence:** Full integration with `.txt` files for permanent data storage.
- **Clean Architecture:** Uses advanced C++ concepts like `Vectors`, `Structs`, and `Enums`.

#### 🛠️ Tech Stack
- **Language:** C++
- **Storage:** File-based Database (.txt)
- **Concepts:** Data Serialization, CRUD Operations, Memory Management.

#### 📖 How to Run
1. Clone the repository.
2. Ensure `Clients.txt` and `Users.txt` are in the same directory as the executable.
3. Compile and run `main.cpp`.
4. #### 🔐 Login Credentials for Testing:
- **Admin Access:** Username: `Admin` | Password: `1234` (Full Access)
- **Cashier Access:** Username: `Cashier` | Password: `5555` (Transactions only)