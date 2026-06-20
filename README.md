# Tradio

Tradio is a MERN MVP for a beginner-first virtual trading education platform with a Groww-inspired clean investing interface. New users verify their email or sign in with Google, receive virtual coins, practice with live-looking market prices, track a simulated portfolio, and receive coach feedback after trades.

## MVP Scope

- Virtual coin wallet
- Email signup/login with verification code
- Google OAuth login when Google client IDs are configured
- Portfolio with intraday positions and delivery holdings
- Equity intraday and delivery simulation
- Mutual fund and IPO simulation screens
- Trading coach with browser voice playback
- Weekly Smart Trader Challenge leaderboard
- Help tooltips and beginner-friendly product copy
- No real money, no real Demat, no broker integration, and no F&O

## Stack

- MongoDB + Mongoose
- Express
- React + Vite
- Node.js

The API can fall back to in-memory storage when `REQUIRE_MONGO=false`, but production-like testing should use MongoDB Atlas with `REQUIRE_MONGO=true`.


```

## Product Rules

- This is an educational simulator only.
- Prices are live-looking seeded data for MVP demos.
- Use a licensed market data vendor before claiming official real-time prices.
- Coach feedback must teach risk, diversification, and discipline, not give investment advice.
