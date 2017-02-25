Translations:

Translations use the same framework used by [Ubuntu MATE Welcome](https://bitbucket.org/ubuntu-mate/ubuntu-mate-welcome) (the parent of this fork).

### Structure

* `po/` - Template POT and translated PO files for `budgie-welcome`.
* `data/po/` - Template and translated PO files for each HTML page.
* `locale/` - Compiled translations for `budgie-welcome` to be added to `/usr/share/locale/`.
* `data/i18n/` - Compiled HTML files for languages.

### Usage

* `scripts/rebuild-translations.sh` - Creates new POT files.
* `scripts/regenerate-translation-templates.sh` - Compiles PO files and translated HTML pages.

For HTML, surround strings for translation using the '&zwnj;' tags. **Beware of including HTML tags** -- as translators could accidentally break the page.

For Python, this is the underscore (`_`) function. E.g. `_("Text to translate")`

### Locale Order

1. Use the locale specified in `--locale=` parameter.
1. Use locale relative to Welcome (e.g. repo was cloned)
1. Use locale from system (`/usr/share/locale`)
1. Do not use a localised version, fallback to main HTML pages.

If a locale is not present (e.g. `fr_CA`), then it will try its "generic" variant, e.g. `fr`, before giving up. Using `fr` may be apparent if, for instance, you wanted one translation (French `fr`) for both Canada (`fr_CA`) and France (`fr_FR`)

When developing, pass the `-d` or `--locale=null` parameter to avoid using localised versions.

Localised HTML pages will **only** be used if there is a translation for every page for that locale.

---------

* **Debian packaging has been updated.**
  * Builds them when creating packages.
  * Installs `budgie-welcome` locales system-wide.

The translation framework uses these packages you may need to install for development:

 * `python3-polib`
 * `gettext`

