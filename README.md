# Single Sign-On (SSO) Project

This project explores enterprise single sign-on and identity federation using Microsoft Entra ID in my simulated enterprise environment, Detrova Mobility, which contains 123 employee identities. It builds on my [Zero Trust IAM Architecture project](https://github.com/MHR01Habib/Zero-Trust-IAM-Architecture-Microsoft-EntraID).

## Project phases

| Phase | Integration | Status |
| --- | --- | --- |
| 1 | [Single Sign-On (SSO) for Salesforce \| Entra ID, SAML 2.0](walkthrough/01-Salesforce-SAML/README.md) | Federation and JIT provisioning verified; interactive login pending email verification |
| 2 | ServiceNow — OpenID Connect (OIDC) | Planned |
| 3 | Microsoft Graph and Postman — OAuth 2.0 | Planned |

## Phase 1: Salesforce SAML SSO

I configured Salesforce as a SAML service provider and Microsoft Entra ID as its identity provider. I exchanged federation metadata, configured certificate trust and application assignments, and implemented Just-in-Time (JIT) provisioning with dynamic user attributes and a static Standard User profile.

### What I accomplished

- Configured SAML 2.0 federation and service provider-initiated SSO.
- Verified that an unassigned employee was denied access (AADSTS50105).
- Successfully provisioned a Salesforce user automatically with the Standard User profile.
- Diagnosed a missing email claim and corrected the attribute mapping.
- Investigated sign-in and audit logs to trace authentication failures and access grants.

Full interactive Salesforce login remained blocked by an email verification challenge in the simulated environment. Access revocation and Single Logout were not tested. SCIM was outside the scope of this phase.

## Documentation

- [Phase 1 walkthrough (screenshots pending)](walkthrough/01-Salesforce-SAML/README.md)
- [Troubleshooting and lessons learned](walkthrough/01-Salesforce-SAML/troubleshooting.md)
