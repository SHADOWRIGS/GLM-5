# Owner Decisions

All items below have been resolved.

## 1. MD024: Duplicate heading names in `example/ascend.md` — RESOLVED

Kept as-is. Standard practice for deployment guides (each framework has its own
"Single-node Deployment" / "Multi-node Deployment" subsections).
Disabled MD024 in `.pymarkdown.yml`. Headings repeat across non-sibling sections by design.

## 2. MD013: Line length in markdown files — RESOLVED

Disabled in `.pymarkdown.yml`. Long lines with URLs are standard for README repos.

## 3. MD033: Inline HTML in README files — RESOLVED

Disabled in `.pymarkdown.yml`. Intentional for centered badges and logos.

## 4. `==highlight==` syntax in `example/ascend.md` — RESOLVED

Replaced all `==text==` with backtick code spans. GitHub does not render `==highlight==`,
so code spans are the correct portable alternative. Also removed `++text++` markers
(non-standard insert/underline syntax).
