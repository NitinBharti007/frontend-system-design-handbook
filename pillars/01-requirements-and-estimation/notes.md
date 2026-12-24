# Requirements and Capacity Estimation — A Beginner-Friendly Study Guide

**Pillar 1 · Simple English study notes**

> **Start here:** You do not need previous system design experience. This guide explains each idea, why it matters, how to calculate it, and how to use it in a real design discussion.
>
> **Learning status:** Guided exercises 1, 2, and 3A–3O have been passed. The TaskSpace integrated design lab passed at 50/50 and the independent EventFlow final assessment passed at 94/100 on 24 December 2026. See the assessment record (discuss and practice in ChatGPT). TaskSpace implementation and performance measurements remain unverified. All traffic and capacity figures in this guide are **illustrative assumptions**, not measured production results.

## What you will learn

By the end of this guide, you should be able to:

1. Separate what a product must **do** from how well it must **work**.
2. Choose a realistic first release when time and people are limited.
3. Estimate average and peak API traffic.
4. Estimate server counts, utilization, and spare capacity.
5. Explain what changes when a server fails.
6. Estimate storage, bandwidth, read/write traffic, and in-flight requests.
7. Make and defend a design decision based on **cost, performance, and reliability**.

**How to read:** Follow the sections in order on your first reading. Each calculation starts with the meaning of the metric, then the formula, then a worked example. Use the quick reference at the end when revising.

---

## 1. Meet TaskSpace: our example application

Imagine you are building **TaskSpace**, a simple team task management application similar to a small Trello board.

A team member should be able to sign in, open their workspace, create a task, assign it to someone, update its status, and find tasks through search or filters.

Our hypothetical project has **three developers and 14 days** for its first release. This matters because a good design is not the one with the most features. It is the one that meets the most important needs within the available time.

### 1.1 Functional requirements: what users can do

A **functional requirement (FR)** describes a feature or action the system must support.

| Requirement | What it means in TaskSpace |
| --- | --- |
| Sign in | A user can access their account. |
| Create a task | A user can enter a title and save a new task. |
| Assign a task | A task can have a responsible team member. |
| Update status | A task can move from To Do to In Progress or Done. |
| Search and filter | A user can find relevant tasks without reading every task. |
| Workspace access | Users can access only workspaces they are authorized to use. |

**How to recognize an FR:** Ask, *“What should the user or system be able to do?”*

### 1.2 Non-functional requirements: how well the system works

A **non-functional requirement (NFR)** describes a quality of the experience or system, such as speed, reliability, security, or accessibility.

Compare these two statements:

- **Too vague:** “Search should be fast.”
- **Testable:** “Under a specified test workload of 100 concurrent users and a dataset of 1,000 tasks, the search API should have p95 response latency of at most 500 ms.”

The second statement is useful because a team can test whether it passes.

**What does p95 mean?** If you sort a large sample of response times from fastest to slowest, p95 is approximately the value at which 95% of observations are at or below that time. It is **not the average**. Also, API response time is not necessarily the same as the full time until a user sees the result.

### 1.3 Constraints, assumptions, and acceptance criteria

These terms sound similar but mean different things.

| Term | Simple meaning | TaskSpace example |
| --- | --- | --- |
| Constraint | A limit we must work within | Three developers; 14 days |
| Assumption | Something we estimate but have not confirmed | Peak traffic may be three times average |
| Acceptance criterion | A condition that tells us whether a feature works | After saving a task, refreshing the page still shows it |

**Example acceptance criterion:**

> Given an authorized workspace member has entered a valid task title, when they select Save, then the task is stored and appears in the task list. If saving fails, the UI shows a clear error and does not falsely claim success.

**Common mistake:** Treating a guessed number as a fact. Write “assumed peak multiplier: 3×” until you have real traffic measurements.

---

## 2. Decide what belongs in the first release

With limited time, we need to prioritize. **MoSCoW** is a simple way to do that:

| Priority | Meaning | Example |
| --- | --- | --- |
| **Must have** | Without it, the MVP does not solve its main problem | Authentication, task creation, task status, workspace authorization |
| **Should have** | Important, but a workable first version can launch without it | Basic search and filtering if delivery is tight |
| **Could have** | Useful improvement, not essential | Extra sorting options |
| **Won't have now** | Explicitly postponed to a later release | Real-time collaboration, attachments, analytics |

A **minimum viable product (MVP)** is the smallest useful version that solves the main user problem. It is not a broken or incomplete product.

**Real-life analogy:** A new restaurant needs a kitchen, food, staff, and a way to accept payment. It does not need a loyalty app on opening day.

**Design lesson:** Agree on the scope before building. Otherwise, “just one more feature” can consume the time needed for testing.

---

## 3. Understand traffic: requests, RPM, and RPS

When a user opens TaskSpace, the browser may send requests to load tasks, update a status, or search. A **request** is one message asking a server to perform an action or return information.

**RPS** means *requests per second*. **RPM** means *requests per minute*. They measure how frequently requests arrive.

### Worked example: convert user activity into RPS

**Given:**

- 600 active users.
- Each user sends an average of 3 API requests per minute.

**Step 1 — Find requests per minute.**

```text
Total RPM = active users × requests per user per minute
          = 600 × 3
          = 1,800 requests/minute
```

**Step 2 — Convert minutes into seconds.**

```text
Average RPS = total RPM ÷ 60
            = 1,800 ÷ 60
            = 30 requests/second
```

**Answer:** TaskSpace receives an estimated **30 RPS** under this assumed activity level.

**Why divide by 60?** One minute contains 60 seconds. The same 1,800 requests are spread across those 60 seconds.

### Estimating from daily users

If you know daily active users (DAU) and the average number of requests each makes in one day:

```text
Requests/day = DAU × requests/user/day
Average RPS = requests/day ÷ 86,400
```

There are **86,400 seconds in a day** (24 × 60 × 60). This gives a whole-day average; it does not show busy-hour spikes.

---

## 4. Average traffic versus peak traffic

**Average traffic** is the typical request rate across the period being measured. **Peak traffic** is the higher rate during busy periods.

Think of a supermarket: the number of customers per hour may be modest across the whole day, but many customers arrive after work. The checkout system must handle those busy periods, not just the daily average.

A simple early estimate uses a **peak multiplier**:

```text
Estimated peak RPS = average RPS × peak multiplier
```

### Worked example: TaskSpace peak

**Given:** Average = **80 RPS**, assumed peak multiplier = **3×**.

```text
Peak RPS = 80 × 3
         = 240 RPS
```

**Interpretation:** During busy periods, we plan for approximately **240 requests every second**.

This does **not** mean the system has been load-tested at 240 RPS. It is a planning estimate that should be checked against real usage data.

**Another example:** 40 average RPS × 4 = **160 peak RPS**.

---

## 5. How many application servers do we need?

An **application server instance** is one running copy of the server application. Several instances can share incoming traffic through a **load balancer**.

A load balancer helps distribute requests among healthy instances. It must also stop routing requests to an instance that fails.

```mermaid
flowchart LR
    U[TaskSpace users] --> LB[Load balancer]
    LB --> A[App server 1]
    LB --> B[App server 2]
    LB --> C[App server 3]
    A --> DB[(Shared database)]
    B --> DB
    C --> DB
```

### 5.1 Safe capacity is not the same as planned load

Suppose testing or an initial assumption says that **one server can safely handle 100 RPS** for our workload.

We may choose to plan for only **80% utilization**. That leaves some capacity unused for variation and unexpected demand.

```text
Planned RPS per server = safe RPS per server × target utilization
                       = 100 × 0.80
                       = 80 RPS
```

Here:

- **100 RPS** = assumed safe capacity.
- **80 RPS** = planned workload per server.
- **20 RPS** = unused modeled capacity per server at the target.

### 5.2 Calculate the minimum number of healthy servers

**Given:** Peak traffic = 240 RPS; planned load per server = 80 RPS.

```text
Required servers = round up(peak RPS ÷ planned RPS/server)
                 = round up(240 ÷ 80)
                 = 3 servers
```

We **round up** because a fraction of a server cannot be provisioned as a whole instance. For example, 2.1 servers means you need **3**, not 2.

### 5.3 Check utilization and headroom

**Utilization** tells us what fraction of total safe capacity is currently used.

```text
Total safe capacity = 3 servers × 100 RPS/server = 300 RPS
Utilization         = 240 ÷ 300 × 100 = 80%
Headroom            = 100% − 80% = 20%
Spare capacity      = 300 − 240 = 60 RPS
```

**Interpretation:** Three healthy servers meet our 80% target at peak traffic. However, this calculation has not yet considered a failed server.

> **Important:** When finding utilization, divide by **total safe capacity** (3 × 100), not by the lower planning limit (3 × 80). The planning limit is for choosing server count; safe capacity is for reporting utilization.

---

## 6. What happens when a server fails?

Systems must be designed for things going wrong. A server may restart, lose network access, or crash.

A **single-server-failure requirement** means the remaining healthy servers must still meet the agreed performance target.

### Compare three, four, and five servers

**Requirements:**

- Peak demand: **240 RPS**.
- Safe capacity: **100 RPS per server**.
- Maximum utilization target: **80%**.
- Remain within that target after **one server fails**.
- Avoid unnecessary infrastructure cost.

| Initial servers | Normal utilization | Remaining after one failure | Utilization after failure | Meets target? |
| ---: | ---: | ---: | ---: | --- |
| 3 | 240/300 = **80%** | 2 | 240/200 = **120%** | **No** |
| 4 | 240/400 = **60%** | 3 | 240/300 = **80%** | **Yes** |
| 5 | 240/500 = **48%** | 4 | 240/400 = **60%** | **Yes** |

### Why four servers is the best choice for this scenario

- **Three servers:** Lowest cost, but after one failure the remaining capacity is insufficient.
- **Four servers:** Meets both the normal and one-failure requirements.
- **Five servers:** More spare capacity, but higher cost than needed for the stated requirement.

**Decision:** Choose **four servers**, assuming all instances cost the same and no other constraint changes the result.

This is an example of an **architecture trade-off**: balancing reliability against cost.

**Important limitation:** More application servers do not automatically make the whole system reliable. The database, network, load balancer, and other dependencies can still fail or become bottlenecks.

### N+1 planning in simple words

First calculate how many **healthy** servers must remain to handle the load. Then add the number of server failures you want to tolerate.

```text
Required provisioned servers
  = required healthy servers + tolerated failed servers
  = 3 + 1
  = 4 servers
```

This simplified rule assumes identical instances and that the remaining instances can handle the workload.

---

## 7. Planning for traffic growth

Today's traffic may be smaller than next month's traffic. A capacity plan should make its growth assumptions explicit.

**Given:**

- Current traffic = **200 RPS**.
- Expected growth = **50%**.
- Safe server capacity = **100 RPS**.
- Target maximum utilization = **75%**.

**Step 1 — Calculate future traffic.**

```text
Additional traffic = 200 × 0.50 = 100 RPS
Future traffic     = 200 + 100 = 300 RPS
```

**Step 2 — Calculate planned load per server.**

```text
100 × 0.75 = 75 RPS/server
```

**Step 3 — Calculate instances.**

```text
round up(300 ÷ 75) = 4 servers
```

**Step 4 — Verify utilization.**

```text
Total safe capacity = 4 × 100 = 400 RPS
Actual utilization  = 300 ÷ 400 × 100 = 75%
Headroom            = 25%
```

**Lesson:** Growth forecasts affect the server count. Always distinguish *forecast demand* from *measured demand*.

---

## 8. Estimating data storage

Storage estimation helps us understand how much data the application may retain.

Start with the size of **one record** and the number of records.

```text
Logical storage = number of records × average size per record
```

### Worked example: TaskSpace tasks

Assume TaskSpace stores **10,000 tasks** and each task uses an estimated **2 KB** of logical data.

```text
10,000 × 2 KB = 20,000 KB = 20 MB
```

### Estimate storage after one year

Suppose users create **5,000 new tasks each month**.

```text
Monthly growth = 5,000 × 2 KB = 10 MB
12-month growth = 10 × 12 = 120 MB
Total after a year = 20 + 120 = 140 MB
```

**Answer:** Approximately **140 MB of raw logical task data**, under these assumptions.

**What is missing?** Database indexes, record metadata, backups, replicas, file attachments, and data changes. A real storage plan must consider these too.

---

## 9. Estimating network bandwidth

A server may send thousands of responses every second. **Bandwidth** describes the amount of data transferred per unit of time.

Remember:

- **B** (uppercase) means **byte**.
- **b** (lowercase) means **bit**.
- **1 byte = 8 bits**.

### Worked example

Assume:

- Peak traffic = **160 RPS**.
- Average response size = **50 KB**.

**Step 1 — Calculate data sent each second.**

```text
160 responses/second × 50 KB/response
= 8,000 KB/second
= 8 MB/second
```

**Step 2 — Convert bytes to bits.**

```text
8 MB/second × 8 = 64 megabits/second
```

**Answer:** Approximately **64 Mbps** of response payload bandwidth.

This does not include uploads, HTTP headers, TLS overhead, retries, or static files.

---

## 10. Read traffic versus write traffic

Not every API request does the same work.

- A **read** retrieves data, such as viewing or searching tasks.
- A **write** changes data, such as creating a task or updating its status.

### Worked example

Assume total traffic is **200 RPS**, with **75% reads** and **25% writes**.

```text
Read RPS  = 200 × 0.75 = 150 RPS
Write RPS = 200 × 0.25 = 50 RPS
```

**Interpretation:** The workload is read-heavy.

This matters because a read-heavy application may benefit from caching, but cached data must still be kept reasonably fresh. A write-heavy workload may place more pressure on database updates and consistency.

**Do not assume:** Every read and write costs the same amount of CPU, database work, or time.

---

## 11. Concurrency is different from throughput

These two ideas are often confused.

**Throughput** answers: *How many requests does the system process each second?*

**In-flight concurrency** answers: *How many requests are being processed at the same time, on average?*

### Everyday analogy

A coffee shop serves **50 orders per hour**. If each order takes some time to prepare, several orders can be in preparation simultaneously. Orders per hour and orders currently being prepared are different measurements.

For a stable workload, **Little's Law** gives a useful relationship:

```text
Average in-flight requests
  ≈ throughput (requests/second) × average duration (seconds)
```

### Worked example

**Given:**

- Throughput = **50 RPS**.
- Average request duration = **400 milliseconds**.

**Step 1 — Convert milliseconds to seconds.**

```text
400 ms ÷ 1,000 = 0.4 seconds
```

**Step 2 — Multiply.**

```text
50 requests/second × 0.4 seconds = 20 requests
```

**Answer:** Approximately **20 requests in flight on average**.

**Important:** This does **not** mean only 20 users are online. One user may have no active request, one active request, or several.

Use **average duration**, not p95 duration, for this average relationship.

---

## 12. A simple TypeScript capacity calculator

After understanding the formulas manually, you can automate repeated calculations.

```ts
type CapacityPlan = {
  averageRps: number;
  peakMultiplier: number;
  safeRpsPerServer: number;
  targetUtilization: number; // 0.8 means 80%
  toleratedServerFailures: number;
};

function estimateServers(plan: CapacityPlan) {
  const {
    averageRps,
    peakMultiplier,
    safeRpsPerServer,
    targetUtilization,
    toleratedServerFailures,
  } = plan;

  if (
    !Number.isFinite(averageRps) ||
    averageRps < 0 ||
    !Number.isFinite(peakMultiplier) ||
    peakMultiplier < 1 ||
    !Number.isFinite(safeRpsPerServer) ||
    safeRpsPerServer <= 0 ||
    !Number.isFinite(targetUtilization) ||
    targetUtilization <= 0 ||
    targetUtilization > 1 ||
    !Number.isInteger(toleratedServerFailures) ||
    toleratedServerFailures < 0
  ) {
    throw new Error("Invalid capacity planning inputs");
  }

  const peakRps = averageRps * peakMultiplier;
  const plannedRpsPerServer =
    safeRpsPerServer * targetUtilization;

  const healthyServersNeeded =
    Math.ceil(peakRps / plannedRpsPerServer);

  const provisionedServers =
    healthyServersNeeded + toleratedServerFailures;

  const normalUtilization =
    provisionedServers === 0
      ? 0
      : peakRps / (provisionedServers * safeRpsPerServer);

  return {
    peakRps,
    healthyServersNeeded,
    provisionedServers,
    normalUtilization,
  };
}

const result = estimateServers({
  averageRps: 80,
  peakMultiplier: 3,
  safeRpsPerServer: 100,
  targetUtilization: 0.8,
  toleratedServerFailures: 1,
});

// peakRps: 240
// healthyServersNeeded: 3
// provisionedServers: 4
// normalUtilization: 0.6 (60%)
```

**Why code comes after the math:** A calculator can produce a number, but you still need to understand the assumptions and decide whether the result is appropriate.

This is a learning example, not a production autoscaling system.

---

## 13. Common mistakes and how to avoid them

| Mistake | Better approach |
| --- | --- |
| “Our average is 80 RPS, so we only need to support 80.” | Estimate and validate peak traffic too. |
| Rounding 2.4 servers down to 2 | Round **up** to 3 whole instances. |
| Treating 80 RPS planned load as the server's safe capacity | Keep planned load and safe capacity separate. |
| Checking utilization only when all servers work | Recalculate after the required number of failures. |
| Saying four servers guarantee uptime | Check database, load balancer, network, and dependencies. |
| Confusing 8 MB/s with 8 Mbps | Convert bytes to bits using ×8. |
| Forgetting that 400 ms is 0.4 seconds | Convert units before using formulas. |
| Calling 20 in-flight requests “20 active users” | Requests and users are different quantities. |
| Reporting 140 MB as total database disk usage | Label it raw logical data; account for overhead separately. |
| Presenting an estimate as a benchmark result | Mark assumptions and measure before making production claims. |

---

## 14. Interview practice: explain the reasoning

**Q1. How would you start designing TaskSpace?**

Clarify users, functional requirements, non-functional requirements, constraints, and the first-release scope. Then estimate scale, identify risks, propose a simple architecture, and explain how you would test it.

**Q2. Why is average traffic not enough for server sizing?**

Because traffic is not evenly distributed. Busy periods can create much higher demand than the daily average.

**Q3. Why leave headroom?**

Unused capacity gives the system room for demand variation, small spikes, and some operational changes. It is not a guarantee against every failure.

**Q4. How do you decide between three and four servers?**

First check normal peak utilization. Then simulate the required failure. In our example, three servers exceed the 80% target after one failure, while four servers still meet it.

**Q5. How would you explain the extra cost of four servers?**

The additional instance is justified by the explicit requirement to continue serving peak traffic within the utilization target after one server fails. If that requirement changed, the cost decision could change too.

**Q6. What would you measure before using these estimates in production?**

Real traffic patterns, latency, error rates, safe throughput under load, database performance, response sizes, and behavior during failure tests.

---

## 15. Formula cheat sheet

All units in the examples use **decimal** KB/MB/GB: 1 KB = 1,000 bytes, 1 MB = 1,000,000 bytes. Binary KiB/MiB use 1,024-based units.

| What to find | Formula |
| --- | --- |
| Requests per minute | Active users × requests/user/minute |
| Requests per second | RPM ÷ 60 |
| Requests per day | DAU × requests/user/day |
| Average RPS from daily traffic | Requests/day ÷ 86,400 |
| Peak RPS | Average RPS × peak multiplier |
| Planned RPS per server | Safe RPS/server × target utilization fraction |
| Minimum healthy servers | Round up(peak RPS ÷ planned RPS/server) |
| Servers with N-failure allowance | Minimum healthy servers + N |
| Total safe capacity | Healthy servers × safe RPS/server |
| Utilization % | Demand RPS ÷ total safe capacity × 100 |
| Headroom % | 100 − utilization % |
| Spare capacity (RPS) | Total safe capacity − demand RPS |
| Raw storage | Records × bytes/record |
| Storage growth | New records/period × bytes/record |
| Data transfer per second | RPS × bytes/response |
| Bandwidth (Mbps) | RPS × bytes/response × 8 ÷ 1,000,000 |
| Read RPS | Total RPS × read fraction |
| Write RPS | Total RPS × write fraction |
| Average in-flight requests | RPS × mean duration in seconds |

### Five numbers worth remembering from TaskSpace

- **80 average RPS × 3** = **240 peak RPS**.
- **100 safe RPS/server × 80%** = **80 planned RPS/server**.
- **240 ÷ 80** = **3 healthy servers needed**.
- **3 healthy + 1 failure allowance** = **4 provisioned servers**.
- **240 ÷ (3 × 100) × 100** = **80% utilization after one failure**.

---

## 16. Test your understanding

Try these questions **without looking at the answers above**:

1. If 900 users each make 2 requests per minute, what is the average RPS?
2. If average traffic is 60 RPS and the peak factor is 4, what is peak RPS?
3. A server has safe capacity 120 RPS and target utilization 75%. What is the planned RPS per server?
4. With peak demand 270 RPS, how many healthy servers from Question 3 are required?
5. If one server must be allowed to fail while the target still holds, how many identical servers should be provisioned?
6. What is the difference between 50 RPS and 50 concurrent requests?
7. Why might a four-server configuration still experience an outage?

**Self-check guidance:** Show your units, write the formula, explain your assumptions, and round up only when calculating whole server counts.

---

## 17. What happens next?

These notes capture **guided learning**, not a completed independent design.

- [x] Requirements, prioritization, traffic, storage, bandwidth, concurrency, and capacity trade-off exercises.
- [ ] **TaskSpace practical design lab:** independently define requirements, estimates, and failure assumptions.
- [ ] **Independent 100-mark assessment:** demonstrate the reasoning without step-by-step hints.
- [ ] Review mistakes and record actual evidence in [PROGRESS.md](../../PROGRESS.md).

For broader Pillar 1 material, see the pillar overview (discuss and practice in ChatGPT). For additional formulas, see the revision reference (discuss and practice in ChatGPT).
