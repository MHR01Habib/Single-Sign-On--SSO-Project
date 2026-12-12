# Single Sign-On (SSO) for Salesforce | Entra ID, SAML 2.0

## Overview

In this project, I connected Salesforce to Microsoft Entra ID using SAML 2.0. My goal was to let approved employees use their existing company accounts to sign in and have Salesforce create their accounts automatically.

I used Detrova Mobility, my simulated company with 123 employee identities, and Salesforce Developer Edition. This project builds on my previous [Zero Trust IAM project](https://github.com/MHR01Habib/Zero-Trust-IAM-Architecture-Microsoft-EntraID).

**Tools used:** Microsoft Entra ID, Salesforce, SAML 2.0, XML and Just-in-Time (JIT) provisioning.

## Authentication flow

```mermaid
flowchart TD
    A[Employee opens Salesforce] --> B[Select Detrova Entra ID]
    B --> C[Entra ID checks employee identity]
    C --> D{Is the employee assigned to Salesforce?}
    D -->|No| E[Access denied: AADSTS50105]
    D -->|Yes| F[Entra sends a signed SAML response]
    F --> G[Salesforce validates the response]
    G --> H{Does the user account exist?}
    H -->|No| I[JIT creates a Standard User account]
    H -->|Yes| J[Match existing account]
    I --> K[Salesforce user account identified]
    J --> K
```

This diagram shows how Entra ID checks the user's identity and application access before Salesforce matches or creates an account.

## Step 1: Add Salesforce to Entra ID

I went to **Enterprise applications > New application** and selected Salesforce from the application gallery.

This created a service principal in my Entra tenant. I can use it to manage who has access to Salesforce, configure SSO and review sign-in logs.

![Salesforce application gallery](walkthrough/01-Salesforce-SAML/screenshots/01.png)

## Step 2: Enable SAML in Salesforce

In Salesforce Developer Edition, I went to **Setup > Single Sign-On Settings** and enabled SAML.

This allows Salesforce to accept sign-in information from an identity provider such as Entra ID. I kept the regular Salesforce login available for administrator access.

![SAML enabled in Salesforce](walkthrough/01-Salesforce-SAML/screenshots/02.png)

## Step 3: Configure the basic SAML settings

In Entra ID, I went to **Salesforce > Single sign-on > SAML** and entered my Salesforce My Domain URL in the following fields:

| Setting | What it does |
|---|---|
| Identifier (Entity ID) | Identifies Salesforce to Entra ID. |
| Reply URL (ACS) | Tells Entra where to send the SAML response. |
| Sign-on URL | Points users to the Salesforce login page. |

All three used the same URL in my lab. I checked the Entity ID and Reply URL against the Salesforce metadata. I left Relay State and Logout URL blank in Entra.

![Basic SAML settings in Entra ID](walkthrough/01-Salesforce-SAML/screenshots/03.png)

## Step 4: Connect Entra ID and Salesforce

I downloaded the Federation Metadata XML file from Entra ID. In Salesforce, I selected **New from Metadata File** and imported it. I named the configuration Detrova Entra ID.

The metadata contains information such as the identity provider's issuer, login URL and public signing certificate. Salesforce uses this certificate to check that the SAML response comes from Entra ID and has not been changed.

I selected RSA-SHA256 for request signing and HTTP Redirect for requests started by Salesforce. I did not enable assertion encryption.

I also checked the Salesforce metadata to make sure its Entity ID and HTTP POST Reply URL matched the settings in Entra.

![Salesforce SAML configuration and endpoints](walkthrough/01-Salesforce-SAML/screenshots/04.png)

## Step 5: Add the SSO login option

I went to **My Domain > Authentication Configuration** in Salesforce and enabled Detrova Entra ID alongside the regular Login Form.

Employees can now start the SSO process from the Salesforce login page. I kept the regular login option so I could still access my administrator account if something went wrong.

![Salesforce login options](walkthrough/01-Salesforce-SAML/screenshots/05.png)

## Step 6: Control who can access Salesforce

In Entra ID, I went to **Salesforce > Properties** and checked the following settings:

- Enabled for users to sign in: Yes
- Assignment required: Yes
- Visible to users: Yes

Assignment required is important because it prevents unassigned employees from getting access through Entra ID. Assigned users can also find Salesforce in the My Apps portal.

![Salesforce application access settings](walkthrough/01-Salesforce-SAML/screenshots/06.png)

## Step 7: Enable Just-in-Time (JIT) provisioning

In Salesforce, I edited the Detrova Entra ID SAML settings and configured:

- SAML Identity Type: Federation ID
- Identity Location: NameIdentifier in the Subject statement
- User Provisioning Enabled: Yes
- User Provisioning Type: Standard

JIT lets Salesforce create an account when an approved employee signs in for the first time through SSO. I do not have to create each account manually.

![JIT provisioning settings](walkthrough/01-Salesforce-SAML/screenshots/07.png)

## Step 8: Map user information

I went to **Salesforce > Single sign-on > Attributes & Claims** in Entra ID and added the claims Salesforce needs to create a user. I left the namespace blank.

| Claim | Source in Entra ID | Type |
|---|---|---|
| NameID | `user.userprincipalname` | Dynamic |
| `User.Username` | `user.userprincipalname` | Dynamic |
| `User.FirstName` | `user.givenname` | Dynamic |
| `User.LastName` | `user.surname` | Dynamic |
| `User.Email` | `user.userprincipalname` | Dynamic |
| `User.ProfileId` | `Standard User` | Static |

Dynamic claims pull information from the account of the employee signing in. For example, the first and last names change depending on the employee. The static claim always sends Standard User as the Salesforce profile.

The screenshot shows my original email mapping using `user.mail`. I corrected it in Step 12.

![SAML claims for JIT provisioning](walkthrough/01-Salesforce-SAML/screenshots/08.png)

## Step 9: Check Salesforce licenses and profiles

I went to **Setup > Company Information > User Licenses** and confirmed that two Salesforce licenses were available.

![Available Salesforce licenses](walkthrough/01-Salesforce-SAML/screenshots/09.png)

I then went to **Setup > Profiles > Standard User** and checked that the profile uses the Salesforce license.

A license controls which features a user can use. A profile controls their basic permissions. I chose Standard User instead of System Administrator to avoid giving employees unnecessary administrator access.

![Standard User profile](walkthrough/01-Salesforce-SAML/screenshots/10.png)

## Step 10: Test an employee without access

Before assigning anyone to Salesforce, I tried to sign in as an unassigned employee, amorgan.

A device compliance policy blocked the first attempt. I adjusted the Conditional Access configuration for testing and tried again.

Entra returned error `AADSTS50105`, which means the user was not assigned to Salesforce. This was the result I expected. The exact policy change was not recorded.

![Unassigned employee denied access](walkthrough/01-Salesforce-SAML/screenshots/13.png)

## Step 11: Assign employees to Salesforce

I went to **Salesforce > Users and groups > Add user/group** in Entra ID.

I assigned Brenda Reyes and Emma Howard the Standard User application role. I assigned them directly because my lab uses Entra ID Free.

The Entra assignment grants access through Entra. The Salesforce profile is set separately through the SAML claim.

![Employees assigned to Salesforce](walkthrough/01-Salesforce-SAML/screenshots/14.png)

## Step 12: Fix the missing email error

I started the SSO process as Brenda without creating a Salesforce account first. Salesforce returned Error 5, `REQUIRED_FIELD_MISSING Email`.

![Missing email error](walkthrough/01-Salesforce-SAML/screenshots/15.png)

My original `User.Email` claim used `user.mail`, which appeared to be empty. I changed the claim to `user.userprincipalname` and checked that I had selected the correct attribute.

This gave Salesforce a value for the required email field. In a real company, I would use the employee's actual email address.

![Corrected User.Email claim](walkthrough/01-Salesforce-SAML/screenshots/17.png)

## Step 13: Confirm that JIT created the account

After trying SSO again, I opened **Profiles > Standard User > View Users** in Salesforce.

Brenda Reyes appeared as an active user even though I had not created her account manually.

![Automatically created Salesforce account](walkthrough/01-Salesforce-SAML/screenshots/18.png)

I opened her account and checked the username, email, Federation ID, Salesforce license and Standard User profile.

This confirmed that JIT created the account and that my SAML attribute and profile mappings worked.

![Brenda's Salesforce account details](walkthrough/01-Salesforce-SAML/screenshots/19.png)

## Step 14: Review sign-in logs

I went to **Salesforce > Sign-in logs** in Entra ID. I reviewed seven interactive sign-in events: four successful, two failed and one interrupted.

- Brenda Reyes: Successful Entra authentication. The log noted existing MFA evidence in the token, not necessarily a new MFA prompt.
- Emma Howard: Error `AADSTS50126`, meaning an incorrect username or password.
- amorgan: Error `AADSTS50105`, meaning the employee was not assigned to Salesforce.

Conditional Access showed Not applied for these events after the earlier policy change.

Sign-in logs help me find out whether a problem is caused by incorrect credentials, missing application access or another part of the sign-in process.

![Salesforce sign-in logs](walkthrough/01-Salesforce-SAML/screenshots/20.png)

## Step 15: Review audit logs

I went to **Salesforce > Audit logs** and opened an Add app role assignment grant to user event from November 25, 2026.

![Salesforce audit logs](walkthrough/01-Salesforce-SAML/screenshots/21.png)

The Activity tab showed which administrator granted access. The Target(s) tab showed Salesforce and Emma Howard.

![Audit log targets](walkthrough/01-Salesforce-SAML/screenshots/22.png)

The Modified Properties tab showed that Emma received the Standard User application role. I also matched her user Object ID with the ID in her sign-in log.

Audit logs help me see who made a change, when the change happened and which user was affected.

![Standard User role assignment details](walkthrough/01-Salesforce-SAML/screenshots/23.png)

## Results

| Test | Result |
|---|---|
| Salesforce SSO configuration | Verified |
| Matching SAML metadata | Verified |
| Unassigned employee blocked | Passed (AADSTS50105) |
| Assigned employee authenticated in Entra | Passed |
| Automatic Salesforce account creation | Passed |
| Standard User profile assigned | Passed |
| Sign-in and audit log review | Completed |
| Access revocation and Single Logout | Not tested |

JIT creates accounts automatically, but removing an employee's Entra application assignment does not automatically deactivate their Salesforce account.

For the problems I ran into and how I investigated them, see [Troubleshooting & Lessons Learned](walkthrough/01-Salesforce-SAML/troubleshooting.md).
