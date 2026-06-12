# Quiz-Console-App
# 🎯 Java Quiz Application

A simple console-based **Quiz Application** developed in **Java** that demonstrates fundamental **Object-Oriented Programming (OOP)** concepts. The application presents multiple-choice questions to users, records their responses, evaluates answers, and displays the final score.

---

## 📌 Project Overview

This project was built to strengthen Java programming skills by implementing core OOP principles such as **Encapsulation**, **Classes and Objects**, **Constructors**, and **Method Invocation**. It provides an interactive command-line quiz experience while maintaining a clean and modular code structure.

---

## ✨ Features

* 📝 Interactive console-based quiz system
* ❓ Multiple-choice questions with predefined options
* ⌨️ Accepts user input using the `Scanner` class
* ✅ Automatically evaluates answers
* 🏆 Displays the final score after quiz completion
* 🔒 Implements encapsulation using private fields and getter/setter methods
* 🏗️ Organized code structure following OOP principles
* 🚀 Easy to extend by adding more questions

---

## 🛠️ Technologies Used

* **Java**
* **Object-Oriented Programming (OOP)**
* **Scanner Class** for user input handling
* **Arrays** for storing questions and user selections

---

## 📂 Project Structure

```text
Quiz-Application/
│
├── Main.java
├── Question.java
├── QuestionService.java
└── README.md
```

### File Description

| File                   | Description                                                      |
| ---------------------- | ---------------------------------------------------------------- |
| `Main.java`            | Entry point of the application.                                  |
| `Question.java`        | Represents the Question model with question details and answers. |
| `QuestionService.java` | Handles quiz execution, user responses, and score calculation.   |

---

## 🎯 OOP Concepts Demonstrated

### 1. Encapsulation

* Private fields are used to protect data.
* Getter and Setter methods provide controlled access to class attributes.

### 2. Classes and Objects

* `Question` objects represent individual quiz questions.
* `QuestionService` manages quiz operations.
* `Main` initializes and executes the application.

### 3. Constructors

* Parameterized constructors initialize question objects with their respective values.

### 4. Method Invocation

* Methods such as `playQuiz()` and `printScore()` encapsulate application logic.

### 5. Separation of Concerns

* Question representation and quiz management are handled in separate classes, improving maintainability.

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

* Java Development Kit (JDK 8 or higher)
* Any Java IDE (IntelliJ IDEA, Eclipse, VS Code) or Terminal

---

## ▶️ How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/java-quiz-application.git
```

### 2. Navigate to the Project Directory

```bash
cd java-quiz-application
```

### 3. Compile the Java Files

```bash
javac Main.java Question.java QuestionService.java
```

### 4. Run the Application

```bash
java Main
```

---

## 🔮 Future Enhancements

* Load questions from a database
* Read questions from external files (JSON/CSV)
* Randomize question order
* Add timer functionality for each question
* Implement difficulty levels (Easy, Medium, Hard)
* Display correct answers after quiz completion
* Build a GUI version using Java Swing or JavaFX
* Store high scores persistently

---

## 📚 Learning Outcomes

Through this project, I gained hands-on experience with:

* Java syntax and programming fundamentals
* Object-Oriented Programming concepts
* Encapsulation and data hiding
* Working with arrays of objects
* User input handling using `Scanner`
* Designing modular and maintainable applications
* Building interactive console-based programs

---

## 👨‍💻 Author

**Pravin Kumar**

Computer Science Undergraduate passionate about:

* Java Development
* Data Structures & Algorithms
* Software Engineering
* Problem Solving

⭐ If you found this project useful, consider giving it a Star on GitHub!

---
