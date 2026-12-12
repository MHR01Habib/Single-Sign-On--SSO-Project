# Troubleshooting & Lessons Learned

During this project, I ran into several errors while setting up SSO and JIT. Here are the problems I found, what I did and what I learned.

## 1. Conditional Access device compliance

**Problem:** A device compliance policy blocked my first sign-in attempt.

**What I did:** I adjusted the Conditional Access configuration and tried again. I did not record the exact policy change or the original error code.

**What I learned:** Existing security policies can affect a new SSO setup. I should check which policies apply to the user and device before making changes. Later sign-in events showed Conditional Access as Not applied.

![Device compliance error](screenshots/11.png)

## 2. AADSTS900561: GET and POST request error

**Problem:** The Microsoft sign-in endpoint expected a POST request but received a GET request.

**What I did:** I continued testing without changing the SAML HTTP Redirect setting. The exact cause was not confirmed.

**What I learned:** An HTTP request error does not always mean the SAML configuration is wrong.

![HTTP request error](screenshots/12.png)

## 3. AADSTS50105: Employee not assigned

**Problem:** An employee who was not assigned to Salesforce tried to sign in.

**Result:** Entra blocked the attempt, which was expected. No fix was needed.

**What I learned:** Having a valid company account does not mean an employee has permission to use every application.

![Application assignment error](screenshots/13.png)

## 4. Salesforce Error 5: Missing email

**Problem:** Salesforce could not create Brenda's account because the required Email field was missing.

**What I did:** I changed the `User.Email` claim from `user.mail` to `user.userprincipalname`. Salesforce created her account after I tried again.

**What I learned:** I should check that required user attributes contain values before setting up automatic account creation.

![Missing email error](screenshots/15.png)

![Corrected email claim](screenshots/17.png)

## 5. Incorrect source attribute

**Problem:** I selected `user.localuserprincipalname` instead of `user.userprincipalname` when correcting the email mapping.

**What I did:** I selected the correct attribute before saving.

**What I learned:** Some directory attributes have similar names but serve different purposes. I should check which one I need.

![Incorrect source attribute](screenshots/16.png)

## 6. AADSTS50126: Invalid credentials

**Problem:** Emma Howard's sign-in attempt failed.

**What I found:** The Entra sign-in log showed error 50126, meaning the username or password was incorrect. The log did not show which one was wrong. I did not complete a successful retest.

**What I learned:** Not every SSO problem is caused by the application configuration. Checking the sign-in error code is a good first step.

---

[Back to the walkthrough](../../README.md)
