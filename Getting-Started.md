## Google Authentication
The app uses Google authentication for logging in users. In order to run the app you will need to obtain Google authentication credentials (Client ID and Client Secret) first. Instructions on to obtain Google auth credentials can be found [here](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid).

## Basic Environment Setup
The app makes extensive use of environment variables for configuration. To get started using the app in development, you will need to create a file named `.env` in the project root and add the following environment variables:
```
GOOGLE_AUTH_CLIENT_ID=[Your Google auth client ID]
GOOGLE_AUTH_CLIENT_SECRET=[Your Google auth client secret]
SESSION_SECRET=[Any string. Used to salt session IDs. (You can set this to something simple like "1234" in development)]
REDIRECT_URI=[URL for your front end. This is usually http://localhost:3000 in development] # App just returns a success message after login if this is not configured
```
These are the environment variables required to run the app locally in Docker. See the [Using Node for Development](#using-node-for-development) section for details on how to run the app on your machine outside of Docker.

## Using Docker for Development
It is highly recommended that devs use Docker in their local development environment. A `docker-compose.yml` file is provided to make running the app in a local environment simple and convenient.
### To run the app locally using docker-compose
1. **Install Docker and docker-compose**: Ensure that Docker and docker-compose are both installed on your host machine.
2. **Start the App with docker-compose**: In your console, navigate to the root directory of the app and run `docker compose up`.
3. **Use the App**: The app should be available for use.
4. **Optional: Set `SEED_DB` Marker**: To seed your database with test data if no existing data is present, set `SEED_DB=true` in your environment. If your database has _any_ existing data, the database seeding script will do nothing.

## Using Node for Development
Devs can also run the app directly on their machine using Node.js.
### To run the app directly on your local machine:
1. **Node.js**: Ensure you have Node.js installed. The exact version can be determined from the engines field in `package.json`, if specified, or use the latest stable version.
2. **MongoDB**: You will either need to install MongoDB locally or use a hosted service like [MongoDB Atlas](https://www.mongodb.com/). See [this guide](setting-up-a-mongodb-database-for-local-testing) for more detailed help setting this up.
3. **Configure `MONGODB_URI`**: In addition to the environment variables outlined in [Basic Environment Setup](#basic-environment-setup), you'll also need to configure the `MONGODB_URI` variable in your environment with the URL for your MongoDB instance.
4. **Start the App**: Run `npm run dev` to start the app.

## Advanced Development Setup
### File Storage
The app uses file storage for images. A few different file storage solutions have been implemented in the app and which one gets used depends on which set of storage service credentials are configured in the environment:
- **Local Storage**: If no file storage service credentials are found in the environment, the app uses the local file system to store image files. This is only for use in development.
- **S3**: To use AWS S3 for file storage, add the `AWS_REGION` and `AWS_S3_BUCKET_NAME` variables in your environment.
- **Imgur**: To use Imgur for file storage, add the `IMGUR_CLIENT_ID` and `IMGUR_CLIENT_SECRET` variables to your environment. See [Imgur API Setup](Imgur-API-Setup) for more info on how to use configure the app to use the Imgur API.

### Virus Scanning
The app can scan image files for viruses prior to upload if the `VIRUS_TOTAL_API_KEY` is configured in the environment with a valid API key for the [VirusTotal](https://docs.virustotal.com/reference/overview) service.