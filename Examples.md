# Strategix Examples

## Basic Example

```python
from strategix import core

# Simple usage
system = core.System()
result = system.process("Hello World")
print(result)
```

## Advanced Examples

### Example 1: Batch Processing

```python
from strategix import core

system = core.System()

# Process multiple items
data_list = ["item1", "item2", "item3"]
results = system.batch_process(data_list)

for item, result in zip(data_list, results):
    print(f"{item}: {result}")
```

### Example 2: Custom Configuration

```python
from strategix import core

# Advanced configuration
config = {
    "mode": "production",
    "max_workers": 8,
    "timeout": 60,
    "retry_count": 3
}

system = core.System(config=config)
result = system.process(complex_data)
```

### Example 3: Error Handling

```python
from strategix import core
from strategix.exceptions import ValidationError

system = core.System()

try:
    result = system.process(invalid_data)
except ValidationError as e:
    print(f"Validation failed: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
```

### Example 4: Monitoring and Metrics

```python
from strategix import core
import time

system = core.System()
system.enable_monitoring()

# Process data
for i in range(100):
    system.process(f"data_{i}")
    time.sleep(0.1)

# Get metrics
metrics = system.get_metrics()
print(f"Total processed: {metrics['total']}")
print(f"Success rate: {metrics['success_rate']}%")
print(f"Average time: {metrics['avg_time']}ms")
```

## Integration Examples

### Integration with Flask

```python
from flask import Flask, request, jsonify
from strategix import core

app = Flask(__name__)
system = core.System()

@app.route('/process', methods=['POST'])
def process_endpoint():
    data = request.json
    result = system.process(data)
    return jsonify(result)

if __name__ == '__main__':
    app.run()
```

### Integration with AsyncIO

```python
import asyncio
from strategix import core

async def async_process(data):
    system = core.System()
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(None, system.process, data)
    return result

async def main():
    tasks = [async_process(f"data_{i}") for i in range(10)]
    results = await asyncio.gather(*tasks)
    print(results)

asyncio.run(main())
```
