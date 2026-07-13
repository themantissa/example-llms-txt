# MongoDB Security Reference

> MongoDB provides multiple layers of security: network isolation, authentication, authorization (RBAC), transport encryption (TLS), encryption at rest, and in-use encryption (Client-Side Field Level Encryption and Queryable Encryption). Use all layers together in production.

## Core Docs

- [Atlas Security Overview](https://www.mongodb.com/docs/atlas/security/)
- [Atlas Authentication Guidance](https://www.mongodb.com/docs/atlas/architecture/current/auth/authentication/)
- [Authorization and Authentication Examples](https://www.mongodb.com/docs/atlas/architecture/current/auth/auth-examples/): Code examples for all Atlas auth mechanisms.
- [Atlas Authorization Guidance](https://www.mongodb.com/docs/atlas/architecture/current/auth/authorization/)
- [Atlas Data Encryption Guidance](https://www.mongodb.com/docs/atlas/architecture/current/data-encryption/)
- [Configure Database Users](https://www.mongodb.com/docs/atlas/security-add-mongodb-users/)
- [MongoDB Security Checklist (self-managed)](https://www.mongodb.com/docs/manual/administration/security-checklist/)

---

## Authentication

Authentication verifies identity. MongoDB supports several mechanisms.

### SCRAM (username/password)
The default. SCRAM-SHA-256 is used for MongoDB 4.0+. Acceptable for development and test; use stronger options in production.

Connection string with SCRAM:
```
mongodb+srv://username:password@cluster.mongodb.net/dbname
```

Atlas setup: https://www.mongodb.com/docs/atlas/security-add-mongodb-users/

### X.509 / mTLS
Certificate-based authentication. Recommended for production workloads where OIDC/Workload Identity Federation is not available. Provides mutual TLS (client and server both authenticate).

- Docs: https://www.mongodb.com/docs/atlas/security-self-managed-x509/
- The authentication database for X.509 users is `$external`.

### AWS IAM
Authenticate using AWS IAM roles or users. Recommended for applications running on AWS (EC2, Lambda, ECS). Uses the `MONGODB-AWS` auth mechanism.

```
mongodb+srv://cluster.mongodb.net/dbname?authMechanism=MONGODB-AWS
```

- Set `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, optionally `AWS_SESSION_TOKEN` as environment variables, or use EC2 instance profile.
- Docs: https://www.mongodb.com/docs/atlas/security-iam-authentication/

### Workload Identity Federation (OIDC)
Industry-standard OAuth2/OIDC. Recommended for production. Enables short-lived tokens and removes the need to manage long-lived credentials. Supports AWS, Azure, and GCP workload identities.

- Docs: https://www.mongodb.com/docs/atlas/security/workload-identity-federation/

### Federated Authentication (Atlas UI)
For human users accessing the Atlas control plane. Manages authentication through a central identity provider (IdP) such as Okta or Azure AD. MFA is required for Atlas credentials.

- Docs: https://www.mongodb.com/docs/atlas/security/federated-authentication/

### Service Accounts (Atlas Administration API)
For programmatic access to the Atlas Administration API. Service accounts use OAuth2 and issue short-lived access tokens. Preferred over API keys.

- Docs: https://www.mongodb.com/docs/atlas/security/service-accounts/

---

## Network Security

### IP Access List (Atlas)
Atlas requires you to allowlist IP addresses that can connect. Required for all Atlas deployments.

- Allowlist your application server's IP address.
- For development, allowlist `0.0.0.0/0` only temporarily (not production).
- Use Atlas VPC Peering or Private Link for production.
- Docs: https://www.mongodb.com/docs/atlas/security/ip-access-list/

### VPC Peering (Atlas)
Connect your Atlas cluster to your cloud VPC (AWS, Azure, GCP) without traversing the public internet.
- Docs: https://www.mongodb.com/docs/atlas/security-vpc-peering/

### Private Link / Private Endpoint (Atlas)
One-way private connection from your VPC to Atlas. Supported on AWS (PrivateLink), Azure (Private Link), GCP (Private Service Connect).
- Docs: https://www.mongodb.com/docs/atlas/security-private-endpoint/

---

## Authorization (Role-Based Access Control)

RBAC controls what authenticated users can do. Assign roles to database users.

### Built-in Atlas Roles

| Role | Access Level |
|---|---|
| `atlasAdmin` | Full admin access |
| `readWriteAnyDatabase` | Read/write on all databases |
| `readAnyDatabase` | Read-only on all databases |
| `dbAdmin` | Database administration (no data read/write) |
| `read` | Read-only on a specific database |
| `readWrite` | Read/write on a specific database |

### Custom Roles
Define fine-grained roles with specific privileges on specific collections:
- Docs: https://www.mongodb.com/docs/atlas/security/add-mongodb-roles/

### Principle of Least Privilege
Grant only the permissions required. For read-only applications, use a `read` role. Avoid `atlasAdmin` in application connection strings.

### Collection-Level Access
You can restrict users to specific collections within a database:
```json
{
  "role": "read",
  "db": "mydb",
  "collection": "public_data"
}
```

---

## Transport Encryption (TLS/SSL)

All Atlas connections use TLS 1.2 or 1.3 by default — no configuration needed. Data in transit between client and server is always encrypted on Atlas.

For self-managed deployments, configure TLS in `mongod.conf`:
```yaml
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /path/to/server.pem
    CAFile: /path/to/ca.pem
```
Docs: https://www.mongodb.com/docs/manual/tutorial/configure-ssl/

---

## Encryption at Rest

### Atlas
Atlas encrypts all data at rest by default using AES-256. Managed by the cloud provider (AWS, Azure, GCP) with no configuration required.

**Customer-Managed Keys (CMK)**: Optionally manage your own encryption keys using your cloud provider's KMS (AWS KMS, Azure Key Vault, GCP KMS):
- Docs: https://www.mongodb.com/docs/atlas/security-kms-encryption/

### Self-Managed (Enterprise only)
MongoDB Enterprise supports native WiredTiger encryption at rest using AES-256-CBC via OpenSSL. Requires external key management via KMIP or a local keyfile.
- Docs: https://www.mongodb.com/docs/manual/core/security-encryption-at-rest/

---

## In-Use Encryption (Client-Side)

Encrypt data before it leaves the client. The database server never sees plaintext values. Two options:

### Client-Side Field Level Encryption (CSFLE)
Encrypts individual document fields on the client. Data is encrypted throughout its lifecycle (in transit, at rest, in use, in logs, in backups). Supports deterministic encryption (queryable by exact match) and random encryption (non-queryable, stronger).

- Supports: Node.js, Python, Java, C#, Go (and others).
- Requires: A compatible driver and the `libmongocrypt` library.
- Key management: AWS KMS, Azure Key Vault, GCP KMS, HashiCorp Vault, local keyfile (dev only).
- Docs: https://www.mongodb.com/docs/manual/core/csfle/

```js
// Node.js CSFLE example (simplified)
const client = new MongoClient(uri, {
  autoEncryption: {
    keyVaultNamespace: "encryption.__keyVault",
    kmsProviders: { aws: { accessKeyId: "...", secretAccessKey: "..." } },
    encryptedFieldsMap: {
      "mydb.users": {
        fields: [{ path: "ssn", bsonType: "string", queries: [{ queryType: "equality" }] }]
      }
    }
  }
});
```

### Queryable Encryption
Next-generation in-use encryption. Fields are stored as fully randomized ciphertext on the server but are still queryable. The server has no knowledge of the data it processes. Supports equality and range queries; prefix/suffix/substring in Public Preview.

- Available in: MongoDB 7.0+ (GA); 6.0+ (Early Access).
- Requires: A Queryable Encryption-compatible driver and the `crypt_shared` or `mongocryptd` library.
- Docs: https://www.mongodb.com/docs/manual/core/queryable-encryption/
- Quick Start: https://www.mongodb.com/docs/manual/core/queryable-encryption/quick-start/

**Important**: You cannot use CSFLE and Queryable Encryption on the same collection fields.

---

## Auditing

Track database operations for compliance and forensics.

- **Atlas**: Built-in audit log. Configure in Atlas UI → Cluster → Audit Log.
- **Self-managed**: Configure `mongod` with `--auditDestination` and `--auditFormat`. Requires MongoDB Enterprise.
- Docs: https://www.mongodb.com/docs/atlas/database-auditing/

---

## Secrets Management

Never hardcode connection strings or credentials. Use:
- Environment variables (minimum viable approach)
- AWS Secrets Manager, Azure Key Vault, GCP Secret Manager
- HashiCorp Vault
- Kubernetes Secrets

Atlas also supports pulling secrets from external providers for database user credentials.

---

## Security Summary: Recommended Configuration

| Layer | Development | Production |
|---|---|---|
| Authentication | SCRAM | X.509 or Workload Identity Federation (OIDC) |
| Authorization | readWrite on one DB | Least-privilege custom roles |
| Network | IP allowlist with your IP | VPC Peering or Private Endpoint |
| Transport | TLS (Atlas default) | TLS (Atlas default) |
| Encryption at rest | Atlas default | Atlas default + CMK |
| In-use encryption | None | CSFLE or Queryable Encryption on sensitive fields |
| Auditing | Optional | Required for compliance |

---

## Further Reading

- [Atlas Security Checklist](https://www.mongodb.com/docs/atlas/security/security-checklist/)
- [MongoDB Security Manual (self-managed)](https://www.mongodb.com/docs/manual/security/)
- [Queryable Encryption Tutorials](https://www.mongodb.com/docs/manual/core/queryable-encryption/tutorials/)
- [RBAC Reference](https://www.mongodb.com/docs/manual/reference/built-in-roles/)
