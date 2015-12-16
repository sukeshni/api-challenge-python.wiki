Welcome to the api-challenge-python wiki!

### INSTALLATION - Steps to install django in ubuntu and running api-first-spec

[reference](https://www.digitalocean.com/community/tutorials/how-to-install-the-django-web-framework-on-ubuntu-14-04)

4 methods to install django 
- Global Install from Packages
- Global Install through pip
- Install through pip in a Virtualenv
- Development Version Install through git

#### I have decided to go with 2nd method as it stable according to our requirement. ####

### STEPS to install django in ubuntu
In terminal
- $ sudo apt-get update
- $ sudo apt-get install python3-pip
- $ sudo pip3 install django
- $ django-admin --version -to check if django is installed correctly.

Note: Here we are using python3 but we can use python version 2 also :)

### STEPS to test django challenge using api-first-spec

In terminal
- $ pip install -r app/requirements.txt
- $ codecheck 

If you get this error 
'django.core.exceptions.AppRegistryNotReady: Apps aren't loaded yet.'
run following commands
- $ pip install djangorestframework
- $ pip install django-nose

Check
- $ codecheck

## references
- [codecheck](https://code-check.io)
- [api-first-spec](https://github.com/shunjikonishi/api-first-spec)
- [codecheck cli](https://github.com/code-check/codecheck)