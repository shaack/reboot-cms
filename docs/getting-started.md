# Getting started with Reboot CMS

This tutorial builds a website of your own with Reboot CMS 4 in three stages. At the end you have a site with its own navigation, an "About us" page and a block type "Team" of your own, which editors fill in as a form in the admin.

Reboot CMS is a flat file CMS in PHP. There is no database and no build step. A page is a file, and its path is its URL.

## 1. Installation

This part starts from a freshly installed Mac. Locally, Reboot CMS runs in a container with Apache and PHP, the same setup as a typical hosting. You need Podman and, optionally, Git, but no PHP, no Composer and no web server on the Mac itself. `vendor/` ships with the CMS.

All commands are typed in the app Terminal, which you find in *Applications › Utilities*. The way to Podman depends on the processor of the Mac, *Apple menu › About This Mac* shows it under "Chip" or "Processor".

### Podman on a Mac with Apple silicon

[Homebrew](https://brew.sh) is the package manager for macOS. It installs the Xcode Command Line Tools as well, and with them Git:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

The installer asks for your password and, on a fresh Mac, confirms the installation of the Command Line Tools. At the end it prints "Next steps" with two commands that put `brew` on your path:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

[Podman](https://podman.io) runs the containers. On macOS it needs a small Linux virtual machine, which `podman machine` sets up once:

```bash
brew install podman
podman machine init
podman machine start
```

`podman machine init` downloads the image of the virtual machine, which takes a minute.

### Podman on a Mac with an Intel processor

Podman 6 no longer supports Intel Macs, and Homebrew only supports them in a limited way until it ends their support in 2027. On an Intel Mac, install Podman 5 with [Podman Desktop](https://podman-desktop.io/downloads/macos) instead, the installer for Intel or the universal one. On its first start Podman Desktop offers to install Podman and to create the Podman machine. The `podman` command is then available in a new Terminal window. The Podman machine is created and started in Podman Desktop, or in the Terminal:

```bash
podman machine init
podman machine start
```

The Podman team supports Podman 5 until the second week of June 2027. After that there are no more updates for Intel Macs, so an Intel Mac is a development machine for Reboot CMS for a while only.

Neither Homebrew nor the Xcode Command Line Tools are needed for Podman. Git is optional, see the next step. Who wants it installs it with the Command Line Tools:

```bash
xcode-select --install
```

### After a restart of the Mac

The Podman machine does not start on its own. Start it again before `run.sh`, with `podman machine start` or in Podman Desktop.

### Create the project

Create the project in your home folder or below it. Podman shares this folder with its virtual machine, so the container can read the files.

With Git:

```bash
git clone -b distrib-4 https://github.com/shaack/reboot-cms.git my-site
cd my-site
```

Without Git, download [the ZIP of the branch `distrib-4`](https://github.com/shaack/reboot-cms/archive/refs/heads/distrib-4.zip), unpack it, rename the folder `reboot-cms-distrib-4` to `my-site` and change into it with `cd ~/Downloads/my-site`, or wherever it lies. The site can be put under Git later on as well.

`distrib-4` is the stable branch of Reboot CMS 4, `main-4` the development state. The updater in the admin later takes its updates from the same branch, it downloads them and needs no Git.

### Run it locally

```bash
./run.sh
```

If the Terminal answers "permission denied", which can happen after unpacking the ZIP, start it with `sh run.sh`.

On the first start Podman pulls the images for PHP with Apache and for Mailpit, which takes a moment. The site then runs at `http://localhost:21007`, the admin at `http://localhost:21007/admin` and Mailpit at `http://localhost:25007`. Mailpit catches every mail the CMS sends, login links for example. The Terminal shows the log of Apache, `Ctrl+C` stops both containers.

The files of the project stay on the Mac and are mounted into the container, so a change in `site/` is visible on the next reload of the page.

On the first start `run.sh` writes the file `local/config.local.yml`, which points the CMS at Mailpit and raises the log level. Other ports and a container name of your own go into `local/run.env`, so `run.sh` itself stays unchanged and can be replaced on an update:

```bash
# local/run.env
HTTP_PORT=21015
MAIL_PORT=24015
MAIL_UI_PORT=25015
CONTAINER_NAME=my-site
```

Both files are for your machine only and ignored by Git.

### Create the first admin

On the first visit to `/admin` there is no user yet. The admin therefore shows a page where you create the first admin account. Then you log in with it.

### The folders at a glance

```
core/           the CMS, replaced on an update, do not change it
vendor/         PHP libraries, replaced on an update
web/            document root: index.php, .htaccess, media/, assets/
web/admin/      the browser side of the admin, replaced on an update
site/           your website
    pages/      pages, their path is the URL
    blocks/     block types: template and blueprint
    blueprints/ page fields and data collections
    data/       records like seminars or team members
    addons/     your own AddOns
    template.php  the HTML frame of every page
    config.yml    navigation, languages, AddOns, redirects
local/          settings of the installation: log level, mail, users
```

The most important rule for later updates: your own work belongs in `site/`, `local/` and your own files in `web/` (stylesheet, fonts, media). The updater replaces only `core/`, `web/admin/` and `vendor/`.

### From the demo to your own site

The CMS ships with a demo site with a start page, a blog, seminars and the documentation. It is the best starting point, because its blocks (`intro`, `text`, `text-image`, `features`, `gallery`) are ready made templates. For a site of your own, clean up:

- Delete the pages in `site/pages/` you do not need, for example `blog/`, `seminars.yml`, `documentation.php`, `blueprints.yml`, `blocks.md` and `testpages/`.
- Delete the collections in `site/data/` you do not need, together with their blueprints in `site/blueprints/`.
- In `site/config.yml`, remove `ExampleAddOn` and every AddOn the site does not need from `addons`.
- Adapt the stylesheet `web/assets/styles/screen.css` and `site/template.php` to your design.

### Production

The server needs PHP 8.1 or higher with the extensions json, fileinfo and dom, and Apache with mod_rewrite or a compatible server. A database is not needed. The project folder is copied to the server with `vendor/`, but without `local/config.local.yml` and `local/run.env`, which belong to your Mac and would send the mail of the server to Mailpit. The document root points to `web/`. The mail credentials and the log level go into `local/config.yml`, which is maintained on the server. See "Configuration" and "Sending mail" in the [README](../README.md).

## 2. Define the page structure

### Pages are files

Every file in `site/pages/` is a page. The path of the file without its extension is the URL:

| File | URL |
|------|-----|
| `site/pages/index.yml` | `/` |
| `site/pages/about.yml` | `/about` |
| `site/pages/services/index.yml` | `/services` |
| `site/pages/services/web.yml` | `/services/web` |
| `site/pages/404.yml` | page for unknown addresses |

A page can be a structured page (`.yml`), a Markdown page (`.md`) or a PHP page (`.php`). Since version 4 the structured page is the default. It consists of page fields and a list of blocks:

```yaml
# site/pages/about.yml
title: About us
description: Who we are and what we do
blocks:
  - type: intro
    heading: About us
    lead: A small studio for websites.
  - type: text
    text: |-
      ## Our story

      Founded in Bremen in 2019.
```

`title` and `description` are the fields of the page, the template reads them with `$page->meta('title')`. Under `blocks` every block has its `type` and the fields its blueprint names. A block with `disabled: true` stays in the file but is not rendered.

In the admin, a right click in the page list creates such a page with *New page*, a new folder starts with an `index.yml`. The page opens as a form with a panel per block and a live preview.

### Navigation

The navigation lives in `site/config.yml`. Each entry names the path and the label:

```yaml
navbar:
  brand: My Studio
  structure:
    /: Home
    /about: About us
    /services: Services
    https://github.com/example: GitHub
```

A full URL opens in a new tab. The template `site/template.php` of the demo reads this structure and marks the active entry. A template of your own reads it with `$site->getConfig()['navbar']`.

### One language or several

The demo is bilingual, `site/config.yml` contains:

```yaml
languages: [en, de]
defaultLanguage: en
```

For a site in one language, remove these two lines, every value is then plain text in the files. On a multilingual site every text field has a value per language, `heading: {en: Our team, de: Unser Team}`, and `/de/about` shows the German version. Navigation entries can have a label per language as well, `/about: {en: About, de: Über uns}`. See "Multilingual sites" in the [README](../README.md).

### Page fields of your own (optional)

By default every structured page has a title, a description and blocks. If the site needs more fields, a preview image for social media for example, `site/blueprints/page.yml` describes the page fields anew. It needs exactly one field of the type `blocks`:

```yaml
# site/blueprints/page.yml
fields:
  title:       {type: text, required: true}
  description: {type: textarea}
  og-image:    {type: image, label: Preview image}
  blocks:      {type: blocks}
```

## 3. Blueprints and block rendering

A block type for structured pages is a folder in `site/blocks/` with two files, both named like the folder:

```
site/blocks/team/
    team.yml    the blueprint: which fields the block has
    team.php    the template: how the block looks as HTML
```

The blueprint is the contract between editor and layout. The admin builds the form from it, and the content is checked against it. The template alone decides about the markup, so editors cannot break the layout.

### Step 1, the blueprint

```yaml
# site/blocks/team/team.yml
# The people of the team, each with photo, name, role and a short text
title: Team
fields:
  heading: {type: text, required: true}
  members:
    type: list
    label: Members
    min: 1
    fields:
      name:  {type: text, required: true}
      role:  {type: select, options: [Management, Design, Development], default: Development}
      photo: {type: image}
      bio:   {type: markdown, label: Short text}
```

`title` is the name of the block type in the menu *Add block*. Under `fields` every field has its type and further props.

Field types:

| Type | In the admin | In the template |
|------|--------------|-----------------|
| `text` | single line input | `get()` |
| `textarea` | multi line input | `get()` |
| `markdown` | Markdown editor | `html()` |
| `number` | number with `min`, `max` | `get()` |
| `date` | date picker | `date($field, "Y-m-d")` |
| `boolean` | switch | `get()` |
| `select` | choice from `options` | `get()` |
| `image` | media browser | `get()` returns the path |
| `url` | link | `get()` |
| `list` | repeatable group with its own `fields` | `items()` |
| `entry` | choice of an entry of `collection` | `entry()` |
| `blocks` | list of blocks | only in `page.yml` |

Further props of a field are `label`, `required`, `default`, `help` (a hint below the field in the admin) and `min` and `max` for numbers and lists.

### Step 2, the template

```php
<?php
// site/blocks/team/team.php
/** @var \Shaack\Reboot\Block $block */
?>
<section class="block block-team">
    <div class="container-fluid">
        <h2><?= $block->get("heading") ?></h2>
        <div class="row">
            <?php foreach ($block->items("members") as $member) { ?>
                <div class="col-md-4">
                    <?php if ($member->get("photo")) { ?>
                        <img class="img-fluid" src="<?= $member->get("photo") ?>" alt="<?= $member->get("name") ?>">
                    <?php } ?>
                    <h3><?= $member->get("name") ?></h3>
                    <p class="text-muted"><?= $member->get("role") ?></p>
                    <?= $member->html("bio") ?>
                </div>
            <?php } ?>
        </div>
    </div>
</section>
```

The methods in the template:

- `$block->get("field")` returns the value, already escaped for HTML. A second parameter is the default, `get("button-label", "More")`.
- `$block->html("field")` renders a Markdown field to HTML.
- `$block->items("field")` returns the items of a list. Every item has `get()`, `html()` and `items()` again.
- `$block->date("field", "Y-m-d")` formats a date.
- `$block->entry("field")` returns the record an `entry` field points to.

Besides `$block`, the template has `$site` and `$request`, for example to query data with `$site->collection("news")`. Helper functions that several blocks need go into a file with a leading underscore like `site/blocks/_helpers.php`, which the templates include with `require_once`. Files with an underscore are no blocks.

A note on robustness: the admin renders every template once without content to fill the menu *Add block*. A template should therefore cope with empty fields, like the `if` around the photo here. If a template throws anyway, a red notice replaces the block and the rest of the page keeps working.

### Step 3, use the block

In the admin, *Add block* now offers "Team" on every structured page. Members are added, moved and removed as a list, `role` shows as a select, `photo` opens the media browser. In the file the result looks like this:

```yaml
# site/pages/about.yml
title: About us
description: Who we are
blocks:
  - type: team
    heading: Our team
    members:
      - name: Anna Example
        role: Management
        bio: Runs the **studio**.
      - name: Ben Example
        photo: media/dummy.svg
```

Ben has no role and gets the `default` "Development". If a required field is missing or a value does not fit the blueprint, the admin marks the field after saving.

The styling belongs in `web/assets/styles/screen.css`, the class `block-team` is the hook for it.

### Blueprints for data

The same blueprint mechanism describes records. Recurring content with fixed fields, like seminars, news or references, does not live in pages but in `site/data/<collection>/`, one YAML file per entry. Its blueprint is `site/blueprints/<collection>.yml`:

```yaml
# site/blueprints/news.yml
title: News
sort: date desc
fields:
  title: {type: text, required: true}
  date:  {type: date, required: true}
  body:  {type: markdown}
```

In the admin the collection shows up under *Data* as a table with a form per entry. A block shows the entries:

```php
<?php foreach ($site->collection("news")->limit(3) as $news) { ?>
    <article>
        <time><?= $news->date("date", "Y-m-d") ?></time>
        <h3><?= $news->get("title") ?></h3>
        <?= $news->html("body") ?>
    </article>
<?php } ?>
```

With `url: news` in the blueprint every entry becomes a page of its own as well, at `/news/<file name>`, rendered by the template `site/blueprints/news.php`. The seminars of the demo work like that.

## Where to go from here

- Copy the blocks of the demo in `site/blocks/` as templates and adapt them to your design.
- Put the site under Git, so every change to pages and blocks becomes a reviewable diff.
- Install updates in the admin under *Update*, after a backup under *Backup*.
- The [README](../README.md) is the complete reference, especially the sections "Structured pages", "Data", "Multilingual sites" and "AddOns".
