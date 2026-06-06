# Pixel Refiner Chinese Translation Design

## Summary

Add Simplified Chinese localization for Pixel Refiner using `zh-CN`.
The scope covers the browser UI, single-page publishing metadata, and project README documentation.
The app remains a single-page application with one canonical URL; this work does not add language-specific routes or query-string language URLs.

## Goals

- Add `zh-CN` as a supported app language.
- Translate all existing user-facing app strings covered by the current i18n resource table.
- Add a `ZH` language switch button alongside `EN` and `JA`.
- Auto-select Chinese when the browser language starts with `zh` and no saved language preference exists.
- Add single-page language metadata for Chinese without changing routing or deployment behavior.
- Add `README.zh-CN.md` and update README language links.
- Verify the new language with focused i18n tests, plus the normal build and test commands.

## Non-Goals

- Do not add `/zh-CN/`, `/en/`, or `/ja/` routes.
- Do not add `?lang=zh-CN` URLs.
- Do not change the canonical URL.
- Do not introduce a new i18n dependency.
- Do not split locale resources into separate files in this change.
- Do not change image processing behavior.

## Architecture

Keep the current single-file i18n architecture in `src/browser/i18n.ts`.
Extend the `Language` type from `"ja" | "en"` to `"ja" | "en" | "zh-CN"`.
Add a `zh-CN` entry to the existing `resources` object with the same keys as the Japanese and English resources.

The existing DOM update model remains unchanged:

- Elements with `data-i18n` receive translated text.
- Elements with `data-i18n-html` keep the existing controlled HTML translation behavior.
- Elements with `data-i18n-attr` receive translated attributes such as `placeholder`, `title`, `aria-label`, and `data-tooltip`.
- Dynamic UI text continues to use `i18n.t(...)`.

No locale file split is planned for this change because the project currently has a compact i18n surface and the smallest safe change is to extend the existing resource table.

## Language Selection Behavior

`I18nManager` keeps the current priority order:

1. Read `localStorage.pixel-refiner-lang`.
2. Use the saved value only if it is one of `en`, `ja`, or `zh-CN`.
3. If there is no valid saved value, inspect `navigator.language`.
4. Select `zh-CN` when the browser language starts with `zh`.
5. Select `ja` when the browser language starts with `ja`.
6. Fall back to `en` for all other languages.

Clicking the `ZH` button calls `setLanguage("zh-CN")`, stores the preference, updates the page, sets `<html lang="zh-CN">`, and updates active language button state.

Invalid saved language values should not be trusted. They should fall back to browser-language detection rather than becoming the current language.

## Publishing Metadata

The app continues to build to one `index.html` with one canonical URL.
Chinese support is declared as a language available on the same page.

Planned metadata updates:

- Add a `zh-CN` language button in the page header.
- Add `hreflang="zh-CN"` alternate metadata pointing to the existing app URL.
- Keep the current canonical URL unchanged.
- Add an Open Graph alternate locale for Simplified Chinese.
- Keep JSON-LD routing assumptions unchanged because there is no separate Chinese page.

This is intentionally a lightweight metadata update. Full multilingual SEO with separate URLs can be designed later as a separate routing and deployment change.

## README Documentation

Add `README.zh-CN.md` as the Simplified Chinese version of the project README.
Update language links in:

- `README.md`
- `README.ja.md`
- `README.zh-CN.md`

The Chinese README should describe the same feature set as the current English and Japanese READMEs and should preserve command examples, paths, package names, and project terminology where appropriate.

## Error Handling

Keep existing i18n error behavior simple:

- Missing translation keys still return the key string.
- `localStorage` access remains guarded with `try/catch` to support restricted browser environments and test environments.
- Invalid saved language values fall back to browser detection.

No fallback language chain is added in this change. The resource table should be complete for `zh-CN`.

## Testing

Add or update focused tests in `src/browser/i18n.test.ts`:

- `error.process_failed` translates correctly in Chinese.
- Parameter interpolation works in Chinese, for example `{count}` in `error.palette_limit`.
- Browser language `zh-CN` selects `zh-CN` by default when no saved preference exists.
- Browser language variants such as `zh-Hans-CN` also select `zh-CN`.
- `setLanguage("zh-CN")` stores `zh-CN` in `localStorage`.
- Missing keys continue to return the key string.

After implementation, run:

- `pnpm test`
- `pnpm build`

If the non-ASCII checker is part of the verification path, update its exclusions so intentional Chinese localization files are allowed. That update is part of localization support, not a workaround.

## Risks

- Long Simplified Chinese tooltip text may affect small-screen layout. The implementation should keep translations concise and verify the build, but no UI redesign is planned.
- Single-URL language metadata is less powerful than language-specific routes for search indexing. This is accepted for this change to avoid routing and deployment scope expansion.
- Keeping all translations in one file may become harder to maintain as languages grow. Locale splitting remains a future refactor, not part of this task.
