# My Pocket Coach

**A cross-platform mobile fitness tracker** for serious athletes who want full control over their training structure and long-term progress.

📱 **Platforms:** iOS & Android (Expo)

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/ee9fe1bf-04fa-4cfc-a82b-b4e1c47b2a3f" />

---

## ✨ Features

### Periodization
- A complete **periodization system**: create and manage plans with phases
- **Assign phases** to training programs and track progression across cycles
- Example: **Wave Periodization** in three stages (Light Phase → Medium Phase → Working Weight), each tied to a % of 1RM

### Programs & Workouts
- Full **CRUD for programs, exercises and supersets**
- Log sets with weight and reps, with a built-in **workout timer**
- **Training templates** to reuse common program structures, so a new cycle doesn't start from scratch

### Planning
- **Calendar** for planning upcoming workouts

### AI Coach
- An **AI layer** analyzes periodization data and **predicts optimal weight and rep targets** for upcoming sessions based on the user's progression curve

### Accounts
- Full **authentication flow** with **JWT-based session management**

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| **Mobile** | React Native, Expo, TypeScript |
| **Navigation** | Expo Router, React Navigation |
| **Data fetching** | TanStack Query, Axios |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **Auth** | JSON Web Token (JWT) |
| **Builds** | EAS (Expo Application Services) |

---

## 🧱 Architecture

```
React Native app (Expo + Expo Router)
        │  TanStack Query + Axios
        ▼
  REST API (Express) ──▶ MongoDB (Mongoose)
        │
        ├──▶ JWT auth & sessions
        └──▶ AI prediction layer (weight & rep targets)
```

- **TanStack Query**: server state, caching and background refetching
- **MongoDB**: users, programs, exercises, supersets, templates and periodization plans
- **AI layer**: reads periodization history and suggests targets for upcoming sessions

---

## 🚀 Getting Started

```bash
# clone the repo
git clone https://github.com/xlaoru/my-pocket-coach.git
cd my-pocket-coach

# install dependencies
npm install

# start the Expo dev server
npx expo start
```

Then open the app in **Expo Go**, or run it on an iOS simulator or Android emulator.

### Backend

```bash
[cd server && npm install && npm run dev]
```

### Environment variables

Create a `.env` file:

```env
[EXPO_PUBLIC_API_URL=...]
[MONGODB_URI=...]
[JWT_SECRET=...]
[AI_API_KEY=...]
```

---

## 👤 Author

**Illia Sokolov**, Full-Stack & Mobile Developer

[GitHub](https://github.com/xlaoru) · [LinkedIn](https://linkedin.com/in/illia-sokolov-423545248) · [sia212007@gmail.com](mailto:sia212007@gmail.com)
