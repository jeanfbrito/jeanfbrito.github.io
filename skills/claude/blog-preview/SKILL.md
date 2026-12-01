---
name: blog-preview
description: "Start the local Jekyll preview for jeanfbrito.github.io with drafts visible when a blog preview is requested."
allowed-tools: Bash
---

# Blog Preview — Serve Jekyll with Drafts

Starts the Jekyll development server for `jeanfbrito.github.io` so the user can preview posts and drafts in the browser.

## Resolve the blog repo path

At the start of every run, resolve the blog repo path in this order:

1. Use `$JEANFBRITO_BLOG_REPO` if set in the environment.
2. Check if `~/Github/jeanfbrito` exists and is a git repo (`git -C ~/Github/jeanfbrito rev-parse --git-dir 2>/dev/null`).
3. Check if `~/projects/jeanfbrito.github.io` exists.
4. If none of the above resolves, stop and ask the user for the path.

```bash
if [ -n "$JEANFBRITO_BLOG_REPO" ]; then
  BLOG_REPO="$JEANFBRITO_BLOG_REPO"
elif git -C "$HOME/Github/jeanfbrito" rev-parse --git-dir >/dev/null 2>&1; then
  BLOG_REPO="$HOME/Github/jeanfbrito"
elif [ -d "$HOME/projects/jeanfbrito.github.io" ]; then
  BLOG_REPO="$HOME/projects/jeanfbrito.github.io"
else
  echo "Blog repo not found. Set JEANFBRITO_BLOG_REPO or clone jeanfbrito.github.io first."
  exit 1
fi
```

## Workflow

### 1. Check for existing server

If port 4001 is already listening, tell the user it is already running and give the URL. Skip the rest.

Pick the check command for the current OS:

```bash
case "$(uname -s)" in
  Linux)
    # ss is part of iproute2, available on all modern Linux distros
    ss -tlnp | grep 4001
    ;;
  Darwin)
    # lsof works without sudo on macOS
    lsof -nP -iTCP:4001 -sTCP:LISTEN
    ;;
esac
```

If the command returns output, the server is already running — report the URL and stop.

### 2. Check port availability

Docker proxy often occupies port 4000. Use **port 4001** by default. If 4001 is also occupied (same check as above returns output), try 4002.

### 3. Start Jekyll in the background

Use the **Bash tool with `run_in_background: true`** — do NOT run in the foreground. This is the Claude Code equivalent of `terminal(background=true)`.

```bash
cd "$BLOG_REPO" && BUNDLE_PATH=vendor/bundle bundle exec jekyll s --drafts --host 0.0.0.0 --port 4001
```

Run this with `run_in_background: true` so Jekyll keeps serving without blocking the conversation.

### 4. Wait and verify

Poll until Jekyll is ready, then confirm with a curl that checks the **body size too**:

```bash
curl -s -o /dev/null -w "%{http_code} %{size_download}" http://localhost:4001/
```

A `200` with a body of several KB confirms the server is up. A `200` with a tiny or 0-byte
body means the running server is stale (its incremental build breaks after days of uptime)
— kill it and start fresh:

```bash
lsof -tiTCP:4001 -sTCP:LISTEN | xargs kill
```

When the user is looking at one specific draft, run the same size check against
`http://localhost:4001/posts/<slug>/` — the index can be fine while a new post is blank.

### 5. Get LAN IP and report back

Pick the command for the current OS:

```bash
case "$(uname -s)" in
  Linux)
    hostname -I | awk '{print $1}'
    ;;
  Darwin)
    # Try en0 first (Wi-Fi), fall back to en1
    ipconfig getifaddr en0 2>/dev/null || ipconfig getifaddr en1 2>/dev/null
    ;;
esac
```

Tell the user:

- Local URL: `http://localhost:<port>/`
- LAN URL: `http://<ip>:<port>/`
- Drafts are visible (they will NOT appear on the published GitHub Pages site)
- The server stays running until killed

## Edge cases

- **Windows:** `lsof` does not exist. Find a listener with `netstat -ano | grep ":4001 .*LISTENING"` and stop it with `taskkill //PID <pid> //F`. If `ruby -v` or `bundle -v` fails, stop and tell the user that the preview needs Ruby and Bundler (RubyInstaller with the DevKit). Do not install it unasked.
- **bundler not installed:**

  ```bash
  case "$(uname -s)" in
    Linux)
      sudo apt install -y ruby-bundler
      cd "$BLOG_REPO" && bundle install --path vendor/bundle
      ;;
    Darwin)
      # Modern Ruby from Homebrew includes bundler; no sudo needed
      brew install ruby
      cd "$BLOG_REPO" && bundle install --path vendor/bundle
      ;;
  esac
  ```

- **Port in use by Docker proxy:** switch to 4001 (or next available)
- **Server already running:** run the size check from step 4 first. If the body is non-empty,
  just give the URL and don't start another instance. If it is empty, or the process is older
  than the newest file in `_posts/`/`_drafts/`, restart it — a long-lived server silently
  serves blank pages for new drafts
- **Blog repo missing:** stop and tell the user

---

Adapted for Claude Code from the Hermes Agent skill at `skills/hermes/blog-preview/SKILL.md`. Substance is the same; only paths, platform commands, and tool names changed.
