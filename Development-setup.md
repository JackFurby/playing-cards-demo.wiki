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


5. Setup environmental variables for `config.py`  
    For some aspects of the demo to function we will need to provide an environmental variable. To set these variables follow the corresponding steps for your operating system.

    **Windows**:

    i. Open `Control Panel`

    ii. Click on the Advanced system settings link and then click `Environment Variables`. Click create new variable under your users Environment Variables.

    iii. Set a variable for each of the following

    ```sh
    PLAYING_CARDS_DEMO_CAMERA="<device0>"
    PLAYING_CARDS_DEMO_MODEL="independent.pth"
    ```

    PLAYING_CARDS_DEMO_CAMERA supports local cameras (e.g. `<video0>`) or IP cameras (e.g. `http://192.168.0.5/mjpg/video.mjpg`)  
    PLAYING_CARDS_DEMO_MODEL sets the file name and extension for a Pytorch model

    **Unix based systems**:

    i.

    ```sh
    nano ~/.bash_profile

    ```

    ii. Enter the following variables

    ```sh
    export PLAYING_CARDS_DEMO_CAMERA="<device0>"
    export PLAYING_CARDS_DEMO_MODEL="independent.pth"
    ```

    PLAYING_CARDS_DEMO_CAMERA supports local cameras (e.g. `<video0>`) or IP cameras (e.g. `http://192.168.0.5/mjpg/video.mjpg`)  
    PLAYING_CARDS_DEMO_MODEL sets the file name and extension for a Pytorch model

    iii. Save the variables
    ```sh
    source ~/.bash_profile
    ```

6. Start the application

    You're done! All that is left now is to start the application and start developing!

    ```sh
    flask --app playing_cards --debug run
    ```


