# Final Project — Weather Advisor Application

Course: ITMO 544 Cloud Computing / Cloud Security

## Overview

Weather Advisor is a two-tier AWS application built with Python infrastructure code and Node.js Express services.

Users enter:
- a date within the next 7 days
- a 5-digit US ZIP code
- a clothing category
- an email address

The report shows Morning and Night values for temperature, wind, visibility, UV, humidity, rain, snow, road advice, dressing advice, and accessories.

## Architecture

```mermaid
flowchart TB
    Internet["Public Internet"] --> ALB["AWS Application Load Balancer<br/>us-east-2"]

    ALB -->|Port 8080| A
    ALB -->|Port 8081| W

    subgraph Advisor["Tier 1 — Advisor"]
        direction TB
        A["EC2 + Auto Scaling Group<br/>advisor-app/app.js<br/>Application port 3000"]
        A --> AF["User interface<br/>Input validation<br/>Weather reports<br/>AI comparison<br/>Email delivery"]
        AF --> AI["Google Gemini<br/>DeepSeek via OpenRouter<br/>Claude Haiku via OpenRouter"]
        AF --> AD["DynamoDB report cache<br/>API usage counters"]
        AF --> SSM["SSM Parameter Store<br/>Encrypted API keys"]
        AF --> SNS["Amazon SNS<br/>Email delivery"]
    end

    subgraph Weather["Tier 2 — Weather"]
        direction TB
        W["EC2 + Auto Scaling Group<br/>weather-app/app.js<br/>Application port 3000"]
        W --> WF["ZIP validation<br/>Geographic coordinates<br/>Weather measurements<br/>Morning and Night aggregation"]
        WF --> WP["National Weather Service<br/>Open-Meteo<br/>Zippopotam.us"]
        WF --> WD["DynamoDB weather cache<br/>TTL expiration"]
    end

    A -.->|Weather facts via ALB| W

    subgraph Automation["Python Infrastructure Automation"]
        CREATE["create_weather_stack.py"]
        DELETE["delete_weather_stack.py"]
    end

    classDef advisor fill:#eef4ff,stroke:#2563eb,color:#172554
    classDef weather fill:#edf8ef,stroke:#16a34a,color:#14532d
    classDef aws fill:#fff3df,stroke:#d97706,color:#78350f

    class A,AF,AI,AD advisor
    class W,WF,WP,WD weather
    class ALB,SSM,SNS aws
```

Both application tiers use separate IAM roles and Auto
Scaling Groups. Python scripts provision and remove the
AWS infrastructure.

Advisor tier:
- public form on ALB port 8080
- validates user input
- calls the Weather tier
- reads Gemini and OpenRouter API keys from SSM
- generates and validates AI advice
- compares Gemini, DeepSeek and Claude Haiku
- stores short-lived reports and Gemini call counters in DynamoDB
- handles SNS email delivery

Weather tier:
- weather data service on ALB port 8081
- validates ZIP/date
- converts ZIP to coordinates
- calls weather APIs
- normalizes Morning/Night data
- derives Rain and Snow categories
- caches facts in DynamoDB

## Data Sources

- Zippopotam.us: ZIP to coordinates
- National Weather Service: primary US weather forecast source
- Open-Meteo: visibility, UV, humidity, precipitation, snowfall, timezone, and supported fallback values

Morning is 06:00-11:59 local time.
Night is 18:00-23:59 local time.

Weather facts come from APIs and application code. Gemini is used only for advice.

## Gemini

The Gemini key is stored in SSM Parameter Store.

Only the Advisor tier may read the key.

Gemini receives weather facts and the selected clothing category. The user's email address is never sent to Gemini.

Gemini returns structured advice for:
- road conditions
- dressing
- accessories

If Gemini fails or the daily call cap is reached, the application uses rule-based fallback advice.


## Experimental AI Model Comparison

The application includes an experimental comparison of three models:

| Model | Provider | Model identifier |
|---|---|---|
| Gemini | Google | gemini-3.1-flash-lite |
| DeepSeek | OpenRouter | deepseek/deepseek-v4.1-flash-1017 |
| Claude Haiku | OpenRouter | anthropic/claude-haiku-5.5 |

All three models receive the same normalized weather facts,
clothing category, system instructions, temperature of 0.2,
and required Morning/Night JSON structure.

The models generate advice, not weather measurements.

### Evaluation methodology

| Criterion | Maximum points |
|---|---:|
| Valid JSON schema | 40 |
| Six complete advice fields | 30 |
| Avoidance of prohibited numeric claims | 20 |
| Response within the 15-second scoring threshold | 10 |
| Total | 100 |

The application also displays latency, token usage,
API cost and actual model outputs when available.

### Live AWS benchmark results

Location: Chicago, IL 60609.
Report date: December 2, 2026.

| Run | Model | Schema | Fields | Prohibited numbers | Latency | Tokens | API cost | Score |
|---|---|---|---|---:|---:|---:|---:|---:|
| 1 | Gemini | PASS | 6/6 | 0 | 1210 ms | N/A | N/A | 100 |
| 1 | DeepSeek | PASS | 6/6 | 7 | 6986 ms | 1607 | $0.000647 | 80 |
| 1 | Claude Haiku | PASS | 6/6 | 6 | 4170 ms | 1779 | $0.000478 | 80 |
| 2 | Gemini | PASS | 6/6 | 0 | 2340 ms | N/A | N/A | 100 |
| 2 | DeepSeek | PASS | 6/6 | 4 | 2701 ms | 1306 | $0.000460 | 80 |
| 2 | Claude Haiku | PASS | 6/6 | 0 | 4209 ms | 1712 | $0.000444 | 100 |

Combined reported OpenRouter cost: $0.002029.

Gemini token usage and cost were not reported by the
benchmark interface and are therefore marked N/A.

These are two illustrative live executions, not a
statistically conclusive comparison. Model responses,
latency and scores may vary across requests.

### Reliability and deployment

- API credentials are stored as SSM SecureString parameters.
- The Advisor tier retrieves the required API credentials.
- Daily comparison requests are limited through DynamoDB.
- Provider failures are reported individually.
- EC2 applications use Node.js 22.
- Large EC2 user-data payloads use native gzip compression.
- The original two-tier Python deployment architecture is preserved.

### Updated deployment verification

- Advisor JavaScript syntax: PASS
- Weather JavaScript syntax: PASS
- Offline tests: 9 passed, 9 deselected
- Advisor public endpoint: HTTP 200
- Weather public endpoint: HTTP 200
- Live Gemini advice generation: PASS
- Live three-model comparison: PASS


## Email

Amazon SNS is used instead of SES.

Flow:
1. User clicks Email this report.
2. SNS sends a subscription confirmation the first time.
3. Recipient confirms the subscription.
4. User clicks Email this report again.
5. The report is delivered.

Each subscription has a recipient-specific filter policy so one user's report is not delivered to another subscriber.

## DynamoDB

Two PAY_PER_REQUEST tables are used:
- Weather facts table
- Advisor reports / Gemini and comparison counter table

TTL uses the `expires_at` attribute.

## Security

Separate IAM roles are used for Weather and Advisor.

Weather role:
- required DynamoDB access to the Weather facts table only

Advisor role:
- required DynamoDB access to the Advisor table
- SSM GetParameter for the Gemini and OpenRouter keys
- SNS Subscribe, Publish and ListSubscriptionsByTopic for the single project topic

Application port 3000 is reachable only from the ALB security group.

## Deployment

All deployment code is Python.

There are no `.sh` files and no Bash user-data.

Create the stack:

`python3 create_weather_stack.py`

Delete the stack:

`python3 delete_weather_stack.py`

The ALB DNS changes after the stack is deleted and recreated.

## Testing

Latest offline test result:

`9 passed, 9 deselected`

Live AWS tests completed successfully:
- Advisor health returned HTTP 200
- Weather health returned HTTP 200
- public form returned HTTP 200
- weather request returned Morning and Night facts
- report contained all ten required rows
- live report used Gemini advice
- SNS confirmation email arrived
- confirmed recipient received the actual Weather Advisor report
- delete script completed successfully
- stack recreated successfully

## Cost Control

The project uses:
- two small EC2 instances
- one ALB
- DynamoDB PAY_PER_REQUEST
- SSM standard encrypted parameters
- SNS email
- Gemini usage with a daily call cap
- OpenRouter spending limit
- DynamoDB-backed daily comparison limit
- API request timeouts and rate controls

The stack is deleted when testing is complete.

## Presentation

1. Run `python3 create_weather_stack.py`.
2. Share the Advisor URL.
3. Allow classmates to test the form.
4. Show IAM and CloudTrail if requested.
5. Present design decisions and differences from earlier course work.
6. Run `python3 delete_weather_stack.py`.
7. Show that the project resources were removed.

## Main Files

- `advisor-app/`
- `weather-app/`
- `stack/`
- `tests/`
- `testing/`
- `create_weather_stack.py`
- `delete_weather_stack.py`
- `GRADUATE_CHECKLIST.md`
- `README.md`

## Reflection

The final design moved away from the older RDS-centered implementation and uses DynamoDB for short-lived application state. This works better with replaceable Auto Scaling instances.

SNS was selected instead of SES because SNS supports explicit recipient confirmation without requiring SES production access for arbitrary classroom recipients.

The system keeps weather facts, derived categories and AI advice separate. APIs provide facts, application code derives categories, and AI models provide advice only. The comparison feature extends the Advisor tier without replacing the original cloud architecture.
