# docs.leywn.org

Homepage and documentation of [Leywn](https://github.com/svenwal/leywn), built with [Hugo](https://gohugo.io/) and published by [statichost.eu](https://www.statichost.eu/).

## Preview locally

```bash
docker run --rm -it -p 1313:1313 -v "$PWD:/src" -w /src hugomods/hugo:exts-0.150.0 \
  hugo server --bind 0.0.0.0 --baseURL http://localhost:1313/
```

## Structure

| Path | Content |
|---|---|
| `content/_index.md` | home page text |
| `content/docs/*.md` | one page per topic; `group` and `weight` place it in the sidebar |
| `layouts/` | templates; `partials/echo.svg.html` is the animation |
| `assets/`, `static/` | style sheet, script, images, `_headers` |
| `statichost.yml` | build settings |

The site loads nothing from third parties.

## Keeping it in step

The documentation describes the current Leywn version. A change in Leywn's behaviour changes the matching page here, and `params.version` in `hugo.toml` follows the release.
