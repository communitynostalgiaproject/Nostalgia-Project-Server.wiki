This article walks you through both methods to help you get a MongoDB database up and configuring backend environment variables in order to set up you development environment for local testing.

## Setting Up the Database
Option 1 - Hosted DB (Recommended):
1. Create an [Atlas](https://www.mongodb.com/) account.
2. Login and [deploy a free cluster](https://www.mongodb.com/docs/atlas/tutorial/deploy-free-tier-cluster/).
3. Follow the subsequent next steps tutorials for adding connection IPs, creating a database user, and connecting to your cluster.
4. By the end of the process you should have a connection URI that can be used to connect to your database.

Option 2 - Local DB:
1. Follow the instructions [here](https://www.prisma.io/dataguide/mongodb/setting-up-a-local-mongodb-database) to set up a local version of MongoDB.

## Configuring the Backend Environment
1. Create a file named ```.env``` in the ```server/``` directory of the project repo.
2. Copy and paste the following line of code into the file 
```MONGODB_URI=[your-mongodb-connection-uri]```
3. Replace placeholder text (```[your-mongodb-connection-uri]```) with your actual MongoDB connection URI string and save the file.

## Loading Test Data
Option 1 - Database seed script: 
1. In your shell of choice, navigate to the ```<root>/server``` directory of the repo.
2. Ensure that you've added your MongoDB connection URI to your environment as outlined in the [previous section](#configuring-the-backend-environment).
3. Run the command ```npm run seed-db```. This will automatically generate mock documents (500 users, 1,500 experiences, and 150 flags) and insert them into your test database.

Option 2 - MongoDB Compass:
1. Download and install [MongoDB Compass](https://www.mongodb.com/try/download/compass) for your development platform.
2. Open Compass and connect to your DB with your connection URI string.
3. To bulk upload from a JSON file, follow the instructions [here](https://www.mongodb.com/docs/compass/current/import-export/) and pass in the ```.json``` files containing the test data.

