# `pathlib.Path("__file__")` treats the string literal `__file__` as a path instead of the module path

**Tool:** `mini_audit`
**Severity:** medium
**Category:** correctness
**Location:** `OSAppListV1.py:99`

## What's wrong

The expression `pathlib.Path("__file__")` passes the string `"__file__"` (not the variable `__file__`) to `Path`, so `HERE` is always `Path("__file__").parent` which resolves to `.` (the current working directory). This means the report path printed on line 256 will be misleading if the script is run from a different directory than where it lives. The fix is `HERE = pathlib.Path(__file__).parent` (without quotes).
