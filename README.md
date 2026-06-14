# SmartTaskManager

A modern, robust Task Management System built with a decoupled architecture, utilizing an **ASP.NET Core Web API** backend and a dynamic **WPF (Windows Presentation Foundation)** desktop client interface.

## 🚀 Project Overview

SmartTaskManager is designed to demonstrate modern software development patterns by separating the data management logic (Backend API) from the user interface (Frontend Client). It provides a sleek desktop environment to create, track, and view pending tasks with real-time database updates.

### Key Features
* **Decoupled Architecture:** Asynchronous data exchange via HTTP RESTful services.
* **Persistent Storage:** Local data management using a fast and reliable SQLite database instance.
* **Automated Migrations:** Database schema updates managed smoothly via Entity Framework Core.
* **Intuitive UI:** Responsive task listing, categorization by priority, and input forms.

---

## 🛠️ Tech Stack & Architecture

### Backend (TaskManager.API)
* **Framework:** .NET 10.0 (ASP.NET Core Web API)
* **Database ORM:** Entity Framework Core (EF Core) 10.0
* **Database Engine:** SQLite (`taskmanager.db`)
* **API Protocol:** RESTful endpoints with built-in native OpenAPI support

### Frontend (TaskManager.Client)
* **Framework:** .NET 10.0 (WPF - Desktop Application)
* **UI Layout:** XAML (Extensible Application Markup Language)
* **Network Client:** System.Net.Http (`HttpClient`) handling JSON payloads asynchronously

---

## 💻 Getting Started

### Prerequisites
* [.NET 10.0 SDK](https://dotnet.microsoft.com/)
* Visual Studio 2022 (with the *ASP.NET and web development* and *.NET Desktop Development* workloads installed)

### Setup & Installation

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/YOUR_GITHUB_USERNAME/SmartTaskManager.git](https://github.com/YOUR_GITHUB_USERNAME/SmartTaskManager.git)
    cd SmartTaskManager
    ```

2.  **Initialize the Database:**
    Open the **Package Manager Console** in Visual Studio and target the `TaskManager.API` project, then run:
    ```shell
    Add-Migration InitialCreate
    Update-Database
    ```

3.  **Run the Application:**
    Set the Solution properties to **Multiple startup projects** ensuring both `TaskManager.API` and `TaskManager.Client` start simultaneously. Click the **Start/Run** button.

---

## 📂 Project Structure

```text
SmartTaskManager/
│
├── TaskManager.API/          # ASP.NET Core Web API Backend
│   ├── Controllers/          # REST Endpoints (TasksController)
│   ├── Data/                 # DB Context & Configuration (AppDbContext)
│   ├── Models/               # Backend Data Entities (TaskItem)
│   └── appsettings.json      # Connection Strings & Environment configuration
│
└── TaskManager.Client/       # WPF Desktop Client Frontend
    ├── Models/               # Client-side Data Models
    ├── MainWindow.xaml       # Desktop Visual Layout (XAML)
    └── MainWindow.xaml.cs    # UI Event Handling & API HTTP integrations
