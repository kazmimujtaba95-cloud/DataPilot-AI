<div align="center">

# 🧭 DataPilot AI
### **Analyze Smarter. Decide Faster.**

An all-in-one, AI-powered data analytics and autonomous data science platform built with **Python**, **Streamlit**, **Plotly**, and **Groq LLMs** that turns raw CSV and Excel spreadsheets into clean insights, interactive visualizations, voice-driven charts, and verified executive reports.

[![Live Demo](https://img.shields.io/badge/🚀_Launch_Live_App-Streamlit_Cloud-FF4B4B?style=for-the-badge)](YOUR_STREAMLIT_APP_URL)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)
[![Groq](https://img.shields.io/badge/Groq-LLM_&_Whisper-F55036?style=for-the-badge)](https://groq.com)

---

### 🌐 **[Click Here to Try DataPilot AI Live](YOUR_STREAMLIT_APP_URL)**

*(Note: Application source code is maintained in a private repository. This public repository serves as the official documentation, feature breakdown, and live website portal for DataPilot AI.)*

</div>

---

## 🖼️ Application Prototype & Interface Showcase

> **Owner Tip:** Once you upload screenshots of your live app to this public repository, replace the placeholder URLs (`https://placehold.co...`) with your actual image filenames (e.g., `overview.png`).

| **1. Workspace Overview & Data Health** | **2. AI & Manual Visualization Studio** |
| :---: | :---: |
| ![Overview Dashboard](https://placehold.co/600x360/0d1526/a5b4fc?text=DataPilot+AI+-+Overview+%26+Health+Score) | ![Visualization Studio](https://placehold.co/600x360/0d1526/22d3ee?text=AI+%26+Manual+Chart+Builder) |
| *Instant KPI metrics, automated data health scoring (0–100), and key statistical takeaways.* | *Describe any chart in plain English or build custom Bar, Scatter, Pie, Donut, Line, and Treemap plots.* |

| **3. Autonomous Data Scientist** | **4. Multi-Agent Intelligence Team** |
| :---: | :---: |
| ![Autonomous Data Scientist](https://placehold.co/600x360/0d1526/34d399?text=Autonomous+Data+Scientist+Engine) | ![Multi-Agent Intelligence](https://placehold.co/600x360/0d1526/f0abfc?text=Multi-Agent+Intelligence+System) |
| *Self-directed AI planning, local tool execution, anomaly detection, and Markdown executive reporting.* | *Customizable team of specialist AI agents verified by a Critic Agent and synthesized by a Chief Analyst.* |

---

## 📖 Complete Feature-by-Feature Guide

DataPilot AI is organized into **Access & Security**, **5 Workspace Modules**, and **3 AI Studio Engines**. Below is a detailed explanation of every feature built into the platform.

---

### 🔐 1. Authentication, Guest Mode & Theme Engine
* **Instant Guest Demo Mode:** Visitors can immediately explore the **Overview** and **Summary** workspaces without creating an account using a preloaded 360-row retail sales dataset (*Electronics, Clothing, Home, and Food* across *North, South, East, and West* regions).
* **Secure User Accounts (`SQLite3` + `scrypt`):** Full workspace access unlocks after signing up or signing in. Passwords are never stored in plain text—each password is salted with a 16-byte cryptographic random salt (`secrets.token_bytes`) and hashed using `hashlib.scrypt` ($N=2^{14}, r=8, p=1$) with constant-time verification (`hmac.compare_digest`). Includes brute-force protection (60-second lockout after 5 failed sign-in attempts) and self-service account/password updates.
* **Multi-Format File Ingestion:** Authenticated users can upload `.csv`, `.xlsx`, and `.xls` files directly from the sidebar. The ingestion engine automatically handles character encoding issues by falling back from `UTF-8` to `Latin-1` when reading legacy CSV files.
* **Adaptive Dark & Bright Theme System:** Switch between a deep-space **Dark** interface and a crisp **Bright** interface from the sidebar. Both the custom CSS design system and every Plotly chart template dynamically adapt to the chosen theme.

---

### 🏠 2. Workspace: Overview
The command center for any newly loaded dataset:
* **Headline KPI Cards:** Displays total **Rows**, **Columns**, **Missing Cells**, and **Duplicate Rows** at a glance.
* **Automated Data Health Score (0–100):** Calculates a real-time health percentage based on the ratio of missing cells and duplicate rows across the dataset, rendered on a visual progress bar.
* **Automated Key Insights:** Extracts the top 3 numeric columns (reporting mean, median, min, and max) and top 2 categorical columns (identifying dominant categories and row counts) alongside total memory footprint in megabytes.
* **Quick Distribution Chart:** Automatically plots a bar chart of the primary categorical column (or a histogram if only numeric columns exist).

---

### 📊 3. Workspace: Visualization Studio
A dual-mode charting studio powered by **Plotly Express**:
* **✨ AI Chart Builder (Natural Language to Chart):**
  * Describe the chart you want in plain English (e.g., *"Show monthly revenue as a line chart"* or *"Show the top 5 categories by revenue"*).
  * **Zero-Code-Execution Safety:** Instead of letting the LLM write raw Python code, Groq (`openai/gpt-oss-120b`) outputs a strict JSON chart specification (`chart_type`, `x`, `y`, `aggregation`, `color`, `top_n`, `time_group`). Local Pandas validates every column name and runs the grouping before Plotly renders the figure.
  * Supports **Bar, Line, Scatter, Pie, Histogram, Box, and Area** charts, automatic time bucketing (*day, week, month, quarter, year*), and one-click **Standalone HTML Download** (`datapilot_ai_chart.html`).
* **🎨 Manual Chart Builder:**
  * Hands-on controls to pick **Bar, Pie, Donut, Histogram, Scatter, Line, or Treemap** charts.
  * Configure X/Category axes, Y/Value metrics (or record counts), color grouping dimensions, and a row-limit slider (`10` to `2,000` rows) for responsive exploration.

---

### 📝 4. Workspace: Summary
Provides clean, tabular statistical overviews ready for quick reporting:
* **Automated Narrative Bullets:** Highlights dataset dimensions, completeness, and central tendencies.
* **Numeric Summary Table:** Transposed descriptive statistics (`count`, `mean`, `std`, `min`, `25%`, `50%`, `75%`, `max`) across all numeric columns.
* **Categorical Summary Table:** Lists every text/categorical column alongside its **Unique Values**, **Most Common Value**, and **Frequency Count**.
* **One-Click Export:** Authenticated users can download the full summary table as a UTF-8 CSV (`datapilot_summary.csv`).

---

### 📈 5. Workspace: Statistics
Deep-dive structural and mathematical profiling:
* **Column Profile Table:** Inspects every column's exact Pandas data type (`dtype`), non-null count, missing cell count, **Missing %**, and unique cardinality.
* **Full Descriptive Matrix:** Combines numeric and categorical statistics into a single unified table.
* **Interactive Correlation Heatmap:** When two or more numeric columns are present, computes a **Pearson Correlation Matrix** (`-1.0` to `+1.0`) rendered as an annotated `RdBu_r` diverging heatmap.

---

### 🧮 6. Workspace: Data Explorer
An interactive spreadsheet viewer and no-code data cleaning pipeline:
* **Missing Value Handling:** Choose to keep missing values as-is, drop rows containing nulls, or automatically impute missing values (**column mean** for numeric fields and **most frequent mode** for text/categorical fields).
* **Deduplication:** Detect and remove exact duplicate rows in one click.
* **Safe Column Renaming:** Rename any column with built-in collision checks so existing column names cannot be accidentally overwritten.
* **Sample Value Inspector & Full Data Grid:** Preview sample values per column and browse the full dataset in a scrollable grid.
* **Dual-Format Export:** Download the cleaned dataset as either **CSV** (`datapilot_cleaned_data.csv`) or native **Excel** (`datapilot_cleaned_data.xlsx` via `openpyxl`).

---

### 💬 7. AI Studio: AI Agent & Voice Assistant
A conversational data analyst with both text and hands-free voice interfaces:
* **Privacy-Preserving Dataset Q&A:** When you ask a question, DataPilot computes a compact local statistical profile (row/column counts, data types, summary statistics, and top 5 values for up to 12 categorical columns) and sends only that compact summary to Groq. Your raw spreadsheet rows are never uploaded to the LLM.
* **Conversation Controls:** Includes one-click starter question pills, answer regeneration, conversation clearing, and full chat transcript export (`datapilot_conversation.txt`).
* **🎙️ Hands-Free Voice Assistant:**
  * Record spoken questions or visualization commands directly in the browser.
  * **Speech-to-Text (`Groq Whisper`):** Transcribes your audio using `whisper-large-v3-turbo` with SHA-256 audio deduplication to prevent repeat processing.
  * **Smart Intent Routing:** Automatically detects whether your voice command is a data question or a chart request (e.g., *"Create a chart of profit by category"*), rendering the Plotly chart right inside the voice panel.
  * **Spoken Audio Replies (`gTTS`):** Converts the AI's written response into an inline playable **MP3 audio player**.

---

### 🧠 8. AI Studio: Autonomous Data Scientist
An end-to-end, self-directed investigation engine that plans, executes, visualizes, and writes executive reports automatically:
* **Dynamic AI Planning:** Given a mission (e.g., *Full Analysis*, *Data Quality Audit*, *Outliers & Anomalies*, *Relationships*, or *Time Trends*), the AI selects and orders a custom pipeline from **7 approved local Python tools**:
  1. `profile` — Schema, dimensions, and memory usage.
  2. `quality` — Missing values, duplicates, and constant (zero-variance) columns.
  3. `numeric_analysis` — Mean, median, standard deviation, quartiles (`Q1`/`Q3`), min/max, and **skewness**.
  4. `categorical_analysis` — Cardinality and top-10 frequency distributions.
  5. `correlations` — Ranked Pearson correlation pairs classified as *Strong* (>= 0.7), *Moderate* (>= 0.4), or *Weak*.
  6. `anomalies` — Interquartile Range (**IQR**, 1.5 x IQR) outlier detection with exact lower/upper bounds, outlier percentages, and sample row indices.
  7. `time_trends` — Automatic date-column detection with monthly record counts and monthly numeric totals.
* **Dataset Fingerprinting:** Generates a `SHA-256` hash of your dataset so the app automatically warns you if the underlying data changes after an analysis was run.
* **3-Tab Output Dashboard:** View the **Executive Report** (downloadable as `.md`), **AI Visualizations** (distribution, top categories, correlation heatmap, and monthly trend lines), and raw **Technical Findings** JSON—complete with a deterministic local fallback report if the API is offline.

---

### 🤝 9. AI Studio: Multi-Agent Intelligence System
A collaborative squad of specialized AI analysts that investigate your dataset from distinct angles and verify each other's work:
* **Agent Control Center:** Toggle individual specialists on or off, or build **up to 10 Custom Domain Agents** (with custom names and investigation instructions) tailored to your industry.
* **5 Built-In Specialist Agents:**
  * **🤖 Data Analyst:** Examines dataset structure, data types, numerical summaries, and dominant patterns.
  * **🤖 Data Quality Agent:** Audits missing cells, duplicates, constant columns, and data reliability risks.
  * **🤖 Statistical Agent:** Evaluates distributions and correlations while enforcing statistical rigor (never confusing correlation with causation).
  * **🤖 Visualization Agent:** Recommends the most effective chart types for your specific columns and mission.
  * **🤖 Business Intelligence Agent:** Translates verified numbers into actionable business opportunities and strategic next steps.
* **🛡️ Critic & Verification Agent:** Independently reviews every specialist's report against the locally calculated factual evidence to catch unsupported numbers, contradictions, or missing caveats.
* **👑 Chief Intelligence Agent:** Synthesizes all verified specialist findings and critic corrections into a cohesive, executive-ready Markdown report (*Executive Summary, Important Discoveries, Data Quality, Statistical Findings, Business Implications, Recommended Actions, and Limitations*).

---

## 🏗️ Safe-by-Design Architecture

DataPilot AI separates **AI Reasoning** from **Data Computation**. The LLM never executes arbitrary Python code against your file and never receives your full raw spreadsheet.

```text
┌───────────────────────────┐      ┌────────────────────────────────────────┐
│   User Spreadsheet        │      │   Local Python & Pandas Engine         │
│   (.CSV / .XLSX / Demo)   │─────▶│   • Schema & Data Health Profiling     │
└───────────────────────────┘      │   • IQR Outlier & Correlation Math     │
                                   │   • Deterministic Grouping & Charts    │
                                   └───────────────────┬────────────────────┘
                                                       │ Compact JSON Evidence
                                                       ▼
┌───────────────────────────┐      ┌────────────────────────────────────────┐
│   Interactive Output      │      │   Groq AI Inference Layer              │
│   • Plotly Dashboards     │◀─────│   • Validated JSON Chart Specs         │
│   • Executive .MD Reports │      │   • Multi-Agent & Critic Synthesis     │
│   • MP3 Voice Responses   │      │   • Whisper Speech-to-Text             │
└───────────────────────────┘      └────────────────────────────────────────┘
```

---

## 🚀 End-to-End Workflow Examples

### Workflow 1: From Messy Spreadsheet to Executive Briefing (5 Minutes)
1. **Sign In & Upload:** Log into your workspace and upload your quarterly sales `.xlsx` file via the sidebar.
2. **Audit & Clean:** Check the **Overview** page to view your Data Health Score. Open **Data Explorer**, fill missing numeric values with column means, remove duplicate rows, and download the cleaned file.
3. **Launch Multi-Agent Investigation:** Navigate to **Multi-Agent Intelligence**, enable the *Data Analyst*, *Statistical Agent*, and *Business Intelligence Agent* (plus a custom *Pricing Strategy Agent*), and launch the **"Business opportunities"** mission.
4. **Verify & Export:** Inspect the **Verification** tab to review the Critic Agent's audit, then download the final briefing as `datapilot_multi_agent_report.md`.

### Workflow 2: Voice-Activated Chart Generation
1. Open the **AI Agent** page and click the microphone button in the **Voice Assistant** panel.
2. Say aloud: *"Create a bar chart showing total profit by region"*.
3. Click **Process voice command**:
   * **Groq Whisper** transcribes your audio.
   * The chart planner maps `"profit"` and `"region"` to your exact dataset columns.
   * **Plotly** renders the interactive bar chart on screen while **gTTS** reads the summary aloud in MP3 audio.

### Workflow 3: Instant Guest Exploration (No Sign-Up Required)
1. Visit the **[Live Website](YOUR_STREAMLIT_APP_URL)**.
2. Explore the preloaded **Demo sales dataset** (360 rows across *Electronics, Clothing, Home,* and *Food*) across the **Overview** and **Summary** dashboards immediately.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & UI** | Streamlit, Custom CSS Design System (Adaptive Dark & Bright Themes) |
| **Data & Math Engine** | Python, Pandas, NumPy, OpenPyXL |
| **Visualizations** | Plotly Express (Interactive Web & Standalone HTML Charts) |
| **AI & Voice Models** | Groq API (`openai/gpt-oss-120b`), Groq Whisper (`whisper-large-v3-turbo`), gTTS |
| **Authentication & Storage** | SQLite3, `hashlib.scrypt` + `hmac` constant-time verification |

---

<div align="center">

### Ready to explore your data?
**[🌐 Launch DataPilot AI Now](YOUR_STREAMLIT_APP_URL)**

*Built by kazmimujtaba95-cloud*

</div>
