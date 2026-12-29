# Why a second Python run starts fresh in Pikopy

[Open the Python editor](https://pikopy.app/#editor) · [Back to my profile](../README.md)

A learner deletes a line, runs the example again and expects the output to reflect the code on screen. A variable left over from a previous run can make an incomplete program look correct. I designed Pikopy’s browser editor around a simple rule. Each press of **Çalıştır** starts a new Python session.

## Try three runs

Keep the same editor tab open. Replace the entire program between runs.

**1. Define a variable.**

```python
puan = 7
print(puan + 5)
```

The output is `12`.

**2. Remove the assignment.**

```python
print(puan)
```

The editor reports `NameError` on line one. Its Turkish hint asks the learner to check spelling, capitalization and quotation marks. The value from the previous program is gone.

**3. Recover without refreshing.**

```python
print(6 * 7)
```

The output is `42`. I verified these three results in order in a single Chromium tab with the public editor.

## What happens behind the editor

```mermaid
sequenceDiagram
    participant E as Editor
    participant W as Web Worker
    participant P as Python via Pyodide
    E->>W: Prepare a worker for one run
    W->>P: Load the interpreter
    W-->>E: Ready
    E->>W: Code and example inputs
    W->>P: Run with fresh variables and captured output
    P-->>W: Output or error details
    W-->>E: Return the result
    E->>W: Terminate this worker
```

The editor runs on the main thread. Python executes in a dedicated Web Worker, so stopping a program can terminate the worker without reloading the page. For exercises with several test inputs, the runner creates a fresh namespace, input stream and temporary working directory for each case within that run.

## The trade-off

Keeping an interpreter alive between clicks can save startup time, but clearing the visible variables alone can leave other state behind. I chose a single-use worker. The editor can prepare one in advance to reduce the delay on the next click. It starts the execution timer only after the interpreter is ready, so loading Python and running the learner’s program have separate time budgets.

This experiment checks variable isolation and recovery after a normal Python error. It does not measure startup speed or establish a security boundary. For a notebook where one cell deliberately depends on another, I would make a different choice.
