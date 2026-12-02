# Fluent UI MDL2 for PHP

The [Fluent UI MDL2](https://icon-sets.iconify.design/fluent-mdl2/) icon set from [Iconify](https://iconify.design), as a PHP enum with every icon name, plus the set's Iconify JSON data.

> [!IMPORTANT]
> This package is generated automatically by [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets) from the [`iconify/json`](https://github.com/iconify/icon-sets) package. Do not edit it by hand. Open issues and pull requests in [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets).

Browse the icons at [icon-sets.iconify.design/fluent-mdl2](https://icon-sets.iconify.design/fluent-mdl2/).

## Installation

```bash
composer require iconify-set/fluent-mdl2
```

## Usage

Each icon is a case of the string-backed `IconifySet\FluentMdl2` enum. The case value is the full Iconify icon name.

```php
use IconifySet\FluentMdl2;

$icon = FluentMdl2::Flow;

// 'fluent-mdl2:flow', the full Iconify icon name
$icon->value;

// FluentMdl2::Flow
FluentMdl2::from('fluent-mdl2:flow');

// null
FluentMdl2::tryFrom('fluent-mdl2:not-an-icon');
```

Case names are the icon names in StudlyCase: `account-check` becomes `AccountCheck`. A part of a name that starts with a digit gets a `_` in front, so `1-2-3` becomes `_1_2_3`. The names `class` and `namespace` also get a `_` in front: `_Class` and `_Namespace`. Icon aliases have their own cases, so the enum can have more cases than the icon count below.

Cases for icons that Iconify has hidden are marked `@deprecated`. They still render, but Iconify no longer lists them.

## Using it with Laravel Iconify API

This package works on its own. The enum and the JSON data need no other package.

To render these icons in a Laravel app, install it alongside [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api). That package serves Iconify icons from your Laravel app to Iconify's on-demand icon components, and renders icons inline as SVG in Blade views and PHP. It reads the icon data from this package, so your app does not need Iconify's npm icon sets. See its README for setup.

## Icon set details

| | |
|---|---|
| Iconify prefix | `fluent-mdl2` |
| Icons | 1,735 |
| Deprecated icons | 0 (hidden by Iconify, still rendered) |
| Author | [Microsoft Corporation](https://github.com/microsoft/fluentui/tree/master/packages/react-icons-mdl2) |
| License | [MIT](https://github.com/microsoft/fluentui/blob/master/packages/react-icons-mdl2/LICENSE) (`MIT`) |
| Category | Archive / Unmaintained |
| Grid height | 32px |
| Colors | Monotone (uses `currentColor`) |
| Tags | Precise Shapes |

## Included files

| Path | Contents |
|---|---|
| `src/FluentMdl2.php` | The `IconifySet\FluentMdl2` enum |
| `icons.json` | The full Iconify JSON for the set: icons, aliases and SVG bodies |
| `info.json` | The set's prefix and info, as in the npm package |

## License

The icons are made by [Microsoft Corporation](https://github.com/microsoft/fluentui/tree/master/packages/react-icons-mdl2) and licensed under [MIT](https://github.com/microsoft/fluentui/blob/master/packages/react-icons-mdl2/LICENSE) (`MIT`). The same license applies to this package.
