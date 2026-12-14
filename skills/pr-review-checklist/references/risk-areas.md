# Risk areas

Path patterns that make a change high risk. Match against the changed file paths. Teams can add their own patterns in a PR to this file.

## Database migrations

| Pattern | Why it matters |
|---|---|
| `**/migrations/**`, `**/migrate/**` | Runs against shared databases; hard to undo once deployed |
| `**/*.sql` | Raw DDL or data fixes |
| `**/flyway/**`, `**/liquibase/**`, `**/alembic/versions/**` | Migration tool directories |
| `prisma/schema.prisma`, `**/schema.rb`, `**/models.py` | Schema definitions that generate migrations |

Ask: is there a down migration? Does it lock a large table? Is it safe to run while the old version of the app is still serving traffic?

## Authentication and authorisation

| Pattern | Why it matters |
|---|---|
| `**/auth/**`, `**/authn/**`, `**/authz/**` | Login, identity and permission checks |
| `**/*session*`, `**/*token*`, `**/*jwt*` | Session lifetime and token validation |
| `**/middleware/**` | Often where auth checks are enforced for every route |
| `**/*permission*`, `**/*role*`, `**/*policy*` | Access rules |
| `**/cors*`, `**/csp*` (security headers) | Browser-side protections |

Ask: can a user now reach something they could not before? Are failures closed (deny) rather than open (allow)?

## Public API surface

| Pattern | Why it matters |
|---|---|
| `**/openapi*.{yaml,yml,json}`, `**/swagger*` | Contract with other teams |
| `**/routes/**`, `**/controllers/**`, `**/handlers/**` | HTTP endpoints |
| `**/*.proto`, `**/*.graphql`, `**/schemas/events/**` | gRPC, GraphQL and event contracts |
| `**/index.ts`, `**/public/**`, `**/sdk/**` | Exported library types |

Ask: is this change backward compatible? Removing or renaming a field, tightening validation, or changing a status code all break consumers.

## Also worth a mention

- Infrastructure as code: `**/*.tf`, `**/bicep/**`, `**/helm/**`, `**/k8s/**`
- CI and release config: `.github/workflows/**`, `Dockerfile`, `azure-pipelines.yml`
- Dependency manifests with major version bumps: `package.json`, `pom.xml`, `requirements*.txt`, `go.mod`
- Feature flag defaults
