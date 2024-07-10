### Setting Up the Application with PostgreSQL

To configure your application to use PostgreSQL, follow these steps:

#### 1. Install PostgreSQL

You need a local installation of PostgreSQL, or you can use a cloud instance. Alternatively, you can set it up using Docker using this command:
```
docker-compose -f .\docker-compose.dev.yml up postgres
```
If you are using docker you can skip step 2 and move on to step 3.

#### 2. Install the pgvector Extension

Your PostgreSQL database requires the `pgvector` extension. Follow the guide provided in the [pgvector GitHub repository](https://github.com/pgvector/pgvector) to install it.

#### 3. Run Database Migrations

Once `pgvector` is installed, execute the database migrations with the following command:
```
bun run migrate
```

#### 4. Prisma ORM

We use Prisma as our ORM. For more information and advanced usage, refer to the [Prisma documentation](https://www.prisma.io/docs/orm).

#### 5. Update Environment Variables

Update your `.env` file to use PostgreSQL by replacing the `MONGODB_URL` variable with the `POSTGRES_URL` variable.

#### 6. Start the Application

After configuring your environment variables, you should be able to start your application normally. It will now use PostgreSQL as its database.