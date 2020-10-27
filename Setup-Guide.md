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

5. Start backend ```npm run start``` - nodemon can be used, but may crash during image-upload from the Google-Vision library.

### Useful Commands
-   **npm run server/go** to start the local server with auto restart on change - (May crash on image uploads)
-   **npm run start** to start production version (Regular node)
-   **npm run rollback** revert running most recent migration(s)
-   **npm run latest** migrate database to the latest schema
-   **npm run seed** wipe database and write seed data
-   **npm run dev** wipe the database, migrate latest, run seeds
