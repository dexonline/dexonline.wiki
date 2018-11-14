## Basics

The _dexonline_ database is in Romanian. Part of the interface, however, has localization support (in general, the part that's visible to unprivileged users; we don't strive to localize the admin interface). To achieve this, strings in PHP and in Smarty templates are written in English and surrounded by call to `gettext()`, such as

```pjp
{'Dictionaries of the Romanian language'|_}
```

or, with argument support,

```php
{'Current status: %s definitions, of which %s learned last month.'|_|sprintf
:{Locale::number($wordsTotal)}
:{Locale::number($wordsLastMonth)}}
```
We use poedit to build the catalog of Romanian translations. So far these are the only languages we support.

## Installation

* Install the `gettext` package for your OS or distribution.
* Activate the `gettext` extension in PHP.
* Choose the preferred locale in `dex.conf`. Note that the names must match exactly. For instance, if your system has a `ro_RO` locale, but the `locale/` directory has a `ro_RO.utf8` subdirectory, localization won't work.

## Usage

We'd like to keep up with localization. You don't need to do the translation yourself, but we'd appreciate it if you tagged the strings that need be localized.

* In PHP, write any literal strings in English and surround them with a call to `_()` (a nice alias for `gettext()`). So instead of 

```php
return 'login failed'; // or
return 'autentificare eșuată';
```

please say

```php
return _('login failed');
```

* In Smarty templates, use the `_` variable modifier around string literals. We recommend doing this at paragraph level:

```php
{'String to be localized'|_}
```

You can use `sprintf()` in both PHP and Smarty so you can localize parametric sentences. Make sure to call `gettext()` first and only then `sprintf()`.

```php
{'Your search %s returned %d results.'|_|sprintf:$query:$numResults}
```

## Contributing translations

This is optional, but we'll love you if you contribute your own translations! We use poedit for translating. It needs some light customization for the Smarty syntax (poedit doesn't know it by default).

* Install poedit.
* Run

```bash
poedit locale/ro_RO.utf8/LC_MESSAGES/messages.po
```

* Go to _Edit > Preferences_ and enter your name and email address.
* Under _Edit > Preferences > Extractors_, hit _+_ to add a new parser. Set these values:
  * language: Smarty
  * extensions = *.tpl
  * parser command = php /path/to/dexonline/tools/tplPoeditParser.php %o %F
  * an item in input files list = %f

To do the actual translation:

* Run _Catalog > Update from sources_.
* Translate any new strings.

Please note that Apache (and possibly other HTTP servers) tend to cache the translated catalog. If you notice your newly added translations aren't being picked up, please restart Apache.