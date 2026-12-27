# 📝 TodoList — Next.js Task Management App

A modern **Todo List application** built using **Next.js 14**, **React 18**, **TailwindCSS**, and **Material UI**.
The goal of this project is to provide a clean task management experience while also serving as a **learning-friendly open source project** for developers who want to contribute and improve their full-stack skills.

This repository is intentionally structured to encourage **real-world collaboration workflows**, similar to how production teams operate.

---

# 🚀 Tech Stack
| Category      | Technologies            |
|---------------|-------------------------|
| Framework     | Next.js 14              |
| UI Library    | React 18                |
| Styling       | Tailwind CSS            |
| UI Components | Material UI             |
| Icons         | Lucide React, MUI Icons |
| Animation     | Anime.js                |
| Tooling       | PostCSS, Autoprefixer   |
---

## 📸 UI Preview

### Home Page
![Home Page](./assets/home_page.png)

### Add Monthly Task
![Add Monthly Task](./assets/home_page_form.png)

### Add Daily Task
![Add Daily Task](./assets/daily_task_form.png)

### Daily Task Page
![Daily Task Page](./assets/daily_task_page.png)

### Monthly Task Page
![Monthly Task Page](./assets/monthly_task_page.png)

# 📦 Installation & Local Setup

Follow these steps to run the project locally.

### 1️⃣ Clone the repository

```bash
git clone https://github.com/<your-username>/todolist.git
```

### 2️⃣ Navigate to the project directory

```bash
cd todolist
```

### 3️⃣ Install dependencies

```bash
npm install
```

### 4️⃣ Run the development server

```bash
npm run dev
```

Now open:

```
http://localhost:3000
```

---

# � Environment Variables

This project uses environment variables to configure the MongoDB connection.

Create a `.env.local` file in the project root with the following value:

```bash
# -----------------------------
# 🔥 Firebase (Frontend - Public)
# -----------------------------
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id


# -----------------------------
# 🔥 Firebase Admin (Backend - Secret)
# -----------------------------
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_CLIENT_EMAIL=your_client_email

# IMPORTANT: keep this in ONE LINE and wrap in quotes
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYOUR_KEY_HERE\n-----END PRIVATE KEY-----\n"


# -----------------------------
# 🍃 MongoDB
# -----------------------------
MONGODB_URI=your_mongo_uri
```

Make sure this file is not committed to version control. Next.js automatically loads `.env.local` during development.

---

# API reference

Browse the [OpenAPI specification](docs/openapi.yaml) in Swagger UI with Docker.
From the repository root, run the following command and open
[http://localhost:8080](http://localhost:8080). You can read the examples without
starting Next.js or configuring Firebase and MongoDB. Press Ctrl+C to stop the viewer.

```sh
docker run --rm -p 127.0.0.1:8080:8080 \
  -v "$PWD/docs:/docs:ro" \
  -e SWAGGER_JSON=/docs/openapi.yaml \
  -e SUPPORTED_SUBMIT_METHODS='[]' \
  swaggerapi/swagger-ui
```

The viewer is read-only. For local requests, start the configured app with
`npm run dev` and send `Authorization: Bearer <Firebase ID token>` to the app on port 3000.

| Method and path | Example usage |
| --- | --- |
| `POST /api/auth` | Verify an ID token after Firebase sign-in. No request body is needed. |
| `POST /api/tasks` | Send `{"title":"Buy milk"}` as JSON. The saved document includes `_id`. |
| `GET /api/tasks` | List your tasks. Each item includes `id`, `title` and `completed`. |

Firebase handles sign-in in the client. The current route handlers do not expose
`POST /api/auth/login` or `PATCH /api/tasks/{id}`.

---

# 📁 Project Scripts

| Command         | Purpose                  |
|-----------------|--------------------------|
| `npm run dev`   | Runs development server  |
| `npm run build` | Builds production bundle |
| `npm start`     | Runs production build    |
| `npm run lint`  | Runs ESLint checks       |

---

# 🤝 Contributing Guidelines

This project welcomes contributions from developers of **all experience levels**.
However, contributions must follow **clear standards to maintain project quality**.

Please read these rules carefully before submitting a pull request.

---

# 📌 Contribution Rules

## 1️⃣ UI Changes

If your contribution modifies the **user interface**, you must:

• Include **before and after screenshots** in the Pull Request <br/>
• Explain **what UI component was modified** <br/>
• Describe **why the change improves the UI** <br/>

Example:

```
Feature: Improved Task Card Layout

Changes:
- Added hover animation
- Improved checkbox styling
- Updated spacing for readability

Impact:
Better visual hierarchy and improved interaction feedback
```

---

## 2️⃣ Backend or Logic Changes

If your contribution modifies **logic, state management, or APIs**, you must:

• Clearly explain **what was changed** <br/>
• Provide **usage examples** <br/>
• Describe the **impact on application behavior** <br/>

Example:

```
Feature: Optimized Task Completion Logic

Changes:
- Updated reducer logic for task state updates
- Reduced unnecessary re-renders

Example Usage:
dispatch({
  type: "TASK_COMPLETED",
  payload: { month: 2, index: 4 }
})

Impact:
Improves state update performance and prevents UI flickering
```

---

## 3️⃣ Code Quality Standards

All contributions must follow these rules:

✔ Use **clean and readable code** <br/>
✔ Follow **existing project structure** <br/>
✔ Avoid unnecessary dependencies <br/>
✔ Write meaningful commit messages <br/>
✔ Test your changes before submitting a PR <br/>

Pull requests that do not follow these guidelines may be rejected.

---

# 🔄 Contribution Workflow

Follow this workflow when contributing.

---

## Step 1 — Fork the Repository

Click the **Fork** button at the top right of the repository page.

This creates your own copy of the project.

---

## Step 2 — Clone Your Fork

```bash
git clone https://github.com/<your-username>/todolist.git
```

---

## Step 3 — Create a New Branch

Never work directly on `main`.

```bash
git checkout -b feature/your-feature-name
```

Example:

```
feature/improve-checkbox-ui
```

---

## Step 4 — Make Your Changes

Update the code, test your changes locally, and ensure everything works.

---

## Step 5 — Commit Your Changes

```bash
git add .
git commit -m "feat: improved checkbox UI with animations"
```

---

## Step 6 — Push to Your Fork

```bash
git push origin feature/your-feature-name
```

---

## Step 7 — Create a Pull Request

Go to your fork on GitHub and click:

```
New Pull Request
```

Provide:

• A **clear description** of your changes <br/>
• **Screenshots (if UI updates)** <br/>
• **Examples (if backend updates)** <br/>

---

# 🧠 Good First Contributions

If you are new to open source, you can start with:

• UI improvements <br/>
• Accessibility improvements <br/>
• Performance optimizations <br/>
• Code refactoring <br/>
• New task management features <br/>

---

# 🌍 Open Source Mission

This project is **open for contributions** from developers who want to learn, build, and collaborate.

Whether you are a beginner exploring open source or an experienced developer improving the architecture, your contributions are welcome.

---

# ⭐ Support the Project

If you found this project helpful:

**Don't just fork — star too ⭐**

It helps the project grow and reach more developers.

---

# 🚀 Final Note

This project is **completely free for newcomers** to explore the codebase, understand how things work, and build something crazy together.

Let’s learn, collaborate, and ship great software.

Happy coding 👨‍💻
