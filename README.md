# sathyasays.com

Source for [sathyasays.com](https://sathyasays.com), built with [Hugo](https://gohugo.io) and the [Blowfish](https://blowfish.page) theme.

## Stack

- Hugo extended **0.174.0**. Blowfish needs 0.169.0 or later.
- Blowfish **v3.17.0**, pulled in as a git submodule at `themes/blowfish`.

## Local development

```sh
git clone --recurse-submodules git@github.com:SathyaBhat/sathyasays.com.git
cd sathyasays.com
hugo server
```

If you already cloned without submodules, run `git submodule update --init`.

Build the production site into `public/`:

```sh
hugo --gc --minify
```

## Deploys

- **Production:** AWS Amplify (app `d2ibyxp3f4i59p`, `eu-west-1`) builds and serves `master`. The build spec lives in the Amplify console, not in this repo.
- **PR previews:** Netlify builds a deploy preview for each pull request, configured in `netlify.toml`.

The Hugo version is set in two places. Keep them in sync when you upgrade Hugo:

1. `HUGO_VERSION` in `netlify.toml`
2. The download URL in the Amplify console build spec (App settings → Build settings)

## Theme customisations

Everything here overrides or extends Blowfish without editing the submodule.

| File | What it does |
| --- | --- |
| `config/_default/params.toml` | Theme options. Uses the v3 floating header, the dropdown mobile menu and card hover zoom. |
| `assets/css/schemes/noir-aa.css` | A copy of Blowfish's `noir` scheme with darker `primary-600` to `primary-900` shades, so light-mode links pass WCAG AA contrast. Selected with `colorScheme = "noir-aa"`. |
| `assets/css/custom.css` | Underlines links in article text, because the `noir-aa` link colour is close to the body text colour. |
| `layouts/shortcodes/speakerdeck.html` | Embeds Speaker Deck slides. |
| `layouts/partials/extend-footer.html` | Adds the Mastodon `rel="me"` link used for profile verification. |

For images, use Blowfish's `figure` shortcode, which includes click-to-zoom:

```
{{< figure src="https://i.sathyabh.at/ss/example.png" alt="Alt text" caption="Caption" >}}
```

## Upgrading Blowfish

1. Read the [release notes](https://github.com/nunocoracao/blowfish/releases) since the current version, and look for breaking changes and Hugo version bumps.
2. Update the submodule: `cd themes/blowfish && git fetch --tags && git checkout vX.Y.Z`.
3. If the new version needs a newer Hugo, update both Hugo versions listed under [Deploys](#deploys).
4. If Blowfish changed `noir.css`, copy the changes into `assets/css/schemes/noir-aa.css`.
5. Build locally, fix any errors or deprecation warnings, then open a PR and check the Netlify preview.
