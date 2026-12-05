# How to Value a Stock: A Beginner’s Guide

*A plain-English, step-by-step introduction using Kohl’s as the worked example.*

You do not need to know finance to read this guide. It explains what valuation numbers mean, what they leave out, and how to question the assumptions behind them. The full interactive version, with working sliders and charts, is available in [`beginners-guide-to-valuation.html`](beginners-guide-to-valuation.html).

## Contents

1. [Price and value](#1-price-and-value-are-different)
2. [A small discounted cash flow example](#2-the-idea-in-one-small-example)
3. [Valuing Kohl’s step by step](#3-kohls-step-by-step)
4. [Why debt matters](#4-why-debt-matters)
5. [The estimate and what the market price requires](#5-the-estimate-and-what-the-price-requires)
6. [Changing the assumptions](#6-changing-the-assumptions)
7. [What if the assets were sold?](#7-what-if-the-assets-were-sold)
8. [How to use this analysis](#8-how-to-use-this-analysis)
9. [How to learn more](#9-how-to-learn-more)
10. [Glossary](#10-glossary)

## 1. Price and value are different

**Price** is what people pay for a stock today. It moves with hope, fear, and news. **Value** is an estimate of what the business is worth based on the cash it can provide to its owners in the future, adjusted for time and risk.

Think about buying a small shop. You would ask: How much cash will it make each year? Will that cash grow, stay flat, or shrink? How certain are you? A discounted cash flow valuation (DCF) is one way to answer those questions for a company.

> **A business is worth the cash it will give its owners in the future, adjusted for time and risk.**

## 2. The idea in one small example

For a business expected to produce a steady stream of cash that grows at a constant rate:

**Value = next year’s cash ÷ (required return − growth rate)**

The required return, also called the **discount rate**, reflects the risk. A riskier business needs to offer a higher return, which lowers the value of its future cash. Higher expected cash or growth raises value; higher risk lowers it.

The interactive HTML guide includes sliders for cash, growth, and risk. A full company model forecasts cash year by year, then adds a terminal value for cash after the forecast period.

## 3. Kohl’s step by step

The example uses a Kohl’s share price of **$24** and a business story in which sales shrink slowly, margins recover a little, and the company does not earn more than its cost of capital.

1. **Tell the business story.** Kohl’s sells clothes, shoes, and home goods in a shrinking department-store market. Cost cuts have improved profit per sales dollar, but the company has no clear edge over Macy’s, Target, or Amazon.
2. **Forecast sales.** Sales are about **$15.4 billion** a year. The example assumes they fall about 0.8% in the next year, then about 0.5% annually before stabilising.
3. **Estimate the operating margin.** Kohl’s currently earns about **4.4 cents per $1 of sales**. The example assumes 5.0 cents in five years. This is the most important assumption in the valuation.
4. **Account for reinvestment.** Stores and inventory require ongoing investment. The model relates that spending to sales; a shrinking business may release some cash as it closes stores.
5. **Discount future cash.** The example uses an approximately **8.5% cost of capital**. A dollar received ten years from now is worth about 45 cents today at that rate.
6. **Move from business value to share value.** Subtract debt-like obligations, add cash, and divide by the share count.

## 4. Why debt matters

Lenders and landlords have claims ahead of shareholders. Kohl’s has about **$6.4 billion** in loans, leases, and other long-term payment obligations, compared with a market value of about **$2.8 billion** for all the shares. The owners’ claim is a thin slice above those obligations, so a modest change in business value can cause a much larger change in the value left for shareholders.

The debt figure includes approximately $1.3 billion of loans, $2.4 billion of finance leases and financing obligations, and $2.7 billion of store leases. Source: Kohl’s 10-Q for the quarter ended 1 August 2026.

## 5. The estimate and what the price requires

| Measure | Estimate |
|---|---:|
| Share price in the example | $24.00 |
| Value from earnings | $5.59 per share |
| Estimated value if assets are sold | $8–18 per share |

For $24 to make sense in this analysis, at least one of two things needs to happen: Kohl’s operating margin rises to about **7 cents per sales dollar**, above the cited industry average and Macy’s; or its owned stores sell for roughly their book value. Kohl’s owns 402 of its 1,153 stores, carried at about $4.2 billion.

The useful result is not only the $5.59 estimate. It is the question the estimate raises: **what must be true for the market price to be fair?** The market may be pricing in a business recovery, valuable real estate, or both.

## 6. Changing the assumptions

The interactive model changes the five-year operating margin while holding its other assumptions fixed. The margin and cost of capital have the greatest effect on the result. Try different assumptions in the [interactive guide](beginners-guide-to-valuation.html) and compare the resulting value with the $24 example price.

## 7. What if the assets were sold?

An earnings valuation asks what the business can earn. An asset valuation asks what its parts might fetch if sold. The example uses recovery rates from failed retailers: Sears recovered 54%–67% of book value, while J.C. Penney recovered about 50%.

**Book value** is the value recorded in the company’s accounts, often based on historical cost; it is not necessarily the asset’s current market price. The estimate is generous because it does not subtract store-closing costs, taxes on gains, or landlord claims.

## 8. How to use this analysis

- Do not buy or sell based on this page alone. It is one method with judgment calls, and it is not investment advice.
- Ask what would need to be true for the current price. Here, the key possibilities are a much higher margin or real-estate proceeds near book value.
- Check later earnings reports. Separate improvements from regular sales and cost cuts from one-time items such as tariff refunds.
- Keep valuation and price momentum distinct. A trend screener studies recent price movement; valuation estimates business worth. They can point in different directions.
- Revisit the assumptions. The full model’s sliders show how margin and cost of capital affect the answer.

## 9. How to learn more

Read the [interactive guide](beginners-guide-to-valuation.html), then the full model page `kss-damodaran-explainer.html` and the project wiki’s `synthesis.md` section 1. Suggested books are *The Little Book of Valuation* and *Narrative and Numbers*. For more depth, see *Investment Valuation*, *The Dark Side of Valuation*, *Strategic Risk Taking*, and *Investment Philosophies* by Aswath Damodaran.

## 10. Glossary

| Term | Plain-English meaning |
|---|---|
| Revenue (sales) | Money a company takes in from customers before costs. |
| Operating margin | Profit kept from each dollar of sales after operating costs, before interest and tax. |
| Cash flow | Money that actually moves in and out; accounting profit and cash are different. |
| Discount rate / cost of capital | The return investors demand for risk; it reduces the value assigned to future cash. |
| Risk-free rate | A government bond yield used as a starting point for estimating required returns. |
| Equity risk premium | The extra return investors demand for stocks over government bonds. |
| Beta | A measure of how strongly a stock tends to move when the market moves; above 1 means larger swings. |
| Lease | A rental contract. Long-term store lease payments can act like debt because the company must keep paying them. |
| Financing obligation | A debt-like promise to make future payments. The example identifies about $452 million Kohl’s initially missed. |
| Discounted cash flow (DCF) | A method that adds up future cash after adjusting for when it arrives and how risky it is. |
| Terminal value | The estimated value of cash flows after the detailed forecast period. |
| ROIC | Return on invested capital: profit earned on each dollar invested in the business. Below the cost of capital means the business earns less than its investment costs. |
| Book value | The value assigned to an asset in company accounts, often based on its cost. |
| Liquidation value | What might be recovered by selling the assets. |
| Intrinsic value | An estimate of business value based on its expected earnings or cash, rather than today’s stock price. |
| Momentum | The recent direction of a stock’s price, which can differ from business value for a long time. |

> **A note on uncertainty:** The original analysis describes earlier mistakes, including missed debt-like obligations, and revised its estimate to $5.59. Treat all figures as estimates; the assumptions are the main lesson. This is an educational guide, not investment advice.

---

## Other work in this repository

- [Tenable valuation](tenb-valuation-2026-12-05.html)
- [Tenable guidance research note](tenb.md)
- [Interactive version of this guide](beginners-guide-to-valuation.html)
