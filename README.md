# Kimball · Apps

Static official product, support and privacy pages for independent apps by Kimball. No JavaScript runtime, tracking scripts or build dependencies.

## KimDrop

| Page | 简体中文 | English |
| --- | --- | --- |
| Product | https://kimball-han.github.io/kimdrop/ | https://kimball-han.github.io/kimdrop/en/ |
| Support | https://kimball-han.github.io/kimdrop/support/ | https://kimball-han.github.io/kimdrop/en/support/ |
| Privacy | https://kimball-han.github.io/kimdrop/privacy/ | https://kimball-han.github.io/kimdrop/en/privacy/ |

Contact: bovvge@gmail.com. Copyright: 2026 Kimball. Product and support content now reflects the 1.2.0 feature set: manual photo-original backups, two-way file and folder transfers, audio/video playback, Notes, local names and Personal Hotspot. English copy uses British spelling. Chinese-only exam-listening examples do not appear in English. A download link is only added after an actual App Store listing is verified.

## Kim Games

Product and support content reflects version 1.2.0: 17 games, including Chess, with shared board-game feedback and Go capture animation.

- Product: https://kimball-han.github.io/kimgames/
- Support: https://kimball-han.github.io/kimgames/support/
- Privacy: https://kimball-han.github.io/kimgames/privacy/

## Preview and validate

```sh
python3 scripts/check-site.py
python3 -m http.server 8198 --bind 127.0.0.1
```

Open `http://127.0.0.1:8198/kimdrop/`. Use an HTTP server because links are rooted at the site domain.

## Publish

In GitHub repository Settings → Pages, set Source to **GitHub Actions**. The `pages.yml` workflow validates the site, stages only public site content, and deploys it after a push to `main` or a manual workflow run. This replaces an unused Next.js template that required a nonexistent package.json.

The workflow excludes submission notes and private account materials. Current App Store source materials live in the KimDrop app repository under `release/1.2.0/`, with local deliverables in `app-store/1.2.0/`, not on this public site. No credentials or review phone numbers belong here.

After publishing, verify all six KimDrop URLs in a signed-out browser before using them in App Store Connect. Adding files locally does not publish them.

Former `/filebridge/` URLs redirect to the corresponding `/kimdrop/` pages, including support, privacy and English localizations.

## KimDrop artwork and content (31 October 2026)

- Product, support and privacy pages remain at the existing Chinese and English URLs.
- `assets/kimdrop/1.2.0/` contains optimised WebP versions of the reviewed 1.2.0 ASO artwork; its manifest records source and output hashes. The artwork combines genuine App/browser captures. It is not an interactive preview.
- The gallery covers two-way transfers, photo-original backups and media playback. Original full-size ASO resources stay in the app repository.
- Privacy information covers on-device Notes and share imports, manual export records, optional clipboard/system search, widget visibility, Trash and local HTTP transfers.
- No visitor analytics, external fonts or client-side runtime were added. Legacy `/filebridge/` redirects and Kim Games are preserved.

## Verified App Store listing

Apple's lookup API for bundle ID `com.bovvge.KBFileBirdge` returned app ID `6768211938` and live version **1.1.0** in China, the UK and the US on 31 October 2026. Product download buttons link to that real listing. The site explicitly labels the 1.2.0 content as an upcoming feature preview; it does not claim that version has shipped. Update the version notice after a verified App Store release.
