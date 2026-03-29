# 🚀 GitPusher Pro

> Automatiza el despliegue de tus proyectos locales a GitHub con un solo clic.

![Python](https://img.shields.io/badge/Python-FastAPI-green?style=for-the-badge&logo=python)
![React](https://img.shields.io/badge/React-Vite-blue?style=for-the-badge&logo=react)

---

## ✨ ¿Qué hace GitPusher Pro?

- 📁 **Selecciona** cualquier carpeta de tu PC con un clic.
- 🔍 **Detecta** automáticamente si ya es un repositorio Git o lo inicializa.
- 📝 **Genera** .gitignore según el lenguaje del proyecto.
- 📜 **Añade** licencia MIT automáticamente con tu nombre de GitHub.
- ☁️ **Crea** repositorios remotos directamente desde la interfaz.
- ⬆️ **Sube** tu proyecto a GitHub con mensaje de commit personalizable.
- 🗑️ **Elimina** repositorios remotos de forma segura.
- 🔐 **Almacena** tu Token de GitHub en el keyring del sistema (nunca en el código).

---

## 🏗️ Arquitectura

`
gitpusher-pro/
├── backend/          # API REST en Python + FastAPI
│   ├── main.py
│   └── requirements.txt
├── frontend/         # UI en React + Vite + TailwindCSS
│   └── src/
│       ├── App.jsx
│       └── index.css
└── package.json      # Script unificado para levantar todo
`

---

## 🚀 Uso rápido

### 1. Instalar dependencias del backend
`ash
cd backend
pip install -r requirements.txt
`

### 2. Instalar dependencias del frontend
`ash
cd frontend && npm install
cd .. && npm install
`

### 3. Levantar el proyecto (frontend + backend juntos)
`ash
npm run dev
`

- 🔵 **Backend API**: http://localhost:8000
- 🟣 **Frontend UI**: http://localhost:5173

---

## 🔐 Token de GitHub

Al abrir la aplicación por primera vez, haz clic en **⚙️ Configuración** para ingresar tu PAT.

El token se guarda en el **keyring seguro del sistema operativo**, nunca en archivos de código.

**Permisos requeridos:** epo, delete_repo

---

## 🛠️ Tecnologías

| Capa | Tecnología |
|------|-----------|
| Backend | Python, FastAPI, GitPython |
| Frontend | React 18, Vite, TailwindCSS |
| Seguridad | Python Keyring |

---

## 📄 Licencia

MIT © 2026 mleon98
