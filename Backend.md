# Overview

This document relates to the files within [`src/pages/api`](https://github.com/liferesearchapp/life-research-members-portal/tree/main/src/pages/api) which contain the functions that handle HTTP requests and execute queries on the database.

See [[Prisma|Prisma]] for details on making database queries.

See [[Authentication|Authentication]] for an explanation of `getAccountFromRequest` and details on authorizing users.

# Next.js API Routes

This is a [Next.js](https://nextjs.org) application, which creates a [Node.js](https://nodejs.org) web server.

That server will serve the frontend React application to clients, and can also handle HTTP requests using [Next.js API Routes](https://nextjs.org/docs/api-routes/introduction)

Next.js allows creating API endpoints by simply exporting a default function within the [`src/pages/api`](https://github.com/liferesearchapp/life-research-members-portal/tree/main/src/pages/api) directory.

The endpoint is then created according to the _file name_.

For example, exporting a default function from `src/pages/api/register-account.ts` creates an endpoint at `<domain root>/api/register-account` which calls that function when it receives an HTTP request, passing the request and response objects as a parameter.

The frontend will be making calls to these URLs repeatedly, so to avoid hardcoding the URLs in multiple places, they are housed in an object at [`src/routing/api-routes.ts`](https://github.com/liferesearchapp/life-research-members-portal/tree/main/src/routing/api-routes.ts). **This object needs to be updated if file names are modified, added, or deleted within `src/pages/api`**.

# API Route Examples

The request body is accessible through `req.body`.

Example (Type-checking and error catching has been removed for brevity):

[`src/pages/api/register-account.ts`](https://github.com/liferesearchapp/life-research-members-portal/blob/main/src/pages/api/register-account.ts)

```typescript
export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse<RegisterAccountRes | string>
) {
  const params: RegisterAccountParams = req.body;
  const { login_email, first_name, last_name, is_admin } = params;

  const currentUser = await getAccountFromRequest(req, res);
  if (!currentUser) return;

  if (!currentUser.is_admin)
    return res.status(401).send("You are not authorized to register accounts.");

  const newUser = await registerAccount(params);
  return res.status(200).send(newUser);
}
```

Parameterized routes can be created using square brackets in the file name. For example exporting a function from `src/pages/api/account/[id].ts` allows calling an endpoint like `<domain root>/api/account/123` where the parameter `id` is `123`.

The parameter can then be accessed using `req.query.<paramName>`.

Example (Type-checking and error catching has been removed for brevity):

[`src/pages/api/account/[id].ts`](https://github.com/liferesearchapp/life-research-members-portal/blob/main/src/pages/api/account/%5Bid%5D.ts)

```typescript
export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse<AccountDBRes | string>
) {
  const id = parseInt(req.query.id);

  const currentAccount = await getAccountFromRequest(req, res);
  if (!currentAccount) return;

  const authorized = currentAccount.is_admin || currentAccount.id === id;
  if (!authorized)
    return res
      .status(401)
      .send("You are not authorized to view this account information.");

  const account = await getAccountById(id);
  if (!account) return res.status(400).send("Account not found. ID: " + id);

  return res.status(200).send(account);
}
```

# Member API Reference Examples

Here is a table of all API routes, their function, the expected contents of the request body, whether or not the access token needs to be passed in an authorization header, and what users are authorized to call the endpoint:

Notes:

- **These API routes were designed with a small database in mind, they do not have limits to the number of rows they return.**
- Admins are prevented from performing actions that may make their own account inaccessible. This ensures there is always at least one admin account.

| Name                             | Route                                    | Function                                                                                 | Expected Body                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Auth Header | Authorized Users                             |
| -------------------------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------- | -------------------------------------------- |
| All Members                      | /api/all-members                         | Retrieves all active members and their public info                                       | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | No          | Admins, Members                                          |
| All Accounts                     | /api/all-accounts                        | Retrieves all accounts and all connected data                                            | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins                                       |
| Register Account                 | /api/register-account                    | Registers an account                                                                     | { login_email: string; first_name: string; last_name: string; is_admin?: boolean; is_member?: boolean; }                                                                                                                                                                                                                                                                                                                                                                       | Yes         | Admins                                       |
| Active Account                   | /api/active-account                      | Retrieves an account and all connected data using an access token                        | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins, Members                                         |
| Active Account Update Last Login | /api/active-account                      | Like Active Account but also updates the last login of the account to the current time   | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins, Members                                         |
| Account                          | /api/account/[id]                        | Retrieves an account and all connected data given the account id                         | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins, Account with matching account id     |
| Public Member Info               | /api/member/[id]/public                  | Retrieves public member information given a member id                                    | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | No          | Admins, Members                                          |
| Private Member Info              | /api/member/[id]/private                 | Retrieves private member information given a member id                                   | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins, Account with matching member id      |
| Delete Account                   | /api/delete-account/[id]                 | Deletes an account given the account id                                                  | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins with account id NOT matching given id |
| Update Account Name              | /api/update-account/[id]/name            | Updates first and last name of an account given the account id                           | { first_name?: string; last_name?: string }                                                                                                                                                                                                                                                                                                                                                                                                                                    | Yes         | Admins                                       |
| Update Account Email             | /api/update-account/[id]/email           | Updates email of an account given the account id                                         | { login_email: string }                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Yes         | Admins with account id NOT matching given id |
| Update Account Grant Admin       | /api/update-account/[id]/grant-admin     | Grants admin privileges to an account given the account id                               | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins                                       |
| Update Account Remove Admin      | /api/update-account/[id]/remove-admin    | Removes admin privileges of an account given the account id                              | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins with account id NOT matching given id |
| Update Account Register Member   | /api/update-account/[id]/register-member | Registers this account as a member (creates entry in member table and assigns member id) | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins, Accounts with matching account id    |
| Update Account Delete Member     | /api/update-account/[id]/delete-member   | Deletes an account's information from the member table given an account id               | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins                                       |
| Update Member Public             | /api/update-member/[id]/public           | Updates a member's public information given a member id                                  | {first_name?: string; last_name?: string; about_me_en: string; about_me_fr: string; faculty_id?: number \| null; type_id?: number \| null; work_email?: string; work_phone?: string; website_link?: string; twitter_link?: string; linkedin_link?: string; cv_link?: string; facebook_link?: string; tiktok_link?: string; deleteProblems?: number[]; addProblems?: {name_en: string \| null; name_fr: string \| null;}[]; deleteKeywords?: number[]; addKeywords?: number[];} | Yes         | Admins, Account with matching member id      |
| Update Member Private            | /api/update-member/[id]/private          | Updates a member's private information given a member id                                 | { address?: string; city?: string; province?: string; country?: string; postal_code?: string; mobile_phone?: string; date_joined?: string \| null; activate?: boolean; deactivate?: boolean;}                                                                                                                                                                                                                                                                                  | Yes         | Admins, Account with matching member id      |
| Update Member Insight            | /api/update-member/[id]/insight          | Updates a member's insight information given a member id                                 | {interview_date?: string \| null; about_member?: string; about_promotions?: string; dream?: string; how_can_we_help?: string; admin_notes?: string; other_notes?: string;}                                                                                                                                                                                                                                                                                                     | Yes         | Admins, Account with matching member id      |
| Update Keyword                   | /api/update-keyword/[id]                 | Updates a keyword given a keyword id                                                     | {name_en: string \| null; name_fr: string \| null;}                                                                                                                                                                                                                                                                                                                                                                                                                            | Yes         | Admins, Members                              |
| Register Keyword                 | /api/register-keyword                    | Registers a new keyword                                                                  | { name_en: string; name_fr: string }                                                                                                                                                                                                                                                                                                                                                                                                                                           | Yes         | Admins, Members                              |
| All Keywords                     | /api/all-keywords                        | Gets all keywords                                                                        | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | No          | Admins, Members                                          |
| All Faculties                    | /api/all-faculties                       | Gets all faculties                                                                       | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | No          | Admins, Members                                          |
| All Member Types                 | /api/all-member-types                    | Gets all member types                                                                    | None                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | No          | Admins, Members                                         |
