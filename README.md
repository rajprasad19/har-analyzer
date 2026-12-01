# HAR Analyzer

Drop in a browser HAR export and see what failed, what was slow and the likely cause, without scrolling through 900 requests.

**Live demo → https://rajprasad19.github.io/har-analyzer/** (click **Load sample** to try it without real data)

![HAR Analyzer screenshot](screenshot.webp)

## Features
- **Findings in plain English.** 5xx errors, status-0 requests (CORS, extensions, blocked), 401/403 auth failures, 429 rate limits with Retry-After, 404s, slow calls, and whether the slowness is server wait (TTFB) or the network
- **Environment card.** What the HAR says about the customer's setup, so you don't have to ask them again: browser and version, OS (Windows 11 vs 10 and the real macOS version when Chrome's client hints give it away, and an honest "not in the HAR" when they don't), device type, the tool that exported the HAR, the page, when it was captured and how long it covers, and the customer's time-zone offset when the timestamps carry one. It also lists the browser extensions that loaded files or started requests (`chrome-extension://`, `moz-extension://`, named when it's a well-known one like uBlock Origin or Grammarly) and every request an ad blocker or extension stopped (`net::ERR_BLOCKED_BY_CLIENT`) or an IT policy blocked, which is a common hidden cause of status-0 calls. It goes at the top of the ticket summary
- **Errors hidden inside 200 responses.** Reads the JSON body of every 2xx response and flags the ones that failed anyway: GraphQL `errors` arrays (with the operation name and the field path), `{"error": ...}` objects, and `"success": false` / `"ok": false`. Each one shows the endpoint, error code and message, plus whether any partial data came back. They never show up as failed requests in DevTools, but they're often the real bug behind "the page loads but my data never shows up". They're included in the ticket summary and the CSV too
- **Redirect chains and loops.** Follows every 3xx through its `Location` / `redirectURL` and flags loops (the same URL coming back around, like an SSO login that bounces forever) and chains of 3+ hops. Each one is drawn hop by hop with status codes, and clicking a hop opens its headers
- **Cookies the browser will drop.** Checks every `Set-Cookie` the way Chrome does when it arrives and flags the ones that never get stored: `SameSite=None` without `Secure`, a `Secure` cookie set over plain http, a `Domain` that doesn't match the host that sent it, broken `__Host-` / `__Secure-` prefix rules and cookies over 4 KB. Cookies that arrive already expired are listed as cleared. Each one shows the request that set it, the plain-English reason, and the redirect loop or 401 that followed, which is usually the whole story behind "I log in and get bounced straight back". Cookie values are never shown
- **CORS preflight failures.** Checks every `OPTIONS` preflight the way the browser does: a 2xx status, an `Access-Control-Allow-Origin` that matches the page's origin, and the requested method and headers listed in `Allow-Methods` / `Allow-Headers`. Each failure names what's missing and the origin, links to the real request it blocked (usually the status-0 call right after), and spells out the exact headers the API needs to return, so the escalation says what to change instead of "CORS is broken"
- **Large and uncompressed responses.** Flags anything over a size threshold (500 KB by default, adjustable) and any JS, CSS, JSON, HTML or other text response sent without gzip or br. The worst offenders are listed with their decoded size, bytes on the wire, encoding and roughly how much compression would save, which is the first thing to check on a "the app is slow on my connection" ticket
- **Caching on static assets.** Checks the `Cache-Control` (or `Expires`) on every JS, CSS, font and image response and flags the ones the browser can't reuse: `no-store`, no caching headers at all, `no-cache` / `max-age=0`, or a lifetime that's too short. Fingerprinted files like `main.4f2a91.js` get a new name on every build, so anything less than a year (plus `immutable`) is flagged. Each one shows what it sent next to what it should send, and how much gets downloaded again on every visit, which is often the whole story behind "it's slow every time I open it"
- **Repeated requests.** Groups calls with the same method, URL and body (ignoring cache-busting params like `_=`, `cb=` or a timestamp) and flags the ones fired over and over: a burst of 3+ in 10 seconds, a retry loop that keeps going after failures, the same request sent twice within 2 seconds (a double submit, if it's a write), or steady polling. Each group shows its count, time span and statuses, and clicking one filters the request table to every call. It's usually the real story behind a rate-limit ticket ("you sent 6 calls in 700 ms, then got 429") and behind "the page keeps spinning"
- **Slow connection setup.** Splits each request's time into what happens before the server starts working (time queued in the browser, the DNS lookup, the TCP connect and the TLS handshake) and the server wait itself, then flags hosts with a slow lookup, connect or handshake, long queueing, a new connection on request after request instead of reusing one, or setup that eats 40% or more of their time. Each flag comes with what it usually means (a slow resolver, a VPN or proxy, HTTPS inspection, keep-alive not working), plus an overall setup-vs-server-wait split, so you can tell "the customer's network is slow" from "our API is slow" before anyone escalates
- **Per-host breakdown.** Every host with its request count, errors, error rate and total time, worst first, so you can tell at a glance whether it's your API, a CDN or a third-party script that's failing. Click a host to filter the request table to it
- **Filterable request table** with a waterfall, plus a detail view for headers, timing breakdown and response body. Cookies and auth headers are masked
- **Search requests** by URL, method or status as you type. It stacks with the type chips, so `errors` + `invoices` finds the failing billing call in a second. Status classes like `5xx` work, and press `/` to jump to the box or `Esc` to clear it
- **Copy summary for ticket** writes a Markdown summary with failed requests, timestamps and request IDs, ready for a Jira or Zendesk escalation
- **Download CSV** of every failed and slow request: the finding (5xx, auth, 429, status 0, CORS, slow…), status, method, URL, time, server wait, request ID and start time, in the order they happened. Attach it to the ticket so engineering can match rows against their logs. It follows the same redaction setting as the summary, and cells that a spreadsheet would treat as formulas are neutralised
- **Private by design.** No backend; the file never leaves the browser

## How it works
1. Parses `log.entries` from the HAR (spec 1.2, as exported by Chrome, Firefox and Safari).
2. Buckets each request by status class, resource type and timing (`blocked`, `dns`, `connect`, `ssl`, `send`, `wait`, `receive`).
3. Runs rules over the buckets to produce findings, ranked by severity.

## Run locally
It's a single static file with no build step and no dependencies. Open `index.html` in a browser.

## Why I built it
I've spent years in support and support engineering roles (Wizards of the Coast, Dwelo), and these are the checks I kept doing by hand on escalations. This turns them into a two-second paste.

---
Built by [Raj Prasad](https://github.com/rajprasad19) · [LinkedIn](https://www.linkedin.com/in/raj-prasad-3a2669140/)
