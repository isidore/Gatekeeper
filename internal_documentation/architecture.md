# general pattern
```mermaid
graph TD
    subgraph sg[ ]
        direction LR
        si["{}"] --> sensor --> so["{errorKey, details}"]
    end
    subgraph mg[ ]
        direction LR
        mi["{json, functionMap}"] --> mapper --> mo["function(details)"]
    end
    subgraph gg[ ]
        direction LR
        gi["{details}"] --> guide --> go["errorCode, consoleOutput"]
    end
    sg --> mg --> gg
```

# Bags

Bags are hash maps. They allow you to add any information that you want and extract any information that we want as it goes along the pipeline. They're very extensible but require documentation as to what you would expect.
# Plugin

- Here is how you run the sensor
- Here is how you map the seonors output to our format
- Here are the prompts you give for those errors



## API pattern

### Empty

This is the base case where there are no issues found.

```json
{
  "issues": []
}
```

### With Issues

json --> sensor -->
```json
{
  "issues":
[
  {
    "errorKey": "max-params",
    "details": 
      {
      }
  }
]
}
```
### Sample Input
Mainly the inputs would be empty: `{}` or ``

Parameters would be things like:
```json
{
  "limit_results": 10,
  "include_file_paths": ["src/"],
  "exclude_file_paths": ["node_modules/"]
}
```


### Sample Lint Output

```json
{
  "issues": [
  {
    "errorKey": "max-params",
    "details": 
    {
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
```
# Sensor

Sensors are composable. This is why they're so valuable.


- Multi sensors
- Cascading sensors
- External wrapper 
- Fail fast sensor
- Recent file only sensor
- Cache sensor 

# Mapper

json, fixerMap <key:function> --> mapper --> function(details)

# Guide

function(details) --> guide --> errorcode + console out
guide

### Sample Function
Send instructions back to the AI via the standard output
```python
def fix(details):
    prompt(f"""
      Please encapsulate the parameters into useful object in {details['filePath']} to cleanup this linting error: {details['messages'][0]['message']}
    """)
```

Run a program to fix the error
``` python
def fix(details):
    run_command("eslint --fix", cwd=details['filePath'])
```

### error code

0: this error is fixed
1: error not fixed yet