Here is the basic structure of the application. Some files and folders have been missed as they are automatically generated and / or can be ignored.

```
Repository root
|
|-playing_cards_app
|     |
|     |-blueprint folder
|     |     |
|     |     |-__init__.py
|     |     |-routes.py
|     |     |-forms.py
|     |     |-utils.py
|     |
...   ...
|     |
|     |-templates
|     |     |
|     |     |-blueprint folders
|     |     |    |
|     |     |    |-template files (.html)
|     |     |
...   ...   ...
|     |     |
|     |     |-template_parts
|     |     |    |
|     |     |    |-template files (.html)
|     |
|     |-__init__.py
|     |-forms.py
|     |
|     |-uploads
|     |     |
|     |     |-User uploads (Images)
|
|-tests
|     |
|     |-functional
|     |
|     |-unit
...   ...   ...
|     |
|     |-conftest.py
|
|-config.py
|-playing_cards.py
|-requirements.txt
|-setup.py
|-Dockerfile
```

* `blueprint folder` is used in place of all blueprints the application use. These are individual sections of the application which are all responsible for a set feature (e.g. errors, dashboard or demo).
* The application is defined in `__init__.py` withing `playing_cards_app/`.