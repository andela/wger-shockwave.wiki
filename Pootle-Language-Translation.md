# APPLYING TRANSLATIONS TO DJANGO APPLICATION WITH POOTLE
## Deriving the default language files for django
- Structure a django project such that it supports translations. For more details on that go to https://docs.djangoproject.com/en/1.11/topics/i18n/translation/
- After setting up the project or when updating the default locale file run `django-admin makemessages -l en`. Use en if your default language is english or the equivalent of your default language like ja for japanese.
To run the command makemessages you need to have installed [gettext](https://www.gnu.org/software/gettext/) on your machine. Look for a variant specific to your operating system.
 
## Set up pootle on your development machine
- To do that you will need redis server, python2, pip, virtualenv installed on your machine.
- [Installation instructions](http://docs.translatehouse.org/projects/pootle/en/latest/server/installation.html)
NB: On some machines you might get an error when running `pootle migrate`. To solve that run `pip uninstall translate-toolkit` and `pip install --no-cache-dir translate-toolkit`, as shown by the threads on the issue [**Migration fails on clean install**](https://github.com/translate/pootle/issues/6152)

## Create localisation project in Pootle
- Follow the instructions at http://docs.translatehouse.org/projects/pootle/en/latest/server/project_setup.html
- For the points of path or url use the path to your project app repository that your locale file for your project is. For path mapping select `Django style` and for File types use `Gettext PO (po/pot)`. 

## Updating translation
- At this point I would advise to add [Machine Translations](http://docs.translatehouse.org/projects/pootle/en/stable-2.8.x/features/machine_translation.html#enabling-machine-translations) like using google translate or yandex translate. Note that yandex is completely free to use unlike google and can get it's api key from https://tech.yandex.com/keys/get/?service=trnsl
- From the pootle main dashboard page, select the application and go on to select the language and then select continue translation. 
- After translating run `pootle fs sync project_name`
