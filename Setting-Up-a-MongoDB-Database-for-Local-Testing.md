This article walks you through both methods to help you get a MongoDB database up and configuring backend environment variables in order to set up you development environment for local testing.

## Setting Up the Database
Option 1 - Hosted DB (Recommended):
1. Create an [Atlas](https://www.mongodb.com/) account.
2. Login and [deploy a free cluster](https://www.mongodb.com/docs/atlas/tutorial/deploy-free-tier-cluster/).
3. Follow the subsequent next steps tutorials for adding connection IPs, creating a database user, and connecting to your cluster.
4. By the end of the process you should have a connection URI that can be used to connect to your database.

Option 2 - Local DB:
1. Follow the instructions [here](https://www.prisma.io/dataguide/mongodb/setting-up-a-local-mongodb-database) to set up a local version of MongoDB.

## Loading Test Data
Option 1 - MongoDB Compass:
1. Download and install [MongoDB Compass](https://www.mongodb.com/try/download/compass) for your development platform.
2. Open Compass and connect to your DB with your connection URI string.
3. Follow the instructions [here](https://www.mongodb.com/docs/compass/current/import-export/) and pass in the ```.json``` files containing the test data.

## Configuring the Backend Environment
1. Create a file named ```.env``` in the ```server/``` directory of the project repo.
2. Copy and paste the following line of code into the file 
```MONGO_DB_CONNECTION_URI=[your-mongodb-connection-uri]```
3. Replace placeholder text (```[your-mongodb-connection-uri]```) with your actual MongoDB connection URI string and save the file.

