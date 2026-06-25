# ⚡ SuperApp

A modern, personalized Super App built with **Next.js 14**, **TypeScript**, **Zustand**, and **Tailwind CSS**. The application combines authentication, personalized onboarding, weather updates, movie recommendations, news, notes, and productivity tools into a single dashboard.

---

## 🚀 Features

### 🔐 Authentication
- User registration form
- Live form validation
- Username, email, mobile, and name validation

### 🎯 Personalized Onboarding
- Category selection
- Minimum 3 categories required
- User preferences saved locally

### 📊 Dashboard
- User profile widget
- Live weather updates
- Countdown timer & stopwatch
- Auto-rotating news feed
- Persistent notes

### 🎬 Movie Explorer
- Genre-based movie recommendations
- Search functionality
- Movie details modal
- Responsive movie cards

---

## 🛠 Tech Stack

- **Framework:** Next.js 14
- **Language:** TypeScript
- **State Management:** Zustand
- **Styling:** Tailwind CSS
- **APIs:**
  - OpenWeatherMap API
  - NewsAPI
  - OMDb API

---

## 📂 Project Structure

```text
super-app/
│
├── src/
│   ├── app/
│   ├── components/
│   ├── lib/
│   ├── store/
│   └── styles/
│
├── public/
├── package.json
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/your-username/super-app.git
```

### Navigate into the project

```bash
cd super-app
```

### Install dependencies

```bash
npm install
```

### Create environment variables

Create a `.env.local` file and add:

```env
OPENWEATHER_API_KEY=your_key
NEWS_API_KEY=your_key
OMDB_API_KEY=your_key
```

### Start the development server

```bash
npm run dev
```

Open:

```
http://localhost:3000
```

---

## 📦 Build for Production

```bash
npm run build
npm start
```

---

## ✨ Highlights

- Responsive UI
- TypeScript support
- Zustand persistent state
- Tailwind CSS styling
- API fallback support
- Reusable components
- Clean project structure

---

## 📸 Screenshots

Add screenshots of:

- Authentication Page
- Category Selection
- Dashboard
- Movie Section

---

## 🌐 Deployment

Deploy easily on **Vercel**:

1. Push the project to GitHub
2. Import the repository into Vercel
3. Add environment variables
4. Deploy

---

## 👨‍💻 Author

**Shiva Prasad Chinthoju**

GitHub: https://github.com/your-username

LinkedIn: https://linkedin.com/in/your-linkedin

---

## 📄 License

This project is licensed under the MIT License.
