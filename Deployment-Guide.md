# Deployment Guide

## Prerequisites
Before starting the deployment, ensure you have the following:
- A database server for storing application data.
- A certificate for the Authority Server.
- A hosting provider (Azure, AWS, Google Cloud, or a dedicated server).

## 1. Prepare the `clients.json` File
This file contains the required scopes and clients for the Authorization Service. Create a file named `clients.json` with the following structure:

```json
{
  "scopes": [
    {
      "name": "web_scope",
      "resource": "web_resource"
    }
  ],
  "PKCEClients": [
    {
      "clientId": "web_client",
      "uri": "https://trackhub/authentication/callback",
      "scope": "web_scope"
    }
  ],
  "serviceClients": [
    {
      "clientId": "syncworker_client",
      "clientSecret": ""
    }
  ]
}
```

## 2. Initialize the Authorization Database
- Build the `ClientSeeder` project from the `AuthorityServer` solution.
- Update the `appsettings.json` connection string to point to your database server.
- Place the `clients.json` file in the root directory of the application.
- Run the `ClientSeeder` console application to create the `TrackHubSecurity` database and its structure.

## 3. Initialize the Application Database
- Build the `DBInitializer` project from the `TrackHubSecurity` solution.
- Update the `appsettings.json` connection string to point to your database server.
- Run the `DBInitializer` console application to create the `TrackHub` database, its structure, and seed data.

## 4. Execute the SQL Initialization Script
Run the `Initialize.sql` script from the `TrackHub.Manager` project on the `TrackHub` database.

## 5. Install the Certificate for the Authority Server
- Generate a certificate using OpenSSL or PowerShell, or obtain one from a trusted Certificate Authority.
- Install the certificate on your server or hosting provider.
  - For Windows: Install in **Local Machine > Personal store**.
  - For Linux: Store the certificate in an appropriate directory and update configuration settings accordingly.
- Ensure the certificate is accessible by the Authorization Service.

## 6. Deploy the APIs
You can deploy the APIs using a publish profile, manually building and deploying packages, or setting up an automated pipeline. The APIs to deploy include:
- **Authorization Service**
- **Security API**
- **Management API**
- **Router API**
- **Geofencing API**

### Deployment Considerations
- Set any required **environment variables** during deployment.
- Determine if each API requires a separate domain/subdomain or can be hosted under a single domain with different paths.

## 7. Configure the Services
Update the `appsettings.json` files for each service with the following configuration values:

### Configuration Values
- `AllowedCorsOrigins` (e.g., `["https://yourfrontend.com"]`)
- `EncryptionKey`
- `GraphQLGeofenceService`
- `GraphQLIdentityService`
- `GraphQLManagerService`
- `GraphQLRouterService`
- `GraphQLSecurityService`
- `RESTIdentityService`
- `Authority`
- `LoadCertFromFile` (Thumbprint or Path and Password, depending on the certificate upload method)

### Connection Strings
- `DefaultConnection`
- `Security`

### Sample `appsettings.json`
If available, use sample `appsettings.json` files to ensure proper configuration.

## 8. Configure and Build the React Application
- Update the `.env` file of the `TrackHub` project with the necessary environment variables.
- Build the React application.
- Locate the `web.config` file in the `public` folder of the React application.
  - This configuration assumes deployment to a single Azure App Service or a single IIS Application Pool.
  - Ensure it includes necessary rewrite rules and API endpoint configurations.

## 9. Deploy the React Application
- Build and deploy the React application to your chosen hosting provider.

---
Your application should now be up and running!

🚀