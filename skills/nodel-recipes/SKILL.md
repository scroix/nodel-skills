---
name: nodel-recipes
description: Author or modify Nodel script.py recipes with the bundled Jython 2.5 runtime and Nodel toolkit. Use for recipe actions, events, parameters, timers, device protocols, automation, and integration logic. Do not use for Nodel platform source changes, live-host REST operations, or index.xml, CSS, and JavaScript dashboard work.
---

# Nodel Recipe Development

Create and revise Nodel `script.py` recipes for device control, automation, and integration work.

## Workflow

1. Inspect the existing recipe, parameter values, bindings, and node logs before changing behavior.
2. Define parameters and public action/event schemas before protocol or device logic.
3. Initialize connections and timers only after parameters are available.
4. Keep protocol callbacks small: parse input, update connection state, and emit stable events.
5. Add cleanup for long-running connections, timers, or processes.
6. Exercise the recipe on a disposable or non-production node and inspect `err` console entries.

## Recipe Layout

```text
My Recipe/
├── script.py
└── content
    ├── index.xml
    ├── css
    │   └── custom.css
    └── js
        └── custom.js
```

Only `script.py` is required.

## Critical Runtime Constraint

Nodel runs node scripts with the bundled Jython 2.5.4-rc1 runtime. Use Python 2.5-era syntax and APIs.

```python
from java.lang import Exception as JavaException

try:
    reply = json_decode(get_url('http://192.168.1.100/status'))
except (Exception, JavaException), e:
    console.error('Operation failed: %s' % e)
```

Do not use Python 3 exception syntax, f-strings, dictionary comprehensions, set literals, or APIs added after Python 2.5. Do not assume CPython packages are available.

## Gotchas

These fail quietly or only at run time.

- `except Exception, e` misses Java exceptions, which is what `get_url`, `json_decode` and the `create_*` calls raise. Use `except (Exception, JavaException), e` with `from java.lang import Exception as JavaException`, or a bare `except:`.
- `Parameter` has no `default`. An unset parameter is `None`. Fall back in code (`param_port or DEFAULT_PORT`) and put the value in the schema as `'hint'` so the web form shows it.
- `json_decode` accepts only a top-level object. Wrap an array first: `json_decode('{"items": %s}' % text)['items']`.
- Decoded objects and object arguments are Java maps. `d['k']`, `d.get('k')` and `'k' in d` work. `d.get('k', x)`, `.items()` and `.keys()` raise. For a default, copy first: `dict(d).get('k', x)`.
- `@local_action({...})` takes metadata from its dict only. A JSON docstring is read only on `def local_action_Name` and `def remote_event_Name`.
- `@local_action` replaces the function with an action object, so calling `Power('On')` raises. Put shared logic in a plain function, or use `Power.call('On')`.
- While `script.py` is loading, `local_event_X.emit()` and `remote_action_X.call()` raise and abort the load. On v2.2.1.561 and older, so do `create_remote_action()`, `create_remote_event()` and `@remote_event`. Doing all of this inside `main()`, `@after_main` or a callback works on every host.
- If `main()` or an `@after_main` function raises, the node's timers and connections never start.
- A `Timer` first fires after one full interval, including after `start()`. For an earlier first tick, pass a delay: `Timer(poll, 30, 1)`.
- `tcp.send()` drops data silently while disconnected. Track the connection, then report or queue the command.
- `TCP` appends `\n` to anything that does not already end in a send delimiter. Set `sendDelimiters='\r'` for a device that expects a bare carriage return.
- A `Process` starts with the node and relaunches after every exit. When the app must stay down, call `stop()` at load and again in the `stopped` callback, which receives the exit code.
- A dashboard `<status>` shows only `{'level': 0-5, 'message': '...'}`. Give the `Status` event that shape.

## Minimal Recipe Shape

```python
param_ipAddress = Parameter({
    'title': 'IP Address',
    'schema': {'type': 'string'}
})

local_event_Power = LocalEvent({'schema': {'type': 'string'}})
local_event_Status = LocalEvent({'schema': {'type': 'object', 'properties': {
    'level': {'type': 'integer'}, 'message': {'type': 'string'}}}})

@local_action({'schema': {'type': 'string'}})
def Power(arg):
    local_event_Power.emit(arg)

def main():
    console.info('Node starting')

@after_main
def setup():
    local_event_Status.emit({'level': 0, 'message': 'Ready'})

@at_cleanup
def cleanup():
    console.info('Node stopping')
```

Use schemas that match the values actions accept and events emit. Prefer explicit state variables updated by protocol callbacks over probing undocumented internals.

## References

- Read [`references/jython-syntax.md`](references/jython-syntax.md) whenever writing language syntax, imports, exception handling, collection code, or standard-library calls.
- Read [`references/toolkit-api.md`](references/toolkit-api.md) when using parameters, actions, events, timers, lifecycle decorators, network protocols, HTTP, processes, utilities, or node-state helpers.
- Read [`references/patterns.md`](references/patterns.md) when implementing polling, health status, state arbitration, binary protocols, HTTP integrations, dynamic bindings, process control, chained operations, logging, or parameter validation.

## Completion Check

- Keep syntax compatible with Jython 2.5.
- Confirm every toolkit symbol and option against the toolkit reference.
- Emit event values that match their declared schemas.
- Handle connection failure, malformed responses, and shutdown without leaving background work running.
