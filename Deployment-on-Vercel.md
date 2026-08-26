> ### Status: unverified, check before relying on this
>
> This project has been deployed to **both** Vercel and Heroku at different times, and the two
> deployment pages in this wiki have disagreed about which is current. As checked on 2026-08-26:
>
> | Environment | URL | Response |
> |---|---|---|
> | Heroku | `https://life-research.herokuapp.com/` | **HTTP 200** |
> | Vercel | `https://life-research-members-portal.vercel.app/` | **HTTP 404** |
>
> So the Vercel URL advertised at the bottom of this page **does not currently serve the app**. The
> deployment may have been renamed, moved to another account, or removed. There is no `vercel.json`
> in the repository either.
>
> The instructions below are still correct as *instructions*; treat the claim that this is where
> RIMS lives as unconfirmed. See [[Deployment via Heroku|Deployment-via-Heroku]].


## **Overview**
Vercel is a modern web hosting platform optimized for Next.js applications. It simplifies deployment and provides features like automatic integration with Git repositories, serverless functions, and analytics.

## **Creating a New Application**
1.  Log in to [Vercel](https://vercel.com/).
2.  Click New Project and connect your GitHub repository.
3.  Select the appropriate repository branch (e.g., main or master) for deployment.
4..  Configure the project settings and click Deploy.

Setting Environment Variables
To ensure the application functions correctly, set up the required environment variables:

1. Go to your project on Vercel.
2. Navigate to Settings -> Environment Variables.
3. Add each variable as a key-value pair. For example:
    * NEXT_PUBLIC_API_URL: API endpoint for the application.
    * DATABASE_URL: Database connection string.

For database connection strings, you can retrieve these from your database provider (e.g., Azure).

## **Deploying**
There are two primary methods to deploy your application:

1. Automatic Deployment
Ensure the Vercel project is linked to your GitHub repository.
Push changes to the linked branch (e.g., main or master).
Vercel will automatically build and deploy the latest commit.

2. Manual Deployment
Install the Vercel CLI:
npm install -g vercel

Navigate to your project directory and run:

vercel --prod
Follow the prompts to complete the deployment.

## **Multi-Institute (RIMS) Version Deployment**

This version of the portal , which supports  multi-institute functionalities, is deployed on Vercel. You can access it here:

(https://life-research-members-portal.vercel.app/)
