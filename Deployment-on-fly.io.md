## Deploying app to Fly.io

Follow these steps to deploy your solution to Fly.io:

1. **Install Flyctl**: Begin by installing `flyctl` from [here](https://fly.io/docs/flyctl/install/).

2. **Log In**: Log in to your Fly.io account with the command:
   ```sh
   fly auth login
   ```

3. **Create PostgreSQL Database**:
   - First, create the PostgreSQL database with the `pgvector` extension. We have provided a Docker image for this, available [here](https://hub.docker.com/r/nearupio/fly-pgvector).
   - Use the following command to spin up the database on Fly.io:
     ```sh
     fly postgres create --image-ref nearupio/fly-pgvector:latest
     ```
   - Choose machine settings according to your needs.
   - Once the command finishes and the machine starts, you will receive the credentials for your PostgreSQL database.
   - Look for a connection string similar to: 
     ```sh
     postgres://postgres:password@app-name.flycast:5432
     ```
   - Since your application will be hosted on the same network, replace `.flycast` with `.internal` in the connection string.

4. **Deploy the Application**:
   - With the `fly.toml` file already generated, you only need to set your environment variables and deploy the app.
   - Note: you might want to change the app name in the `fly.toml` file
   - Adjust the `fly.toml` file if your machine requirements differ from the specified minimum.

5. **Set Environment Variables**:
   - Refer to the `.env.example` file and add all the necessary environment variables. Ensure the `PORT` is set to `8080` to access your app.
   - Use the following command to set environment variables:
     ```sh
     fly secrets set PORT=8080 ENV2=VALUE2 ENV3=VALUE3
     ```

6. **Deploy the App**: After setting all environment variables, deploy the app with:
   ```sh
   fly deploy
   ```

Once the deployment is complete, you can access your application on the Fly.io dashboard and find your domain name there. Use this domain name to execute your requests.

By following these steps, you can easily deploy your solution on Fly.io!