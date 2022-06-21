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

* Creamos las vistas dentro de la aplicación relecov_dashboard, archivo views.py 
```
from django.shortcuts import render

def hackaton_group1(request):
    return render(request, "relecov_dashboard/hackaton_group1.html")
```


