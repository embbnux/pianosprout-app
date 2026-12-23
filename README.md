# pianosprout.xyz

Website of PianoSprout (宝宝钢琴师), a piano app for children and beginners on iPhone and iPad: <https://pianosprout.xyz/>

Built by GitHub Pages with Jekyll from the `main` branch.

| Where | What |
| --- | --- |
| `_data/languages.yml` | The 9 languages: addresses, the app's name, App Store badge |
| `_data/i18n/<code>.yml` | Every word on the home page, one file per language |
| `_layouts/` | `base` (head, top bar, footer), `home`, `privacy` |
| `privacy.*.md` | Privacy policies. The old addresses (`/privacy.en`, `/privacy.zh-Han`, `/privacy.jp`, `/privacy.es`, `/privacy.pt`) are linked from App Store Connect: keep them |
| `assets/img/<code>/` | Screenshots for the site, made by `tools/export_screenshots.py` |
| `assets/badges/` | Apple's localized "Download on the App Store" badges |

## Version 2.6

Version 2.6 is available on the App Store. Keep `release_26_live: true` in `_config.yml`.
Link to `#practice` for acoustic piano, two-hand practice and replay, or
`#accompaniment` for the guide to choosing a backing part in an imported score.
Both links work on every language's home page.
The 2.5 help paths remain available for people who have yet to update.

To refresh just the three practice examples, place the unframed iPhone captures
`acoustic-piano.png`, `two-hands.png` and `free-play.png` under
`<raw>/<code>/iphone-6.9/` and run `python3 tools/export_screenshots.py <raw> --practice-only`.
Run the same command without `--practice-only` for the other phone screens,
the iPad score view and the share cards. Include `tracks.png` in each phone
folder for the import guide. The 2.6 iPhone originals are 2532 × 1170.

## Local preview

Use the same versions as GitHub Pages.

```bash
bundle exec jekyll serve   # with a Gemfile that has `gem "github-pages", group: :jekyll_plugins`
```

Questions and feedback: [support@pianosprout.xyz](mailto:support@pianosprout.xyz). We use your emails only to reply to you.

You can also use <https://github.com/embbnux/pianosprout-app/issues>. Issues are public, so please leave out personal details.
