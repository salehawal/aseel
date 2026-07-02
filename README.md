<div align="center">

# ▲ Aseel

**A structural notation that gives AI coding agents a blueprint before they touch your code.**

`x0` root · `x1` stream · `x2` hierarchy · `x3` event loop · `x4` module boundary

</div>

---

## Start here

Paste this into Pi, Claude Code, Codex, or any coding agent that can fetch a URL:

```
Fetch https://raw.githubusercontent.com/salehawal/aseel/main/prompt.md and follow the instructions in it.
```

That's it. Your agent reads the notation, scans your codebase (or plans a new one), and generates `architecture.md` — then uses it as the source of truth for every future read, write, and edit.

No install. No dependencies. No hosting required — it just reads three files straight out of this repo.

---

## What it looks like in code

Aseel works two ways: agents can generate a standalone `architecture.md`, or — in **markers mode** — tag the code directly, one line per unit, using each language's native comment syntax. Same five symbols, every stack.

<table>
<tr><td>

**HTML**
```html
<!-- x0 -->
<!doctype html>
<html>
  <head><title>App</title></head>
  <body>
    <nav data-role="x4"></nav>
    <main id="app"></main>
  </body>
</html>
```

</td><td>

**CSS**
```css
/* x4 */
.theme {
  --bg: #0f172a;
  --accent: #ff7a3d;
}

/* x3 */
@keyframes pulse {
  from { opacity: 0.4; }
  to   { opacity: 1; }
}
```

</td></tr>
<tr><td>

**JavaScript**
```js
// x1
export async function streamOrders(socket) {
  for await (const chunk of socket) {
    yield parse(chunk);
  }
}

// x3
window.addEventListener('scroll', onScroll);
```

</td><td>

**Python**
```python
# x0
def main():
    app = create_app()
    app.run()

# x2
class BaseModel:
    def save(self): ...

class User(BaseModel):
    def save(self):
        super().save()
```

</td></tr>
</table>

Each tag marks *what role that unit plays* — not what it's named or what language it's in. An agent applying Aseel reads these the same way whether it's PHP, C#, Go, or Rust.

---

## How the agent uses it

1. **`prompt.md`** — the entry point. Tells the agent what Aseel is and where to find the rules.
2. **`aseel.md`** — the actual notation and instructions: how to scan a codebase (or plan a new one), assign symbols, and generate `architecture.md`.
3. **`architecture.md`** — generated *in your repo*, by your agent, from your code. This is the file the agent actually works from going forward.

Aseel doesn't explain itself to people — it doesn't need to. The notation is for the agent. Your codebase stays exactly as readable as it was; only the plan behind it gets sharper.

---

<sub>[aseel.md](./aseel.md) · [prompt.md](./prompt.md) · MIT</sub>
