# Security policy

## Reporting a vulnerability

Report vulnerabilities privately through GitHub Security Advisories:

[https://github.com/RENATOVIEIRA10/solomon/security/advisories/new](https://github.com/RENATOVIEIRA10/solomon/security/advisories/new)

Please do not open a public issue, and do not include live credentials, customer data, or policy documents in the report.

A useful report names the affected path, how to reproduce the behavior, and the impact you expect. We will acknowledge the advisory and follow up there.

## Scope

Solomon stores broker accounts, client notes, and policy text, and it calls third-party model APIs. Issues in authentication, row-level access, webhooks, billing, or prompt paths that leak one broker's data to another are in scope.

The pre-claim feature is decision support for a broker. A wrong answer from the model, by itself, is a product-quality bug and can be a public issue. A flaw that lets someone skip authentication, read another broker's data, or forge a webhook is a vulnerability.

## Supported code

Security fixes land on `master`. There is no separate long-term release branch.
