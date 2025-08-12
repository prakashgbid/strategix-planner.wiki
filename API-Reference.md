# Strategix API Reference

## Core Module

### `core.System`

Main system class for Strategix.

#### Constructor

```python
System(config: Optional[Dict[str, Any]] = None)
```

**Parameters:**
- `config` (dict, optional): Configuration dictionary

#### Methods

##### `process(data: Any) -> Any`

Process input data.

**Parameters:**
- `data`: Input data to process

**Returns:**
- Processed result

**Example:**
```python
result = system.process(data)
```

##### `batch_process(data_list: List[Any]) -> List[Any]`

Process multiple items in batch.

**Parameters:**
- `data_list`: List of items to process

**Returns:**
- List of processed results

##### `get_status() -> Dict[str, Any]`

Get current system status.

**Returns:**
- Dictionary containing status information

## Utils Module

### `utils.setup_logger`

Setup logging for the system.

```python
logger = setup_logger(name: str, level: str = "INFO")
```

### `utils.validate_input`

Validate input data.

```python
is_valid = validate_input(data: Any) -> bool
```

## Types Module

### Type Definitions

```python
from strategix.types import (
    ConfigType,
    ResultType,
    StatusType
)
```

## Exceptions

### `StrategixError`

Base exception for all Strategix errors.

### `ConfigurationError`

Raised when configuration is invalid.

### `ValidationError`

Raised when validation fails.
