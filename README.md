<div align="center">

# 📈 Derivatives Simulator

**Compare theoretical option prices with real market prices, using Black-Scholes, Black-76 and EWMA volatility.**

[![.NET Core](https://img.shields.io/badge/.NET_Core-2.1-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-backend-239120?logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![Aurelia](https://img.shields.io/badge/Aurelia-frontend-ED2B88?logo=aurelia&logoColor=white)](https://aurelia.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)

[Overview](#-overview) •
[Why it's challenging](#-why-its-challenging) •
[Models](#-the-models) •
[Architecture](#-architecture) •
[Getting started](#-getting-started) •
[API](#-api)

![Market price vs. theoretical prices](imgs/result.png)

</div>

---

## 🔎 Overview

**Derivatives Simulator** is a full-stack application that answers a classic question in quantitative finance:

> *Is this option fairly priced?*

It takes the real daily history of a **USD/BRL call option** traded on B3 (the Brazilian exchange), its underlying **dollar futures contract (DOL F20)**, and the **PTAX** reference rate. For every trading day it computes the option's theoretical price with two models and plots them next to the price the market actually paid.

| | |
|---|---|
| **Field of study** | Quantitative finance · Derivatives pricing · Financial engineering · Volatility modeling |
| **Instrument** | Call option on USD/BRL dollar futures (B3) |
| **Pricing models** | Black-Scholes (1973) · Black-76 (options on futures) |
| **Volatility models** | Historical (annualized standard deviation) · EWMA (RiskMetrics style) |
| **Stack** | C# / ASP.NET Core Web API · Aurelia + TypeScript · Chart.js · Bootstrap |

### ✨ Features

- 🧮 **Two pricing models side by side.** Black-Scholes for spot underlyings and Black-76 for options on futures.
- 🌊 **Dynamic volatility.** The EWMA estimator gives more weight to recent returns, so the model reacts to volatility regimes as they change.
- 🎛️ **Interactive parameters.** Set the risk-free rate, a fixed σ, the EWMA decay factor λ and the look-back window from the UI.
- 📊 **Visual comparison.** Market price and four theoretical curves (B&S, Black-76, B&S + EWMA, Black-76 + EWMA) on one chart.
- 🔌 **REST API.** The pricing engine runs as a standalone HTTP service, so other clients can use it.

![Simulation input form](imgs/input.png)

---

## 🧠 Why it's challenging

Building this simulator takes more than plugging numbers into a formula:

1. **Translating financial math into reliable code.** The models depend on the cumulative standard normal distribution *N(x)*, which has no closed form. The project ships its own numerical approximation (`Math/StandardNormalDistribution.cs`) instead of relying on a statistics library.
2. **Choosing the right model for the right instrument.** Black-Scholes assumes a spot underlying with a cost of carry. Options on futures need **Black-76**, which discounts the whole payoff. Seeing that gap between the two models on real data is the point of the exercise.
3. **Volatility is not observable.** σ is the one input the market does not give you. The simulator estimates it in two ways:
   - **Historical volatility** over a configurable window (default 252 trading days ≈ 1 year).
   - **EWMA**, a recursive estimator that needs a warm-up period with exponentially decaying weights, then updates day by day.
4. **Time series alignment.** Option, futures and FX series have to be matched by date. Time to maturity is counted in **business days** (`TTM / 252`) and the series are walked in the right order so each EWMA step uses *yesterday's* return and volatility.
5. **End-to-end delivery.** A typed .NET API, a SPA frontend and interactive charts, all wired together.

---

## 📐 The models

### Black-Scholes (call)

$$C = S\,N(d_1) - K e^{-r(T-t)} N(d_2)$$

$$d_1 = \frac{\ln(S/K) + (r + \tfrac{1}{2}\sigma^2)(T-t)}{\sigma\sqrt{T-t}}, \qquad d_2 = d_1 - \sigma\sqrt{T-t}$$

### Black-76 (call on a futures contract)

$$C = e^{-rT}\left[F\,N(d_1) - K\,N(d_2)\right]$$

### EWMA volatility

$$\sigma_t^2 = \lambda\,\sigma_{t-1}^2 + (1-\lambda)\,r_{t-1}^2$$

The initial σ₀ is a weighted sum over the look-back window, with weights $w_i = (1-\lambda)\lambda^{i}$.

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Frontend["🖥️ Frontend · Aurelia + TypeScript"]
        UI[Simulation form] --> Chart[Chart.js dashboard]
    end

    subgraph API["⚙️ ASP.NET Core Web API"]
        C[SimulationController<br/>POST /api/simulation] --> S[DerivativeService]
        S --> R[SecurityRepository]
        S --> P1[BlackAndScholes]
        S --> P2[Black76]
        S --> V[EWMA · StdDev · ReturnCalculator]
        V --> N[StandardNormalDistribution]
        P1 --> N
        P2 --> N
    end

    R --> D[(dados.csv<br/>PTAX · DOL F20 · CALL)]
    UI -- JSON --> C
    C -- SimulationOutput --> Chart
```

```text
DerivativesSimulator/
├── backend/DerivativesSimulator/
│   ├── API/
│   │   ├── Controllers/      # REST endpoints
│   │   ├── Math/             # Normal CDF, standard deviation, returns
│   │   ├── Pricer/           # Black-Scholes, Black-76, EWMA
│   │   ├── Model/            # Securities, data series, simulation I/O
│   │   ├── Repositories/     # Market data loader (dados.csv)
│   │   └── Service/          # Simulation orchestration
│   └── Tests/
└── frontEnd/src/             # Aurelia SPA (views, services, charts)
```

---

## 🚀 Getting started

### Prerequisites

- [.NET Core SDK 2.1+](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) and the [Aurelia CLI](https://aurelia.io/docs/cli/basics) (`npm i -g aurelia-cli`)

### Backend

```bash
cd backend/DerivativesSimulator/API
dotnet restore
dotnet run
```

### Frontend

```bash
cd frontEnd/src
npm install
au run --watch
```

Then open the URL printed by the Aurelia CLI in your browser.

---

## 🔌 API

`POST /api/simulation`

```json
{
  "timeWindow": 252,
  "riskFree": 4.5,
  "sigma": 0,
  "lambda": 0.94
}
```

| Field | Description |
|---|---|
| `timeWindow` | Look-back window in business days (default `252`) |
| `riskFree` | Annual risk-free rate in % (default `4.5`) |
| `sigma` | Fixed annual volatility in %. Send `0` to use historical volatility |
| `lambda` | EWMA decay factor (RiskMetrics uses `0.94`) |

The response holds the parameters that were used and a `dataSeries` array. Each item has the date, underlying price, market price, and the four theoretical prices (`blackAndScholesPrice`, `black76Price`, `blackAndScholesPriceEWMA`, `black76PriceEWMA`) along with the EWMA volatility.

---

## 📚 References

- Black, F. & Scholes, M. (1973). *The Pricing of Options and Corporate Liabilities.*
- Black, F. (1976). *The Pricing of Commodity Contracts.*
- J.P. Morgan / Reuters (1996). *RiskMetrics™ Technical Document* (EWMA volatility).
- Hull, J. C. *Options, Futures, and Other Derivatives.*

---

## 📄 License

Distributed under the [MIT License](LICENSE). © 2020 Robson Ramos

---

<div align="center">

Made with ☕ by [Robson Ramos](https://github.com/RobsonRamos) · If this project helped you, consider giving it a ⭐

</div>
