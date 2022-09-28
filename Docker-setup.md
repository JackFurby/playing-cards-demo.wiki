The following instructions will set up a local instance of the playing cards demo. This page is for setup with Docker and is targeted at deployment / setup independent operation. We do not reccomment deployment to an online enviroment as we have not run testing for security or simultaneous users. We also have a page for using the demo with Conda.

*Note*: The Docker environment does not provide a GPU pass-though 


1. Clone repository to your local machine

    ```sh
    git clone https://github.com/JackFurby/playing-cards-demo.git
    ```

2. Install Docker

    Install Docker onto your machine. Docker should be accessible via the command line.

3. Add devices and required files
    The demo requires a couple of files and devices to operate correctly.

    **Model**: Place a Pytorch model file in `playing-cards-demo/playing_cards_app/demo/model_saves/<model_file>`  
    **Example inputs**: Place example model inputs into the folder `playing-cards-demo/playing_cards_app/static/examples`  

4. Setup environmental variables in `config.py`  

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

3. Create and setup environment 

    ```sh
    docker build --tag playing-cards-demo .
    ```



6. Start the application

    ```sh
    docker run -p 5000:5000 --env PLAYING_CARDS_DEMO_CAMERA="<video0>" --env PLAYING_CARDS_DEMO_MODEL=independent.pth playing-cards-demo
    ```

    Environmental variables are pased to the container with the `--env` flag. `PLAYING_CARDS_DEMO_CAMERA` supports local cameras (e.g. `<video0>`) or IP cameras (e.g. `http://192.168.0.5/mjpg/video.mjpg`). `PLAYING_CARDS_DEMO_MODEL` sets the file name and extension for a Pytorch model.

    To pass through a USB camera the `--device` flag will need to be added.
    
    ```sh
    docker run -p 5000:5000 --device=/dev/video0 --env PLAYING_CARDS_DEMO_CAMERA="<video0>" --env PLAYING_CARDS_DEMO_MODEL=independent.pth playing-cards-demo
    ```