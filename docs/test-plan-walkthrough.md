# Test Plan Walkthrough — Deep Dive

## Execution Order (Full Test Plan)

```
Test Plan Start
    │
    ▼
Load Config Elements
(Headers, Cookies, Cache, User Variables, Request Defaults)
    │
    ▼
setUp Thread Group (runs ONCE)
    └── Generate Token (GraphQL mutation → accessToken)
         ├── JSON Extractor   : token = $.data.generateToken.accessToken
         ├── BeanShell Post   : ${__setProperty(token,${token})}
         ├── Response Assert  : HTTP 200 + body NOT contains "error"
         └── Constant Timer   : 500ms warmup
    │
    ▼
Thread Group (10 threads × 1 loop)
    ├── Domain Listing (Transaction Controller)
    │   ├── getDomainList?limit=30   + Response Assertion
    │   ├── getDomainList?limit=50   + Response Assertion
    │   └── getDomainList?limit=70   + Response Assertion
    ├── Bundle Listing (Transaction Controller)
    │   └── getBundleList?limit=30   + Response Assertion
    └── Keyword Listing (Throughput Controller)
        ├── getKeywordList?limit=30  + Response Assertion
        ├── getKeywordList?limit=50  + Response Assertion
        └── getKeywordList?limit=70  + Response Assertion
    │
    ▼
tearDown Thread Group (runs ONCE after all threads finish)
    └── Constant Timer (60s — allows Prometheus metrics to flush)

END TEST
```

---

## Component Deep Dive

### User Defined Variables — `${__P()}` Pattern
```
Variable    Default Value              Override via CLI
base_url    api.example.com           -Jurl=prod.api.com
email       test@example.com          -Jemail=user@company.com
password    your_password_here        -Jpassword=secret
```
The `${__P(variable, default)}` pattern is best practice because:
- Same script runs on dev/qa/prod with zero changes
- CI/CD passes secrets as flags, never hardcoded
- Local dev uses defaults in user.properties

---

### Token Flow — Why BeanShell + Property?

JMeter variables (`${token}`) are **thread-local** — each thread has its own copy.
JMeter properties (`${__P(token)}`) are **global** — shared across all threads.

```
JSON Extractor:    ${token}           ← thread-local variable
BeanShell:         ${__setProperty(token, ${token})}
Header Manager:    Bearer ${__P(token, )}   ← global property — all threads use same token
```

This means token is generated ONCE in setUp TG and all 10 threads in the main TG reuse it.

---

### GraphQL Assertion — NOT Contains "errors"

GraphQL APIs always return HTTP 200, even for failures:
```json
HTTP 200
{
  "errors": [{ "message": "Unauthorized" }]
}
```

Standard HTTP status assertion misses this. The framework uses:
```
Field to Test: Text Response
Pattern:       errors
Condition:     NOT contains
```

Any GraphQL error will fail the sampler — this is critical for accurate error rate reporting.

---

### BeanShell PreProcessor — Query Name Extraction

Each sampler has a BeanShell PreProcessor that extracts the GraphQL operation name:
```java
String requestBody = sampler.getArguments().getArgument(0).getValue();
JsonNode jsonNode = objectMapper.readTree(requestBody);
String query = jsonNode.get("query").asText();
Pattern pattern = Pattern.compile("\\b(query|mutation)\\s+(\\w+)");
Matcher matcher = pattern.matcher(query);
if (matcher.find()) {
    queryName = matcher.group(2);  // e.g., "getDomainList"
}
vars.put("queryName", queryName);
```

This enables Prometheus/Grafana dashboards to categorize metrics **by operation name** instead of showing all requests as generic "HTTP Request".

---

### Transaction Controller vs Throughput Controller

| Feature | Transaction Controller | Throughput Controller |
|---|---|---|
| Purpose | Group samplers into one logical transaction | Control execution frequency |
| Reports | Combined duration for the group | Individual sampler timings |
| Use case | Measure total time for a user flow | Limit specific requests to N% of load |
| In this plan | Domain + Bundle Listing | Keyword Listing |

Domain and Bundle listings use **Transaction Controller** — reports the total time for the full listing operation (multiple pagination requests).

Keyword Listing uses **Throughput Controller** — because keyword APIs are more expensive; we want to test them at a controlled rate.

---

### Listeners and Monitoring

| Listener | Purpose | When to use |
|---|---|---|
| View Results Tree | Debug individual requests | Development only — disable in load test |
| Summary Report | Quick pass/fail overview | Always on |
| Aggregate Report | Percentiles (p90/p95/p99) | Always on |
| Response Time Graph | Visual latency over time | On in load test |
| Prometheus Listener | Real-time Grafana metrics | Production monitoring integration |

**Important**: Disable View Results Tree during actual load tests — it consumes significant memory storing all request/response data.

---

### JDBC Connection — Ready but Disabled

The JDBC Connection Configuration is included but disabled. It's configured to establish a MySQL connection pool. Activate it when you need to:
- Validate database state after API calls
- Seed test data before the run
- Clean up test data in tearDown

To enable: right-click → Enable, then add JDBC Request Samplers.

---

## CLI Commands Reference

```bash
# Basic run
jmeter -n -t test-plans/TestPlan_GraphQL_Performance.jmx -l results/results.jtl

# With HTML report
jmeter -n -t test-plans/TestPlan_GraphQL_Performance.jmx -l results/results.jtl -e -o reports/html-report

# With all parameters
jmeter -n \
  -t test-plans/TestPlan_GraphQL_Performance.jmx \
  -l results/results.jtl \
  -e -o reports/html-report \
  -Jurl=api.example.com \
  -Jemail=user@example.com \
  -Jpassword=secret \
  -Jthreads=50 \
  -Jrampup=30 \
  -Jduration=300

# Generate HTML report from existing .jtl (post-run)
jmeter -g results/results.jtl -o reports/html-report
```
