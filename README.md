# Rime Configuration

Personal Rime configuration for Squirrel (macOS). The main copy is tracked in
this repository and deployed to `/Library/Input Methods/Squirrel.app`'s shared
support directory.

## Active schemas

| Schema id | Language / mode | Notes |
| --- | --- | --- |
| `wubi_pinyin` | Simplified Chinese | Wubi 86 + Pinyin mixed input, emoji suggestion toggle, local custom phrases |
| `japanese` | Japanese | Kana/romaji dictionary with `-` / `q` long vowel marks |
| `luna_pinyin_tw` | Taiwan Traditional Chinese | Luna Pinyin with extended charset, local custom phrases, and `easy_en` English candidates |
| `double_pinyin_flypy` | Taiwan Traditional Chinese | Xiaohe double pinyin with extended charset and local custom phrases |

## Shared customizations

- **Candidate layout**: vertical (`stacked`), 9 candidates per page.
- **Key bindings**:
  - `Shift+space`: toggle full/half shape.
  - `,` / `.`: previous / next candidate page while the menu is open.
  - `-` / `=`: previous / next candidate page (except Japanese, where `-` is kept for long vowel input such as `グループ`).
  - `;` / `'` (Wubi only): select the 2nd / 3rd candidate.
  - `Shift_L` / `Shift_R`: commit the raw input code without switching to inline ASCII.
  - `Caps_Lock`: no-op; `Escape`: escape.
- **Japanese long vowels**: dictionary codes use `-`, so `japanese.schema.yaml` overrides the shared `minus -> Page_Up` binding while the candidate menu is open. Both `guru-pu` and `guruqpu` produce `グループ`.
- **Taiwan Traditional schemas**: both apply `t2tw.json` and expose the `extended_charset` toggle. The hidden `zh_tw` switch is enabled by default.
- **Emoji suggestion**: scoped to `wubi_pinyin` only.

## Customization files

- `default.custom.yaml`: schema order, switcher options, shared key bindings.
- `wubi_pinyin.custom.yaml`: extended dictionary, reverse lookup, custom phrases, emoji suggestion, Wubi-specific keys.
- `luna_pinyin_tw.custom.yaml`: extended dictionary, charset filter, `easy_en`, custom phrases.
- `double_pinyin_flypy.custom.yaml`: extended dictionary, Taiwan conversion, charset filter, custom phrases.
- `japanese.schema.yaml`: Japanese schema and long-vowel key binding.
- `squirrel.custom.yaml`: Squirrel panel style, graphite theme, per-app ASCII mode.
- `emoji_suggestion.yaml`: emoji suggestion filter and switch states.

## Build verification

Use a temporary copy so the active Squirrel build and user databases are not
modified:

```sh
TMP=$(mktemp -d)
rsync -a --exclude build --exclude '*.userdb' --exclude .git ./ "$TMP/"
"/Library/Input Methods/Squirrel.app/Contents/MacOS/rime_deployer" \
  --build "$TMP" \
  "/Library/Input Methods/Squirrel.app/Contents/SharedSupport" \
  "$TMP/build"
```

The command should exit `0` with no error output. To apply changes in Squirrel,
use **Deploy** / **重新部署** from the Squirrel menu (or deploy into the live
build directory). User dictionaries (`*.userdb`) are intentionally ignored by
Git.
