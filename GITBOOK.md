# GitBook yayın rehberi / Publishing guide

Bu depo `YapiNet/.github` içindeki ürün tanıtımı ve kullanıcı makalelerini GitBook'a ayrı dil alanlarıyla aktarmak için hazırlanmıştır. Her dil klasöründe kendi `README.md`, `SUMMARY.md`, makaleleri, kullanım rehberleri ve `.gitbook/assets/` görselleri vardır. Teknik kaynak kod gerekmez.

1. GitBook'ta her dil için ayrı Space oluşturun.
2. Her Space'i Git Sync ile `YapiNet/.github` deposuna ve `main` dalına bağlayın. Monorepo / project directory seçeneği ile aşağıdaki dil klasörünü seçin. İlk içe aktarmada GitHub → GitBook yönünü kullanın.
3. GitBook site yapısında Türkçe veya İngilizce Space'i varsayılan seçin. Kalan 14 Space'i dil varyantı olarak ekleyin. Varyant adlarını kendi dilinde gösterin.
4. GitBook'ta önizlemeyi açın, sayfa menüsünü ve görselleri kontrol edin, sonra Publish ile yayınlayın.

| Dil / Language | Git Sync project directory |
| --- | --- |
| Türkçe | `docs/tr` |
| English | `docs/en` |
| العربية | `docs/ar` |
| Azərbaycanca | `docs/az` |
| Deutsch | `docs/de` |
| עברית | `docs/he` |
| 日本語 | `docs/ja` |
| Қазақша | `docs/kk` |
| 한국어 | `docs/ko` |
| Русский | `docs/ru` |
| ไทย | `docs/th` |
| ئۇيغۇرچە | `docs/ug` |
| Oʻzbekcha | `docs/uz` |
| Tiếng Việt | `docs/vi` |
| 简体中文 | `docs/zh` |

## Official GitBook references

- [Git Sync and multilingual repository directories](https://gitbook.com/docs/guides/content-organization-and-localization/use-github-actions-to-translate-gitbook-pages)
- [Localize docs with site variants](https://gitbook.com/docs/guides/content-organization-and-localization/localize-your-docs-with-variants-in-gitbook)
- [Import or migrate content with Git Sync](https://gitbook.com/docs/guides/editing-and-publishing-documentation/import-or-migrate-your-content-to-gitbook-with-git-sync)

This repository has not been published to GitBook. Each language folder is independently importable; no global `.gitbook.yaml` is needed when multiple project directories are selected per space.
