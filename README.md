<div align="center">

# SUPPLY CHAIN IQ

### AI-Powered Supply Chain Risk & Decision Intelligence Platform

**Predict supplier disruptions before inventory buffers break.**

<p>
  <a href="https://sc-iq.onrender.com/"><strong>Live Demo</strong></a> ·
  <a href="https://github.com/shreepriyasayam/SC-IQ"><strong>Source Code</strong></a>
</p>

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini%20AI-8E75B2?logo=google&logoColor=white)

</div>

---

## 📌 Overview

**SUPPLY CHAIN IQ (SC-IQ)** is an integrated supply-chain risk prediction and decision intelligence platform. It brings supplier monitoring, dataset quality checks, machine-learning experimentation, risk prediction, AI-assisted investigation, financial impact analysis, scenario simulation, and reporting into one web application.

The platform is designed to help procurement, operations, and supply-chain teams identify vulnerable suppliers, understand the factors behind potential disruptions, estimate operational and financial exposure, and evaluate mitigation decisions before shortages affect business operations.

> **Core idea:** Convert supplier, delivery, inventory, and procurement data into explainable risk signals and actionable decisions.

## 🌐 Project Links

| Resource | Link |
|---|---|
| Live application | https://sc-iq.onrender.com/ |
| GitHub repository | https://github.com/shreepriyasayam/SC-IQ |

## 🖥️ Application Screenshots

The following screenshots are from the project interface.

### 1. Platform Landing Page

![SUPPLY CHAIN IQ landing page](assets/screenshots/00-platform-landing.png)

### 2. Executive Intelligence Centre

Portfolio-level overview of supplier risk, predicted disruptions, delivery-delay probability, financial exposure, and inventory-shortage alerts.

![Executive Centre](assets/screenshots/01-executive-centre.png)

### 3. Supplier Intelligence

Inspect supplier profiles, compare selected vendors, and review risk scores, reliability, average delivery delays, dependency share, and financial-health indicators.

![Supplier Intelligence](assets/screenshots/02-supplier-intelligence.png)

### 4. Data Management

Upload CSV or Excel data, inspect raw and cleaned records, run data-quality checks, handle missing values and outliers, and prepare a clean dataset for analysis.

![Data Management](assets/screenshots/03-data-management.png)

### 5. ML Experiment Lab

Train and benchmark classification models, configure the test split and validation options, and review comparative model evaluation results.

![ML Experiment Lab](assets/screenshots/04-ml-experiment-lab.png)

### 6. Prediction Centre

Enter supplier and inventory indicators, select a trained model, and generate disruption, delivery-delay, and inventory-shortage risk estimates with supporting explanations.

![Prediction Centre](assets/screenshots/05-prediction-centre.png)

### 7. Analytical Intelligence

Explore regional risk concentration, delivery-delay distributions, statistical relationships, correlation drivers, and anomaly-oriented analysis.

![Analytical Intelligence](assets/screenshots/06-analytical-intelligence.png)

### 8. AI Investigation Centre

Run a structured seven-step supplier investigation to bring together supplier telemetry, historical delivery patterns, model feature attributions, root-cause analysis, financial exposure, and mitigation planning.

![AI Investigation](assets/screenshots/07-ai-investigation.png)

### 9. Business Impact

Translate risk estimates into financial exposure, production downtime, shortage runway, procurement cost surge, and supplier-level impact comparisons.

![Business Impact](assets/screenshots/08-business-impact.png)

### 10. Reports Centre

Generate executive PDF reports, Excel workbooks, and CSV exports for supplier risk, model benchmarking, and recommended decisions.

![Reports Centre](assets/screenshots/09-reports-centre.png)

---

## ✨ Key Features

### 📊 Executive Centre
- Portfolio-wide supply-chain risk overview.
- Supplier counts and risk-category summaries.
- Predicted disruption and delivery-delay indicators.
- Financial exposure and inventory-shortage alerts.
- Dataset, region, and time-window controls.

### 🏭 Supplier Intelligence
- Supplier-level risk profiles.
- Supplier search and profile inspection.
- Side-by-side vendor comparison.
- Delivery reliability and average delay indicators.
- Dependency share and financial-health information.
- Risk explanations based on supplier performance indicators.

### 🧹 Data Management
- CSV and Excel dataset upload.
- Raw-versus-cleaned record comparison.
- Duplicate detection.
- Missing-value handling using median/mode imputation.
- IQR-based outlier capping/winsorization.
- Optional derived risk features.
- Non-destructive preprocessing workflow that preserves the raw upload.

### 🤖 ML Experiment Lab
The interface provides five classification-model options for benchmarking:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting
5. XGBoost

Experiment controls include:
- Training dataset selection.
- Binary target-variable selection.
- Configurable train/test split.
- Stratified K-fold cross-validation option.
- Grid hyperparameter tuning option.
- Leakage-conscious feature selection.
- Comparative evaluation and best-model selection.

### 🔮 Prediction Centre
- Select a trained model artifact.
- Enter supplier reliability, delivery delay, dependency, shipment distance, inventory, order quantity, safety-stock, and historical-disruption inputs.
- Estimate disruption, delivery-delay, and inventory-shortage risk.
- Review explanatory risk factors and suggested operational actions.

### 📈 Analytical Intelligence
- Regional risk comparison.
- Delivery-delay distribution.
- Statistical correlation analysis.
- Supplier-performance dispersion.
- Regional risk concentration.
- Anomaly-oriented analysis and business takeaways.

### 🧠 AI Investigation Agent
A seven-step evidence-grounded investigation workflow that organizes:
- Supplier telemetry review.
- Historical delivery-performance investigation.
- ML feature-attribution review.
- Root-cause investigation.
- Financial-loss projection.
- Operational impact assessment.
- Mitigation and action planning.

The application uses the Google Gemini API for its AI investigation capability.

### 💰 Business Impact
- Financial exposure estimation.
- Production downtime analysis.
- Average inventory-shortage runway.
- Procurement cost-surge estimation.
- Supplier spend-concentration analysis.
- Supplier-level business-impact ledger.

### 🧪 What-If Simulation
Evaluate supply-chain stress scenarios and compare potential outcomes to support procurement and inventory decisions.

### ✅ Decision Support
Organize risk findings into prioritized operational recommendations to support mitigation planning.

### 📄 Reports Centre
- Executive PDF report generation.
- Excel workbook export.
- Supplier risk register CSV.
- ML benchmark runs CSV.
- Actionable decisions CSV.
- Consolidated reporting sections for executive KPIs, data quality, model comparisons, predictions, supplier risks, business impact, simulations, and recommendations.

---

## 🧠 Machine Learning & Risk Indicators

The platform's visible ML workflow includes five model families: Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, and XGBoost.

Model experiments can be compared using classification metrics displayed by the application, including:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Training or inference latency, where available

### Example supplier and inventory indicators

| Indicator | Purpose |
|---|---|
| Supplier reliability | Represents historical delivery dependability |
| Average delivery delay | Captures typical shipment lateness |
| Supplier dependency | Represents reliance on a supplier |
| Shipment distance | Captures transportation distance |
| Current inventory | Indicates stock currently available |
| Daily consumption | Supports inventory runway estimation |
| Expected disruption days | Represents anticipated disruption duration |
| Safety-stock threshold | Helps identify shortage exposure |
| Historical disruptions | Captures previous disruption events |

**Note:** Model metrics and risk values depend on the selected dataset, target variable, trained model, and input values. Screenshots show example application states and should not be interpreted as guaranteed live predictions.

---

## 🏗️ Technology Stack

The following technologies are reflected in the project's package configuration and application setup.

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Build and development | Vite, TSX |
| Styling | Tailwind CSS |
| Backend/API | Node.js, Express |
| AI integration | Google Gemini API (`@google/genai`) |
| Charts and visualization | Recharts |
| Icons | Lucide React |
| Animation and interaction | Motion |
| CSV processing | PapaParse |
| Excel processing/export | SheetJS (`xlsx`) |
| PDF reporting | jsPDF, jsPDF AutoTable |
| Authentication utilities | bcryptjs, JSON Web Tokens |
| Configuration | dotenv |

---

## 🔄 High-Level Workflow

```text
        Supplier / Inventory Data
                   |
                   v
          Dataset Ingestion
             CSV / Excel
                   |
                   v
          Data Quality Pipeline
       Deduplication / Imputation
          Outlier Treatment
                   |
                   v
         Cleaned ML Dataset
                   |
                   v
        Model Experimentation
     LR / DT / RF / GB / XGBoost
                   |
                   v
           Model Selection
                   |
                   v
          Risk Prediction
      Disruption / Delay / Shortage
                   |
          +--------+--------+
          |                 |
          v                 v
   AI Investigation    Analytical Insights
          |                 |
          +--------+--------+
                   |
                   v
          Business Impact Analysis
                   |
                   v
        What-If & Decision Support
                   |
                   v
          Reports and Exports
```

---

## ⚙️ Getting Started

Follow these steps to run SUPPLY CHAIN IQ on your local machine.

### Prerequisites

Install the following:

- [Node.js](https://nodejs.org/) (LTS version recommended)
- npm (included with Node.js)
- Git
- A Google Gemini API key for AI investigation features

### 1. Clone the repository

```bash
git clone https://github.com/shreepriyasayam/SC-IQ.git
cd SC-IQ
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file from the example:

**Windows PowerShell**
```powershell
Copy-Item .env.example .env.local
```

**macOS / Linux**
```bash
cp .env.example .env.local
```

Open `.env.local` and add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

If your local setup requires an application URL, configure `APP_URL` as appropriate for your environment. Keep real API keys and secrets private.

### 4. Start the development server

```bash
npm run dev
```

Open the local URL printed in your terminal (the Vite development server is commonly available at `http://localhost:5173`).

### 5. Create a production build

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

---

## 📁 Repository Structure

The repository currently includes the following top-level application files and folders:

```text
SC-IQ/
├── src/                  # Application source code
├── .env.example          # Example environment configuration
├── .gitignore            # Git ignore rules
├── index.html            # HTML entry point
├── metadata.json         # Application metadata
├── package.json          # Dependencies and npm scripts
├── package-lock.json     # Dependency lock file
├── bun.lock              # Bun lock file
├── server.ts             # Node/Express application server
├── tsconfig.json         # TypeScript configuration
├── vite.config.ts        # Vite configuration
├── assets/
│   └── screenshots/      # README application screenshots
└── README.md             # Project documentation
```

---

## 🔐 Environment & Security

- Never commit `.env`, `.env.local`, API keys, tokens, or passwords.
- Use `.env.example` only for placeholder configuration.
- Keep Gemini API credentials on the server side.
- Do not publish private credentials in screenshots, source files, or documentation.
- Review deployment environment variables before publishing or sharing the application.

---

## 🚀 Deployment

The project is deployed on Render:

**Live URL:** https://sc-iq.onrender.com/

For a new deployment, configure the repository's required environment variables in the hosting provider and use the project's production start/build configuration. Do not expose API secrets in frontend code or public repository files.

---

## 🎯 Project Objectives

- Identify supplier disruption risks before they become operational problems.
- Improve visibility into supplier delivery performance and dependency.
- Prepare reliable datasets for machine-learning workflows.
- Compare classification models through a consistent experiment interface.
- Generate risk estimates with supporting explanations.
- Convert risk predictions into financial and operational impact indicators.
- Support proactive procurement, inventory, and mitigation decisions.
- Provide consolidated reports for analysis and communication.

## 🔮 Future Enhancements

Potential directions for further development include:

- Live supplier and logistics data integrations.
- Automated alerts for changing supplier risk.
- More extensive model monitoring and drift detection.
- Explainability dashboards with deeper feature-level diagnostics.
- Role-based access and collaborative approval workflows.
- Additional scenario templates and optimization methods.
- Scheduled report generation and notification integrations.

## 🤝 Contributing

Contributions, suggestions, and issue reports are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "Add your feature"`.
4. Push the branch: `git push origin feature/your-feature`.
5. Open a Pull Request.

## 📜 License

No license information was confirmed from the project files at the time this README was prepared. If you intend to make the source code reusable by others, add a license file and update this section.

---

<div align="center">

### SUPPLY CHAIN IQ

**Turning supply-chain data into predictive intelligence and better decisions.**

[Live Demo](https://sc-iq.onrender.com/) · [GitHub Repository](https://github.com/shreepriyasayam/SC-IQ)

</div>
