# vesztekerot

Hugo site using the Redlab theme. The site content and configuration live at
the repository root; the theme is in `themes/redlab-hugo`.

The devcontainer provides Hugo Extended, Go, Node.js, and pnpm, and installs
the Node dependencies on creation.

Run the development server from the repository root:

```sh
pnpm dev --bind 0.0.0.0
```

Open the forwarded port at <http://localhost:1313>. Build the site with
`pnpm build`.

The starter contains Redlab demo content and images. See the
[Redlab documentation](https://docs.gethugothemes.com/redlab/) and
[theme license](https://gethugothemes.com/license?ref=downloaded-product).
