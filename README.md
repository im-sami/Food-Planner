# FoodPlanner — Recipe & Meal Planning Platform

A full-stack MERN recipe management, weekly meal planning, and automated shopping-list platform with JWT authentication, public/private cookbook sharing, ratings, Docker packaging, and Kubernetes (Minikube) manifests.

![React 18](https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite)
![Node.js + Express](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb)
![Docker](https://img.shields.io/badge/Docker-Nginx-2496ED?style=flat-square&logo=docker)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Minikube-326CE5?style=flat-square&logo=kubernetes)

---

## Preview

<p align="center">
  <img src="screenshots/home-page.png" alt="FoodPlanner Home Page" width="100%" />
</p>

<table>
  <tr>
    <td width="50%">
      <img src="screenshots/meal-planner.png" alt="Weekly Meal Planner" width="100%" />
      <p align="center"><sub><b>Weekly Meal Planner</b> — Schedule breakfasts, lunches, and dinners across the week.</sub></p>
    </td>
    <td width="50%">
      <img src="screenshots/shopping-list.png" alt="Automated Shopping List" width="100%" />
      <p align="center"><sub><b>Automated Shopping List</b> — Generate and export ingredient lists from planned meals.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="screenshots/recipe-detail.png" alt="Recipe Detail & Reviews" width="100%" />
      <p align="center"><sub><b>Recipe Detail</b> — Ingredients, step-by-step instructions, ratings, and comments.</sub></p>
    </td>
    <td width="50%">
      <img src="screenshots/my-cookbook.png" alt="My Cookbook" width="100%" />
      <p align="center"><sub><b>My Cookbook</b> — Manage private and shared recipes with tag filters.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="screenshots/recipe-form.png" alt="Create or Edit Recipe" width="100%" />
      <p align="center"><sub><b>Recipe Builder</b> — Structured ingredients, quantities, units, and tags.</sub></p>
    </td>
    <td width="50%">
      <img src="screenshots/user-profile.png" alt="User Profile" width="100%" />
      <p align="center"><sub><b>User Profile</b> — Account overview and personal recipe stats.</sub></p>
    </td>
  </tr>
</table>

---

## Key Features

- **Recipe Management & Sharing:** Create, edit, organize, and publish recipes with structured ingredients, cooking steps, and searchable tags.
- **Interactive Weekly Meal Planner:** Schedule recipes onto a weekly calendar with drag-and-drop planning.
- **Automated Shopping List Generator:** Aggregates required ingredients and quantities from your weekly plan, with CSV export support.
- **Discovery, Ratings & Comments:** Browse community-shared recipes, filter by tags, leave star ratings, and post comments.
- **JWT Authentication:** Secure user registration, login, and protected cookbook endpoints (`app/backend`).
- **Container & Kubernetes Ready:** Includes Nginx reverse-proxy frontend image, backend Dockerfile, Minikube deployment/service YAML manifests, and GitHub Actions workflow.

---

## Local Development Setup

### Prerequisites

- **Node.js** 18+ and **npm**
- **MongoDB** running locally (or MongoDB Atlas URI)

### 1. Clone & Configure Backend

```bash
git clone https://github.com/im-sami/Food-Planner.git
cd Food-Planner/app/backend
npm install
cp .env.example .env
```

Edit `app/backend/.env` with your MongoDB URI and a strong `JWT_SECRET`, then start the API:

```bash
npm run dev
```

Backend runs at `http://localhost:5000`.

### 2. Start the Frontend

In a second terminal:

```bash
cd Food-Planner/app/frontend
npm install
npm run dev
```

Frontend runs at `http://localhost:5173`.

---

## Docker Usage

Run MongoDB, the Express backend, and the Nginx-proxied frontend containers individually:

```bash
# 1. Start MongoDB
docker run -d --name foodplanner-mongo -p 27017:27017 mongo:6

# 2. Build & run Backend (set MONGO_URI=mongodb://mongo:27017/recipe-planner in app/backend/.env)
docker build -t foodplanner-backend ./app/backend
docker run -d --name foodplanner-backend --env-file ./app/backend/.env -p 5000:5000 --link foodplanner-mongo:mongo foodplanner-backend

# 3. Build & run Frontend (Nginx serves static build and proxies /api/* to backend)
docker build -t foodplanner-frontend ./app/frontend
docker run -d --name foodplanner-frontend -p 5173:80 foodplanner-frontend
```

Open [http://localhost:5173](http://localhost:5173).

---

## Kubernetes / Minikube Deployment

Manifests are provided at the repository root (`namespace.yaml`, `deployment-*.yaml`, `service-*.yaml`):

```bash
# 1. Start Minikube and create namespace
minikube start --driver=docker
kubectl apply -f namespace.yaml

# 2. Create backend secret (copy backend-env-secret.yaml.example -> backend-env-secret.yaml with real JWT_SECRET)
cp backend-env-secret.yaml.example backend-env-secret.yaml
kubectl apply -f backend-env-secret.yaml -n food-planner

# 3. Deploy MongoDB, Backend, and Frontend in order
kubectl apply -f deployment-mongo.yaml -f service-mongo.yaml -n food-planner
kubectl wait --for=condition=ready pod -l app=mongo -n food-planner --timeout=120s

kubectl apply -f deployment-backend.yaml -f service-backend.yaml -n food-planner
kubectl wait --for=condition=ready pod -l app=recipe-planner-backend -n food-planner --timeout=120s

kubectl apply -f deployment-frontend.yaml -f service-frontend.yaml -n food-planner
minikube service recipe-planner-frontend-service -n food-planner
```

*(Note: Never commit `backend-env-secret.yaml` or `.env` — both are gitignored.)*

---

## Project Structure

```text
Food-Planner/
├── app/
│   ├── backend/                 # Express API, Mongoose schemas, JWT auth & routes
│   │   ├── .env.example
│   │   ├── Dockerfile
│   │   └── server.js
│   └── frontend/                # React + TypeScript + Vite SPA & Nginx proxy config
│       ├── Dockerfile
│       └── nginx.conf
├── deployment-*.yaml            # Kubernetes deployments (mongo, backend, frontend)
├── service-*.yaml               # Kubernetes services
├── namespace.yaml               # food-planner K8s namespace
├── backend-env-secret.yaml.example
├── screenshots/                 # Application UI screenshots
└── .github/workflows/           # Minikube CI/CD deployment workflow
```
