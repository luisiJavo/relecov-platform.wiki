> ##  **Github**
#### .gitignore:
We have to include the next elements:

```
#
migrations/
static/
virtualenv/
manage.py

```
for fixed problems [see here](https://github.com/luisiJavo/relecov-platform/wiki/FAQs#error-git-rm---fatal-pathspec-did-not-match-any-files)
#### Create and add new ssh key

```
ssh-keygen -t ed25519 -C "luis.aranda.lillo@gmail.com"

eval "$(ssh-agent -s)"

ssh-add /home/birbi/.ssh/id_ed25519

cat /home/birbi/.ssh/id_ed25519.pub
```

#### Add new repository

`git remote add  upstream  git@github.com:BU-ISCIII/relecov-platform.git`

`git pull upstream develop`

#### My laptop doesn't update new contents
```
git stash # Guarda el estado actual de los archivos
git pull origin master # sincroniza con los cambios en el remoto
git stash pop # Aplica los cambios guardados anteriormente
git add -A # Prepara los archivos para el commit
git commit -m "Nuevo commit en ordenador 2" # Crea el commit
git pull origin master # Sube el nuevo commit al remoto
```



> ## **Notes**
#### Read JSON
```
na_json_data = json.loads(request.POST["table_data"])
def process_rows_in_json(na_json_data):
    """
    This function:
     - checks that the first field is not empty, then
        - checks that the rest of the fields are not empty:
            1. If it finds one, it enters it in the "wrong_rows" list.
            2. If not empty fields, it enters it in the "complete_rows" list

    returns a dictionary: 
        process_rows["wrong_rows"] = wrong_rows
        process_rows["complete_rows"] = complete_rows 

    """
    wrong_rows = []
    complete_rows = []
    process_rows = {}

    for row in na_json_data:
        if row[0] == "":
            continue

        # check if all fields are completed
        for field in range(len(row)):
            if row[field] == "":
                wrong_rows.append(row)
                break

        if "" not in row:
            complete_rows.append(row)

        process_rows["wrong_rows"] = wrong_rows
        process_rows["complete_rows"] = complete_rows

    return process_rows


```

#### Set Trace
```
import pdb; pdb.set_trace()
```
press 'q' to quit


#### User Control
> ##### request.session
```
# Set a session value:
request.session["fav_color"] = "blue"

# Get a session value -- this could be called in a different view,
# or many requests later (or both):
fav_color = request.session["fav_color"]

# Clear an item from the session:
del request.session["fav_color"]

# Check if the session has a given key:
if "fav_color" in request.session:
    ...
```

> ##### user auth:
```
user=auth.authenticate(
            username=request.user.username,
            password=request.user.password,
        ),
```

>
> ##  **Database**
#### Including MySQL in a django project
We include in settings.py the next code:
```
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "USER": "birbigaming",
        "PASSWORD": "0xfa0xff",
        "PORT": "3306",
        "NAME": "relecov",
    }
}
```ssssssssssssssssssssssssssssssssssssss


#### Custom table name:
We use **class Meta:**

```
class Caller(models.Model):
    name = models.CharField(max_length=60)
    version = models.CharField(max_length=20)
    created_at = models.DateTimeField(auto_now_add=True, verbose_name=('created at'))
    updated_at = models.DateTimeField(auto_now=True, verbose_name=('updated at'))
    class Meta:
        db_table = "Caller"

```
problems to update project, [see here](https://github.com/luisiJavo/relecov-platform/wiki/FAQs#error-git-rm---fatal-pathspec-did-not-match-any-files)
#### Get name of columns
> 
for field in Model._meta.fields:
    field.get_attname_column()
```
def sample_table_columns_names():
    """
    This function returns a list containing the names of the columns of the Sample table 
    """
    sample_table_columns_names = []
    for field in Sample._meta.fields:
        sample_table_columns_names.append(field.get_attname_column()[1])

    return sample_table_columns_names

#returns a tuple[('id', 'id'),]The second element of the tuple is the actual name in the database.
```
####  *Delete all registers into database*
variants = Variant.objects.all()

variants.delete()

#### Class Manager:
Use => Caller.objects.create_new_sample(data=data_sample)
```
#Caller Table
class CallerManager(models.Manager):
    def create_new_caller(self, data):
        new_caller = self.create(name=data["name"], version=data['version'])
        return new_caller

class Caller(models.Model):
    name = models.CharField(max_length=60)
    version = models.CharField(max_length=20)
    created_at = models.DateTimeField(auto_now_add=True, verbose_name=('created at'))
    updated_at = models.DateTimeField(auto_now=True, verbose_name=('updated at'))

    class Meta:
        db_table = "Caller"

    def __str__(self):
        return "%s" % (self.name)

    def get_version(self):
        return "%s" % (self.version)

    objects = CallerManager()
```

#### Load json file directly in database:

```
para que django lo meta en base de datos.
./manage.py dumpdata relecov_core.SampleState --indent 4 --natural-foreign > conf/sample_state.json
despues con
./manage.py loaddata con/sample_state.json
te lo carga en la base de datos
```

#### Update a value
```
sample = Sample.objects.get(id=sample_id)
        sample.sequencing_date = dat[1]
        sample.save()
```

> ##  **Install packages from file**

We use pip install -r conf/requirements.txt 

> ##  *Admin site*

python3 manage.py createsuperuser

Into admin.py
rom django.contrib import admin
from .models import *

admin.site.register(Variant)

> ## Templates
#### Load Dictionay content in template.
```
{% for item in sample_recorded.sample %}
            {% if "date" in item.Format %}
                { type: 'calendar', title: "{{item.Label}}", width:280 },
            {% else %}
                { type: 'text', title: "{{item.Label}}", width:280 },
            {% endif %}
        {% endfor %}
```
```
{% for key, value in request.session.pending_data_list.items %}
     {{ key }} : {{value}}
{% endfor %}     

```

> ##  **Montar aplicacion Django en servidor**
#### Pasos a seguir:
 - Ingresamos en el servidor e introducimos password.:
   ```
   $ ssh -X dadmin@ddjango.isciiides.es
   ```
 - vamos a la carpeta /opt : 

   ```cd /opt```
 - Clonamos el repositorio:
 
   ```$ sudo git clone https://github.com/BU-ISCIII/relecov-platform.git relecov-platform```
 - Creamos entorno virtual dentro de nuestra carpeta de proyecto:
 
   ```cd /opt/relecov-platform```    

   ```sudo /opt/python/3.9.6/bin/virtualenv --python=/opt/python/3.9.6/bin/python3.9 virtualenv```

Create django User
Create user ‘django’ and group ‘bioinfo’.

useradd django
groupadd bioinfo
Add django and apache user to bioinfo group.

For CentOS :

usermod -a -G bioinfo django
usermod -a -G bioinfo apache
For Ubuntu :

usermod -a -G bioinfo django
usermod -a -G bioinfo www-data

arrancar aplicación ./manage.py runserver
realizar migraciones:  ./manage.py makemigrations  y  ./manage.py migrate 
La primera migración se crean las tablas propias de Django:

![image](https://user-images.githubusercontent.com/94523342/164199968-b236aaf2-ec29-492a-a20d-b4d12445452d.png)

Para crear las tablas que hemos elaborado para la aplicacion realizamos otro migracion especificando la aplicación que queramos:
- $ ./manage.py makemigrations **relecov_core**

![image](https://user-images.githubusercontent.com/94523342/164200773-e7d045b9-1f8e-4594-9fbf-6654eb33b8d8.png)



Accedemos a la base de datos para comprobar acciones realizadas:
mysql -u relecov -p -h dmysqlps.isciiides.es  (-h host remoto)


```  ```
Rutinas diarias:
 - ignorar cambios(git toma el cambio de fecha como un _"cambio"_)
 - git pull
 - ejecutamos script: sudo bash /scripts/hardening.sh



