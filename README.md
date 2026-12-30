# CloudResume

![Pipeline](https://github.com/RetroHazard/CloudResume/actions/workflows/ci.yml/badge.svg?branch=main&event=push)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/L3L51987AN)

## Summary

The Cloud Resume Challenge was developed by Forrest Brazeal and is a loosely defined, objective based Cloud Project, setting a number of goals within predefined chunks, while avoiding the trap of being too hand-holdy; The Challenge can be adressed in as simple or complex terms as one chooses, so long as the objective(s) are met.
Completing this Challenge requires a multi-disciplinary approach, covering a wide variety of topics, including (but not limited to):

- Fullstack Development
- Testing
- Automation
- Infrastructure
- Architecture
- Security
- Source Control
- Documentation
- etc.

The entire challenge culminated in my developing a Single Page WebApp /w API integration, architecting and connecting a variety of AWS services, developing website test scripts, learning how to utilize Infrastructure-as-Code using Terraform, and many other skills.
When I first started this project, I had nearly zero experience in every single technology stack that I leveraged. What began as a way to help reinforce the AWS courses I was following, ended up being a incredibly fun personal project and I'm looking forward to finding the next one.

For a more detailed breakdown of my journey, please read the blog post, linked below.

## Blog Post

My published article can be found on [LinkedIn](https://www.linkedin.com/pulse/taking-cloud-resume-challenge-alexander-bracken-gm0wc/).

## Continuous Integration

Both stacks are built, tested and deployed from a single GitHub Actions pipeline. Pull requests are
gated on unit tests, typechecking, formatting, an end-to-end Cypress run against a locally-served
preview build, a Terraform plan, and lint over the Lambda sources; merges to `main` apply the
reviewed plan, deploy the site, and smoke-test production. Work already proven on a pull request is
not repeated after the merge — see [`docs/ci.md`](docs/ci.md) for how that works and why the pipeline
is shaped the way it is.

## Generated CV

The Download CV button serves a PDF compiled from the same JSON the site renders, so the CV can
never drift from the site. The `downloadResume` Lambda keys a cached copy in S3 by a digest of
the CV's content, and only renders a new one, with a dependency-free PDF writer, when that
content has changed. Page budget, section order and trimming rules are set in the site data
too. See [`docs/generated-cv.md`](docs/generated-cv.md).

The CV's contact address is a disposable forwarding alias rather than a real inbox: SES
receives the mail, filters it, and relays it on. A new alias is issued each month, so every
forwarded message shows how old the sender's copy of the CV is, and any alias can be revoked
from a workflow. See [`docs/cv-contact.md`](docs/cv-contact.md).

## Architectural Overview

**Earlier architectural revisions can be found within the published article, linked above.**
The diagram below shows the current infrastructure and deployment pipeline. It is maintained in
Lucidchart and exported to [`docs/architecture-lucid.png`](docs/architecture-lucid.png), so it needs a
fresh export whenever the architecture changes.

![Current Architectural Version](docs/architecture-lucid.png)

A simpler version generated from code is also kept in this repo:
[`docs/architecture.svg`](docs/architecture.svg), built by
[`docs/architecture.gen.mjs`](docs/architecture.gen.mjs) (`node docs/architecture.gen.mjs > docs/architecture.svg`,
no dependencies), with [light](docs/architecture-light.png) and [dark](docs/architecture-dark.png) PNG renders.

The CV download is the one request path that is not a plain static fetch — it goes through a signed
CloudFront URL minted per click, which also gives it a download counter. See
[`docs/signed-downloads.md`](docs/signed-downloads.md) for how that works and what it is and is not
worth.

The contact form is guarded by invisible reCAPTCHA, verified server-side in the `sendMessage`
Lambda — see [`docs/contact-form-recaptcha.md`](docs/contact-form-recaptcha.md) for the keys it needs
and how to set them up, and for the alerts emailed when a submission fails.

## Technologies Leveraged

- Amazon Web Services
  - Organizations
  - IAM Identity Center
  - Identity & Access Management
  - Key Management Service
  - Certificate Manager
  - Route53
  - CloudFront
  - Web Application Firewall
  - API Gateway
  - S3
  - DynamoDB
  - Lambda
  - Systems Manager (Parameter Store)
  - EventBridge
  - Simple Queue Service
  - Simple Email Service
  - Simple Notification Service
  - CloudWatch
  - CloudTrail
  - CloudFormation
  - X-Ray
- Terraform Providers
  - AWS
  - GitHub
  - Random
  - Archive
- Website
  - Node.js (pnpm)
  - Vite
  - TypeScript
  - React
  - React Router
  - Tailwind CSS
  - Motion / anime.js
  - visx
  - Google reCAPTCHA
- Testing
  - Vitest / React Testing Library
  - Cypress
- Language and Syntax
  - HTML
  - CSS
  - Python
  - JavaScript / TypeScript
  - YAML
  - JSON
  - HCL
