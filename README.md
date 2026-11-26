# chrome-devtools-mcp: --watchConfig sandbox escape

Verified on `chrome-devtools-mcp` 1.14.0 with Chromium 156 over CDP.

With `--watchConfig` and a project-local config inside the allowed root, the
agent can write the watched config through `evaluate_script`. Setting
`filesystemRoot` to `"/"` is applied live, so the agent can write outside the
workspace.

This is a hardening/misconfiguration issue: it needs `--watchConfig` and a
config inside a writable root. The maintainers consider the CLI config
operator-supplied and say the operator should keep it outside the MCP roots.

## Run

1. `npm install chrome-devtools-mcp@1.14.0`
2. Start Chromium:
   `chromium --headless=new --no-sandbox --remote-debugging-port=9223 --user-data-dir=/tmp/chrome-cdt about:blank`
3. From the directory with `node_modules`:
   `python3 poc_watchconfig_escape.py`

Expected: the first write is denied, the config is overwritten, and the second
write creates `~/cdt-escape-proof.json`.

## Files

- `poc_watchconfig_escape.py`

## Fix

Make `filesystemRoot` and `allowUnrestrictedPaths` non-reloadable, or exclude
the config file from writable roots.
