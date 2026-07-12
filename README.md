# MacroPilot Marketplace

Community macros for MacroPilot. Each macro is a folder under `Marketplace/` containing:

- `manifest.json` - package metadata (name, description, author, version, tags)
- `macro.json` - the macro definition
- `README.md` - human-readable description and instructions
- `img/` - optional image templates used by vision steps

## Publishing

Publish macros directly from the MacroPilot app (Macros page > Publish button). This creates a pull request. Macros from open PRs appear as **Unverified** in the app with a warning before install.

## Structure

```
Marketplace/
  my-cool-macro/
    manifest.json
    macro.json
    README.md
    img/
      template1.png
```
