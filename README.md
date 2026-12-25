# stock-market-recommender
An AI research assistant that helps new traders, especially people without a finance background, understand the key stock market concepts and the risk of a trade before they act. It explains in simple terms and answers from trusted sources, with citations.

## 1. Problem
Stock trading, and intraday trading in particular, needs a lot of information: price moves, volume, indicators, company news and results, and risk. A new trader has to read it all and make sense of it quickly. People without a financial background struggle most. They rely on tips, do not understand the terms, and do not know how much of their money is at risk.

## 2. User
A first-time or early-stage retail trader in India. They are comfortable with mobile apps but not with financial jargon. They want to understand what the main indicators mean and how risky a planned trade is, in plain language, before they put money in.

## 3. Three AI use cases
1. **Explain market concepts simply.** Answer questions about indicators and terms (support and resistance, volume, moving averages, RSI, stop-loss) with plain-language explanations and examples, drawn from a curated knowledge base.
2. **Answer questions about a stock from trusted data.** Use RAG over company filings, exchange announcements and news, and show the source for every answer.
3. **Trade risk check.** Given a planned trade (capital, entry, stop-loss, position size), show the percentage of capital at risk, flag common mistakes, and explain the result in simple words. This is educational, not a prediction.

## 4. Why a plain chatbot is not enough
- It only knows what it was trained on, so it lacks current prices, filings and news.
- It can invent figures or facts and cannot show where an answer came from.
- It may give advice that the product is not allowed to give.
- It has no knowledge base or risk logic built for traders.

## 5. Success metrics
- Number of active users each week.
- Number of questions a user needs to ask to get a satisfactory answer (fewer is better).
- Time a user needs to understand a stock or a trade (less is better).
- Share of answers that cite a trusted source.
- Disclaimer shown on 100% of answers.
- Pass rate on an evaluation set of test questions.

## Disclaimer
This project is for education only. It is not investment advice, and trading carries a risk of loss.
