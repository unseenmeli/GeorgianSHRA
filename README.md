<div align="center">

<img src="geoarsh/blog/static/blog/images/newlogo.jpeg" alt="GARSH logo: two stylised figures in grey, green and teal framing a heart with a small figure inside" width="150">

<h1>GARSH</h1>

<h3>Georgian Association of Reproductive and Sexual Health</h3>

<p>
A bilingual (English / Georgian) Django website for the association:<br>
news, events, education, guidelines, publications and patient information.
</p>

<p>
<a href="#what-makes-this-site-good">Why it's good</a> &nbsp;·&nbsp;
<a href="#whats-on-the-site">What's on the site</a> &nbsp;·&nbsp;
<a href="#technical-choices-that-matter">Technical choices</a> &nbsp;·&nbsp;
<a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
<a href="#deployment">Deployment</a>
</p>

<img alt="Django" src="https://img.shields.io/badge/Django-111111?style=flat-square&logo=django&logoColor=white">
<img alt="Python" src="https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=white">
<img alt="SQLite" src="https://img.shields.io/badge/SQLite-111111?style=flat-square&logo=sqlite&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-111111?style=flat-square&logo=docker&logoColor=white">
<img alt="Fly.io" src="https://img.shields.io/badge/Fly.io-111111?style=flat-square">

</div>

<br>

<img src="docs/images/hero.svg" alt="Conceptual illustration of the GARSH website: an abstract browser window with a navigation bar, an EN and GE language toggle, a banner and three cards. Not a screenshot." width="100%">

---

## About

This repository holds the source of the GARSH website. The Django project lives in [`geoarsh/`](geoarsh): a project package (`garsh`) and a single app (`blog`) that serves every page.

This was one of the author's first projects. It was started roughly four or five years ago, when Python and Django were the first things they were learning, and it is kept here as a keepsake of that starting point.

<br>

## What makes this site good

<table>
<tr>
<td width="50%" valign="top">

<h3>Truly bilingual</h3>
<p>Every page can switch between English and Georgian without a reload. The wording lives in two JSON dictionaries, so translators edit data and not templates.</p>

</td>
<td width="50%" valign="top">

<h3>Editors publish without developers</h3>
<p>A form turns an English and Georgian text, images and captions into a finished, routed page, so staff can post news without writing HTML.</p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>Built not to overwrite itself</h3>
<p>The generator checks view functions, URL patterns and template files before choosing a post number, and refuses to replace an existing page.</p>

</td>
<td width="50%" valign="top">

<h3>Simple to run</h3>
<p>One Django app, SQLite, WhiteNoise for static files and Gunicorn in a single Docker image that deploys to Fly.io. There is no separate frontend build or cache layer to maintain.</p>

</td>
</tr>
</table>

<br>

## What's on the site

| Section | Routes |
|:---|:---|
| **About** | `/about/`, `/about/association/`, `/about/become-member/` |
| **Scientific information** | `/scientific-information/`, `/publications/`, `/about-congresses/` |
| **Congress** | `/first-congress/`, `/first-congress-abstract/` |
| **GAPAG guidelines** | `/GAPAG/`, `/GAPAG/About/`, `/GAPAG/News/`, `/GAPAG/Events/` |
| **Education** | `/education/`, upcoming and completed events, `/education/webinars/` |
| **For patients** | `/for-patients/` and `/for-patients1/` to `/for-patients5/` |
| **News** | `/news/` plus individual articles `/news1/` to `/news61/` |
| **Contact** | `/contact/` |
| **Django admin** | `/admin/` |

Most pages are templates in `geoarsh/blog/templates/blog/` (news articles are in `news/`, events in `for_events/`, patient pages in `for_patients/`).

<br>

## Technical choices that matter

### Language switching as data, in the browser

<img src="docs/images/i18n.svg" alt="Five-step diagram: the visitor picks a language, the choice is saved in localStorage, the page fetches a JSON dictionary from /api/translations/ plus the language, Django returns it, and every element with a data-translation-key attribute gets new text." width="100%">

UI strings are stored in `geoarsh/blog/static/blog/lang/english.json` and `georgian.json`. Elements in `base.html` carry a `data-translation-key`. When a visitor changes language, a small script saves the choice in `localStorage`, fetches `/api/translations/<lang>/` (served by the `get_translations` view) and replaces the text of every tagged element.

**Why it matters:** one template serves both languages, the choice is remembered across visits, and adding a language means adding one JSON file. Long-form article bodies use a second mechanism: each generated page contains both an English and a Georgian block with an on-page toggle.

### A publishing form that generates real pages

<img src="docs/images/publishing.svg" alt="Diagram: an editor fills in a bilingual form; the generator picks the next free number, writes a page template, adds a view and a URL pattern and a news listing card; a collision guard checks views, URLs and templates so nothing is overwritten; the result is a live page with an EN and GE toggle." width="100%">

A password-gated form at `/create-post-admin/` unlocks `/create-post/`. There an editor enters English and Georgian titles and bodies, a main image, up to three extra images with captions, and a category (News, Publications, Events, GAPAG News or GAPAG Events). The `post_creator` view then:

1. saves the images under `blog/static/blog/images/`,
2. picks the next free number for that category,
3. writes a new bilingual page template,
4. appends a view function to `views.py` and a path to `urls.py`, and
5. for news, adds a card to the news listing.

**Why it matters:** staff get the same polished, routed pages as hand-written ones, in two languages, from one form. That is how the site grew to dozens of news articles.

**Collision guard.** `get_used_post_numbers` collects numbers from view functions, URL patterns and template files, and `create_numbered_post` bumps past any used number and raises instead of overwriting an existing template. Adding the view is also idempotent. This is the kind of defensive detail that keeps a code-generating workflow safe to use repeatedly.

**Operational note.** The generator writes into the project's working tree, so generated templates, views and URL entries must be kept (committed) to survive a redeploy to a fresh container.

### Database-backed posts, ready when needed

The `DynamicPost` model stores paired English and Georgian titles, bodies and image captions, up to four images, a category and a slug, and is served at `/post/<slug>/` and `/posts/<category>/`. It is not registered in the Django admin in the current code, and the form above does not use it, so treat it as an available foundation for database-driven content.

### Deliberately small operations

`geoarsh/Dockerfile` installs the requirements, runs `collectstatic` and serves with Gunicorn on port 8000; WhiteNoise serves static files. `geoarsh/fly.toml` deploys it to Fly.io in the `fra` region.

**Why it matters:** a content site for an association does not need a large stack. This setup is easy to hand over and to run on a single small machine.

<br>

## Getting started

**Requirements:** Python 3.10 or newer (the Dockerfile uses `python:3.10-slim`).

```sh
cd geoarsh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser    # optional, for /admin/
python manage.py runserver
```

Then open <http://127.0.0.1:8000>.

`python-decouple` is listed in `requirements.txt`, but `garsh/settings.py` does not currently read any environment variables, so no `.env` file is needed to run the site locally.

### Docker

```sh
cd geoarsh
docker build -t garsh .
docker run -p 8000:8000 garsh
```

The container runs `collectstatic` and then serves the project with Gunicorn on port 8000. Static files are served by WhiteNoise.

## Deployment

`geoarsh/fly.toml` configures [Fly.io](https://fly.io) (app `geoarsh`, region `fra`, internal port 8000, built from the Dockerfile). `ALLOWED_HOSTS` allows `.fly.dev`, `localhost` and `127.0.0.1`; add your own domain to `ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS` in `garsh/settings.py` if you deploy elsewhere.

```sh
cd geoarsh
fly deploy
```

## Project structure

```
geoarsh/
  manage.py
  requirements.txt  Dockerfile  fly.toml
  generate_program_pdf.py     Script that builds the congress program PDF (needs reportlab)
  garsh/                      Django project (settings, urls, wsgi/asgi)
  blog/
    models.py                 Translation, DynamicPost
    views.py  urls.py         Page views, translations endpoint, post generator
    templates/blog/           Page templates (news/, for_events/, for_patients/, webinars/, ...)
    static/blog/              CSS, images, lang/*.json
    migrations/
docs/images/                  Conceptual illustration and diagrams used in this README
```

## Before using this in production

Review the authentication, configuration and storage setup before any public deployment: how secrets and debug settings are managed, how editors are authenticated, and where data and uploaded files are persisted.

## Notes

- Images in this README are conceptual illustrations, not screenshots. The logo is the one used on the site.
- `generate_program_pdf.py` imports `reportlab` (not in `requirements.txt`) and points to a font file on the original author's machine; adjust the path before running it.

## Built with

Django 5.1 · Django REST framework · django-cors-headers · SimpleJWT · WhiteNoise · Gunicorn · Pillow · SQLite

## License

No license file is included in this repository.
