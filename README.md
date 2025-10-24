# 🪙 NOF1 Clone – AI-Powered Crypto Portfolio Tracker

> A full-stack clone of [NOF1.ai](https://nof1.ai/) with real-time price tracking, AI prediction ("LEADING MODELS"), and portfolio valuation — deployed for free on **Vercel + Render**.

![NOF1 Clone Preview](https://placehold.co/800x400/000/fff?text=NOF1+Clone+Preview)  
*(Actual UI mimics NOF1.ai exactly — see live demo below)*

---

## 🌟 Features

- ✅ Real-time prices for **BTC, ETH, SOL, BNB, DOGE, XRP**
- ✅ Simulated **TOTAL ACCOUNT VALUE** based on your portfolio
- ✅ AI-powered short-term price prediction (LSTM model = "LEADING MODELS")
- ✅ UI identical to [nof1.ai](https://nof1.ai/):
  - Coin SVG icons from `https://nof1.ai/coins/`
  - NOF1 logo from `https://nof1.ai/logos/`
  - "CONNECTING TO SERVER" + progress bar
- ✅ Fully open-source & self-hostable
- ✅ **Free deployment** via Vercel (frontend) + Render (backend)

---

## 🚀 Live Demo

👉 **Frontend**: [https://nof1-clone.vercel.app](https://nof1-clone.vercel.app)    
*(Replace with your URL after deployment)*

---

## 🛠️ Tech Stack

- **Frontend**: React + Vite + Axios
- **Backend**: FastAPI + PyTorch + ccxt
- **AI Model**: Lightweight LSTM for multi-asset price forecasting
- **Deployment**: Vercel (frontend), Render (backend)

---

## 📦 Local Development

### 1. Clone the repo
```bash
git clone https://github.com/your-username/nof1-clone.git
cd nof1-clone
