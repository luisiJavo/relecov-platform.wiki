## **error with mysqlclient**

       raise ImproperlyConfigured(
     django.core.exceptions.ImproperlyConfigured: Error loading MySQLdb module.
     Did you install mysqlclient?
### **Solution:**
    $ apt-get install default-libmysqlclient-dev
    $ pip install mysqlclient

## **error with mod_wsgi**

### **Solution:**
    $ sudo apt-get install default-libmysqlclient-dev
    

sudo apt-get install default-libmysqlclient-dev

## **error: git rm - fatal: pathspec did not match any files**

### **Solution:**
Use **git filter-branch** instead of git rm.

git rm will delete the files in the sense that they will not be tracked by git anymore, but that does not remove the old commit objects corresponding to those images, and so you will still be stuck with pushing the earlier commits which correspond to 12GB of images.

The git filter-branch, on the other hand, can remove those files from all the previous commits as well, thus doing away with the need to push any of them.

Use the command

git filter-branch --force --index-filter 'git rm -r --cached --ignore-unmatch ****_public/photos_****' \
  --prune-empty --tag-name-filter cat -- --all
After the filter branch is complete, verify that no unintended file was lost.

Now add a .gitignore rule

echo public/photos >> .gitignore
git add .gitignore && git commit -m "ignore rule for photos"
Now do a push

git push -f origin branch