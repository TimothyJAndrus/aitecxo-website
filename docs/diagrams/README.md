# Diagrams

Four diagrams, drawn from the code. Each `.html` file is self-contained and is the source of
truth: open it in a browser. GitHub shows the markup of an HTML file, not the drawing, so every
diagram has a `.png` beside it, exported from the HTML at scale 2.

## Architecture

![Architecture: a visitor reaches the CloudFront distribution and the contact HTTP API; the distribution reads the private S3 bucket, the API invokes a Lambda function that sends through Amazon SES, a Route 53 hosted zone points at the distribution, and GitHub Actions syncs the build to the bucket and invalidates the distribution](architecture.png)

[`architecture.html`](architecture.html): what a visitor's browser talks to (the CloudFront
distribution in front of the private S3 bucket, and the contact HTTP API in front of the Lambda
function and Amazon SES), the hosted zone that points the domain at the distribution, and how a
change gets in: a pull request, GitHub Actions, then the bucket and the distribution. Zones are
the GitHub repository and the AWS account.

## From pull request to production

![Sequence: a pull request runs ci.yml without AWS credentials; the push to main runs deploy.yml, which assumes the deploy role, deploys the CDK stacks, reads their outputs, builds the site, syncs dist to S3 and invalidates CloudFront](sequence-deploy.png)

[`sequence-deploy.html`](sequence-deploy.html): the two workflows in order. `ci.yml` builds the
site and synthesizes the CDK stacks on a pull request; `deploy.yml` runs on a push to `main` and
does the OIDC sign-in, `cdk deploy --all`, the build with `PUBLIC_CONTACT_API_URL`, the S3 sync
and the CloudFront invalidation.

## A contact form submission

![Sequence: the contact form checks its honeypot and required fields, posts JSON to the HTTP API, the Lambda handler validates and, only for a valid message, sends mail through Amazon SES, then answers 200, 400 or 502](sequence-contact.png)

[`sequence-contact.html`](sequence-contact.html): one submission from `ContactForm.astro`
through `POST /contact` and `infra/lambda/contact/index.mjs` to Amazon SES, with the checks each
side makes and the responses the handler returns.

## Deployment

![Deployment: the DNS stack owns the hosted zone and the SES domain identity, the site stack owns the CloudFront distribution and the S3 bucket, the contact API stack owns the HTTP API and the Lambda function](deployment.png)

[`deployment.html`](deployment.html): the three CDK stacks from `infra/bin/aitecxo.ts`, the
resources each one owns, the settings that matter on each, and the links that cross stacks.

## Left out, on purpose

- The pages, layouts and components of the Astro site. They are static files by the time they
  are deployed; `src/pages/` is the map.
- A data-model diagram. The only schema is the frontmatter of the two content collections in
  `src/content.config.ts` (`case-studies` and `insights`), which have no relationship to each
  other; the file itself is shorter than a diagram of it.
- A state diagram. An insight has a `draft` flag, not a lifecycle.
- Whoever writes a content pull request. The diagrams start at the pull request, because that
  is where this repository's files start.
- In the architecture diagram: `cdk deploy --all`, which changes every stack rather than one
  box (it is in the sequence), the certificate, and the mail records in the hosted zone (both
  are in the deployment diagram).
- In the deploy sequence: `paths-ignore`. A push to `main` that touches only root-level `*.md`
  files, `docs/**`, `LICENSE`, `.gitignore` or `.editorconfig` does not start `deploy.yml`.
- In the contact sequence: the `mailto:` branch the form takes when it was built without
  `PUBLIC_CONTACT_API_URL` (named on the form's box only), and what API Gateway answers when
  the stage throttle rejects a request before the handler runs.
- In the deployment diagram: the four ALIAS records one by one, the error responses that map
  403 and 404 to `/404.html`, the Lambda role, and the stack outputs.

Nothing here is published by the site. `astro build` writes only `dist/`, and `deploy.yml`
uploads only `dist/`.

## Keeping them current

`manifest.yaml` lists each diagram, the source files it depicts, and the commit at which it was
last checked against them (`verified_commit`).

**A major change updates the affected diagram in the same pull request.** Major means: a
resource, stack, external dependency or trust boundary added or removed; a changed call or
workflow step; a new deploy target; a renamed route, construct, output or setting that a diagram
names. Refactors, copy, new posts and dependency bumps are not major.

Check for drift with the `diagram_drift.py` script from the `project-diagrams` skill:

```bash
python3 diagram_drift.py .                                  # OK, or which diagrams are stale and why
python3 diagram_drift.py . --mark-verified sequence-deploy  # after checking or redrawing one
```

`STALE` means a listed source changed since `verified_commit`. Read the change. If the diagram
is still right, mark it verified; if not, redraw it from the code, re-run the checks of the
`diagram-design` skill (`self_check.py`, `verify_geometry.py`, then render and look), and mark it.

After changing an `.html` file, export its image again at scale 2, in the same commit:

```bash
python scripts/export_png.py docs/diagrams/architecture.html docs/diagrams/architecture.png 2
```

The diagrams use the AITeCXO profile, selected by the `.diagram-design` file at the repository
root. Nothing in them names an account, a bucket, a hostname, an address or a person.
