# ISFT Cloud — Talabalar Takliflar Portali

## Lokal ishga tushirish
    python -m venv venv
    venv\Scripts\activate          (Linux/macOS: source venv/bin/activate)
    pip install -r requirements.txt
    python manage.py migrate
    python manage.py createsuperuser
    python manage.py runserver

## Render.com sozlamalari
Build Command:
    pip install -r requirements.txt && python manage.py collectstatic --noinput && python manage.py migrate
Start Command:
    gunicorn config.wsgi:application
Environment Variables:
    SECRET_KEY = <uzun_tasodifiy_kalit>
    DEBUG = False
    ALLOWED_HOSTS = .onrender.com
