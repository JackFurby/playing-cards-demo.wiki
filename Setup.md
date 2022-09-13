The following instructions will set up a local instance of the playing cards demo.

1. Install Docker: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04










TODO: update below

1. Clone repository to your local machine.

    ```sh
    git clone https://git.cardiff.ac.uk/aimlackies/reporter.git
    ```

2. Create a Conda environment and install Python packages. The Conda enviroemtn is set to use Python 3.8 as, at the time of creation, that was the latest version PyTorch supported. Ensure compatibility with dependencies before upgrading.

    ```sh
    conda create -n aimlacReporter python=3.8
    conda activate aimlacReporter
    pip install -r requirements.txt
    ```

3. Set up local MySQL server

    **Useful guide**: https://dev.mysql.com/doc/mysql-getting-started/en/#mysql-getting-started-installing

    **Note**: MySQL workbench is not required to use MySQL but it makes viewing database entries easier.

    **Note:** If this system is live then ensure the password for both root and the database user is strong.

    **Windows**:

    i. Download MySQL installer and install and install MySQL server and Workbench (you do not need any other MySQL applications): https://dev.mysql.com/downloads/installer/

    ii. Configure MySQL within MySQL installer so it starts on computer start-up and has a root password (note down this password)

    iii. Start MySQL server command line utility

    iv. Continue from `all operating systems`

    **Unix based systems**:

    i. Install MySQL server and workbench for your distro / Mac OS

    iii. Enable start-up on computer boot and start MySQL server now

    ```sh
    sudo systemctl enable mysqld.service
    sudo systemctl start mysqld.service
    ```

    ii. Find the default password for MySQL

    ```sh
    sudo grep 'temporary password' /var/log/mysqld.log
    ```

    iii. Change the default password and configure MySQL server

    ```sh
    sudo mysql_secure_installation
    ```

    iv. Enter MySQL interactive shell

    ```sh
    mysql -u root -p
    ```

    v. Continue from `all operating systems`

    **All operating systems**:

    i. Create a user with a password (note these down)

    ```sh
    CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';

    # Change newuser to a username of your choosing
    # Change password to a password of your choosing
    ```

    ii. Create database

    ```sh
    CREATE DATABASE db_name;

    # Change db_name to a name of your choosing for the database
    ```

    iii. Grant access to the database for your user

    ```sh
    GRANT ALL ON db_name.* TO 'newuser'@'localhost';

    # Change db_name to the name you set for the database
    # Change newuser to the username you set for your user
    ```

    iv. Save changes made to mysql. You can exit MySQL once done

    ```sh
    FLUSH PRIVILEGES;
    ```


4. Set system environment variables for the Flask application. The first tells the Flask command the file to run on start-up and the second will cause the Flask application to start in development mode.

    **Windows**:
    ```sh
    SET FLASK_APP=reporter.py
    SET FLASK_ENV=development
    ```
    **Unix based systems**:
    ```sh
    export FLASK_APP=reporter.py
    export FLASK_ENV=development
    ```

5. Setup environmental variables for `config.py`  
    For some aspects of the web application to function we will need to provide a variable value that should **NOT** be added to the repository. We will therefore set these up as environmental variables that the web application can access, but is not set as part of the application. To set these variables follow the corresponding steps for your operating system.

    **Windows**:

    i. Open `Control Panel`

    ii. Click on the Advanced system settings link and then click `Environment Variables`. Click create new variable under your users Environment Variables.

    iii. Set a variable for each of the following

    ```sh
    AIMLAC_CC_MACHINE=34.72.51.59
    AIMLAC_API_KEY=AIMLACkies275001901
    AIMLACKIES_REPORTER_SECRET_KEY
    AIMLACKIES_REPORTER_SECURITY_PASSWORD_SALT
    AIMLACKIES_REPORTER_DATABASE_URL

    # AIMLACKIES_REPORTER_DATABASE_URL = mysql+pymysql://reporter_db_user:reporter_db_password@127.0.0.1/local_reporter

    # reporter_db_user = database user name
    # reporter_db_password = database user password
    # local_reporter = local database name

    # generate secure random varables on your local machine. This can be done use command line utilities such as `openssl rand -base64 64`
    # or in python with `secrets.SystemRandom().getrandbits(128)`
    ```

    **Unix based systems**:

    i.

    ```sh
    nano ~/.bash_profile

    ```

    ii. Enter the following variables

    ```sh
    export AIMLAC_CC_MACHINE=34.72.51.59
    export AIMLAC_API_KEY=AIMLACkies275001901
    export AIMLACKIES_REPORTER_SECRET_KEY= # Enter your generated secret key (e.g. openssl rand -base64 64)
    export AIMLACKIES_REPORTER_SECURITY_PASSWORD_SALT= # Enter your generated password salt (e.g. secrets.SystemRandom().getrandbits(128))
    export AIMLACKIES_REPORTER_DATABASE_URL=mysql+pymysql://reporter_db_user:reporter_db_password@127.0.0.1/local_reporter

    # reporter_db_user = database user name
    # reporter_db_password = database user password
    # local_reporter = local database name

    # generate secure random varables on your local machine. This can be done use command line utilities such as `openssl rand -base64 64`
    # or in python with `secrets.SystemRandom().getrandbits(128)`

    ```

    iii. Save the variables
    ```sh
    source ~/.bash_profile
    ```

    4. Initiate, create and seed your local database with a default admin user. The commands to `migrate` and `upgrade` the database will also be used to make updates to the database schema. The default admin user will have the email `admin@aimlackies.com` and the password `password`. **The password should be changed straight away on a live Installation**.

        ```sh
        flask db init
        flask db migrate
        flask db upgrade
        flask seed
        ```

7. Start the application.

    You're done! All that is left now is to start the application and start developing!

    ```sh
    flask run
    ```