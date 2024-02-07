# Getting Started
## Prerequisites
- **Node.js**: Ensure you have Node.js installed. The exact version can be determined from the engines field in `package.json`, if specified, or use the latest stable version.
- **TypeScript**: The project uses TypeScript, so it should be installed globally or as part of the project dependencies.
- **MongoDB**: A running instance of MongoDB is required for the database.
- **Google Auth**: The app uses Google OAuth as its primary form of user authentication. To run the app locally, you'll need to obtain Google auth credentials.

## Additional Services
- **AWS**: The app uses the AWS SDK for Javascript (V3), mainly to manage S3 storage of user images. You'll need to provide AWS access credentials to test this feature. Alternatively, set `BYPASS_FILE_STORAGE=true` in your environment to bypass.
- **Virus Total**: The app uses the [VirusTotal API](https://support.virustotal.com/hc/en-us/articles/115002100149-API) to scan image files prior to storage. You'll need a VirusTotal API key to test this feature.

## Installation Instructions
- Clone the Repository: Clone the backend server repository to your local machine.
- Install Dependencies: Run `npm install` in the project's root directory to install the required packages.
- Environment Setup:
  - The following will work to run the app in your local environment. See the [Environment Config Guide](https://github.com/communitynostalgiaproject/Nostalgia-Project-Server/wiki/Environment-Configuration-Guide) for more information on setting up the environment to test various features of the app and prepare it to run in production:
```
MONGODB_URI=<your-mongodb-uri>
GOOGLE_AUTH_CLIENT_ID=<your-google-auth-client-id>
GOOGLE_AUTH_CLIENT_SECRET=<your-google-auth-client-secret>
SESSION_SECRET=some_secret
REDIRECT_URI=http://localhost:3000
BYPASS_IMAGE_VIRUS_SCAN=true
BYPASS_IMAGE_SCALING=true
```

## Running the Application
- **Local Development Environment**:
  - Use `npm run dev` to start the server in development mode with hot reloading.
- **Seeding the Database**:
  - Run `npm run seed-db` to populate your development database with mock data.
- **Production**:
  - Use `npm start` to run the app in production.
- **Docker Environment**:
  - Ensure Docker is installed and running.
  - Use `docker-compose up` to start the server in a Docker container as defined in the `docker-compose.yml` file.