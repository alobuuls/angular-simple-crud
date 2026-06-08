<h1 align="center">👨‍💼 Angular Simple CRUD</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-12-DD0031?logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/TypeScript-4.x-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Completed" />
</p>

<p align="center">
  <a href="https://github.com/alobuuls/angular-simple-crud" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repository-181717?logo=github&logoColor=white" alt="Repository" /></a>
  <a href="https://github.com/alobuuls/angular-simple-crud/stargazers" target="_blank"><img src="https://img.shields.io/github/stars/alobuuls/angular-simple-crud?style=social" alt="GitHub Stars" /></a>
  <a href="https://github.com/alobuuls/angular-simple-crud/commits/main" target="_blank"><img src="https://img.shields.io/github/last-commit/alobuuls/angular-simple-crud" alt="Last Commit" /></a>
</p>

---

## 📑 Table of Contents

* [👨‍💼 Angular Simple CRUD](#-angular-simple-crud)

  * [🌐 Live Demo](#-live-demo)
  * [📖 Description](#-description)
  * [⚙️ System Requirements](#️-system-requirements)
  * [🚀 Project Installation](#-project-installation)
  * [▶️ Run the Project](#️-run-the-project)
  * [🧠 Project Architecture](#-project-architecture)
  * [✨ Features](#-features)
  * [🛠 Technologies Used](#-technologies-used)
  * [📁 Project Structure](#-project-structure)
  * [🔥 Best Practices Implemented](#-best-practices-implemented)
  * [🎯 Project Goal](#-project-goal)
  * [📄 License](#-license)

---

## 🌐 Live Demo

🔗 https://alobuuls.github.io/angular-simple-crud/

---

## 📖 Description

> [!NOTE]
> An Angular application that implements a basic employee CRUD system using in-memory state management and Angular Forms.

The project allows creating, editing, listing, and deleting employee records while demonstrating component state management, two-way data binding, form handling, and clean Angular architecture.

---

## ⚙️ System Requirements

Before running the project, make sure you have installed:

- 📦 **Node.js:** `v12.14.x – v14.x` *(recommended: v14.21.3 LTS)*
- 📦 **npm:** `v6+`
- 🅰️ **Angular CLI:** `v12.x`

---

## 🔍 Verify Installed Versions

Run the following commands in your terminal:

```bash
node -v
npm -v
ng version
```

---

## 🚀 Project Installation

### 1️⃣ Clone the repository

```bash
git clone git@github.com:alobuuls/angular-simple-crud.git

cd angular-simple-crud
```

### 2️⃣ Install dependencies

```bash
npm install
```

---

## ▶️ Run the Project

Start the development server:

```bash
ng serve
```

Then open:

```text
http://localhost:4200
```

---

## 🧠 Project Architecture

The application follows a simple component-based architecture focused on CRUD operations and form management.

### 📦 AppComponent

Responsible for:

* Employee list management
* Record creation
* Record editing
* Record deletion
* Form state handling
* UI updates

### 📦 Employee Model

Responsible for:

* Employee data structure
* Type consistency
* Business entity definition

---

## ✨ Features

* ➕ Create employees
* ✏️ Edit employee information
* 📋 Display employee list
* ❌ Delete employees
* 🧾 Angular Forms integration
* 🔄 Two-way data binding
* 🎯 In-memory state management
* 🎨 Bootstrap-based interface
* ⚡ Real-time UI updates
* 🚀 Simple and scalable architecture

---

## 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| Angular 12 | Front-End Framework |
| TypeScript | Application Logic |
| Angular Forms | Form Management |
| Bootstrap | UI Styling |
| HTML5 | Structure |
| CSS3 | Styling |

---

## 📁 Project Structure

```text
angular-simple-crud/

├── src/
│   ├── app/
│   │   ├── models/
│   │   │   └── employee.ts
│   │   │
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.component.css
│   │   └── app.module.ts
│   │
│   ├── styles.css
│   ├── index.html
│   └── main.ts
│
├── package.json
├── angular.json
└── README.md
```

---

## 🔥 Best Practices Implemented

* Strong typing with TypeScript
* Model abstraction
* Two-way data binding (`ngModel`)
* Separation of concerns
* Reactive UI updates
* Clean component architecture
* Form-driven development
* Reusable code structure
* Maintainable project organization

---

## 🎯 Project Goal

Practice and strengthen Angular fundamentals through the implementation of a complete CRUD application:

* Component Architecture
* Angular Forms
* TypeScript Modeling
* State Management
* CRUD Operations
* Two-Way Data Binding
* User Interaction Handling
* Front-End Development Best Practices

---

## 📄 License

This project is intended for educational and portfolio purposes.

Created by **Alondra Francisco**.
