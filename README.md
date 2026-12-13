# 🌍 Global Income Inequality Analysis

> An interactive web platform that turns scattered global income-distribution data into clear dashboards, country comparisons, and policy insights — built for economists, researchers, policymakers, and curious citizens.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [The Problem](#-the-problem)
3. [The Solution](#-the-solution)
4. [Key Features](#-key-features)
5. [Application Map](#-application-map)
6. [Tech Stack](#-tech-stack)
7. [Project Structure](#-project-structure)
8. [Getting Started](#-getting-started)
9. [Available Scripts](#-available-scripts)
10. [Research Reports](#-research-reports)
11. [Screenshots](#-screenshots)
12. [Challenges & Learnings](#-challenges--learnings)
13. [Future Scope](#-future-scope)


---

## 📌 Overview

**Global Income Inequality Analysis** is a data-visualization web application that lets users explore how income and wealth are distributed across countries and regions, and how that has changed over time.

The project started as a Power BI–based initiative to collect, clean, and structure global income-distribution data. It was then extended into a full web application with authentication, multiple dashboards, interactive world maps, country-level profiles, side-by-side comparisons, and "what-if" policy tools — so that the insights are accessible to anyone through a browser, not only to analysts with BI software.

---

## ❗ The Problem

Income inequality is one of the most discussed economic issues in the world, but understanding it in practice is hard:

- **Data is fragmented.** Gini indices, income shares, and regional statistics are spread across many sources, in different formats and time ranges.
- **Raw tables don't tell a story.** A spreadsheet of Gini values for 150+ countries makes it nearly impossible to spot regional patterns or long-term trends.
- **Comparison is manual and slow.** Researchers and students often have to clean and merge datasets by hand before they can even compare two countries.
- **Insights don't reach decision-makers.** Policymakers and the general public rarely have the tools to ask "what would happen if…?" or to see which factors drive inequality in a given country.

---

## 💡 The Solution

This platform brings the data, the visuals, and the analysis into one place:

| Problem | How this project addresses it |
|---|---|
| Fragmented data | Structured, cleaned dataset served through a single app, plus an **Upload & Merge** tool to bring your own data |
| Hard-to-read tables | **Interactive global heatmap**, trend charts, and dashboards that make patterns visible instantly |
| Slow manual comparison | Dedicated **Compare Countries** module with metric, timeline, and summary views |
| No decision support | **Insights** module: mobility timeline, opportunity calculator, policy-impact simulator, and factor breakdown |
| Limited access | Browser-based, responsive UI with light/dark theme — no BI software needed |

---

## ✨ Key Features

### 📊 Dashboards
Three dedicated dashboards (Dashboard 1–3) presenting Gini index trends, income-distribution patterns, and global inequality indicators.

### 🔎 Data Explorer
- **Overview** – high-level summary of the dataset
- **Global Heatmap** – world map colored by inequality level (built with D3 geo + TopoJSON)
- **Trend over Time** – how a metric evolves across years
- **Variable Correlations** – relationships between inequality and other economic variables
- **Upload & Merge** – upload your own CSV and merge it with the platform's data (CSV parsing via PapaParse)

### 🏳️ Country Profile
- **Country Overview** – key indicators for a selected country
- **Regional Comparison** – how a country stands against its region
- **Country Trends** – historical trajectory
- **Policy Insights** – policy-oriented takeaways

### ⚖️ Compare Countries
- **Compare Metrics** – side-by-side metric comparison
- **Multi-Timeline** – overlay several countries' trends on one chart
- **Metric Summary** – condensed comparison summary

### 🧠 Insights & Simulators
- **Mobility Timeline** – economic mobility over time
- **Opportunity Calculator** – interactive estimate of opportunity based on inputs
- **Policy Impact Simulator** – explore the possible effect of policy choices
- **Factor Breakdown** – which factors contribute to inequality

### 📚 Research Hub
Datasets, case studies, publications, and a data dictionary — so users can trace where numbers come from and what each variable means.

### 🧩 Platform Features
- 🔐 **Authentication** – signup/login with protected routes
- 🤖 **Chatbot widget** – available on every page
- 💬 **Feedback widget** – collect user feedback in-app
- 🌗 **Light/Dark theme** support
- 📄 **Export to PDF** (jsPDF + html2canvas)
- 🛠️ **Admin page** and **Timeline** page
- 📱 Responsive layout built with Tailwind CSS and shadcn/ui

---

## 🗺️ Application Map

| Section | Route |
|---|---|
| Landing / Login / Signup | `/`, `/login`, `/signup` |
| Home, Contact, Timeline, Admin | `/home`, `/contact`, `/timeline`, `/admin` |
| Dashboards | `/dashboard1`, `/dashboard2`, `/dashboard3` |
| Data Explorer | `/data-explorer/overview`, `/global-heatmap`, `/trend-time`, `/correlations`, `/upload-merge` |
| Country Profile | `/country-profile/overview`, `/regional-comparison`, `/country-trends`, `/policy-insights` |
| Compare Countries | `/compare-countries/metrics`, `/multi-timeline`, `/summary` |
| Insights | `/insights/mobility-timeline`, `/opportunity-calculator`, `/policy-impact`, `/factor-breakdown` |
| Research | `/research/datasets`, `/case-studies`, `/publications`, `/data-dictionary` |

All pages except the landing, login, and signup pages are wrapped in a `ProtectedRoute`.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Framework** | React 18, TypeScript, Vite 5 (SWC) |
| **Styling / UI** | Tailwind CSS, shadcn/ui, Radix UI, Lucide icons, Framer Motion |
| **Routing & State** | React Router v6, TanStack React Query, React Hook Form + Zod |
| **Charts & Maps** | Recharts, D3 (d3-geo, d3-scale, d3-scale-chromatic), react-simple-maps, TopoJSON |
| **Data Handling** | PapaParse (CSV), Axios |
| **Export** | jsPDF, html2canvas |
| **Tooling** | ESLint, PostCSS, Autoprefixer |
| **Original analysis** | Power BI (data preparation & dashboard design) |

---

## 📂 Project Structure

```
global-income-inequality-analysis/
├── public/                         # Static assets
├── src/
│   ├── components/                 # Reusable UI (ProtectedRoute, ThemeProvider, Chatbot, FeedbackWidget, ui/*)
│   ├── pages/
│   │   ├── Landing, Login, Signup, Home, Contact, Timeline, Admin, NotFound
│   │   ├── Dashboard1Enhanced, Dashboard2Enhanced, Dashboard3Enhanced
│   │   ├── Data_explorer/          # Overview, GlobalHeatmap, TrendTime, VariableCorrelations, UploadMerge
│   │   ├── Country_profile/        # CountryOverview, RegionalComparison, CountryTrends, PolicyInsights
│   │   ├── Compare_countries/      # CompareMetrics, MultiTimeline, MetricSummary
│   │   ├── Insights/               # MobilityTimeline, OpportunityCalculator, PolicyImpactSimulator, FactorBreakdown
│   │   └── Research/               # Datasets, CaseStudies, Publications, DataDictionary
│   ├── App.tsx                     # Route configuration & global providers
│   ├── main.tsx                    # App entry point
│   └── index.css                   # Design tokens (HSL) & Tailwind layers
├── world-110m.json                 # TopoJSON world map used by the heatmap
├── global_inequality_report.pdf    # Research brief
├── wealth_distribution_tax_policy.pdf
├── economic_mobility_barriers.pdf
├── tailwind.config.ts
├── vite.config.ts                  # Dev server on port 8080, "@" alias → src
├── package.json
└── LICENSE
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** v18 or higher
- **npm** (or Bun)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/global-income-inequality-analysis.git

# 2. Move into the project
cd global-income-inequality-analysis

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

The app will be available at **http://localhost:8080**.

Open `http://localhost:8080/signup` to create an account, then log in to access the dashboards.

### Production build

```bash
npm run build
npm run preview
```

---

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite dev server (port 8080) |
| `npm run build` | Create an optimized production build |
| `npm run build:dev` | Build in development mode |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint on the project |

---

## 📄 Research Reports

The repository includes three short research briefs that provide context for the analysis:

| Report | Key takeaways |
|---|---|
| **Global Inequality: Trends and Patterns (2024)** | Inequality has decreased slightly since 2005, but wealth concentration among the top 10% continues to grow; low-income regions show minimal upward mobility. |
| **Wealth Distribution & Tax Policy Effectiveness** | Wealth inequality keeps rising globally; progressive tax systems help stabilize middle-class growth; capital-gains reform strongly influences distribution. |
| **Economic Mobility Barriers in Developing Nations** | Education inequality is the strongest predictor of poverty; informal job markets block stable income growth; policy reforms can significantly improve mobility. |

---

## 🧗 Challenges & Learnings

- **Structuring messy global data** so that countries, years, and indicators line up consistently across dashboards.
- **Rendering an interactive world map** with TopoJSON and D3 while keeping zoom/pan smooth.
- **Designing a large multi-module app** (30+ routes) with a consistent design system and protected navigation.
- **Turning analysis into decision tools** — moving from static charts to simulators and calculators.

---

## 🔮 Future Scope

- Connect to live APIs (World Bank, OECD, UNU-WIDER) for automatically refreshed data
- Move authentication to a secure backend with a database
- Add forecasting models for inequality trends
- Multi-language support
- Deploy publicly (Vercel / Netlify) with a live demo link
- Unit and end-to-end tests (Vitest, Playwright)




Whole  WEBAPP Code Files drivelink Click Here:
https://drive.google.com/drive/folders/1_9McKAv3u2vZU7henoYXud78c6mfId5H?usp=drive_link


To see the web App use this local address
http://localhost:8080/signup
