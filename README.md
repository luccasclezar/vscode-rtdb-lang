# Firebase RTDB Rules

VS Code language support for Firebase Realtime Database Security Rules.

The extension registers the **Firebase RTDB Rules** language for
`database_rules.json`, `database.rules.json`, `*.rtdb.rules.json`, and
`.rtdbrules` files. Rule values such as `.read`, `.write`, and `.validate` are
highlighted as multiline expressions, including RTDB variables, wildcard
variables, operators, function calls, and `//` comments inside those
expressions. `.indexOn` values use ordinary JSON-style highlighting.

The grammar provides syntax highlighting, not Firebase Rules validation. The
`database_rules.json` sample is a generic highlighting showcase and includes
multiline expression strings, which this language mode accepts even though
they are not valid JSON strings.

## Run in VS Code

1. Open this folder in VS Code.
2. Press `F5` to launch an Extension Development Host.
3. Open `database_rules.json` in the new window. Its language mode should show
   **Firebase RTDB Rules** instead of JSON.

The extension is declarative and does not require a build step.
