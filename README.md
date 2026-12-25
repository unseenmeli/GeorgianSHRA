<div align="center">

<h1>GARSH</h1>

<h3>Georgian Association of Reproductive and Sexual Health</h3>

<p>
A bilingual (English / Georgian) Django website for the association:<br>
news, events, education, guidelines, publications and patient information.
</p>

<img alt="Django" src="https://img.shields.io/badge/Django-111111?style=flat-square&logo=django&logoColor=white">
<img alt="Python" src="https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=white">
<img alt="SQLite" src="https://img.shields.io/badge/SQLite-111111?style=flat-square&logo=sqlite&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-111111?style=flat-square&logo=docker&logoColor=white">
<img alt="Fly.io" src="https://img.shields.io/badge/Fly.io-111111?style=flat-square">

</div>

---

## About

This repository holds the source of the GARSH website. The Django project lives in [`geoarsh/`](geoarsh): a project package (`garsh`) and a single app (`blog`) that serves every page.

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

Most pages are hand-written templates in `geoarsh/blog/templates/blog/` (news articles are in `news/`, events in `for_events/`, patient pages in `for_patients/`).

### Bilingual content

The UI strings are stored in `geoarsh/blog/static/blog/lang/english.json` and `georgian.json`. The client fetches them from `/api/translations/<lang>/`, which is served by the `get_translations` view.

### Post creator

Newer content does not need a new template. A password-gated form at `/create-post-admin/` unlocks `/create-post/`, where an editor can publish a `DynamicPost` with English and Georgian titles and bodies, a main image, up to three extra images with captions, and one of these categories: News, Publications, Events, GAPAG News, GAPAG Events. Published posts are served at `/post/<slug>/`, and category listings at `/posts/<category>/`.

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
    views.py  urls.py
    templates/blog/           Page templates (news/, for_events/, for_patients/, webinars/, ...)
    static/blog/              CSS, images, lang/*.json
    migrations/
```

## Before using this in production

Review the authentication, configuration and storage setup before any public deployment: how secrets and debug settings are managed, how editors are authenticated, and where data and uploaded files are persisted.

## Built with

Django 5.1 · Django REST framework · django-cors-headers · SimpleJWT · WhiteNoise · Gunicorn · Pillow · SQLite

## License

No license file is included in this repository.
