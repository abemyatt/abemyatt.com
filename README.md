# abemyatt

[My personal website, where I share my personal things.](https://www.abemyatt.com)

## Technologies

- HTML
- CSS
- nginx

## Layout

| Folder  | Served from         | URL                            |
| ------- | ------------------- | ------------------------------ |
| `site/` | `/var/www/abemyatt` | https://www.abemyatt.com       |
| `cdn/`  | `/var/www/cdn`      | https://cdn.abemyatt.com       |

Pages are served without the `.html` extension, e.g. `site/cars/mazda.html` → `/cars/mazda`.
Links use root-absolute paths (`/about`, `/cars/mazda`).

`cdn/images`, `cdn/game` and `cdn/sounds` aren't in the repo; copy them from the server for local dev.

## Local development

```sh
docker compose up
```

Then open http://localhost:8080. The dev nginx config (`nginx/dev.conf`) mounts `site/` and `cdn/`
at the same paths as production and rewrites `https://cdn.abemyatt.com` to `http://cdn.localhost:8080`,
so local edits to CSS/JS are picked up without changing any URLs in the source.
