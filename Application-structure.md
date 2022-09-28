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

# Config

The demo has a number of variables that can be set in `config.py`. Some of these are set with by environmental variables.

```
UPLOAD_EXTENSIONS: List of accepts file types for model input images
UPLOAD_FOLDER: Folder for user uploads and results
CAMERA: Camera device. This supports local cameras (e.g. <video0>) or IP cameras (e.g. http://192.168.0.5/mjpg/video.mjpg)
CONCEPT_SORT: Sort method for model concept predictions. Options are: index, softmax or concept
MODEL_NAME: File name and extension for Pytorch filename
```