# Overview

Welcome is basically a python3 backend showing HTML based pages in a GTK+3 webkit application. Javascript is used to modify some actions on the webpage itself e.g. lightbox feature in the themes page hence why you need to compile the scripts as per the README

The python3 backend responds via the webpage javascript when various “actions” are selected from the webpages - clicking on links, buttons etc.

UB welcome is bootstrap v4 based HTML/javascript - so pretty easy to modify - lots of documentation on the web.

e.g. https://getbootstrap.com/docs/4.1/getting-started/introduction/

So all the webpages are in the data subfolder, webpages uses relative links to images in a img subfolder off data

the config subfolder off data drives the various packages, themes etc - so the python welcome backend reads these and remembers the contents.

e.g. https://github.com/UbuntuBudgie/budgie-welcome/blob/master/data/config/packages.json

The initial page shown is index.html

https://github.com/UbuntuBudgie/budgie-welcome/blob/master/data/index.html

The image and distro name is coded here:

https://github.com/UbuntuBudgie/budgie-welcome/blob/master/budgie-welcome#L1157

So from the welcome page you can navigate to the other pages e.g.

https://github.com/UbuntuBudgie/budgie-welcome/blob/master/data/index.html#L34

The python3 backend loads the page into the webkit container - before it does that it looks for the page in the code and if necessary injects jquery stuff to modify the page e.g. https://github.com/UbuntuBudgie/budgie-welcome/blob/master/budgie-welcome#L125

Various debugging options are built into the python app - run ./welcome --help to show them

Hope that helps to navigate the project structure


# Translations:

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

