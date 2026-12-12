# Troubleshooting & Lessons Learned

> Screenshot files are prepared but not yet uploaded to this repository. The image references will render after the `screenshots/` folder is added.

During this integration, I encountered several authentication and provisioning errors. I documented what the error showed, how I investigated it and what I learned. Expected negative tests are distinguished from configuration issues.

## 1. Conditional Access device compliance block

**Issue:** The first unassigned-user attempt was blocked by a device compliance requirement from my earlier Zero Trust lab.

**Resolution:** I adjusted the Conditional Access configuration and retested. The exact policy modification and original error code were not recorded.

**Lesson:** Existing security policies can interfere with new SSO integrations. Identify the applicable policy and scope any test exceptions carefully. The later displayed sign-in events showed Conditional Access as Not applied.

![Device compliance restriction during sign-in](screenshots/39-error-device-compliance.png)

## 2. AADSTS900561 — GET versus POST

**Issue:** The Microsoft authentication endpoint expected a POST request but received a GET request.

**Resolution:** I continued testing without changing the configured SAML HTTP Redirect request binding. The exact cause was not confirmed; an interrupted browser flow was a possible explanation.

**Lesson:** An endpoint method error does not automatically mean the SAML binding configuration is wrong.

![AADSTS900561 endpoint request method mismatch](screenshots/40-error-aadsts900561-get-post.png)

## 3. AADSTS50105 — unassigned user (expected denial)

**Issue:** An employee without an application assignment attempted Salesforce SSO.

**Result:** Entra returned the expected application assignment error. No fix was required.

**Lesson:** Successful identity authentication and authorization to use an application are separate controls.

![Expected application assignment error](screenshots/41-negative-test-aadsts50105.png)

## 4. Salesforce Error 5 — missing required email

**Issue:** Salesforce could not create a new user because the required Email field was missing.

**Resolution:** I changed the custom `User.Email` claim from `user.mail` to `user.userprincipalname`. Brenda's account was subsequently created.

**Lesson:** Verify that required identity attributes contain usable values before provisioning.

![Missing Email field error](screenshots/43-error-jit-missing-email.png)

![Corrected email mapping](screenshots/46-corrected-email-claim.png)

## 5. Incorrect source attribute selected

**Issue:** I initially selected `user.localuserprincipalname` when correcting the email claim.

**Resolution:** I changed it to `user.userprincipalname` before saving.

**Lesson:** Similar-looking source attributes should be checked against the intended identity mapping.

![Incorrect local UPN attribute before correction](screenshots/45-incorrect-local-upn-claim.png)

## 6. Salesforce email verification

**Issue:** Salesforce requested an email verification code after the JIT retry.

**Investigation:** The Salesforce administrator portal confirmed that Brenda's account was active and had the correct profile. The simulated employee lacked an accessible mailbox.

**Decision:** I did not bypass verification or claim that full interactive access worked. I deferred this part of the test.

**Lesson:** A UPN is not necessarily a deliverable email address; federation, provisioning and interactive login are separate milestones.

![Additional Salesforce identity verification challenge](screenshots/47-salesforce-email-verification-challenge.png)

![Account creation verified independently of email verification](screenshots/49-jit-created-user-list.png)

## 7. AADSTS50126 — invalid credentials

**Issue:** Emma Howard's sign-in failed with error 50126 in the Entra sign-in logs.

**Investigation:** The log explicitly reported invalid username or password. It did not identify which credential was wrong. A successful retest was not performed.

**Lesson:** Not every SSO failure is caused by the SAML configuration. Start with the recorded error code and failure reason.

---

[Back to the walkthrough](README.md)
