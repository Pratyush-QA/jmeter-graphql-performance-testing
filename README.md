# JMeter GraphQL API Performance Testing Framework

An end-to-end **JMeter 5.6.3** performance testing framework for **GraphQL APIs**, designed to simulate real-world load, validate response quality, and generate detailed HTML performance reports. Built as a Senior SDET POC demonstrating production-grade performance testing patterns.

---

## What This Framework Tests

| API | Test Type | Thread Variants |
|---|---|---|
| **Domain Listing** | GraphQL Query | Limit 30, 50, 70 (pagination load) |
| **Bundle Listing** | GraphQL Query | Limit 30 |
| **Keyword Listing** | GraphQL Query (Throughput Controller) | Limit 30, 50, 70 |
| **Token Generation** | GraphQL Mutation | Single run (setUp) |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     JMeter Test Plan                        │
│                                                             │
│  Config Elements (loaded at startup)                        │
│  ├── User Defined Variables  (base_url, email, password)    │
│  ├── HTTP Header Manager     (Content-Type, Bearer token,   │
│  │                            x-applicationid, x-orgid)     │
│  ├── HTTP Cookie Manager     (clear each iteration)         │
│  ├── HTTP Cache Manager      (clear each iteration)         │
│  └── HTTP Request Defaults   (protocol, host, /graphql)     │
│                                                             │
│  setUp Thread Group (runs ONCE)                             │
│  └── Generate Token (GraphQL mutation)                      │
│       ├── JSON Extractor     → extracts accessToken         │
│       ├── BeanShell Post     → sets token as global prop    │
│       ├── Response Assertion → asserts HTTP 200             │
│       └── Constant Timer     → 500ms wait                   │
│                                                             │
│  Thread Group (main load test)                              │
│  ├── Domain Listing (Transaction Controller)                │
│  │   ├── Domain Listing - Limit 30                          │
│  │   ├── Domain Listing - Limit 50                          │
│  │   └── Domain Listing - Limit 70                          │
│  ├── Bundle Listing (Transaction Controller)                │
│  │   └── Bundle Listing - Limit 30                          │
│  └── Keyword Listing (Throughput Controller)                │
│      ├── Keyword Listing - Limit 30                         │
│      ├── Keyword Listing - Limit 50                         │
│      └── Keyword Listing - Limit 70                         │
│           (each with Response Assertion + BeanShell Pre)    │
│                                                             │
│  tearDown Thread Group (runs ONCE after all)                │
│  └── Constant Timer → wait for metrics flush                │
│                                                             │
│  Listeners                                                  │
│  ├── Summary Report                                         │
│  ├── Aggregate Report                                       │
│  ├── View Results Tree                                      │
│  ├── Graph Results                                          │
│  ├── Response Time Graph                                    │
│  └── Prometheus Listener                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Design Decisions

### Token as Global JMeter Property
```
setUp TG → generateToken mutation
              ↓
         JSON Extractor ($.data.generateToken.accessToken → ${token})
              ↓
         BeanShell: ${__setProperty(token,${token})}
              ↓
         All threads read: Bearer ${__P(token,)}
```
Token is generated **once** and shared across all threads via JMeter properties — this is how real load tests avoid N×login calls.

### GraphQL-aware Assertions
GraphQL always returns HTTP 200 even on errors. The framework asserts `NOT contains "errors"` on response body — catching application-level failures that HTTP status code misses.

### BeanShell PreProcessor — Query Name Extraction
Extracts the GraphQL operation name from the request body and stores it as a JMeter variable for **Prometheus/Grafana metric categorization**:
```java
String query = jsonNode.get("query").asText();
Pattern pattern = Pattern.compile("\\b(query|mutation)\\s+(\\w+)");
// Stores: getDomainList, getBundleList, getKeywordList
```

### Parameterized via `${__P()}` — Environment Agnostic
```bash
# Dev
jmeter -n -t test-plans/TestPlan_GraphQL_Performance.jmx -l results/results.jtl \
  -Jurl=api.dev.com -Jemail=qa@dev.com -Jpassword=secret

# QA
jmeter -n -t test-plans/TestPlan_GraphQL_Performance.jmx -l results/results.jtl \
  -Jurl=api.qa.com -Jemail=qa@qa.com -Jpassword=secret

# Prod (readonly)
jmeter -n -t test-plans/TestPlan_GraphQL_Performance.jmx -l results/results.jtl \
  -Jurl=api.prod.com
```

---

## Prerequisites

| Tool | Version |
|---|---|
| Apache JMeter | 5.6.3 |
| Java | 8 or 11+ |

Download JMeter: https://jmeter.apache.org/download_jmeter.cgi

---

## Setup

### 1. Clone the repository
```bash
git clone https://github.com/Pratyush-QA/jmeter-graphql-performance-testing.git
cd jmeter-graphql-performance-testing
```

### 2. Configure environment variables

**Option A — user.properties (recommended for local runs)**
```bash
cp user.properties.example apache-jmeter-5.6.3/bin/user.properties
# Edit with your values
```

**Option B — CLI flags (recommended for CI/CD)**
```bash
jmeter -n -t test-plans/TestPlan_GraphQL_Performance.jmx \
  -l results/results.jtl \
  -Jurl=your-api-host.com \
  -Jemail=your@email.com \
  -Jpassword=yourpassword
```

---

## Running the Tests

### GUI Mode (for debugging/script development)
```bash
bin/jmeter -t test-plans/TestPlan_GraphQL_Performance.jmx
```

### CLI Mode (for CI/CD and load testing — recommended)
```bash
jmeter -n \
  -t test-plans/TestPlan_GraphQL_Performance.jmx \
  -l results/results.jtl \
  -e -o reports/html-report \
  -Jurl=api.example.com \
  -Jemail=test@example.com \
  -Jpassword=your_password
```

### With custom thread config
```bash
jmeter -n \
  -t test-plans/TestPlan_GraphQL_Performance.jmx \
  -l results/results.jtl \
  -Jthreads=50 \
  -Jrampup=30 \
  -Jduration=300
```

### View HTML Report
After running, open:
```
reports/html-report/index.html
```
You get: Response time graphs, TPS, error rate, percentiles (p50/p90/p95/p99).

---

## Test Plan Structure

```
test-plans/
└── TestPlan_GraphQL_Performance.jmx
    ├── HTTP Header Manager          (global auth + content-type headers)
    ├── HTTP Cookie Manager          (auto cookie handling)
    ├── HTTP Cache Manager           (cache simulation)
    ├── User Defined Variables       (base_url, email, password)
    ├── HTTP Request Defaults        (host, protocol, /graphql path)
    ├── CSV Data Set Config          (disabled — ready for data-driven use)
    ├── HTTP Authorization Manager   (disabled — using Bearer token approach)
    ├── JDBC Connection Config       (disabled — ready for DB validation)
    │
    ├── setUp Thread Group           (1 thread, 1 loop)
    │   ├── Generate Token Request
    │   │   ├── JSON Extractor       (extracts accessToken)
    │   │   ├── BeanShell PostProc   (promotes to global property)
    │   │   └── Response Assertions  (HTTP 200, no "error" in body)
    │   └── Constant Timer           (500ms warmup wait)
    │
    ├── Thread Group (10 threads, 1 loop)
    │   ├── Domain Listing (Transaction Controller)
    │   │   ├── getDomainList - Limit 30
    │   │   ├── getDomainList - Limit 50
    │   │   └── getDomainList - Limit 70
    │   ├── Bundle Listing (Transaction Controller)
    │   │   └── getBundleList - Limit 30
    │   └── Keyword Listing (Throughput Controller)
    │       ├── getKeywordList - Limit 30
    │       ├── getKeywordList - Limit 50
    │       └── getKeywordList - Limit 70
    │           (each: BeanShell PreProc + Response Assertion)
    │
    └── tearDown Thread Group
        └── Constant Timer (60s wait for metrics export)
```

---

## CI/CD Integration (GitHub Actions)

```yaml
# Runs automatically on push to main
# See: .github/workflows/performance-test.yml
```

The workflow:
1. Sets up Java + JMeter 5.6.3
2. Runs the test plan in CLI mode
3. Generates HTML dashboard report
4. Uploads report as build artifact

---

## Metrics & Reporting

### JMeter Listeners configured:
- **Summary Report** — throughput, avg response time, error %
- **Aggregate Report** — p90, p95, p99 percentiles per request
- **View Results Tree** — per-request debugging
- **Response Time Graph** — visual latency over time
- **Prometheus Listener** — real-time Grafana integration

### Sample HTML Report Output

| Metric | Value |
|---|---|
| Total Requests | ~500 |
| Avg Response Time | ~500ms |
| 90th Percentile | ~1000ms |
| Error Rate | 0% |
| Throughput | ~10 req/s |

---

## Project Structure

```
JMeter_Performance_Testing/
├── test-plans/
│   └── TestPlan_GraphQL_Performance.jmx   # Main test plan
├── data/
│   └── test-data.csv.example              # Template for CSV data-driven tests
├── results/                               # Generated .jtl files (gitignored)
├── reports/
│   └── html-report/                       # Generated HTML dashboard (gitignored)
├── docs/
│   └── test-plan-walkthrough.md           # Deep-dive component explanation
├── .github/
│   └── workflows/
│       └── performance-test.yml           # GitHub Actions CI/CD
├── user.properties.example                # Environment config template
├── .gitignore
└── README.md
```

---

## Tech Stack

| Layer | Tool |
|---|---|
| Load Tool | Apache JMeter 5.6.3 |
| API Type | GraphQL over HTTPS |
| Auth | Bearer Token (GraphQL mutation) |
| DB | MySQL via JDBC (connection pool, ready for validation) |
| Monitoring | Prometheus + Grafana (via Prometheus Listener) |
| CI/CD | GitHub Actions |
| Reporting | JMeter HTML Dashboard |
