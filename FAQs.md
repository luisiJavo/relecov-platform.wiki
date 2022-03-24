## **error with mysqlclient**

       raise ImproperlyConfigured(
     django.core.exceptions.ImproperlyConfigured: Error loading MySQLdb module.
     Did you install mysqlclient?
### **Solution:**
    $ apt-get install default-libmysqlclient-dev
    $ pip install mysqlclient