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



> ##  **Database**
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
problems to update project, 
