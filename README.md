# 🎓 JPA Student Management System

A simple **Java Student Management System** demonstrating **CRUD operations** using **Jakarta Persistence API (JPA)** with **PostgreSQL**. This beginner-friendly project covers basic **Create, Read, Update, Delete** operations with proper entity management and transaction handling.

---

## 🧠 Concepts Covered

- CRUD operations (Create, Read, Update, Delete)
- JPA Entity and `EntityManager`
- Transaction management
- PostgreSQL database integration
- Basic service layer for clean code

---

## ✨ Features

- ➕ Add a new student
- ✏️ Update student details
- 🗑️ Delete a student by roll number
- 📋 View a student by roll number
- 🔄 Service-based structure for scalable architecture

Each student record includes:

- Roll Number
- Name
- Marks

---

## 🔧 Skills Practiced

- Configuring **JPA Persistence Unit**
- Managing **EntityManagerFactory** and **EntityManager**
- Handling **transactions safely**
- Entity mapping with **annotations**
- Integration with **PostgreSQL**

---

## 🛠️ Technologies Used

- Java 8+
- Jakarta Persistence API (JPA)
- PostgreSQL
- JDBC Driver
- IDE: IntelliJ IDEA / Eclipse

---

## 📁 Project Structure

```
JPAStudentManagementSystem/
│
├───src
│   └───main
│       └───java
│           └───com
│               └───learning
│                   ├── Main.java          # Main application
│                   ├── Student.java       # Entity class
│                   └── StudentService.java # CRUD operations
├───resources
│   └── persistence.xml                    # JPA configuration
└── README.md                               # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- Java installed
- PostgreSQL running
- PostgreSQL JDBC driver in classpath
- IDE (IntelliJ IDEA / Eclipse)

### Setup Steps

1. Clone the repository:

```bash
git clone https://github.com/mhnuk2007/JPAStudentManagementSystem.git
cd JPAStudentManagementSystem
```

2. Create the PostgreSQL database:

```sql
CREATE DATABASE demo1;
```

3. Configure your `persistence.xml` with database credentials.

4. Compile and run the project:

- If using an IDE, run `Main.java`.

---

## 📷 Sample Output

```text
Student created: Student{rollNo=104, name=Munesh, marks=54}
Student retrieved: Student{rollNo=104, name=Munesh, marks=54}
Student updated: Student{rollNo=104, name=Munesh, marks=98}
Student with rollNo 103 not found.
```

---

## 👨‍💻 Author

**Mohan Lal**  
Java Learner | Backend Developer Aspirant  

- GitHub: [mhnuk2007](https://github.com/mhnuk2007)  
- LinkedIn: [Mohan Lal](https://www.linkedin.com/in/mhnuk2007/)

---

## 📜 License

This project is licensed under the MIT License.

---

**Mohan Lal** · [Portfolio](https://mhnuk2007.tech/)
