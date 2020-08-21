Back End Setup Guide

1. Clone BE repository and run ```npm install``` to install all required dependencies

2. Create Docker PostgreSQL container. Skip this step if you have already installed PostgreSQL/pgAdmin locally.
      - Use ```docker pull postgres:12.1-alpine``` to download image.  
        PostgreSQL Docker image - https://hub.docker.com/_/postgres
      - Run image using the following command:  
        ```docker run --name ss-postgres --publish 5432:5432 postgres:12.1-alpine```   
        (12.1-alpine is the current version as of 3.12.20.  
        It may be a different version now. Use the above link to check version and change run command as needed)

3. Add the following environment variables in a .env file:
      ```
      PORT=5000
      JWT_SECRET=Its a secret (example - create your own)
      SECRET_SIGNATURE=Its a secret (example - create your own)
      DATABASE_URL=postgresql://postgres:1234@localhost:5432/postgres
      AWS_ACCESS_KEY='THE_EMAIL_AND_IMAGE_UPLOAD_SERVICE_AWS_ACCESS_KEY'
      AWS_SECRET_KEY='THE_EMAIL_AND_IMAGE_UPLOAD_SERVICE_AWS_SECRET_KEY'
      GOOGLE_APPLICATION_CREDENTIALS='THE_GOOGLE_CLOUD_VISION_SERVICE_ACCOUNT_API_INFORMATION'
      BE_ENV=development
      ADMIN_USERNAME=admin
      ADMIN_PASSWORD=password
      ```

4. Run migrations and seeds using the following commands:
      - ```npm run latest```
      - ```npm run seed```

5. Install Python dependencies ```pipenv install```  
   This will convert the requirements.txt to Pipfile and Pipfile.lock, these should be in the .gitignore and should not be uploaded to Github.

6. Start backend ```npm run go```

### Pipenv Issues
### Getting Started with Python

> Please follow this written tutorial to Install Python (latest version) pip and pipenv included - > https://github.com/LambdaSchool/CS-Wiki/wiki/Installing-Python-3-and-pipenv
>
> 
>
> After Installing Python open Powershell / your preferred terminal other than GitBash and ensure you receive a version response for the following commands:
>
> 1. ```
>    $ python3 --version OR python --version
>    ```
>
> 2. ```
>    $ pipenv --version
>    ```
>
>    If you receive an error message for pipenv such as the one below you will need to follow the next set of numbered sets.
>
> ```json
> pipenv : The term 'pipenv' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the 
> spelling of the name, or if a path was included, verify that the path is correct and try again.
> At line:1 char:1
> 
> + pipenv install
> ```
>
> 1. Run Powershell as ADMIN
> 2. run `$ pip uninstall pipenv ` then run `$ pip install pipenv`
> 3. Inside of a non-ADMIN Powershell run `$ pipenv --version` to ensure it installed properly.
>
> You may now continue to run `$ pipenv install` in the repositories root directory.


### Useful Commands
-   **npm run server** to start the local server with auto restart on change
-   **npm run go** to start the local server in the Python virtual environment with environment variables
-   **npm run start** to start production version
-   **npm run rollback** revert running most recent migration(s)
-   **npm run latest** migrate database to the latest schema
-   **npm run seed** wipe database and write seed data
-   **npm run dev** wipe the database, migrate latest, run seeds, and start development server in python virtual environment
