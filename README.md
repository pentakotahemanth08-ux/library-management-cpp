<div align="center">

# 📚 Library Management System

**A clean, object-oriented library manager that runs right in your terminal.**

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![OOP](https://img.shields.io/badge/Paradigm-OOP-orange?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Progress-brightgreen?style=for-the-badge)

</div>

---

## ✨ Features

| | Feature | What it does |
|---|---|---|
| ➕ | **Add books** | Every book gets a unique auto-generated ID |
| 📖 | **View catalogue** | See all books and whether each is available or issued |
| 🔍 | **Smart search** | Case-insensitive search by title or author |
| 📤 | **Issue books** | Lend a book to a member, with duplicate-issue protection |
| 📥 | **Return books** | Validates that the book was actually issued |
| 🛡️ | **Safe input** | Bad input never crashes the program |

---

## 🎬 Demo

```text
===== Library Management System =====
1. Add book
2. Show all books
3. Search book
4. Issue book
5. Return book
0. Exit
Enter choice: 1
Title: Clean Code
Author: Robert Martin
Book added with ID 1

Enter choice: 4
Book ID: 1
Member name: Hemanth
Book issued to Hemanth.

Enter choice: 2
[1] Clean Code by Robert Martin - Issued to Hemanth
```

---

## 🧠 Design

The program is split into small classes, each with a single responsibility.

```mermaid
classDiagram
    class Book {
        -int id
        -string title
        -string author
        -bool issued
        -string issuedTo
        +issue(member)
        +giveBack()
    }
    class Library {
        -vector~Book~ books
        -int nextId
        +addBook(title, author)
        +showAll()
        +search(keyword)
        +issueBook(id, member)
        +returnBook(id)
    }
    Library "1" o-- "*" Book : manages
```

### OOP concepts used
| Concept | Where |
|---|---|
| **Encapsulation** | Book data is `private` and accessed through getters |
| **Abstraction** | `main.cpp` talks to `Library`, never to raw book data |
| **Constructors** | `Book` is initialised with an initializer list |
| **Const-correctness** | `const` methods and `const&` parameters throughout |
| **STL** | `std::vector`, `std::string`, `<algorithm>` |

---

## 🚀 Getting Started

**Requirements:** any C++17 compiler (g++, clang or MSVC).

```bash
# 1. Clone
git clone https://github.com/YOUR-USERNAME/library-management-cpp.git
cd library-management-cpp

# 2. Compile
g++ -std=c++17 main.cpp -o library

# 3. Run
./library        # on Windows: library.exe
```

---

## 📁 Project Structure

```text
library-management-cpp/
├── Book.h        # Book class (data and behaviour of one book)
├── Library.h     # Library class (manages the whole collection)
├── main.cpp      # Menu and user input handling
└── README.md
```

---

## 🗺️ Roadmap

- [x] Add, view and search books
- [x] Issue and return books
- [x] Input validation
- [ ] Save and load books from a file (data persistence)
- [ ] `Member` class with borrowing history
- [ ] Due dates and fine calculation
- [ ] Unit tests

---

## 🎓 What I Learned
- Designing a program as cooperating classes instead of one
