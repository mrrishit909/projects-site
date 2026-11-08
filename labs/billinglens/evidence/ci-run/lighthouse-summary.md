Lighthouse 13.5.0 on a local preview server (127.0.0.1:4173), simulated throttling, commit 2e5ac48fa90e8ab79469e37259dd635f2968acec, e2e run 42414093214. Synthetic data.

| run | perf | a11y | best-practices | SEO | LCP ms | CLS | TBT ms | form factor | throttling (rtt ms, kbps, cpu x) |
|---|---|---|---|---|---|---|---|---|---|
| landing-desktop | 100 | 100 | 96 | 100 | 344 | 0 | 1 | desktop | simulate: 40, 10240, 1 |
| landing-mobile | 99 | 100 | 96 | 100 | 1408 | 0 | 108 | mobile | simulate: 150, 1638.4, 4 |
| workspace-desktop | 100 | 100 | 96 | 100 | 341 | 0 | 0 | desktop | simulate: 40, 10240, 1 |
| workspace-mobile | 99 | 100 | 96 | 100 | 1409 | 0 | 122 | mobile | simulate: 150, 1638.4, 4 |

The workspace rows load the same single page as landing: the app has no workspace route.
