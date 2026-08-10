# Hardcoded API bearer token placeholder committed to source

**Tool:** `mini_audit`
**Severity:** high
**Category:** security
**Location:** `OSAppListV1.py:79`

## What's wrong

The `TOKEN` variable is assigned a literal placeholder string in source. While this specific value is not a real secret, the pattern means any real token substituted here gets committed to version control and shipped in the script. The `HEADERS` dict on line 87–92 embeds this token directly into every HTTP request. The correct fix is to read the token from an environment variable (e.g., `os.environ['KANDJI_TOKEN']`) or a local config file excluded from VCS, so no credential ever appears in source.
