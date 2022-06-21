### Inicio:
* Creamos entorno virtual con conda:
`conda create -n my_env`
* Activamos entorno virtual:
`conda activate my_env`

* En relecov-platform, dentro de la aplicación relecov_dashboard, en la carpeta templates/relecov_dashboard creamos 1 nuevo template:
1.  hackaton_group1.html, con el siguiente contenido:
```
{% extends 'relecov_core/base.html' %}

{% load static %}
{%load plotly_dash%}

{% block content %}
<br><br><br><br>
  <div class="container d-flex flex-column text-center">
        {% include "relecov_dashboard/variantSideBar2.html" %}
    </div>
        <br>
        <div class="container-fluid d-flex flex-column" style="width:auto;margin-left: 17%;">
            {% plotly_app name="needle_plot" ratio=1 %}
        </div>
{% endblock %}
```


![image](https://user-images.githubusercontent.com/94523342/174872045-2f737243-8c9e-4f81-8c48-993327d6782b.png)

* Creamos las vistas, dentro de la aplicación relecov_dashboard, archivo views.py 
```
from django.shortcuts import render

def hackaton_group1(request):
    return render(request, "relecov_dashboard/hackaton_group1.html")
```
Completamos con el siguiente codigo:

```
from django.shortcuts import render
from django_plotly_dash import DjangoDash
import plotly.express as px
from dash.dependencies import Input, Output

import json
import urllib.request as urlreq
import dash_bio as dashbio
import dash_html_components as html
import dash_core_components as dcc


def hackaton_group1(request):
    app = DjangoDash("needle_plot")

    data = urlreq.urlopen("https://git.io/needle_PIK3CA.json").read().decode("utf-8")

    mdata = json.loads(data)

    app.layout = html.Div(
        [
            "Show or hide range slider",
            dcc.Dropdown(
                id="default-needleplot-rangeslider",
                options=[{"label": "Show", "value": 1}, {"label": "Hide", "value": 0}],
                clearable=False,
                multi=False,
                value=1,
                style={"width": "400px"},
            ),
            dashbio.NeedlePlot(id="dashbio-default-needleplot", mutationData=mdata),
        ]
    )

    @app.callback(
        Output("dashbio-default-needleplot", "rangeSlider"),
        Input("default-needleplot-rangeslider", "value"),
    )
    def update_needleplot(show_rangeslider):
        return True if show_rangeslider else False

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