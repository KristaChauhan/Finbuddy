# FinBuddy Dashboard Web App

**FinBuddy** is a modern, interactive financial dashboard web application built with **React**, **Tailwind CSS**, and **Vite**.  
It helps users **track expenses, visualize spending insights, monitor goals, and manage rewards** with a clean and responsive interface.

---

## Features

- **Expense Tracking** – Add, edit, and categorize your expenses using intuitive forms.  
- **Rewards Center** – Monitor rewards earned through various activities.  
- **Interactive Charts** – Visualize data with multiple chart types: Area, Bubble, Bar, Line, Radar, Pie, Gauge, and TreeMap.  
- **Goal Tracking** – Set and track financial goals over time.  
- **Spending Insights** – Analyze spending patterns with insights and summaries.  
- **User Setup** – Personalized dashboard setup for individual users.  
- **WhatsApp Connect** – Quick integration for notifications and sharing.  

---

## Technologies Used

- **Frontend:** React (JSX components), Tailwind CSS  
- **Build Tool:** Vite  
- **Styling:** Tailwind + PostCSS  
- **Charts:** Custom chart components (Area, Bubble, Bar, Line, Radar, Pie, TreeMap, Gauge)  
- **JavaScript Modules:** ES6 modules for structured code  
- **Linting & Configs:** ESLint, Tailwind, PostCSS  

---

## Folder Structure

/FinBuddy
├─ /workspace/dashboard
│ ├─ index.html
│ ├─ tailwind.config.js
│ ├─ vite.config.js
│ ├─ postcss.config.js
│ ├─ package.json
│ ├─ todo.md
│ ├─ README.md
│ └─ /src
│ ├─ index.css
│ ├─ main.jsx
│ ├─ App.jsx
│ ├─ /components
│ │ ├─ Header.jsx
│ │ ├─ Sidebar.jsx
│ │ ├─ Dashboard.jsx
│ │ ├─ ExpenseForm.jsx
│ │ ├─ RewardsCenter.jsx
│ │ ├─ SpendingInsights.jsx
│ │ ├─ GoalTracker.jsx
│ │ ├─ StatsCard.jsx
│ │ ├─ UserSetup.jsx
│ │ ├─ WhatsAppConnect.jsx
│ │ └─ /charts
│ │ ├─ AreaChart.jsx
│ │ ├─ BubbleChart.jsx
│ │ ├─ BarChart.jsx
│ │ ├─ LineChart.jsx
│ │ ├─ RadarChart.jsx
│ │ ├─ PieChart.jsx
│ │ ├─ GaugeChart.jsx
│ │ └─ TreeMap.jsx
│ └─ /data
│ ├─ rewardsData.js
│ ├─ finbuddyData.js
│ └─ mockData.js
├─ /build
│ ├─ /v1
│ │ ├─ index.html
│ │ └─ /assets
│ │ ├─ index-C27Qz7UY.js
│ │ └─ index-CGSvvGk6.css
│ └─ /original
│ ├─ index.html
│ └─ /assets
│ ├─ index-DQu6yWWc.js
│ └─ index-CGSvvGk6.css
└─ /cover
├─ 60415d6bceb34f38815e7771c692ce73.jpg
└─ d08e76f75057485392018c002d81394d.jpg

## How to Run Locally

To run the FinBuddy Dashboard on your local machine, follow these steps:

1. **Clone the repository**:

```bash
git clone https://github.com/your-username/FinBuddy.git
Navigate to the dashboard folder:
cd FinBuddy/workspace/dashboard
Install dependencies:
npm install
# or if you are using pnpm
pnpm install
Start the development server:
npm run dev
# or
pnpm dev
Open your browser at the URL shown in the terminal (usually http://localhost:5173) to view and interact with the dashboard.
