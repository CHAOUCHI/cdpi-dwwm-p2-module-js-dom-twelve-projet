# 🧩 JS DOM — Twelve Exercises

A collection of 14 interactive JavaScript DOM exercises covering common UI patterns and browser APIs.

---

## ✨ Exercises

| # | Name |
|---|------|
| 1 | Banniere |
| 2 | Abonne |
| 3 | Dark Mode |
| 3.1 | Dark Mode Multiple Boutons |
| 4 | Menu Burger |
| 5 | Modal Scroll |
| 5.5 | Modal Timeout |
| 6 | Toast |
| 7 | FAQ |
| 8 | Fiche Produit |
| 9 | Blog |
| 10 | Formulaire |
| 11 | Todolist |
| 12 | Banniere LocalStorage |

---

## 🛠️ Tech Stack

- 🌐 **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- 🐳 **Containerization**: Docker + Apache HTTP Server 2.4

---

## ⚙️ Prerequisites

- 🐳 [Docker](https://www.docker.com/get-started) version 20 or higher

---

## 📦 Installation

**1. Clone the repository**
```bash
git clone https://github.com/LuzRivera154/cdpi-dwwm-p2-module-js-dom-twelve-projet.git
cd cdpi-dwwm-p2-module-js-dom-twelve-projet
```

**2. Build the Docker image**
```bash
docker build -t twelve-prod .
```

---

## 🚀 Run

**1. Start the container**
```bash
docker run -d -p 8080:80 --name project-twelve twelve-prod
```

**2. Open your browser and go to:**

```
http://localhost:8080
```

The index page lists all 14 exercises with direct links to each one.

---

## 🛑 Stop & Remove

```bash
docker stop project-twelve
docker rm project-twelve
```
