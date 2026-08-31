# Malformed query string with two `?` separators silently ignores `platform` filter

**Tool:** `mini_audit`
**Severity:** high
**Category:** correctness
**Location:** `OSAppListV1.py:106`

## What's wrong

The URL uses `?` twice: `?limit='10000'?platform=iPad`. The second `?` is not a valid query-string separator (`&` is required). As a result, the `platform=iPad` parameter is part of the literal path string and will either cause a 400/404 from the API or be silently ignored, meaning the endpoint returns devices for all platforms instead of only iPads. Additionally, `limit` is wrapped in single quotes (`'10000'`) which may not be accepted by the API. Fix: `endpoint = "devices/?limit=10000&platform=iPad"`.
