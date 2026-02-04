# Trackibit – Development Roadmap

This page tracks planned improvements and future development ideas.
Items may move or change as the project evolves.

---

## Phase 1 – Production Stability (High Priority)

- [✔️] Add backend proxy for CoinGecko API check Attribution guide- https://brand.coingecko.com/resources/attribution-guide
- [✔️] Use serverless functions for API access
- [✔️] Add caching (30–60 seconds) for coin market data
- [✔️] Update frontend to fetch from proxy instead of CoinGecko directly
- [✔️] Reduce React Query retry and refetch behavior
- [ ] Switch Clerk to production keys
- [✔️] Verify deployment stability under repeated refreshes
- [✔️] Add backend proxy for News API
- [✔️] Update frontend news hook to fetch from backend instead of NewsAPI directly
- [✔️] Store News API key in server environment variables
- [✔️] Add basic caching (5–10 minutes) for news data

---

## Phase 2 – UX & Reliability Improvements

- [ ] Loading skeletons for coin list
- [ ] Graceful error UI when API fails
- [ ] Cached fallback data if API is unavailable
- [ ] Improve accessibility (aria labels, keyboard navigation)
- [ ] Better empty and edge-state handling

---

## Phase 3 – Feature Enhancements

- [ ] Timeframe toggle (1h / 24h / 7d)
- [ ] Enhanced price alerts
- [ ] Persist alerts more robustly
- [ ] Performance optimizations
- [ ] Mobile UX improvements

---

## Notes

- This roadmap is intentionally flexible.
- Stability is prioritized over feature count.
- Major architectural decisions should be documented here.
- Frontend must not call third-party APIs directly in production.
- CoinGecko and News API will follow the same backend proxy pattern.

