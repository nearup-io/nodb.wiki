### Setting Up the Application with PostgreSQL

To configure your application to use PostgreSQL with pgvector, follow these steps:

#### 1. Install PostgreSQL with pgvector

You need a local installation of PostgreSQL with pgvector, or you can use a cloud instance. Alternatively, you can set it up using Docker using this command:
```
docker-compose -f .\docker-compose.dev.yml up postgres
```
If you are using docker you can skip step 2 and move on to step 3.

#### 2. Run Database Migrations

Once `pgvector` is installed, execute the database migrations with the following command:
```
bun run migrate
```

#### 3. Prisma ORM

We use Prisma as our ORM. For more information and advanced usage, refer to the [Prisma documentation](https://www.prisma.io/docs/orm).

#### 4. Set Environment Variables

Copy .env.example to your .env file and set your variables

#### 5. Start the Application

After configuring your environment variables, you should be able to start your application normally. It will now use PostgreSQL as its database.