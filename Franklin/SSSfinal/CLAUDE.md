# SSSfinal — Claude session guide

Franklin.jl static site for alt.ssshupe.com. Goal: attractive, not-too-busy personal blog.
Owner is learning site internals — always show actual code changes, not just descriptions.

## Key files

| File/Dir | Purpose |
|---|---|
| `index.md` | Home page — uses `{{blogposts}}` template variable |
| `config.md` | Franklin config; sets `div_content = "container"` |
| `_css/franklin.css` | All styles — single CSS file, start here for any visual change |
| `_layout/` | HTML templates (head, navbar, foot, social_share, etc.) |
| `assets/` | Images and static files (e.g. `LRCorniche.jpg` = header photo) |
| `blog/` | Blog post markdown files |
| `utils.jl` | Franklin utility functions (e.g. `blogposts` hfun) |
| `setup_publication.jl` | One-time setup: creates the Standard.site/Bluesky publication record |

## Layout structure

```
<body>                         ← max-width: 720px, margin: auto (in franklin.css)
  <header>                     ← full-bleed background image (LRCorniche.jpg)
    <nav> … </nav>
  </header>
  <main>
    <div class="container">   ← Franklin wraps page content here
      … page content …
    </div>
  </main>
  <footer> … </footer>
</body>
```

## Dev server

```julia
julia -e "using Franklin; serve()"
```
