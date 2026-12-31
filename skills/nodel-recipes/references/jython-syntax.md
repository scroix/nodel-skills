# Jython 2.5 Syntax Reference

Nodel recipes run on the bundled Jython 2.5.4-rc1 runtime (Python 2.5 syntax on the JVM). This reference covers syntax differences from modern Python.

## Contents

- [Critical syntax differences](#critical-syntax-differences)
- [Available built-ins](#available-built-ins)
- [Common patterns](#common-patterns)

## Critical Syntax Differences

### Exception Handling

```python
# CORRECT - Python 2.5 syntax
try:
    result = risky_operation()
except Exception, e:
    console.error('Failed: %s' % e)

# WRONG - Python 3 syntax
try:
    result = risky_operation()
except Exception as e:  # SyntaxError!
    console.error(f'Failed: {e}')  # f-strings don't exist!
```

`Exception` covers Python errors only. `get_url`, `json_decode` and other toolkit calls raise Java exceptions, so catch both around them:

```python
from java.lang import Exception as JavaException

try:
    reply = get_url(url)
except (Exception, JavaException), e:
    console.error('Error: %s' % e)
```

### String Formatting

```python
# CORRECT - % formatting (always works)
message = 'Device %s at port %d' % (name, port)
message = 'Status: %(level)s - %(message)s' % {'level': 0, 'message': 'OK'}

# WRONG - f-strings (Python 3.6+)
message = f'Device {name} at port {port}'  # SyntaxError!

# WRONG - .format() (Python 2.6+)
message = 'Device {} at port {}'.format(name, port)  # AttributeError - method doesn't exist in 2.5
```

### Print Statement

```python
# Works and appears as gray "out" lines in Nodel console
print 'legacy style'
print('function style')

# Preferred for severity-aware logging
console.info('Message here')
console.log('Debug message')
```

### Integer Division

```python
# In Python 2, / is integer division for integers
result = 5 / 2  # Returns 2, not 2.5

# For float division
result = 5.0 / 2  # Returns 2.5
result = float(5) / 2  # Returns 2.5
```

### Dictionary Methods

```python
# CORRECT - Python 2 style
for key in mydict.keys():
    pass
for key, value in mydict.items():
    pass

# dict.iteritems() available but items() is fine
# dict.viewitems() does NOT exist
```

### Limited `with` Statement Support

```python
# The with statement requires a future import in Python 2.5
from __future__ import with_statement

# Then you can use it
with open('file.txt') as f:
    content = f.read()

# Alternative without import - use try/finally
f = open('file.txt')
try:
    content = f.read()
finally:
    f.close()
```

**Note:** In Nodel recipes, prefer try/finally for compatibility, or verify `with` works in your Jython version.

### Exception Introspection

```python
import sys

try:
    do_work()
except:
    exc_type, exc_value, exc_tb = sys.exc_info()
    console.error('Failed: %s' % exc_value)
```

### Class Definitions

```python
# Inherit from object for new-style classes
class MyClass(object):
    def __init__(self):
        pass

# Old-style class (avoid)
class OldStyle:
    pass
```

### No Set Literals

```python
# CORRECT
my_set = set([1, 2, 3])

# WRONG - Set literals (Python 2.7+)
my_set = {1, 2, 3}  # SyntaxError in Python 2.5
```

### No Dictionary Comprehensions

```python
# CORRECT - Use dict()
result = dict((k, v*2) for k, v in items)

# WRONG - Dict comprehensions (Python 2.7+)
result = {k: v*2 for k, v in items}  # SyntaxError!
```

### Conditional Expressions

```python
# CORRECT - Ternary exists in 2.5
result = 'on' if power else 'off'
```

### Lambda Functions

```python
# Lambdas work but have limitations
process = lambda x: x * 2

# For complex logic, use def
def process(x):
    if x > 0:
        return x * 2
    return 0
```

## Available Built-ins

### Safe to Use

- `len()`, `range()`, `enumerate()`
- `str()`, `int()`, `float()`, `bool()`
- `long()` (useful for Java interop values)
- `list()`, `dict()`, `tuple()`, `set()`
- `map()`, `filter()`, `reduce()` (reduce is built-in)
- `sorted()`, `reversed()`
- `min()`, `max()`, `sum()`
- `abs()`, `round()`
- `isinstance()`, `type()`
- `getattr()`, `setattr()`, `hasattr()`

### JSON Handling

```python
# Nodel provides json helpers
obj = json_decode('{"key": "value"}')
text = json_encode({'key': 'value'})

# Don't try to import json module
```

### Common Standard Modules

```python
import re
import socket
import struct
```

These are available in Jython and commonly used in Nodel recipes.

### Version-Limited or Unmanaged APIs

- `collections.OrderedDict` - Not in 2.5
- `collections.Counter` - Not in 2.5
- `argparse` - Not in 2.5
- `logging` exists in the Python standard library, but Nodel's `console` integrates with the node console levels
- `subprocess` and `urllib2` are not Nodel-managed; prefer `Process`/`quick_process` and `get_url` so lifecycle and instrumentation stay with the node toolkit

## Common Patterns

### Safe Dictionary Access

```python
# A plain Python dict takes a default. A map from json_decode or an action argument does not
value = mydict.get('key', 'default')
value = dict(decoded).get('key', 'default')

# Check existence
if 'key' in mydict:
    value = mydict['key']
```

### List Operations

```python
# Append
items.append(value)

# Extend
items.extend([1, 2, 3])

# Insert at position
items.insert(0, value)

# Remove
items.remove(value)
del items[0]
```

### String Operations

```python
# Unicode string literal
title = u'Delta steps'

# Split and join
parts = 'a,b,c'.split(',')
result = ','.join(parts)

# Strip whitespace
clean = '  text  '.strip()

# Find substring
pos = text.find('needle')  # Returns -1 if not found
if 'needle' in text:
    pass

# Replace
result = text.replace('old', 'new')

# Case conversion
upper = text.upper()
lower = text.lower()
```

### None Checks

```python
# Check for None
if value is None:
    pass
if value is not None:
    pass

# Truthy check (includes None, empty string, 0, empty list)
if value:
    pass
if not value:
    pass
```
