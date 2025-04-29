release: flask db upgrade
web: gunicorn flasttestapp.app:create_app\(\) -b 0.0.0.0:$PORT -w 3
