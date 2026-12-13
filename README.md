# Aryan Saraf

I build small tools to explore how software behaves under load.

### [QueueLab](https://github.com/sarafaryan/queuelab)  ·  JavaScript

What happens when 30 jobs arrive every second and only 10 workers are available? Simulate a traffic spike, take workers offline, and watch retries build up in a live queue.

**[Try the simulator ↗](https://sarafaryan.github.io/queuelab/)**

### [latency-diff](https://github.com/sarafaryan/latency-diff)  ·  Python

A command-line tool for catching slow requests that averages can hide. Compare two CSV traces by route and flag changes that exceed a p95 latency budget.

| Example route | Median before → after | p95 before → after |
| :--- | ---: | ---: |
| `/feed` | 44 → 37 ms | 67 → 60 ms |
| `/search` | 99 → 99 ms | 144 → **179 ms** |

[Run the example ↗](https://github.com/sarafaryan/latency-diff#try-it)
