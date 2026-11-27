# tawkir

Blog engine from 'Django 3 By Example' (third build): posts, comments, tags, email sharing, RSS, sitemap and search.

## Use cases

- Reference blog implementation in Django
- Learning models, managers, forms, template tags, feeds and search

## Features

- Published/draft posts with custom manager and SEO slugs
- Comments with moderation
- Tagging (django-taggit) and similar posts
- Share a post by email
- Custom template tags, Markdown filter
- RSS feed and sitemap
- Full-text search

## Tech stack

Python, Django 3, django-taggit, PostgreSQL/SQLite

## Getting started

```bash
python -m venv .venv && source .venv/bin/activate
pip install django django-taggit markdown
python manage.py migrate
python manage.py runserver   # http://127.0.0.1:8000
```

## Usage

Create posts in /admin, then open /blog/.

## Project structure

- `blog/`: models, views, forms, feeds, sitemaps, templatetags, templates

## Status

Learning project ('Django 3 By Example', ch. 1–3).
