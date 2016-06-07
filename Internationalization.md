## Translation of text
##### Translations in Django

[Django translation docs](https://docs.djangoproject.com/en/1.9/topics/i18n/translation/)

##### Update or create localization file

1. Generate messages from source files for fi language. The -i "env" ignores env folder.

    `django-admin.py makemessages -l fi -i "env"`

2. Make translations using rosetta.

3. Generate the .po files.

    `django-admin.py compilemessages`

##### Translating models

[django-modeltranslation](http://django-modeltranslation.readthedocs.io/en/latest/)

Use the admin user interface.



