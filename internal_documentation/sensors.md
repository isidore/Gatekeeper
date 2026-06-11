# Sensors

Sensors detect what's wrong. They run a tool and append issues to the shared bag.

## Role in the Pipeline

```
{} --> sensor --> { "issues": [{ "errorKey": "...", "details": { ... } }] }
```

Sensors are **additive** — they append to the issues list. Start with an empty bag and run as many sensors as you need.

## Input / Output

### Input
```json
{ "issues": [] }
```

### Output
```json
{
  "issues": [
    {
      "errorKey": "max-params",
      "details": {
        "filePath": "/repo/src/billing.ts",
        "messages": [
          {
            "ruleId": "max-params",
            "message": "Function 'chargeCard' has too many parameters (5). Maximum allowed is 3.",
            "line": 2,
            "column": 22,
            "severity": 2
          }
        ]
      }
    }
  ]
}
```

## Composability

Sensors are composable — this is their key value. You can mix and match:

| Wrapper | Purpose |
|---|---|
| **Multi Sensor** | Run several sensors (e.g. TypeScript linter, Java linter, Coverage) and merge results |
| **Limit** | Cap results (e.g. limit to 10 issues) |
| **Fail Fast** | Stop after the first issue |
| **Change Set** | Only run on recently changed files |
| **Cache Sensor** | Cache results to avoid re-running expensive checks |
| **External CLI** | Wrap any command-line tool as a sensor |
| **Custom Sensor** | Write your own |

Compose the sensor that's right for your project. Customize the pieces you need.

## Determinism

Sensors should be fully deterministic. Detection is mechanical and certain — no judgment involved. Push every rule as far left as possible; only what truly needs judgment should reach the AI.

Example sensor output for a complexity violation:
```json
{
  "errorKey": "complexity",
  "value": 12,
  "max": 5,
  "loc": "billing.py:42"
}
```

## Plugin

A plugin's sensor answers: **how do you run your tool?**

The sensor is the first of three plugin components:
1. **Sensor** — how to run your tool
2. Mapper — how to route its output
3. Guide — what prompt to give the AI
