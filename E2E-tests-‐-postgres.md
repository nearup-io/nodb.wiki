# Setting Up Your Environment for E2E Tests using Postgres database

## Step 1: Configure the `.env.postgres.test` File

First, you need to set up your `.env.postgres.test` file with the required environment variables:

```plaintext
POSTGRES_URL=
DEFAULT_POSTGRES_DATABASE_URL=
CLERK_SECRET_KEY=
CLERK_PUBLISHABLE_KEY=
USER_1=
USER_2=
USER_3=
USER_4=
```

### Important Notes:
- **POSTGRES_URL**: Ensure you specify a database in the URL to achieve the desired results.
- **DEFAULT_POSTGRES_DATABASE_URL**: We just connect to this database in order to create and drop the database specified in the POSTGRES_URL so we could maintain clean tests which are not dependent on each other
- **CLERK_SECRET_KEY & CLERK_PUBLISHABLE_KEY**: These variables are essential for setting up test users in your environment.

## Step 2: Set Up Test Users

You need to manually create test users in your Clerk development environment and generate JWT tokens according to your long-lived JWT tokens template.

_**Make sure you do this in your clerk development/testing environment!**_
### Steps to Create Test Users:

1. **Create the JWT Template**:
   - Follow Clerk's documentation to [generate a long-lived JWT template](https://clerk.com/docs/testing/postman-or-insomnia#generate-long-lived-jwt-template).

2. **Create Users**:
   - Navigate to your Clerk dashboard: [Clerk Dashboard](https://dashboard.clerk.com/).
   - From the left side, go to the **Users** tab.
   - Press the **Create User** button and provide the user with any email address.
   - Once the user is created, open the newly created user profile and add a first name and last name.

3. **Generate Long-Lived JWT Token**:
   - Impersonate the newly created user.
   - Follow this guide to [fetch the long-lived JWT token](https://clerk.com/docs/testing/postman-or-insomnia#fetch-long-lived-token).
   - Save the email, userId, and JWT token in this order separated by commas to your `.env.postgres.test` file, and add them to any user there.

### Example Entry in `.env.postgres.test`:
```plaintext
USER_1=user1@example.com,user1_id,user1_jwt
USER_2=user2@example.com,user2_id,user2_jwt
...
```

## Step 3: Running the Tests

Once the above steps are completed, you should be able to run MongoDB integration tests by executing any of the E2E commands specified in your `package.json` for postgres e2e tests.