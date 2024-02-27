This document contains detailed information about usage of our API. A reference page for each endpoint in the API can be found [here](https://communitynostalgiaproject.github.io/Nostalgia-Project-Server/).

## Postman Collection
We've created a Postman collection to provide a comprehensive tool for exploring and interacting with the API. The collection can be accessed [here](https://restless-comet-540935.postman.co/workspace/TRM-API~fe648e45-4056-4209-9ed9-9337719cedd6/collection/11374313-12a6b453-f8e2-40ed-a285-a024155a5783?action=share&creator=11374313&active-environment=11374313-38a965dd-12a3-4c88-bfea-6170a15f8e92)

## Authentication and Session Management
The API uses Passport for authentication, supporting both Google OAuth for production and a mock strategy for testing.

### Mock Authentication (Test Environment Only)
- **GET `/auth/mock`**
  - Authenticates a user using a mock strategy.
  - Used exclusively in the testing environment to simulate user authentication.

### Google Authentication
- **GET `/auth/google`**
  - Initiates authentication using the Google OAuth strategy.
  - Users are redirected to Google for authentication and consent.
- **GET `/auth/google/callback`**
  - The callback endpoint after Google authentication.
  - On success, users are redirected based on the `REDIRECT_URI` environment variable or receive a successful login message.

### Logout
- **GET `/auth/logout`**
  - Logs out the user.
  - On success, users receive a logout success message. On failure, an error message is sent.

## Base CRUD Operations
The API uses a base class `CRUDControllerBase` for common CRUD operations across different models. This class provides the following endpoint handlers:
- **`create`**: `POST` request to create a new document.
- **`readById`**: `GET` request to retrieve a document by its ID.
- **`read`**: `GET` request to retrieve documents based on query parameters.
- **`update`**: `PATCH` request to update an existing document by its ID.
- **`delete`**: `DELETE` request to remove a document by its ID.

## Common `GET` Query Parameters
For endpoints that retrieve a list of documents, the API supports several common query parameters to filter and paginate results.
### Pagination
- **`limit`**: Specifies the maximum number of documents to return.
- **`offset`**: Specifies the number of documents to skip before starting to return results.
### Filtering by Date
- **`createdBefore`**: Returns documents created before the specified date.
- **`createdAfter`**: Returns documents created after the specified date.
### Filtering by ID
- **`excludedIds`**: Exclude documents by specifying their IDs.
### General Field Filtering
- The API allows filtering by any field present on the document. For example, `status=active` would return only documents where `status` is `active`.

## Special Query Parameters for GET /experiences
- **`bbox` (Bounding Box)**: Filters experiences based on a geographical bounding box. The parameter expects four comma-separated numbers representing the coordinates for the lower-left and upper-right corners of the box, e.g., `bbox=lng1,lat1,lng2,lat2`.
- **`locationsOnly`**: When set to `true`, the response includes only the location data for each experience.

## Experience Endpoints
- **`POST /experiences/`**
  - Requires authentication.
  - Accepts multipart form-data with fields for experience JSON and files for `foodPhoto` and `personPhoto`.
  - Only `experience` and `foodPhoto` are required.
-  **`GET /experiences/`**
  - Optional query parameters for pagination and filtering based on creation date or other model fields.
- **`GET /experiences/:documentId`**
  - Retrieves a single experience by its document ID.
- **`PATCH /experiences/:documentId`**
  - Requires authorization.
  - Accepts multipart form-data for updating experience JSON and optional photo uploads.
  - Only the creator, a moderator, or an admin can update an experience.
- **`DELETE /experiences/:documentId`**
  - Requires authorization.
  - Only the creator, a moderator, or an admin can delete an experience.

## Flag Endpoints
- **`POST /flags/`**
  - Creates a new flag document.
  - Requires authentication.
- **`GET /flags/`**
  - No authentication required for listing flags.
- **`GET /flags/:documentId`**
  - No authentication required for retrieving a single flag.
- **`PATCH /flags/:documentId`**
  - Requires authorization.
  - Only a moderator or an admin can update a flag.

Delete Flag
- **`DELETE /flags/:documentId`**
  - Requires authorization.
  - Only a moderator or an admin can delete a flag.

## Reaction Endpoints
- **`POST /reactions/`**
  - Creates a new reaction document.
  - Requires authentication.
- **`GET /reactions/`**
  - No authentication required for listing reactions.
- **`GET /reactions/:documentId`**
  - No authentication required for retrieving a single reaction.
- **`DELETE /reactions/:documentId`**
  - Requires authorization.
  - Only the user who created the reaction can delete it.

## User Endpoints
- Endpoints that return user data will only return a limited set of data if the logged-in user is not a moderator, admin, or the user whose data is being requested. This is to protect the privacy of our users.
  - Ex. User A (not a moderator) with ID `1111111` is logged in under their own account and sends a `GET` request to `/users/1111112`. The response will look like this:
```
{
  _id: 1111112,
  displayName: "User B"
}
```
But if User A calls `GET /users/1111111`, since he's requesting his own data the response will look like this:
```
{
  _id: 1111111,
  displayName: "User A",
  emailAddress: "user.a@gmail.com",
  isModerator: false,
  isAdmin: false,
  ...
  loginCount: 205
}
```
- **`GET /users/`**
  - No authentication required for listing users.
- **`GET /users/:documentId`**
  - No authentication required for retrieving a single user.
- **`PATCH /users/:documentId`**
  - Requires authentication.
  - Only the user can update their own information.
  - Filters all update fields except `displayName` to prevent things like users upgrading their own permissions. Permissions upgrades and other such changes should be made through dedicated endpoints.
- **`DELETE /users/:documentId`**
  - Requires authentication.
  - Only the user can delete their own account.
  - Accepts the `deletePosts` query parameter. If `deletePosts=true` is passed, the user's experience posts are deleted after they delete their account.