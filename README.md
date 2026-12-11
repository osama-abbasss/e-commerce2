# e-commerce2

A shop plus blog written with Django in late 2019, my first larger project: it covers a product catalogue, a cart, orders, coupons and a payment step with Stripe's test mode.

## What it does

- Blog with comments and a search box
- REST API for the blog (Django REST Framework)
- Products, cart and orders, with reference codes for each order
- Coupons and a refund step
- Stripe integration in test mode

## Stack

Django 2.2, SQLite, Django REST Framework, django-allauth, django-crispy-forms, django-ckeditor, Stripe (test keys).

## Running it

This project is pinned to Django 2.2, so it needs Python 3.8 or older:

```bash
python3.8 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Configuration is read from the environment: `DJANGO_SECRET_KEY` and `DJANGO_DEBUG`.

## Note

This is a learning project from 2019-2020, kept as it was written. It has not been updated to a current Django version, has no automated tests, and was never deployed.
