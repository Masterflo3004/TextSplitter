# Text Splitter

A small single-page web app: paste text, type a string, and line breaks are
inserted **before** or **after** every occurrence of it (or the string is
**replaced** by a line break). Copy the result with one click, or **in chunks** of N lines (default 50) for
programs that can't handle long pastes: press "Copy next chunk" repeatedly,
or click a specific "Lines 51–100" button. Copied chunks are ticked off.

Options: case sensitivity, several split strings at once (separated by `|`),
trimming spaces on each line, and removing empty lines. Settings are remembered
in your browser. Everything runs locally; no text is sent anywhere.

## Hosting on GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick the
   branch (e.g. `main`) and the `/ (root)` folder, then **Save**.
4. After a minute the app is live at `https://<your-username>.github.io/<repo-name>/`.
