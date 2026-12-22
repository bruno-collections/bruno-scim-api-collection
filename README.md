# Bruno SCIM API Collection

A ready-to-run [Bruno](https://www.usebruno.com) collection for the Bruno License Server's SCIM 2.0 API. Use it to explore the API, test your SCIM API key, or manage users by hand before connecting an identity provider.

Full API reference: [Bruno SCIM API docs](https://docs.usebruno.com/license-administrators/scim-provisioning/bruno-scim-api)

## Get the collection

**Option 1: Fetch in Bruno**

[<img src="https://fetch.usebruno.com/button.svg" alt="Fetch in Bruno" style="width: 130px; height: 30px;" width="130" height="30">](https://fetch.usebruno.com?url=https://github.com/bruno-collections/bruno-scim-api-collection.git "target=_blank rel=noopener noreferrer")

**Option 2: Clone it**

```bash
git clone https://github.com/bruno-collections/bruno-scim-api-collection.git
```

Then in Bruno, choose **Open Collection** and select the `scim-collection` folder.

## Setup

1. Enable SCIM provisioning and generate a SCIM API key in your Bruno license portal. See [SCIM Provisioning](https://docs.usebruno.com/license-administrators/scim-provisioning/overview) for the steps.
2. In Bruno, select the **Production** environment.
3. Paste your key into the `scimApiKey` variable. It is marked as a secret, so it stays on your machine and is not written to the collection files.
4. Run **Service Provider Config** to confirm you can reach the server, then **List Users** to confirm your key works.

| Variable     | Default                        | Description                                         |
| ------------ | ------------------------------ | --------------------------------------------------- |
| `baseUrl`    | `https://license.usebruno.com` | License server URL. Change it if you self-host.     |
| `scimApiKey` | _(empty)_                      | Your SCIM API key, sent as a bearer token.          |
| `adminRole`  | `bruno-license-admin`          | Role value that marks an administrator. Must match your Admin Role Mapping. |
| `userId`     | _(set at runtime)_             | Set automatically when **Create User** or **Create Admin** succeeds. |

## What's included

| Request                 | Method   | Endpoint                         | Notes                                                       |
| ----------------------- | -------- | -------------------------------- | ----------------------------------------------------------- |
| Service Provider Config | `GET`    | `/scim/v2/ServiceProviderConfig` | Public endpoint, no key needed. Lists supported features.   |
| List Users              | `GET`    | `/scim/v2/Users`                 | Paginated. Includes an optional `filter` param you can turn on. |
| Get User                | `GET`    | `/scim/v2/Users/:userId`         | Uses the `userId` variable.                                 |
| Create User             | `POST`   | `/scim/v2/Users`                 | Saves the new user's ID to `userId`.                        |
| Update User (PUT)       | `PUT`    | `/scim/v2/Users/{{userId}}`      | Replaces the whole user record.                             |
| Update User (PATCH)     | `PATCH`  | `/scim/v2/Users/{{userId}}`      | Changes only the fields you send.                           |
| Deactivate User         | `PATCH`  | `/scim/v2/Users/{{userId}}`      | Sets `active: false`.                                       |
| Delete User             | `DELETE` | `/scim/v2/Users/{{userId}}`      | Deactivates the user. The record is kept as inactive.       |

The **Admins** folder covers License Manager administrators. These use the same Users endpoints with the `roles` attribute:

| Request               | Method  | Endpoint                    | Notes                                                        |
| --------------------- | ------- | --------------------------- | ------------------------------------------------------------ |
| Create Admin          | `POST`  | `/scim/v2/Users`            | Creates an admin-only account. No license, no seat.          |
| Promote User to Admin | `PATCH` | `/scim/v2/Users/{{userId}}` | Adds admin access to an existing user. Their license stays.  |
| Update Admin (PUT)    | `PUT`   | `/scim/v2/Users/{{userId}}` | Full update that keeps the admin role in the body.           |
| Remove Admin Role     | `PATCH` | `/scim/v2/Users/{{userId}}` | Removes admin access. A licensed user keeps their license.   |

Each request has its own docs tab in Bruno with field details. **Create User** and **Create Admin** also include saved example responses.

## Typical workflow

1. **Create User** → the new user's ID is saved to `userId`.
2. **Update User (PATCH)** or **Update User (PUT)** to change details.
3. **Deactivate User** to suspend a user without deleting them.
4. **Delete User** to remove them.

The `userId` variable is reused by every request after step 1. To work with an existing user, find their ID with **List Users** and set `userId` yourself.

## Provisioning administrators

SCIM can also provision License Manager administrators: people who manage licenses in the portal. There is no separate admin endpoint. You send the `roles` attribute on the user, and Bruno compares it with your **Admin Role Mapping**. See [Provisioning administrators](https://docs.usebruno.com/license-administrators/scim-provisioning/overview#provisioning-administrators) in the docs.

**Set up**

1. In the license portal, go to **Settings → SCIM Provisioning → Admin Role Mapping** and save the role value you want to use, for example `bruno-license-admin`. This is separate from the role mapping under **Settings → SSO**.
2. Set the `adminRole` environment variable to the same value. Matching is exact and case-sensitive.

**What you send**

```json
"roles": [{ "value": "bruno-license-admin" }]
```

| `roles` in the request          | Result                                                    |
| ------------------------------- | --------------------------------------------------------- |
| Matches the Admin Role Mapping  | Portal administrator. No license issued, no seat used.    |
| No match, or no `roles` sent    | Licensed user. A license is issued and a seat is used.    |

**Common cases**

| Goal                               | Requests to run                                         |
| ---------------------------------- | ------------------------------------------------------- |
| Admin only, no license             | **Create Admin**                                        |
| Licensed user who is also an admin | **Create User**, then **Promote User to Admin**         |
| Change an admin's details          | **Update Admin (PUT)**, or a PATCH that leaves `roles` alone |
| Take admin access away             | **Remove Admin Role**                                   |

**Things to plan for**

- **`roles` is not returned.** Bruno reads `roles` on create and update, but responses don't include it. To see current administrators, check **Settings → Admins** in the portal.
- **Admin-only accounts aren't in List Users.** They appear under **Settings → Admins** instead.
- **PUT replaces everything, including `roles`.** Once an Admin Role Mapping is saved, a PUT without the admin role removes that user's admin access. This includes administrators added by hand in the portal. Keep the role in every PUT for anyone who should stay an admin.
- **PATCH only changes admin access when it touches `roles`.**
- **Send the role on the first create call.** A user created first and promoted later keeps the license already issued.
- **Admin-only accounts can't gain a license through SCIM.** For someone who needs both, create them as a user first, then promote them.
- **The subscription owner and the last administrator are protected.** A request that would remove their admin access returns `409 Conflict`.
- **An empty Admin Role Mapping means SCIM leaves administrators alone.**

## Good to know

- **Authentication:** every request except Service Provider Config sends `Authorization: Bearer {{scimApiKey}}`.
- **Rate limits:** 100 requests per minute, with bursts of up to 20 requests per 10 seconds.
- **Pagination:** `count` goes up to 200. Increase `startIndex` by `count` until you have all `totalResults`.
- **Groups:** this collection covers Users only. Group endpoints aren't included yet.
- **Format:** the collection uses Bruno's YAML (OpenCollection) format. Use a recent version of Bruno to open it.

## Troubleshooting

| Response           | Likely cause                                                                           |
| ------------------ | -------------------------------------------------------------------------------------- |
| `401 Unauthorized` | `scimApiKey` is missing or wrong, or the **Production** environment isn't selected.     |
| `404 Not Found`    | `userId` points to a user that doesn't exist. Run **Create User** or check **List Users**. |
| `409 Conflict`     | An active user with that email already exists, or the request would remove admin access from the subscription owner or the last administrator. |
| User created instead of admin | The `roles` value doesn't exactly match your Admin Role Mapping, or the mapping is empty. |
| Network error      | Your network blocks outbound HTTPS to `license.usebruno.com`. Check your firewall, proxy, or VPN. |

## License

[MIT](LICENSE)
