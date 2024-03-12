This guide describes how to configure the application to use the Imgur API. It provides details both for setting up the app in your local environment as well as for maintaining the app in production.

## Registering an Application and Obtaining Credentials
You will first need to obtain client ID and client secret credentials in order to use the Imgur API.
### In development:
1. Create an Imgur account or log in if you already have one.
2. Fill out the app registration form [here](https://api.imgur.com/oauth2/addclient).
  - Select "OAuth 2 authorization with a callback url" for Authorization Type.
  - Copy and paste this URL for Authorization callback URL: `https://api.imgur.com/oauth2/addclient`https://oauth.pstmn.io/v1/browser-callback`
  - No need to provide anything in the Application Website field.
3. After successfully submitting the form, you should be shown a page that lists both your Client ID and Client secret. Copy and paste these into the `.env` file in your project directory and name them `IMGUR_CLIENT_ID` and `IMGUR_CLIENT_SECRET` respectively.

### In production:
There should already be an app registered for the project in production. Ask senior devs for the project about how to gain access to the production Imgur account. After logging in:
1. Navigate to settings/applications.
2. The Client ID for the registered production app should be listed.
3. **Important:** Clicking "generate new secret" will cause the app running in production to be unable to refresh its tokens. This is not an immediately breaking change but if you generate a new secret key for whatever reason, you will need to update the corresponding environment variable in AWS (or wherever the app is being hosted) ASAP.

## Obtaining Tokens
After obtaining credentials, the next step is to use them to acquire an **access token** and a **refresh token**.
### In development or for production:
1. **Load the Imgur API Collection in Postman**: Go to the Imgur API docs page [here](https://apidocs.imgur.com) and click "Run in Postman" in the top right corner of the docs page.
2. **Start Auth Process in Postman**: Once the Imgur API collection is loaded in your workspace, click the "authorization" tab and fill out the form as shown, using `https://api.imgur.com/oauth2/authorize` in the "Auth URL" field and `https://api.imgur.com/oauth2/token` in the "Access Token URL" field. 
![get_tokens](https://github.com/communitynostalgiaproject/Nostalgia-Project-Server/assets/25517492/59d98a50-df2e-4f0d-a480-854222dc411d)
3. **Allow Postman to Access Your Imgur Account**: After clicking "Get New Access Token", an Imgur log in pop-up window should appear asking if you'd like to authorize the app to use your account. Click "Allow"
![imgur_consent](https://github.com/communitynostalgiaproject/Nostalgia-Project-Server/assets/25517492/79656b2d-0603-4c91-b9e2-becc59e9ae1e)
4. **View Tokens in Postman**: A modal should pop up displaying the results of your authentication request along with your access and refresh tokens.
![got_tokens](https://github.com/communitynostalgiaproject/Nostalgia-Project-Server/assets/25517492/5097a8c5-4255-420d-9afd-5cca36d6548e)
You should be all set up to use Imgur for image storage at this point if you are using docker-compose for development as docker-compose is configured to automatically grab the tokens from your `.env` file and add them to your database if they are present. However, if you are running the app in Node, you'll need to complete an additional step.
5. **Add Tokens to `.env` (Docker only)**: If you're using docker-compose for development, you'll need to add your tokens to your project's `.env` file. This is because the project's docker-compose development setup is configured to automatically grab the tokens from your `.env` file and add them to your database if they are present. You can then copy and paste your tokens into your `.env` files with the names `IMGUR_ACCESS_TOKEN` and `IMGUR_REFRESH_TOKEN` respectively. After this, you should be all set up to run the app locally with Docker.
6. **Add the Tokens to Your Database (Node only)**: If you're running the app in Node for development, you'll need to add the tokens to your database. You can either do this using one of two methods:
  1. **Add Tokens to `.env` and Run Configuration Script**: Follow the instructions in step 6 to add your auth tokens to your project's `.env` file. Make sure the `MONGODB_URI` is configured with your database URL as well. Then, run `npm run set-config`. This will run a script which grabs the Imgur tokens from `.env` and adds them to your database.
  2. **Add Tokens to Database Manually**: You can also set the configuration records in the database manually using the tool of your choice. Create a collection in your MongoDB database called "configurations". Each document in the "configurations" collection should have a "key" field and a "value" field. Add a record for each token with the key field for the access token document named `IMGUR_ACCESS_TOKEN` and the key field for the refresh token named `IMGUR_REFRESH_TOKEN`. The records should look as shown.
![token_documents](https://github.com/communitynostalgiaproject/Nostalgia-Project-Server/assets/25517492/e667ee5f-47e7-4b25-a836-4d0d8b15ec30)
