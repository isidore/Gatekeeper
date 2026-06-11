# General Pattern
```mermaid
graph TD
    subgraph sg[ ]
        direction LR
        si["{issues: []}"] --> sensor --> so["{issues: [{errorKey, details}]}"]
    end
    subgraph mg[ ]
        direction LR
        mi["{issues: [{errorKey, details}]}"] --> mapper --> mo["function(details)"]
    end
    subgraph gg[ ]
        direction LR
        gi["function(details)"] --> guide --> go["errorCode, consoleOutput"]
    end
    sg --> mg --> gg
```

# Bags

Bags are hash maps. They allow you to add any information that you want and extract any information that we want as it goes along the pipeline. They're very extensible but require documentation as to what you would expect.

# Plugin

- Here is how you run the sensor
- Here is how you map the sensor's output to our format
- Here are the prompts you give for those errors

## API Pattern

### Empty

This is the base case where there are no issues found.

```json
{
  "issues": []
}
```

### With Issues

```json
{
  "issues": [
    {
      "errorKey": "max-params",
      "details": {}
    }
  ]
}
```

### Sample Input

Mainly the inputs would be empty: `{}` or `""`

Parameters would be things like:
```json
{
  "limit_results": 10,
  "include_file_paths": ["src/"],
  "exclude_file_paths": ["node_modules/"]
}
```

# Sensor

Sensors detect what's wrong and append issues to the bag. See [sensors.md](sensors.md) for details.

# Mapper

`{issues, fixerMap}` → mapper → `function(details)`

See [mappers.md](mappers.md) for details.

# Guide

`function(details)` → guide → `errorCode + consoleOutput`

### Sample Function

Send instructions back to the AI via standard output:
```python
def fix(details):
    prompt(f"""
      Please encapsulate the parameters into useful object in {details['filePath']} to cleanup this linting error: {details['messages'][0]['message']}
    """)
```

Run a program to fix the error:
```python
def fix(details):
    run_command("eslint --fix", cwd=details['filePath'])
```

### Error Code

- `0`: this error is fixed
- `1`: error not fixed yet
