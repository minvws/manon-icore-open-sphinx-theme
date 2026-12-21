# Sphinx iCore Open Theme (sphinx-icore-open-theme)

A visually clean, responsive, and configurable theme for [Sphinx](https://www.sphinx-doc.org), built with the
[Manon](https://github.com/minvws/nl-rdo-manon) design framework. The `sphinx_icore_open` theme is part of the iCore Manon
Sphinx theme collection, providing a modern and accessible documentation experience.

Features:

- **Clean and Modern Design**: Based on the Manon design framework, using the Manon `icore-open` theme
- **Accessibility Focused**: Built with accessibility best practices in mind
- **Customizable**: Configurable theme options and styling

## Installation

### Requirements

- Python 3.11 or newer
- Sphinx 8.2 (the package depends on `Sphinx==8.2.3`)

### Install

Install the theme via pip:

```console
pip install sphinx-icore-open-theme
```

### Setup

Add the theme to your `conf.py` file:

```python
html_theme = "sphinx_icore_open"
```

If you're using the `logo` option or a [custom stylesheet](#custom-stylesheet), you'll also want to tell Sphinx where
to get these files from. Add a line like this to your `conf.py` (changing the path if necessary):

```python
html_static_path = ["_static"]
```

## Configuration

The theme behavior and style can be customized in multiple ways:

- Various template-level settings can be configured via `html_theme_options` in your `conf.py`.
- You can provide your own CSS stylesheet overrides for minor modifications.

### Theme options

The theme's primary configuration route is the `html_theme_options` variable in `conf.py`.

```python
html_theme_options = {
    "logo_text": "Project Name",
    "slogan": "Project Slogan",
    "show_copyright_privacy_block_footer": True,
    "copyright_url": "/copyright.html",
    "privacy_url": "/privacy.html",
    "home_url": "https://example.org",
}
```

#### Basics

Settings related to text display and logo.

- `logo`: Path to a logo image, relative to the root of the built documentation. Defaults to `_static/img/logo.svg`.
- `logo_text`: Text to appear next to or under the logo.
- `slogan`: A project slogan to appear in the footer.
- `home_url`: URL for the logo and home links in the header, and for the first breadcrumb. Defaults to the
  documentation root.

#### Footer

Settings related to the copyright and privacy information in the footer.

- `show_copyright_privacy_block_footer`: Set to `True` to show the copyright and privacy block in the footer.
  Defaults to `false`.
- `copyright_url`: URL for the copyright page. Defaults to an empty string.
- `privacy_url`: URL for the privacy page. Defaults to an empty string.
- `meta_footer`: A blurb of text to appear in the metadata footer section.

### Custom stylesheet

If you need to modify the default CSS styles in a way not covered by the theme options, you can provide a custom CSS
stylesheet as follows:

1. Create a file named `custom.css` (typically in `_static/`).
2. Add your desired CSS overrides.
3. Set the `html_static_path` in `conf.py` to include the directory where `custom.css` is located.

## Usage

Once enabled in `conf.py`, the theme is used when you build your documentation, for example:

```console
sphinx-build -b html docs/source docs/build/html
```

The theme works well with standard Sphinx extensions:

```python
extensions = [
    "sphinx.ext.extlinks",
    "myst_parser",
]
```

- See the [Sphinx Markdown docs](https://www.sphinx-doc.org/en/master/usage/markdown.html) for details on using
  MyST-Parser.
- See the [Sphinx extlinks docs](https://www.sphinx-doc.org/en/master/usage/extensions/extlinks.html) for details on
  the extlinks extension.

## Development

See [DEVELOPING.md](./DEVELOPING.md) for setting up a development environment, building the static assets and
deploying.

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull
request on the [GitHub repository](https://github.com/minvws/manon-icore-open-sphinx-theme). For non-trivial changes, we recommend
opening an issue first so we can discuss your planned changes. This increases the chance that your pull
request will be accepted.

## License

This theme is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
