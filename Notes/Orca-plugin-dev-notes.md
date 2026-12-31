# Orca Plugin Development Notes

## Local Development & Releasing

### Validate a plugin during development:

```sh
# move to plugin directory
cd /path/to/orca-plugin

# validate plugin
orca plugin validate .

# loads this folder into Orca and prints its logs and reloads; Ctrl-C unloads it
orca plugin dev watch .

# Load a plugin in development mode for live testing:
orca plugin dev load path/to/orca-plugin
```

## Publish a new plugin release to `orca-catalog.json`:

1. Bump `"version"` in `/path/to/orca-plugin/<name>/orca-plugin.json` and commit your changes.

2. Generate the pinned commit release entry:

   ```bash
   orca plugin release-entry /path/to/orca-plugin
   ```

3. Add the generated JSON block to `releases` in `orca-catalog.json`, validate, and push.

  ```bash
  # Validate plugin locally before pushing
  orca plugin validate /path/to/orca-plugin

  # Validate the catalog locally before pushing
  orca plugin validate orca-catalog.json
  ```
