## Se añadió django-prometheus a requirements.txt
```
Django==5.1
mysqlclient==2.2.4
pillow==10.4.0
reportlab==4.2.2
reportlab-qrcode==0.1.6
six==1.17.0
django_weasyprint
djangorestframework
djangorestframework-simplejwt
django-cors-headers
django-filter
django-prometheus
```

## Se añade prometheus a los installed apps
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django_prometheus',
    'rest_framework',
    'rest_framework_simplejwt',
    'corsheaders',

    'materias',
    'usuarios',
    'api'
```

## Se añade a middlewares
```
MIDDLEWARE = [
    'django_prometheus.middleware.PrometheusBeforeMiddleware',
    'django.middleware.security.SecurityMiddleware',
    'corsheaders.middleware.CorsMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'corsheaders.middleware.CorsMiddleware',
    'django_prometheus.middleware.PrometheusAfterMiddleware',
]
```

## Se agrega el endpoint de prometheus al urls.py
```
urlpatterns = [
    path('admin/', admin.site.urls),
    path('materias/', include('materias.urls')),
    path('usuarios/', include('usuarios.urls')),
    path('', home, name='home'),

    path('api/', include('api.urls')),
    path('', include('django_prometheus.urls')),
]
```

## Se ejecuta curl http://localhost:8000/metrics
```
# HELP python_gc_objects_collected_total Objects collected during gc
# TYPE python_gc_objects_collected_total counter
python_gc_objects_collected_total{generation="0"} 11622.0
python_gc_objects_collected_total{generation="1"} 2252.0
python_gc_objects_collected_total{generation="2"} 184.0
# HELP python_gc_objects_uncollectable_total Uncollectable objects found during GC
...
...
...

django_http_responses_total_by_charset_created{charset="utf-8"} 1.7803079801254754e+09
# HELP django_http_responses_streaming_total Count of streaming responses.
# TYPE django_http_responses_streaming_total counter
django_http_responses_streaming_total 0.0
# HELP django_http_responses_streaming_created Count of streaming responses.
# TYPE django_http_responses_streaming_created gauge
django_http_responses_streaming_created 1.780307979285449e+09
# HELP django_http_exceptions_total_by_type_total Count of exceptions by object type.
# TYPE django_http_exceptions_total_by_type_total counter
# HELP django_http_exceptions_total_by_view_total Count of exceptions by view.
# TYPE django_http_exceptions_total_by_view_total counter
```
**Se confirman los logs de django-prometheus**
