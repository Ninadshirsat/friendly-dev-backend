# Friendly Dev Backend 🛠️

This is the **backend repository** for the **Friendly Dev** Personal blog platform.  
It is a powerful **Headless CMS** built with **Strapi**, designed to serve content to the [Friendly Dev Frontend](https://github.com/Ninadshirsat/friendly-dev-frontend) application.

The backend manages **blog posts, categories, authors, and media assets**, providing a robust and flexible API for the frontend to consume.

---

## ✨ Key Features

- **Headless CMS** – Powered by Strapi with an intuitive admin panel to create, manage, and publish content effortlessly.
- **API Endpoints** – Auto-generated RESTful APIs for blog posts, authors, categories, and more.
- **Media Management** – Integrated with **Cloudinary** for optimized and scalable media uploads.
- **Secure Authentication** – Strapi’s built-in authentication system secures the admin panel and API endpoints.
- **Production Ready** – Configured for deployment on **Render.com**, connected to a **Neon (PostgreSQL)** database.

---

## 🛠️ Technologies Used

- **CMS:** Strapi
- **Framework:** Node.js, Koa.js (via Strapi)
- **Database:** Neon (PostgreSQL), SQLite (for local development)
- **Media:** Cloudinary
- **Deployment:** Render.com

---

## ⚙️ Installation

1. **Clone the repository**:

```bash
git clone https://github.com/Ninadshirsat/friendly-dev-backend.git
```

2. **Navigate to the project directory**:

```bash
cd friendly-dev-backend
```

3. **Install dependencies**:

```bash
npm install
```

**🔧 Environment Variables**
Create a .env file in the root of the project with the following variables:

env

## Strapi Secret

### Generate a secure string: `openssl rand -base64 32`

APP_KEYS=<Your_Strapi_App_Keys>

### Database configuration (SQLite for development)

DATABASE_CLIENT=sqlite
DATABASE_FILENAME=.tmp/data.db

### Cloudinary Credentials

CLOUDINARY_NAME=<Your_Cloudinary_Cloud_Name>
CLOUDINARY_KEY=<Your_Cloudinary_API_Key>
CLOUDINARY_SECRET=<Your_Cloudinary_API_Secret>

### PostgreSQL (Neon) for production

DATABASE_URL=<Your_Neon_PostgreSQL_URL>

## Live Demo Setup

This project consists of **two repositories deployed on different hosting websites**:

- **Backend (Strapi CMS):** [Friendly Dev Backend](https://friendly-dev-backend-01d6.onrender.com)
- **Frontend (React App):** [Friendly Dev Frontend](https://friendly-dev-frontend-taupe.vercel.app)

### 🛠 How to Run

1. **Start the Backend First**  
   The backend (Strapi CMS) must be running before the frontend can fetch data.

   - Local: `npm run develop` (backend repo)
   - Or use the deployed backend: [https://friendly-dev-backend-01d6.onrender.com](https://friendly-dev-backend-01d6.onrender.com)

2. **Then Start the Frontend**  
   Once the backend is running:
   - Local: `npm run dev` (frontend repo)
   - Or use the deployed frontend: [https://friendly-dev-frontend-taupe.vercel.app](https://friendly-dev-frontend-taupe.vercel.app)

> ⚠️ **Important:** Always ensure the backend is running before starting the frontend, otherwise the app will not load blog data.

**🚀 Usage**
Start the Strapi development server:

```bash
npm run develop
```

Access the Strapi Admin Panel at:
👉 http://localhost:1337/admin

From here, you can create content models (e.g., Blog Post, Author, Category) and start managing content.

🌍 Deployment
This backend is configured for deployment on Render.com.
Uses Neon PostgreSQL for production database.
Cloudinary is used for media management.
Ensure all production environment variables are set correctly on Render before deployment.

🤝 Contributing
**To contribute:**

1. **Fork the project.**

2. **Create your feature branch:**

```bash
   git checkout -b feature/AmazingFeature
```

3. **Commit your changes:**

```bash
   git commit -m 'Add some AmazingFeature'
```

4. **Push to the branch:**

```bash
   git push origin feature/AmazingFeature
```

5. **Open a Pull Request** For issues or feature requests, open an issue in the repo.

📜 License
This project is licensed under the MIT License — see the LICENSE file for details.
