# 2nd KRX Algorithmic Trading Competition

**제2회 KRX 알고리즘 주식투자 경진대회**

> **Encouragement Award** — *Chairman of Korea Exchange (KRX)*
> **Prize:** KRW 3,000,000

---

## 📌 Overview

* **Organizer:** Korea Exchange (KRX)
* **Participation:** Individual
* **Period:** July 3, 2023 – November 14, 2023

### 🎯 Objective

Design algorithmic trading strategies and evaluate performance through portfolio returns and execution logic.

---

## 🛠 Preliminary Round — Pattern-Based Trading Strategy

### Approach

1. **Chart Similarity Strategy**

   * Searched historical windows showing **patterns similar** to the current market condition
   * Selected stocks that historically displayed **strong upward/downward movements** after similar patterns
   * Constructed a **50 Long / 50 Short** portfolio

2. **Evaluation**

   * Performance measured over a one-month out-of-sample period
   * Strategy’s stability and reproducibility led to **qualification for the Finals**

**Preliminary Code:**
[https://dacon.io/competitions/official/236117/codeshare/8516](https://dacon.io/competitions/official/236117/codeshare/8516)

---

## 🛠 Final Round — Algorithmic Trading Library Development

### Requirements

* Transaction fees applied
* Trading allowed daily
* Realistic execution & order logic required

### Strategy

1. **Trade Frequency Optimization**

   * Reduced unnecessary trading to minimize fee costs
   * Incorporated key **Fundamental indicators**

2. **Time-Dependent Long-Term Strategy**

   * Designed a model with **time-dependent coefficients**
   * Allocated initial capital efficiently to maximize long-term returns

3. **Fundamental-Driven Model**

   * Quantified **Direction** and **Velocity** using core financial indicators
   * Established clear **stop-loss / take-profit rules** based on the two strongest signals

---

## 📈 Key Achievements

### Technical Contributions

1. **Python-Based Algorithmic Trading Library**

   * Modular and reusable architecture
   * Included features:

     * Chart pattern similarity search
     * Fundamental-based signal generation
     * Capital allocation and time-dependent portfolio logic

2. **Structured Trading Logic**

   * Combined pattern similarity + fundamentals for a unique hybrid strategy
   * Enhanced entry/exit logic with quantified direction/velocity
   * Clear risk-controlled stop-loss/take-profit rules

3. **Clean Code & Documentation**

   * High readability and well-defined functions/modules
   * Fully documented for standalone execution
   * Praised for its structure, clarity, and maintainability

---

## 📎 Reference Image

![img](./README_ASSETS/제2회_KRX_주식투자_알고리즘_경진대회.png)
