<img src=".github/project-cover.svg" width="100%" alt="Libraria · Follow a book from the catalog to checkout.">

[Shop](app1/) · [Pages](SiteInfo/) · [Templates](templates/)

# Libraria · Django bookshop

Browse books, manage a cart and place orders. The [shop application](app1/) handles products and orders, [SiteInfo](SiteInfo/) handles contact pages, and [ecom](ecom/) contains the Django configuration.

## Local setup

Create an isolated Python environment and install the dependencies with `pip install -r requirements.txt`. Set a unique `SECRET_KEY` and point `DATABASE_URL` to a **fresh** development database, for example `sqlite:///local.sqlite3`. Configure `RECAPTCHA_SECRET_KEY`, `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` with development credentials for the integrations.

```sh
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Visit [localhost](http://127.0.0.1:8000/). Keep local databases and uploaded files outside version control.
