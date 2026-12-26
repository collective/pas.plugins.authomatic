<div align="center">

<img alt="logo" src="https://raw.githubusercontent.com/collective/pas.plugins.authomatic/main/docs/authomatic.svg" width="70" />
<h1 align="center">OAuth2 / OpenId Authentication in Plone</h1>

</div>

<div align="center">

[![PyPI](https://img.shields.io/pypi/v/pas.plugins.authomatic)](https://pypi.org/project/pas.plugins.authomatic/)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/pas.plugins.authomatic)](https://pypi.org/project/pas.plugins.authomatic/)
[![PyPI - Wheel](https://img.shields.io/pypi/wheel/pas.plugins.authomatic)](https://pypi.org/project/pas.plugins.authomatic/)
[![PyPI - License](https://img.shields.io/pypi/l/pas.plugins.authomatic)](https://pypi.org/project/pas.plugins.authomatic/)
[![PyPI - Status](https://img.shields.io/pypi/status/pas.plugins.authomatic)](https://pypi.org/project/pas.plugins.authomatic/)


[![PyPI - Plone Versions](https://img.shields.io/pypi/frameworkversions/plone/pas.plugins.authomatic)](https://pypi.org/project/pas.plugins.authomatic/)

[![CI](https://github.com/collective/pas.plugins.authomatic/actions/workflows/main.yml/badge.svg)](https://github.com/collective/pas.plugins.authomatic/actions/workflows/main.yml)
![Code Style](https://img.shields.io/badge/Code%20Style-Black-000000)

[![GitHub contributors](https://img.shields.io/github/contributors/collective/pas.plugins.authomatic)](https://github.com/collective/pas.plugins.authomatic)
[![GitHub Repo stars](https://img.shields.io/github/stars/collective/pas.plugins.authomatic?style=social)](https://github.com/collective/pas.plugins.authomatic)

</div>

## Features

**pas.plugins.authomatic** provides OAuth2 and OpenID login capability for Plone sites by integrating the awesome [Authomatic](https://authomatic.github.io/authomatic/) package.

```
Authomatic is a framework agnostic library
for Python web applications
with a minimalistic but powerful interface
which simplifies authentication of users
by third party providers like Facebook or Twitter
through standards like OAuth and OpenID.
```
*by author Peter Hudec on Authomatic website*

### Supported Providers

Out of the box,  **pas.plugins.authomatic** supports the following providers

#### OAuth 1.0

- Bitbucket
- Flickr
- Meetup
- Plurk
- Twitter
- Tumblr
- UbuntuOne
- Vimeo
- Xero
- Xing
- Yahoo

#### OAuth 2.0

- Amazon
- Behance
- Bitly
- Cosm
- DeviantART
- Eventbrite
- Facebook
- Foursquare
- GitHub
- Google
- LinkedIn
- PayPal
- Reddit
- Viadeo
- VK
- WindowsLive
- Yammer
- Yandex

#### OpenID

- python-openid
- Google App Engine based OpenID.


## Documentation

This package supports Plone sites using Volto or the Classic UI.

### Volto Frontend

- Endpoint `@login` with GET: Returns list of authentication options
- Endpoint `@login-authomatic` with GET: Provide information to start the OAuth process.
- Endpoint `@login-authomatic` with POST: Handles OAuth login and returns a JSON web token (JWT).
- For Volto sites you must also install [@plone-collective/volto-authomatic](https://github.com/collective/volto-authomatic).
- Plugin configuration is available in the Control-panel `/controlpanel/authomatic` (linked under users)
- Example JSON configuration (first level key is the PROVIDER):

```json
{
  "github": {
    "display": {
      "title": "Github",
      "cssclasses": {
          "button": "plone-btn plone-btn-default",
          "icon": "glypicon glyphicon-github"
      },
      "as_form": false
    },
    "propertymap": {
      "email": "email",
      "link": "home_page",
      "location": "location",
      "name": "fullname"
    },
    "class_": "authomatic.providers.oauth2.GitHub",
    "consumer_key": "5c4901d141e736f114a7",
    "consumer_secret": "d4692ca3c0ab6cc1f8b28d3ccb1ea15b61e7ef5c",
    "access_headers": {
      "User-Agent": "Plone Authomatic Plugin"
    }
  },
}
```

### Classic UI

- This package creates a view called `authomatic-handler` where you can login with different providers.
- The view can be used as well to add an identity from a provider to an existing account.
- The provider is choosen in the URL so if you call `/authomatic-handler/PROVIDER` you will use PROVIDER to login.
- Plugin configuration is available in the Controlpanel `@@authomatic-controlpanel` (linked under users)
- Example JSON configuration (first level key is the PROVIDER):

```json
{
  "github": {
    "display": {
      "title": "Github",
      "cssclasses": {
          "button": "plone-btn plone-btn-default",
          "icon": "glypicon glyphicon-github"
      },
      "as_form": false
    },
    "propertymap": {
      "email": "email",
      "link": "home_page",
      "location": "location",
      "name": "fullname"
    },
    "class_": "authomatic.providers.oauth2.GitHub",
    "consumer_key": "5c4901d141e736f114a7",
    "consumer_secret": "d4692ca3c0ab6cc1f8b28d3ccb1ea15b61e7ef5c",
    "access_headers": {
      "User-Agent": "Plone Authomatic Plugin"
    }
  },
}
```

## Installation

Add **pas.plugins.authomatic** to the Plone installation using `pip`:

```bash
pip install pas.plugins.authomatic
```
or add it as a dependency on your package's `setup.py`

```python
    install_requires = [
        "pas.plugins.authomatic",
        "Products.CMFPlone",
        "plone.restapi",
        "setuptools",
    ],
```

Start Plone and activate the plugin in the addons control-panel.

## Configuration

Using Classic UI, go to the `Authomatic` controlpanel.

<img alt="Screenshot" src="https://raw.githubusercontent.com/collective/pas.plugins.authomatic/main/docs/plone-control-panel.png" width="300" />

Configuration parameters for the different authorization are provided as JSON text in there. We use JSON because of its flexibility.

<img alt="Screenshot" src="https://raw.githubusercontent.com/collective/pas.plugins.authomatic/main/docs/plugin-settings.png" width="300" />

Details about the configuration of each provider can be found at [Authomatic provider section](https://authomatic.github.io/authomatic/reference/providers.html).

There are some differences in configuration:

- Value of `"class_"` has to be a string, which is then resolved as a dotted path.
- Each provider can get an optional entry `display` with sub-enties such as:

  - `title` which is used in the templates instead of the section name.
  - `iconclasses` which is applied in the templates to an span.
  - `buttonclasses` which is applied in the templates to the button.
  - `as_form` (true/false) which renders a form for OpenId providers.

- Each provider can get an optional entry `propertymap`.
  It is a mapping from authomatic/provider user properties to plone user properties, like `"fullname": "name",`. Look at each providers documentation which properties are available.

## Migrating user identities

When migrating a site — for example moving to a new instance — you can export the complete set of user identities stored in the Authomatic plugin to a JSON file and import them again later.

Two helper functions are available in `pas.plugins.authomatic.utils.exportimport`:

- `export_plugin_data(path)`: writes all stored identities to the JSON file at `path` and returns the path.
- `import_plugin_data(path)`: reads the JSON file at `path` and restores the identities into the plugin, returning `True` on success (or `False` when no Authomatic plugin is installed).

Both accept an optional `delimiter` argument used to serialize the provider identity keys (defaults to `|`).
Using the console, to export the identities:

```python
from pas.plugins.authomatic.utils import exportimport
from pathlib import Path
from plone import api
from zope.component.hooks import setSite


path = Path("export_authomatic.json")

app = globals()["app"]
site = app.Plone
setSite(site)

with api.env.adopt_roles(["Manager"]):
    exportimport.export_plugin_data(path)

```

To import them again:

```python
from pas.plugins.authomatic.utils import exportimport
from pathlib import Path
from plone import api
from zope.component.hooks import setSite

import transaction


path = Path("export_authomatic.json")

app = globals()["app"]
site = app.Plone
setSite(site)

with api.env.adopt_roles(["Manager"]):
    exportimport.import_plugin_data(path)

transaction.commit()
```

## Integration with Entra ID

Enumeration PAS plugin: if you're using **pas.plugins.authomatic** with *Microsoft Entra ID*, we recommend pairing it with [pas.plugins.eea](https://github.com/eea/pas.plugins.eea) for proper user enumeration and metadata synchronization. This complementary plugin enables listing all the Entra ID users and groups and is compatible with Plone 6.1 and 6.2.

## Source Code and Contributions

If you want to help with the development (improvement, update, bug-fixing, ...) of `pas.plugins.authomatic` this is a great idea!

- [Issue Tracker](https://github.com/collective/pas.plugins.authomatic/issues)
- [Source Code](https://github.com/collective/pas.plugins.authomatic/)

Please do larger changes on a branch and submit a Pull Request.

Creator of **pas.plugins.authomatic** is Jens Klein.

We appreciate any contribution and if a release is needed to be done on PyPI, please just contact one of us.

### Development

You need a working `python` environment (system, virtualenv, pyenv, etc) version 3.11 or superior.

Then install the dependencies and a development instance using:

```bash
make install
```

To run tests for this package:

```bash
make test
```

To lint the codebase:

```bash
make lint
```

By default we use the latest Plone version in the 6.x series.

### Changelog entries

The `CHANGELOG.md` file is managed using [towncrier](https://towncrier.readthedocs.io/). All non trivial changes must be accompanied by an entry in the `news` directory. Using such a tool instead of editing the file directly, has the following benefits:

* It avoids merge conflicts in CHANGELOG.md.
* It avoids news entries ending up under the wrong version header.

The best way of adding news entries is this:

* First create an issue describing the change you want to make. The issue number serves as a unique indicator for the news entry. As example, let's say you have created issue 42.

* Create a file inside of the news/ directory, named after that issue number:

  * For bug fixes: 42.bugfix.
  * For new features: 42.feature.
  * For internal changes: 42.internal.
  * For breaking changes: 42.breaking.
  * For documentation changes: 42.documentation.
  * For test changes: 42.tests.
  * Any other extensions are ignored.

* The contents of this file should be markdown formatted text that will be used as the content of the CHANGELOG.md entry.

Towncrier will automatically add a reference to the issue when rendering the CHANGELOG.md file.

The CI changelog check fails a pull request that has no news entry. A pull request that needs no entry can carry the `skip changelog` label, and then CI skips the check.

### Releasing `pas.plugins.authomatic`

Releases are made with [repoplone](https://github.com/plone/repoplone) 2.x. `make release` runs repoplone, which sets the new version, writes the changelog, commits both, tags the release, pushes to `main` and creates the GitHub release. repoplone does not upload the package. After the GitHub release is published, the `Release` workflow builds the package and publishes it to PyPI, once a reviewer has approved it.

#### What is needed once

* A GitHub token that can create releases. Either export `GITHUB_TOKEN` with a fine-grained token that has *Contents: Read and write* on this repository, or log in with the GitHub CLI (`gh auth login`). When you run the release in a terminal without `GITHUB_TOKEN`, repoplone offers to use the GitHub CLI token.
* An administrator has set up, in the repository settings, the `release` environment with `jensens`, `ericof` and `mauritsvanrees` as required reviewers, and the trusted publisher on PyPI for the repository `collective/pas.plugins.authomatic`, the workflow `release.yml` and the environment `release`. Create the environment before the first release. GitHub creates a missing environment by itself, and then it has no reviewers.

#### Making a release

1. Update `main` and check that the working tree is clean:

   ```bash
   git switch main
   git pull --ff-only
   git status --short
   ```

   repoplone stops when a tracked file has uncommitted changes, or when `main` is behind its remote.

2. Preview the changelog entry the release will write:

   ```bash
   make changelog
   ```

3. Rehearse the release with a dry run. Replace `patch` with the keyword or version you want, as step 4 explains:

   ```bash
   make release VERSION=patch RELEASE_ARGS=--dry-run
   ```

   The dry run goes through every step and prints what it would change. It commits nothing, creates no tag, pushes nothing and publishes nothing. Answer `y` to each question it asks.

4. Release for real:

   ```bash
   make release VERSION=patch
   ```

   `VERSION` is the new version, or a keyword that repoplone turns into one. `patch`, `minor` and `major` count from the version in `version.txt`: from `3.1.1`, `patch` gives `3.1.2`, `minor` gives `3.2.0` and `major` gives `4.0.0`. The keyword `release` is only for a version that ends in `.dev0`: it turns `3.1.1.dev0` into `3.1.1`, so use it once, for the first release from the development version. To see the version each keyword gives, run `uvx --from repoplone==2.0.0a5 repoplone versions next`. You can also give the version itself, for example `VERSION=3.1.2`.

   repoplone asks you to confirm the changelog entry, and then the new version. **The confirmation of the version is the last chance to stop.** Right after it, repoplone changes `version.txt`, `src/pas/plugins/authomatic/__init__.py` and `CHANGELOG.md`, removes the news entries it used, commits, tags the release, pushes the commit to `main` and the tag, and creates the GitHub release. The question at the end comes when all of this is done, so it does not undo anything.

   Always give `VERSION`. Without it, repoplone shows a menu of versions, and the release starts as soon as you choose one.

5. Approve the publication. Publishing the GitHub release starts the `Release` workflow. Its build job runs first, then its publish job waits for approval. One of the reviewers, `jensens`, `ericof` or `mauritsvanrees`, opens the run on the Actions page and approves the `release` environment. When the approval is given, the workflow uploads the package to PyPI.

#### The version after a release

repoplone does not go back to a development version. After releasing 3.1.1, `main` stays at `3.1.1`. For the next release, use `patch`, `minor` or `major`: from `3.1.1`, `patch` gives `3.1.2`. The `release` keyword is only for a version that ends in `.dev0`.

#### Retrying a failed upload

If the upload to PyPI fails, open the `Release` workflow on the Actions page, choose *Run workflow*, and enter the tag of the release, for example `3.1.1`. The run needs the same approval. Files already on PyPI are skipped.

## License

The project is licensed under the GPLv2.
