The following instructions will set up a local instance of the playing cards demo. This page is for setup with Conda and is targeted at development. We also have a page for using the demo with Docker which is more for deployment.

1. Clone repository to your local machine

    ```sh
    git clone https://github.com/JackFurby/playing-cards-demo.git
    ```

2. Install conda

    Install conda onto your machine. Conda should be accessible via the command line. Depending on your operating system you may have to use Conda or Anaconda or another alternative.

3. Create and setup environment 

    ```sh
    conda create -n playing_cards_app python=3.10
    conda activate playing_cards_app
    pip install -r requirements.txt
    ```

4. Add devices and required files
    The demo requires a couple of files and devices to operate correctly.

    **Model**: Place a Pytorch model file in `playing-cards-demo/playing_cards_app/demo/model_saves/<model_file>`  
    **Example inputs**: Place example model inputs into the folder `playing-cards-demo/playing_cards_app/static/examples`  

5. Setup environmental variables in `config.py`  

    a. Open `config.py`  
    b. Set config parameters  

    ```
    UPLOAD_EXTENSIONS: List of accepts file types for model input images
    UPLOAD_FOLDER: Folder for user uploads and results
    CAMERA: Camera device. This supports local cameras (e.g. <video0>) or IP cameras (e.g. http://192.168.0.5/mjpg/video.mjpg)
    CONCEPT_SORT: Sort method for model concept predictions. Options are: index, softmax or concept
    MODEL_NAME: File name and extension for Pytorch filename
    ```

    *note*: `CAMERA` set to `<video>` may not work on all operating systems. Only tested on unix.

6. Start the application

    You're done! All that is left now is to start the application and start developing!

    ```sh
    flask --app playing_cards --debug run
    ```


