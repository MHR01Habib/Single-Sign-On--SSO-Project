# Single Sign-On (SSO) for Salesforce | Entra ID, SAML 2.0

> Screenshot files are prepared but not yet uploaded to this repository. The image references will render after the `screenshots/` folder is added.

## Overview

In this walkthrough, I integrated Salesforce with Microsoft Entra ID in my simulated enterprise environment, Detrova Mobility. The goal was to allow authorized employees to authenticate with their existing company identities and automatically create Salesforce accounts using Just-in-Time (JIT) provisioning.

I used my existing Entra ID tenant with 123 simulated employee identities and a Salesforce Developer Edition organization. This builds on my previous [Zero Trust IAM project](https://github.com/MHR01Habib/Zero-Trust-IAM-Architecture-Microsoft-EntraID).

**Technologies:** Microsoft Entra ID, Salesforce, SAML 2.0, federation metadata (XML), JIT provisioning.

**Lab result:** SAML authentication at Entra, automatic Salesforce account creation, profile assignment and unauthorized access denial were verified. Full interactive Salesforce login was not completed because of an email verification challenge.

## Authentication flow

```mermaid
flowchart TD
    A[Employee opens Salesforce] --> B[Select Detrova Entra ID]
    B --> C[Entra ID authenticates employee]
    C --> D{Application assignment valid?}
    D -->|No| E[Access denied - AADSTS50105]
    D -->|Yes| F[Signed SAML response sent to Salesforce]
    F --> G[Salesforce validates assertion]
    G --> H{Matching user exists?}
    H -->|No| I[JIT creates user with Standard User profile]
    H -->|Yes| J[Match existing account]
    I --> K[Salesforce session subject to identity verification]
    J --> K
```

This is the intended flow. In my test, account creation was verified, but Salesforce required additional email verification before granting interactive access.

---

## Step 1 — Add Salesforce to Microsoft Entra ID

I navigated to **Enterprise applications > New application** and selected Salesforce from the application gallery.

This created the enterprise application (service principal) in my tenant. It provides a central place to manage Salesforce access, SSO settings and sign-in logs.

![Selecting Salesforce in the Microsoft Entra application gallery](screenshots/11-salesforce-gallery-selection.png)

## Step 2 — Enable SAML in Salesforce

I created a Salesforce Developer Edition organization and navigated to **Setup > Single Sign-On Settings**. I enabled SAML while keeping the native Salesforce login available.

Salesforce needs to support SAML so that it can accept authentication responses from an external identity provider instead of requiring a separate Salesforce password.

![Enabling SAML authentication in Salesforce](screenshots/18-salesforce-saml-enabled.png)

## Step 3 — Configure Basic SAML settings

In Entra, I opened **Salesforce > Single sign-on > SAML** and configured the following values using my Salesforce My Domain URL:

| Setting | Purpose |
|---|---|
| Identifier (Entity ID) | Identifies Salesforce in the federation relationship |
| Reply URL (ACS) | Endpoint where Salesforce receives the SAML response |
| Sign-on URL | Salesforce login page used to initiate SSO |

All three used the same Salesforce My Domain URL in this lab. I later confirmed the Entity ID and ACS against Salesforce's metadata. Relay State and Logout URL were left blank in the saved Entra configuration.

![Saved Basic SAML settings, default claims and signing certificate in Entra](screenshots/22-entra-saml-metadata-and-claims.png)

## Step 4 — Establish trust between Entra ID and Salesforce

I downloaded the Entra Federation Metadata XML and imported it into Salesforce using **New from Metadata File**. I named the configuration `Detrova Entra ID`.

The metadata supplied the issuer, identity provider login URL and public signing certificate. I used RSA-SHA256 for Salesforce request signing and HTTP Redirect for SP-initiated requests. Salesforce was configured to accept signed SAML assertions; assertion encryption was not enabled.

After saving, I downloaded the Salesforce SP metadata and verified that its Entity ID and HTTP POST ACS endpoint matched the saved Entra settings. This avoids relying on guessed endpoint URLs.

![Saved Salesforce SAML settings and service provider endpoints](screenshots/25-salesforce-saml-saved-endpoints.png)

## Step 5 — Enable the SSO login option

In Salesforce, I went to **My Domain > Authentication Configuration** and enabled `Detrova Entra ID` alongside `Login Form`.

This allowed employees to start SSO from the Salesforce login page. I kept the original login form available so I would not lose administrator access if the SSO configuration failed.

![Both native login and Detrova Entra ID enabled](screenshots/27-my-domain-authentication-after.png)

## Step 6 — Restrict application access

In Entra, I opened **Salesforce > Properties** and verified these settings:

- Enabled for users to sign in: **Yes**
- Assignment required: **Yes**
- Visible to users: **Yes**

Requiring assignment prevents ordinary unassigned employees from obtaining federated access through Entra. This is especially important before enabling automatic account creation.

![Salesforce enterprise application properties with assignment required](screenshots/28-entra-assignment-required.png)

## Step 7 — Enable Just-in-Time provisioning

Back in Salesforce, I edited the `Detrova Entra ID` SAML configuration and selected:

- SAML Identity Type: **Federation ID**
- Identity Location: **NameIdentifier element of the Subject statement**
- User Provisioning Enabled: **Checked**
- User Provisioning Type: **Standard**

JIT allows Salesforce to create a user record during the first valid federated sign-in rather than requiring an administrator to create the account in advance.

![Standard JIT enabled with Federation ID and NameIdentifier](screenshots/29-salesforce-jit-configuration.png)

## Step 8 — Configure SAML attribute mappings

In Entra, I opened **Single sign-on > Attributes & Claims** and added Salesforce-specific claims. I left the namespace blank so Salesforce would receive the expected attribute names.

| Claim | Final source | Type |
|---|---|---|
| NameID | `user.userprincipalname` | Dynamic |
| `User.Username` | `user.userprincipalname` | Dynamic |
| `User.FirstName` | `user.givenname` | Dynamic |
| `User.LastName` | `user.surname` | Dynamic |
| `User.Email` | `user.userprincipalname` | Dynamic |
| `User.ProfileId` | `Standard User` | Static |

Dynamic claims change depending on the employee signing in. The static profile claim assigns the same Salesforce profile to provisioned employees. The screenshot below shows the initial `user.mail` mapping, which I corrected during testing in Step 12.

![Initial custom JIT claims before correcting the email mapping](screenshots/34-jit-claims-initial-email-mapping.png)

## Step 9 — Verify the Salesforce license and profile

I checked **Setup > Company Information > User Licenses** and confirmed two Salesforce licenses were available. I then opened **Setup > Profiles > Standard User** and verified that the profile uses the Salesforce license.

The license determines which features are available to the account, while the profile determines baseline permissions. I chose a non-administrative profile instead of System Administrator.

![Salesforce user license availability](screenshots/35-salesforce-license-availability.png)

![Existing Standard User profile and its Salesforce license](screenshots/38-standard-user-profile.png)

## Step 10 — Test an unassigned employee

Before assigning employees, I attempted to sign in as the unassigned user `amorgan`. An existing device compliance Conditional Access policy initially blocked the attempt. After adjusting the policy for lab testing, I received `AADSTS50105`.

This was the expected result: the employee was not assigned to Salesforce, so Entra denied federated access. The precise Conditional Access change was not recorded; it should be reviewed before reusing the environment.

![Expected AADSTS50105 application assignment denial](screenshots/41-negative-test-aadsts50105.png)

## Step 11 — Assign employees to Salesforce

I navigated to **Salesforce > Users and groups > Add user/group** and assigned Brenda Reyes and Emma Howard the Standard User application role.

I used direct assignments because the lab was using Entra ID Free. The Entra application role controls the assignment in Entra; the Salesforce profile is assigned separately through the SAML claim.

![Two employees assigned the Standard User Entra application role](screenshots/42-brenda-emma-app-assignments.png)

## Step 12 — Test JIT and resolve the missing email error

I initiated SSO as Brenda Reyes without creating a Salesforce account manually. Salesforce returned Error 5, `REQUIRED_FIELD_MISSING Email`.

The initial mapping used `user.mail`, which apparently did not provide a populated email value. I changed `User.Email` to `user.userprincipalname`. I also caught an incorrect selection of `user.localuserprincipalname` before saving.

The corrected UPN mapping supplied an email-shaped value for this lab. In production, I would map a real, deliverable employee email address.

![Salesforce JIT error with required Email field missing in the URL](screenshots/43-error-jit-missing-email.png)

![Corrected User.Email claim using user.userprincipalname](screenshots/46-corrected-email-claim.png)

## Step 13 — Verify automatic account creation

After retrying, Salesforce displayed an email verification challenge. Rather than creating an account manually, I returned to the administrator portal and opened **Profiles > Standard User > View Users**.

Brenda Reyes appeared as an active user. I opened her record and verified the username, email, Federation ID, Salesforce license and Standard User profile. This confirmed that JIT successfully created her account and that the profile mapping worked.

I did not complete the email challenge because the simulated employee did not have an accessible mailbox. The account creation result is verified; full interactive access is not.

![Salesforce identity verification challenge after retry](screenshots/47-salesforce-email-verification-challenge.png)

![Automatically provisioned Brenda Reyes account in the Standard User profile](screenshots/49-jit-created-user-list.png)

![Provisioned account details including profile, license and Federation ID fields](screenshots/50-jit-created-brenda-user-details.png)

## Step 14 — Review Entra sign-in logs

I opened **Salesforce > Sign-in logs** and reviewed seven interactive authentication events: four successful, two failed and one interrupted.

- Brenda Reyes: successful Entra authentication; existing MFA evidence was noted in the token details. This does not prove that a fresh MFA challenge occurred.
- Emma Howard: `AADSTS50126`, invalid username or password.
- Unassigned employee: expected `AADSTS50105` denial.

The displayed events showed Conditional Access as Not applied after the earlier lab change. This exercise helped distinguish authentication failures, authorization failures and downstream provisioning failures. A successful Entra log does not prove that the user completed Salesforce login.

![Salesforce sign-in logs showing successful, failed and interrupted events](screenshots/51-entra-sign-in-logs.png)

## Step 15 — Review administrative audit logs

I opened **Salesforce > Audit logs** and investigated an `Add app role assignment grant to user` event from November 25, 2026.

The Activity tab identified the initiating administrator. The Target(s) tab identified Salesforce and Emma Howard. Modified Properties confirmed the Standard User application role assignment. I matched Emma's object ID with her sign-in event to understand how directory identifiers support investigations.

This provides evidence of who granted access, when it happened, which user received it and which role was assigned.

![Enterprise application audit logs](screenshots/53-entra-audit-logs.png)

![Audit target objects: Salesforce service principal and Emma Howard](screenshots/54-emma-audit-targets.png)

![Modified properties showing Standard User role assignment](screenshots/55-emma-audit-modified-properties.png)

---

## Results

| Test | Outcome |
|---|---|
| Salesforce SSO option enabled | Verified |
| Entra and Salesforce federation metadata matched | Verified |
| Unassigned user blocked | Passed — AADSTS50105 |
| Assigned employee authenticated in Entra | Passed |
| Automatic Salesforce account creation | Passed — Brenda Reyes |
| Standard User profile assigned | Passed |
| Sign-in and audit log investigation | Completed |
| Full interactive Salesforce login | Not completed — email verification |
| Access revocation and Single Logout | Not tested |
| SCIM provisioning | Outside the scope of this lab |

JIT handles account creation at sign-in; it does not independently deactivate a downstream account when its Entra assignment is removed. This is an important lifecycle limitation.

For the errors encountered during this implementation and what I learned, see [Troubleshooting & Lessons Learned](troubleshooting.md).

**Note:** The screenshots are original lab captures with selected identifying fields masked or cropped. Review them before public publication.
