# Setting Up Your Environment for E2E Tests

## Step 1: Configure the `.env.test` File

First, you need to set up your `.env.test` file with the required environment variables:

```plaintext
MONGODB_URL=
CLERK_SECRET_KEY=
CLERK_PUBLISHABLE_KEY=
```

### Important Notes:
- **MONGODB_URL**: Ensure you specify a database in the URL to achieve the desired results (or avoid overriding the default database).
- **CLERK_SECRET_KEY & CLERK_PUBLISHABLE_KEY**: These variables are essential for setting up test users in your environment.

## Step 2: Set Up Test Users

You need to manually create test users in your Clerk development environment and generate JWT tokens according to your long-lived JWT tokens template. Currently, this configuration is managed in `testUsers.ts`. Creating four users should be sufficient for now.

## Step 3: Running the Tests

Once the above steps are completed, you should be able to run MongoDB integration tests by executing any of the E2E commands specified in your `package.json`.

---

This structure helps in clearly understanding the steps required and ensures the information is organized in a user-friendly manner.