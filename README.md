# art-check-shopify-section

Forgers recycle photographs and portraits. A quick check can raise a flag.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

**Be upfront about limits.** Get a proper provenance report for any serious purchase.

**Small.** Shopify may block third-party scripts on checkout pages; keep this on a normal page.

## Using it

1. Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
2. Create a page and pick the `face-check` template.
3. Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- App block version
- Locale strings
- Preset with intro copy

## Related

For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT
