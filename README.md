# PR Terminal (市赚率终端) 📈

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/Language-Vue3-blue" alt="Vue">
  <img src="https://img.shields.io/badge/License-MIT-purple" alt="License">
</p>

**PR Terminal** is a professional-grade, browser-based financial analysis dashboard. It enables investors to perform rapid valuation analysis using key financial ratios and AI-driven insights, helping you identify undervalued stocks and monitor potential financial red flags.

---

## 🚀 Key Features

* **Dual Valuation Engine**: Seamlessly toggle between **PE Model** and **PB Model** to fit the sector-specific characteristics of any stock.
* **AI-Powered Insights**: Integrated support for **Claude**, **OpenAI (GPT-4o)**, and **Gemini** to provide deep-dive fundamental analysis.
* **Automated Risk Detection**: Automatically scans for "Red Lights," such as:
    * **High Debt Levels** (> 70% Liabilities)
    * **Poor Profit Quality** (OCF/Net Income discrepancy)
    * **Asset Risks** (Excessive Goodwill & Inventory)
* **Privacy-First**: A 100% client-side application. Your API keys and historical data reside securely within your browser's `localStorage`.
* **Smart History Tracking**: Save and retrieve your analysis history for quick comparison and long-term portfolio monitoring.

---

## 🛠 Setup & Usage

### 1. Quick Start
1.  **Download** the `PR_Analyzer_2.0.html` file to your local device.
2.  **Open** the file in any modern web browser.
3.  **Configure API**: Click the **"API Keys"** section to securely save your provider keys (Claude, OpenAI, or Gemini).
4.  **Input Data**: Enter the stock ticker and financial metrics, or use the **"Copy AI Instruction"** button to generate a structured data prompt for your favorite AI.

### 2. Supported Financial Metrics
The system calculates the **PR Score** using the following inputs:

| Metric | Purpose |
| :--- | :--- |
| **ROE** | Evaluates management efficiency |
| **PE / PB Ratio** | Determines valuation relative to earnings or book value |
| **Payout Ratio** | Analyzes dividend sustainability |
| **Risk Factors** | Monitors debt, cash flow, and asset impairment |

---

## 🔒 Security & Data
* **No Backend**: This tool functions entirely in your browser.
* **Local Storage**: All data (API keys, history, notes) is stored in your local browser environment.
* **Open Source**: The code is fully transparent, allowing you to audit exactly how your data is processed.

---

## 💡 How it works
This tool translates raw financial statements into a "Value Score," allowing you to quickly determine if a stock is a **"Deep Value"** buy or significantly **"Overvalued."**

* **Sensitivity Analysis**: The tool calculates potential future price scenarios based on ±30% fluctuations in performance, giving you a better understanding of your margin of safety.

---

## 🤝 Contributing
Feel free to fork this project and submit pull requests to add new valuation models or custom metrics.

---
<p align="center">Built with ❤️ for Value Investors</p>