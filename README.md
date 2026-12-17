# Xyloforge

Backend engineer from Cambodia (UTC+7).

I mostly write Go and TypeScript for payment systems. The part I care about is when things break in the middle: a retry after the money already went out, the same request coming in twice, a callback that shows up late, numbers that don't match at the end of the day.

Lately I'm also building test automation where AI agents use real Android and iOS phones, and checking whether what they report is actually right.

**Start here:** [go-dletter](https://github.com/Xyloforge/go-dletter). A small Go library for retrying failed work. One of its tests kills the process in the middle of a replay and checks that every payment still gets applied only once.

At work: withdrawals and callbacks, Go tests for reward and refund rules, AI test runs on real phones.

Go, TypeScript, Vue, Python, PostgreSQL, Redis, Docker, Flutter
