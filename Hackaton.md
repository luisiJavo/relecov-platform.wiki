### Inicio:
* Creamos entorno virtual con conda:
`conda create -n my_env`
* Activamos entorno virtual:
`conda activate my_env`

* En relecov-platform, dentro de la aplicación relecov_dashboard, en la carpeta templates/relecov_dashboard creamos 4 nuevos templates:
1.  hackaton_group1.html
2.  hackaton_group2.html
3.  hackaton_group3.html
4.  hackaton_group4.html


![image](https://user-images.githubusercontent.com/94523342/174872045-2f737243-8c9e-4f81-8c48-993327d6782b.png)

* Creamos las vistas, dentro de la aplicación relecov_dashboard, archivo views.py 
```
from django.shortcuts import render

def hackaton_group1(request):
    return render(request, "relecov_dashboard/hackaton_group1.html")
```

* Creamos el path de nuestra url, dentro de la aplicación relecov_dashboard, archivo urls.py 
```
from django.urls import path, include
from . import views
from django.conf.urls.static import static

urlpatterns = [
    path("", views.index, name="index"),
    path("methodology", views.methodology_index, name="methodology_index"),
    path("hackatonGroup1", views.hackaton_group1, name="hackaton_group1"),
    path("hackatonGroup2", views.hackaton_group2, name="hackaton_group2"),
    path("hackatonGroup3", views.hackaton_group3, name="hackaton_group3"),
    path("hackatonGroup4", views.hackaton_group4, name="hackaton_group4"),
    path("django_plotly_dash/", include("django_plotly_dash.urls")),
]
```
Nuestra url quedará definida de esta manera http://127.0.0.1:8000/dashboard/hackatonGroup1