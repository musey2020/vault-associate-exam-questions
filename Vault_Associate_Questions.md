# HashiCorp Vault Associate — Practice Questions

Total: 56 questions. The correct option in each question is marked with ✅, followed by a short explanation.
Note: answers to questions marked ⚠️ are less certain.

---

## 1. Transit datakey policy

Your application development team wants to use Vault to retrieve a generated data key from the transit engine for a shopping cart payment service. Which policy best meets this requirement for the application to retrieve a key?

1. `path "transit/datakey/paymentservice" { capabilities = ["read"] }`
2. `path "transit/datakey/paymentservice" { capabilities = ["create", "update", "delete", "list"] }` ✅
3. `path "transit/datakey/paymentservice" { capabilities = ["create", "list"] }`
4. `path "transit/datakey/paymentservice" { capabilities = ["create", "read", "update", "delete", "list"] }`

**Explanation:** Generating a data key is a `POST` to `transit/datakey/...`, which needs `update`. Only options 2 and 4 grant `update`. Option 2 is closer to least privilege because it does not add the unneeded `read`.

---

## 2. Transit key rotation

Rotating a transit encryption key results in a loss of access to previously encrypted data.

1. True
2. False ✅

**Explanation:** Older key versions stay in the keyring, so previously encrypted data can still be decrypted. Old data becomes inaccessible only if `min_decryption_version` is raised.

---

## 3. Scheduler — track & revoke access

Your organization would like to use a scheduler to track & revoke access granted to a job (by Vault) at completion. What auth-associated Vault object should be tracked to enable this behavior?

1. Authentication method
2. Lease ID
3. Token accessor ✅
4. Token ID

**Explanation:** A token accessor lets you look up, renew and revoke a token without exposing it, and it cannot be used to log in. Storing the token ID itself would be a security risk.

---

## 4. Policy creation error

When creating a policy, an error was thrown (screenshot in Exhibit). How do you fix this issue?

1. You must remove the wildcard (`*`) in the path.
2. Replace `write` with `put` in the capabilities list.
3. `sudo` is not a capability and must be removed.
4. Replace `write` with `create` in the capabilities list. ✅

**Explanation:** There is no `write` capability. Valid capabilities are `create`, `read`, `update`, `patch`, `delete`, `list`, `sudo` and `deny`. `sudo` and the `*` wildcard are both valid; `put` does not exist.

---

## 5. HTTP header

Which header should you use to make an authenticated request via the Vault HTTP API?

1. `X-Vault-Namespace`
2. `X-Vault-Token` ✅
3. `X-Vault-Request`
4. `Content-Type`

**Explanation:** The token is sent in `X-Vault-Token` (`Authorization: Bearer <token>` also works). `X-Vault-Namespace` selects a namespace.

---

## 6. KV v2 read (pick 2)

Which commands access the secret named `my-secret` from the KV V2 secrets engine mounted at `secret/`?

1. `vault read kv/my-secret`
2. `vault read secret/data/my-secret` ✅
3. `vault kv get secret/my-secret` ✅
4. `vault read kv/secret/my-secret`
5. `vault kv get secret my-secret`

**Explanation:** KV v2 stores data under `secret/data/...`, so the generic `vault read` needs the `data/` prefix. `vault kv get` adds it automatically. The other options use the wrong mount or invalid syntax.

---

## 7. Enable AppRole

Which command implements the AppRole authentication method?

1. `vault enable approle`
2. `vault mount enable approle`
3. `vault mount approle`
4. `vault auth enable approle` ✅

**Explanation:** Auth methods are enabled with `vault auth enable <type>`; secrets engines use `vault secrets enable`.

---

## 8. Vault Secrets Operator

Vault Secrets Operator can transform secret data to a format compatible with your application.

1. True ✅
2. False

**Explanation:** VSO supports secret transformation (the `transformation` section and the `SecretTransformation` CRD) using Go templates.

---

## 9. List endpoints

You need to give a role the ability to output all of the endpoints under the `secrets/apps/*` path. Which capability would work?

1. `update`
2. `read`
3. `list` ✅
4. `sudo`
5. None of these capabilities are correct.

**Explanation:** Listing the keys under a path requires `list`; `read` returns the data of a single secret.

---

## 10. Manually created Azure SQL credentials

You manually created some usernames and passwords for a Microsoft SQL database on Azure, and need to store these credentials in Vault. What secrets engine should you use for this?

1. Transit secrets engine
2. MSSQL database secrets engine
3. Azure secrets engine
4. Key/Value secrets engine version 2 ✅

**Explanation:** These are static, manually created credentials that only need to be stored, so KV is the right engine. The database engine generates dynamic credentials, and the Azure engine is for Azure service principals.

---

## 11. `*` wildcard

The `*` wildcard character allows you to denote any number of characters within a single path segment. (Exhibit: `path "secret/*/*/teamb"`)

1. True
2. False ✅

**Explanation:** A single path segment is matched with `+`, e.g. `secret/+/+/teamb`. `*` is a glob that only works at the end of a path and matches everything after it, including `/`.

---

## 12. Vault policies (pick 2)

Which are true about Vault policies?

1. Vault must be restarted in order for a policy change to take an effect.
2. The default policy can not be modified.
3. Policies deny by default (an empty policy grants no permission). ✅
4. You must use YAML to define policies.
5. Policies provide a declarative way to grant or forbid access to certain paths and operations in Vault. ✅

**Explanation:** Policy changes take effect immediately. The `default` policy can be modified but not deleted (`root` is the one that cannot be modified). Policies are written in HCL or JSON.

---

## 13. Secret `bar` — UI error ⚠️

You click on the secret `bar` in Image 1. Next, you see the message displayed in Image 2. What went wrong?

1. Your policy does not grant access to `read` this secret. ✅
2. Your policy does not grant access to `update` this secret.
3. The secret has no contents.
4. None of these describe the problem.

**Explanation:** The secret appears in the list (so `list` is granted), but opening it fails, so `read` is missing.

---

## 14. Auth method for DBAs

You are a database administrator. You need to use Vault to give other database administrators access to generate their own privileged database credentials. Corporate requirements state passwords must be frequently rotated, and manual configuration for new users inside Vault must be minimal. Which authentication method meets these requirements?

1. LDAP ✅
2. PKI
3. AppRole
4. Username and password

**Explanation:** The users are humans who can log in with their existing corporate accounts, with no per-user setup in Vault, and password rotation is handled by LDAP/AD policy. AppRole is for machines; userpass and PKI need manual per-user configuration.

---

## 15. LDAP login CLI

A screenshot is displayed in the Exhibit (UI: method LDAP, mount path `ldap-mo`, username `slartibartfast`). Which CLI command corresponds to the UI settings?

1. `vault -method=ldap -path=ldap-mo username=slartibartfast`
2. `vault login ldap -mount=ldap-mo username=slartibartfast`
3. `vault login -method=ldap -path=ldap-mo username=slartibartfast` ✅
4. `vault login -method=ldap -path=ldap-mo --username=slartibartfast`

**Explanation:** Option 1 is missing `login`. Option 2 uses a positional argument and `-mount`, which `vault login` does not support. Option 4 passes `username` as a flag instead of `key=value`.

---

## 16. `vault lease renew`

The `vault lease renew` command renews leases for dynamic secrets and tokens in Vault.

1. True
2. False ✅

**Explanation:** `vault lease renew` renews secret leases; tokens are renewed with `vault token renew`.

---

## 17. Danielle — KV v1 permission denied

Danielle needs to retrieve a secret from the KV v1 secrets engine stored in `secret/devteam/creds` using the Vault API. Oliver created the policy in the Exhibit (`path "secret/data/devteam/creds" { capabilities = ["read"] }`). When Danielle attempts to read the secret, she receives a permission denied error. What can Oliver do to the policy to ensure Danielle can read the secret?

1. Update the policy path to `"secret/devteam/creds"` to support the KV v1 secrets engine. ✅
2. Update the capabilities to `["read", "list"]` to support the API listing the secret.
3. Create a role in the userpass auth method and attach the policy to the role instead of to Danielle's username.
4. Create a new policy and update the capabilities to `["get"]` to support the Vault API.

**Explanation:** The `data/` prefix only exists in KV v2. For KV v1 the path is `secret/devteam/creds`, and `read` is enough. There is no `get` capability.

---

## 18. Revoke Azure SQL dynamic credential

You manage a Vault implementation integrated with Azure SQL to provide dynamic credentials for DBAs. A DBA requested a credential with `vault read azuresql/creds/dba_access`. The DBA has completed their work and would like to proactively remove the credential now. Which command should the DBA execute?

1. `vault delete azuresql/creds/dba_access`
2. `vault delete azuresql/creds/dba_access/2e5b1e0b-a081-c7e1-5622-39f58e79a719`
3. `vault lease revoke v-token-dba_access-...` (the username)
4. `vault lease revoke azuresql/creds/dba_access/2e5b1e0b-a081-c7e1-5622-39f58e79a719` ✅

**Explanation:** A dynamic credential is revoked early with `vault lease revoke` and its `lease_id`. Option 3 passes the username, not the lease ID, and `vault delete` does not revoke leases.

---

## 19. Dynamic vs static secrets engine

Which statement best describes how a dynamic secrets engine differs from a static secrets engine?

1. Dynamic secrets engines can generate short-lived credentials on demand, and can automatically revoke the credentials. ✅
2. You can configure a dynamic secrets engine faster than you can configure a static secrets engine.
3. Dynamic secrets engines store information in plain text, but static secrets engines encrypt information.
4. You can access a dynamic secrets engine without the need for an authentication method.

**Explanation:** Dynamic engines create credentials on request and revoke them when the lease expires. Vault never stores data in plain text, and every engine requires authentication.

---

## 20. Encryption at rest

Which of these encrypts Vault data at rest?

1. Vault key
2. Encryption key ✅
3. Root key
4. Unseal key

**Explanation:** Data in storage is encrypted by the encryption key (keyring). The root key encrypts the encryption key, and the unseal keys (or auto-unseal) decrypt the root key.

---

## 21. Seal configuration (pick 2)

Where do you set the Vault seal configuration?

1. Environment variables ✅
2. Vault API
3. Vault configuration file ✅
4. Cloud Provider KMS
5. Vault CLI

**Explanation:** The seal is configured in the `seal` stanza of the server config file, and some parameters can be supplied as environment variables (e.g. `VAULT_SEAL_TYPE`, `AWS_REGION`). The API and CLI do not configure the seal; a cloud KMS is only the service the seal uses.

---

## 22. Auto-auth & caching

Which of the following has auto authentication and Vault Agent Caching features?

1. Vault Agent ✅
2. Vault's in-memory database
3. The HashiCorp Consul storage backend
4. Vault server

**Explanation:** Vault Agent is a client-side daemon providing auto-auth (login and token renewal), caching of tokens and leases, and template rendering.

---

## 23. Dynamic secrets benefits (pick 2)

Which statements about the benefits of using dynamic or static secrets are true?

1. Dynamic secrets are more complex than static secrets.
2. Dynamic secrets can be versioned.
3. Dynamic secrets can be revoked immediately after they are used. ✅
4. Dynamic secrets are pre-provisioned.
5. Dynamic secrets can be assigned a maximum time to live (TTL). ✅

**Explanation:** Versioning is a KV v2 feature, not a feature of dynamic secrets. Dynamic secrets are created on demand, not pre-provisioned.

---

## 24. Lease renewal increment

Vault leases can be renewed based on what increment of time?

1. Seconds ✅
2. Minutes
3. Hours
4. Days

**Explanation:** The `increment` is given in seconds, e.g. `vault lease renew -increment=3600 <lease_id>`.

---

## 25. AppRole `max_lease_ttl` 2880h

The operations team configured the AppRole auth method with the settings in the Exhibit (`vault read sys/auth/approle/tune` shows `default_lease_ttl = 768h`, `max_lease_ttl = 768h`). A new application requires a `max_lease_ttl` of 2880 hours. What does the operations team need to do?

1. Create a new role with a `max_lease_ttl` of 2880 hours.
2. Update the `max_lease_ttl` on the auth mount. ✅
3. The maximum lease duration is 768 hours.
4. Allow the lease to be renewed 3 additional times.

**Explanation:** The mount's limit caps any value set on a role, so the mount limit must be raised first: `vault auth tune -max-lease-ttl=2880h approle/`.

---

## 26. Two clusters — flag vs env var

You manage two Vault clusters: `vault-cluster1.acme.corp` and `vault-cluster2.acme.corp`. You write a secret to the first cluster. You run the command again with `-address` pointing to cluster 1, while the terminal session defines `VAULT_ADDR` pointing to cluster 2. Why was the second attempt successful?

1. Flags take precedence over environment variables ✅
2. `VAULT_CLUSTER_ADDR` needs to be provided
3. Vault listener is misconfigured
4. Environment variables take precedence over flags

**Explanation:** In the Vault CLI, a flag always overrides the matching environment variable, so the command went to the address given in the flag.

---

## 27. `sudo` capability

What is the purpose of adding the `sudo` capability in a Vault policy?

1. Provides access to the `root` token.
2. Grants access to root-protected paths. ✅
3. Allows access to any path, regardless of any other defined `deny` capabilities.
4. Allows access to subscribe to events.

**Explanation:** `sudo` is required, together with the other needed capabilities, for root-protected paths such as `sys/audit` and `sys/raw`. It never overrides `deny` and does not give access to the root token.

---

## 28. Policy path matching

How do you write a policy that matches any part of a secret path?

1. Use `+` to match any part of the path, including the end of the path.
2. Use `*` to match any part of the path, and `+` at the end of the path.
3. Use `+` to match any part of the path, and `*` at the end of the path. ✅
4. Use `*` to match any part of the path, including the end of the path.

**Explanation:** `+` matches a single segment anywhere in the path; `*` is a prefix glob allowed only at the end. Example: `secret/+/teamb/*`.

---

## 29. Orphan tokens ⚠️

You can create orphan tokens using the Vault CLI, API, and UI.

1. True
2. False ✅

**Explanation:** Orphan tokens are created with the CLI (`vault token create -orphan`) and the API (`auth/token/create-orphan`). The Vault UI has no token creation form (only the built-in web CLI console, which is effectively the CLI).

---

## 30. NOT a benefit of dynamic secrets

Which of these is **not** a benefit of dynamic secrets?

1. Minimizes damage of credentials leaking.
2. Ensures that administrators can see every password used. ✅
3. Replaces cumbersome password rotation tools and practices.
4. Supports systems which do not natively provide a method of expiring credentials.

**Explanation:** Dynamic secrets aim to keep credentials away from people, administrators included. The other three are real benefits.

---

## 31. Wrapped token login error

You have been given the CLI output in the Exhibit (it contains `wrapping_token`, `wrapping_accessor`, `wrapping_token_ttl`, ...). When you try to log into Vault using the information provided, you receive: `Error authenticating: error looking up token ... GET /v1/auth/token/lookup-self Code: 403 permission denied`. What is the most likely cause?

1. The policy attached to the token does not allow logins.
2. You need to select the correct auth method for the token.
3. The token TTL has expired.
4. You need to unwrap the token. ✅

**Explanation:** The token you were given is a response-wrapping token and cannot be used to log in directly. Run `vault unwrap <wrapping_token>` first, then log in with the real token it returns.

---

## 32. Orphan batch tokens

Orphan batch tokens can only be used on the cluster where it was created.

1. True
2. False ✅

**Explanation:** Orphan batch tokens also work on replicated clusters, such as a performance secondary. Non-orphan batch tokens are the ones limited to the cluster where they were created, because their parent lives there.

---

## 33. Purpose of auth methods

What is the primary purpose and functionality of authentication methods in Vault?

1. A mechanism to validate the identity of a client. ✅
2. Multi-factor Authentication (MFA) access to Vault paths.
3. Models for how to configure modern applications to use encryption as a service.
4. Vault authentication methods add all of these functionalities.

**Explanation:** Auth methods verify who the client is and, on success, issue a token with policies. MFA is a separate feature, and encryption as a service is the Transit engine.

---

## 34. Entity alias ⚠️

An entity cannot have more than one ______ for a particular authentication backend.

1. group
2. alias ✅
3. batch token
4. All of the above are correct

**Explanation:** An entity can have only one alias per auth method (mount), but it can have aliases on several different auth methods (e.g. one in LDAP and one in userpass).

---

## 35. Secrets engine functions

Which of these functions can a secrets engine in Vault perform?

1. Encrypt data
2. Store secrets
3. Assign identity
4. All of the above can be performed by a secrets engine in Vault ✅

**Explanation:** Transit encrypts data, KV stores secrets, and the built-in Identity secrets engine manages entities and groups and issues OIDC identity tokens.

---

## 36. Batch tokens

Which is true about batch tokens?

1. Batch tokens allow a client some functionality while not requiring storage in Vault. ✅
2. Batch tokens support all features such as renewal, revocation, creating child tokens, and more.
3. Batch tokens are heavier weight compared to service tokens.
4. All of the above are true.

**Explanation:** Batch tokens are lightweight encrypted blobs that are not written to storage. They cannot be renewed, revoked individually or used to create child tokens.

---

## 37. Token TTL expires

What happens when a token's time-to-live (TTL) expires?

1. The token reverts to the parent token's TTL.
2. The token is no longer valid. ✅
3. The token's TTL switches to the `max_ttl` setting.
4. The token is automatically renewed.
5. The token becomes read-only, and other permissions are revoked.

**Explanation:** When the TTL expires, Vault revokes the token automatically, together with its child tokens and leases.

---

## 38. Least relevant ACL question

You are gathering requirements from an application owner for a Vault ACL policy. Which question is the least relevant to designing the policy?

1. Which programming language does your team use to build the application? ✅
2. Does your application need to create or renew its own tokens?
3. What secrets paths does your application read at runtime?
4. Does your application need to generate dynamic database credentials?

**Explanation:** Policies are built from paths and capabilities; the programming language has no effect on them. The other three questions directly shape the policy.

---

## 39. Root token permissions ⚠️

Which of the following best describes the permissions of a root token?

1. Has no permission within Vault
2. Can perform any operation within Vault ✅
3. Enables authentication methods
4. Generates another root token
5. Seals Vault

**Explanation:** The root token has the `root` policy, which allows any operation. Options 3–5 are only some of the things it can do, so option 2 is the best description.

---

## 40. Transit — NOT true

Which of these is **not** true of Vault's transit secrets engine?

1. It doesn't store the data sent to the secrets engine.
2. It is able to act as a source of random bytes.
3. It is able to sign and verify data, generate hashes, and HMACs of data.
4. It requires developers to embed cryptographic libraries into their applications. ✅

**Explanation:** The point of Transit is that developers do *not* need crypto libraries: encryption is done as a service through the Vault API. The other statements are true (`transit/random`, sign/verify, hash, HMAC; data is not stored).

---

## 41. Unsealing a cluster

Unsealing a single Vault node in a cluster automatically unseals all other servers in the cluster.

1. True
2. False ✅

**Explanation:** Each node must be unsealed separately. Auto-unseal (KMS, HSM, etc.) is used to automate this.

---

## 42. Shamir unseal keys

When unsealing Vault, each Shamir's unseal key **should** be entered:

1. By different administrators, each connecting from different computers. ✅
2. Sequentially, from one system that all of the administrators are in front of.
3. At the command line, in one single command.
4. While encrypted, with each administrator's PGP key.

**Explanation:** Shamir's purpose is that no single person holds all the key shares. Unseal is stateful, so each administrator can submit their share from their own machine. PGP encryption is used when *distributing* the keys; during unseal the key is entered decrypted.

---

## 43. Static credentials risk

Which risk of using static, long-lived secrets can be mitigated by using Vault dynamic secrets engines?

1. Static credentials generate too much network traffic and slow API response times.
2. Static credentials are too complex for human operators to recall.
3. Static credentials can only be used once before a new one must be requested.
4. Static credentials can get shared, stored in code, or remain active long after needed. ✅

**Explanation:** Dynamic secrets are short-lived, unique per client and revoked automatically when the TTL ends, which limits this risk.

---

## 44. Token with 30m TTL, no max TTL

Which flag creates a non-root token with time-to-live (TTL) set to 30 minutes, but with no max TTL?

1. `-explicit-max-ttl=0`
2. `-ttl=30m`
3. `-orphan`
4. None of these is the correct flag ✅

**Explanation:** This is a periodic token, created with `-period=30m`; each renewal resets the TTL to 30 minutes. `-ttl=30m` does not remove the max TTL, `-explicit-max-ttl=0` does not set a 30-minute TTL, and `-orphan` only removes the parent relationship.

---

## 45. Integrated Storage data loss

What Vault feature helps recover from potential data loss when using Integrated Storage?

1. Cluster node health check
2. Snapshot ✅
3. Enabling audit devices
4. Dead server cleanup

**Explanation:** Raft snapshots are saved with `vault operator raft snapshot save` and restored with `vault operator raft snapshot restore`. Health checks and dead server cleanup manage cluster state but do not restore data.

---

## 46. Protect a secret from a trusted entity

Which will protect a secret provided by a trusted entity?

1. Logging
2. Event handling
3. Response wrapping ✅
4. Randomization

**Explanation:** Response wrapping returns a single-use wrapping token with a short TTL instead of the secret. If someone intercepts and uses it, the real recipient cannot unwrap it and immediately knows the secret was compromised.

---

## 47. AppRole login command ⚠️

A command is displayed in the Exhibit (`vault write auth/approle/login role_id=... secret_id=...`; the output has been trimmed). Which statement describes what occurs during this operation?

1. Configures the AppRole auth method with a token that can not be renewed.
2. Authenticates the client using the AppRole auth method and provides a batch token.
3. Authenticates the client using the AppRole auth method and provides a service token. ✅
4. Configures the AppRole auth method with user-specified role ID and secret ID.

**Explanation:** The command is a login, not configuration. The returned token starts with `hvs.` and the output includes a `token_accessor`, which means a service token. Batch tokens start with `hvb.` and have no accessor.

---

## 48. HCP base namespace

The base namespace for HCP Vault Dedicated clusters is `admin`.

1. True ✅
2. False

**Explanation:** HCP Vault Dedicated users cannot access the root namespace; all work happens in `admin` and its child namespaces (hence `VAULT_NAMESPACE=admin`).

---

## 49. HCP DR replication

HCP Vault Dedicated automatically enables cross-region disaster recovery replication.

1. True
2. False ✅

**Explanation:** Cross-region DR replication must be configured separately (Plus tier). By default a cluster is deployed across availability zones within one region.

---

## 50. Machine-oriented auth

Which of these is a machine-oriented Vault authentication backend?

1. GitHub
2. AppRole ✅
3. Okta
4. Transit

**Explanation:** AppRole is designed for machines and applications (`role_id` + `secret_id`). GitHub and Okta are for humans, and Transit is a secrets engine, not an auth method.

---

## 51. Required parameters ⚠️

Vault ACL policies allow you to specify required parameters for a given path.

1. True ✅
2. False

**Explanation:** Policies support `required_parameters`, as well as `allowed_parameters` and `denied_parameters`:

```hcl
path "secret/foo" {
  capabilities        = ["create"]
  required_parameters = ["bar", "baz"]
}
```

---

## 52. `vault lease revoke -prefix aws/`

What effect will the Vault command below have when trying to revoke a lease? `vault lease revoke -prefix aws/`

1. Disables all dynamic secrets that are configured for AWS from issuing new leases.
2. Removes all leases that are prefixed with `aws/`. ✅
3. Fails because it does not contain a list of lease IDs.
4. Removes all leases that are prefixed with `aws/`, if a list of lease IDs is provided.

**Explanation:** `-prefix` revokes every lease under the given prefix at once (it requires `sudo`). No list of lease IDs is needed, and the AWS engine keeps issuing new leases afterwards.

---

## 53. AppRole configuration from screenshot ⚠️ (answer not confirmed)

A screenshot is shown in the Exhibit. Which statement describes this AppRole auth method configuration?

1. Generates batch tokens with TTL set to 5 minutes.
2. Enabled at the `auth_approle_f23dd79f` path.
3. Generates multiple tokens with TTL set to 5 minutes.
4. Enabled at the `App1` path.
5. Generates token with the `approle` policy attached.

**Explanation:** The answer depends on the Token Type, TTL, Path and Policies fields in the exhibit. Option 2 is almost certainly wrong, because `auth_approle_...` is the mount accessor, not the path.

---

## 54. Performance replication

What benefit does performance replication offer in Vault?

1. Allows bursting to HCP Vault Dedicated when additional performance is required.
2. Automatic failover to a secondary cluster when the primary cluster fails.
3. Increases read throughput within the primary cluster by taking advantage of resources on standby nodes.
4. Provides localized read and write access to Vault data for scaling. ✅

**Explanation:** Performance secondaries serve clients locally in other regions: reads are served locally, and writes are handled locally or forwarded to the primary. Option 2 describes DR replication; option 3 describes performance standby nodes.

---

## 55. Enable versioned KV at `my-secrets`

Which CLI command would enable a versioned key value store secrets engine in Vault at path `my-secrets`?

1. `vault secrets enable -version=2 kv`
2. `vault secrets enable -path="my-secrets" kv-v2` ✅
3. `vault secrets enable -path="my-secrets" kv`
4. `vault auth enable userpass`

**Explanation:** `kv-v2` is the versioned KV engine and `-path` mounts it at `my-secrets`. Option 1 mounts at the default `kv/`, option 3 is KV v1 (not versioned), and option 4 is an auth method.

---

## 56. AWS RDS settings management

You're a Vault admin and are asked to recommend a method to provide credentials for users to manage the settings for an AWS RDS (Amazon Web Services Relational Database Service) instance:
- Users must be able to manage the RDS instance size and type, but not access the data.
- Credentials must be automatically revoked after a specified period.

Which secrets engine meets these requirements?

1. Use the Cubbyhole secrets engine to share AWS access and secret key.
2. Use the K/V secrets engine to share AWS access and secret key.
3. Use the AWS secrets engine to generate dynamic credentials and provide a TTL. ✅
4. Use the Database secrets engine to generate dynamic credentials and provide a TTL.

**Explanation:** Changing instance size and type is an AWS API (IAM) permission, not access inside the database. The AWS engine issues dynamic IAM credentials with a TTL. The Database engine creates users inside the database, which would give access to the data.

---

## Answer key

| # | Answer | # | Answer | # | Answer | # | Answer |
|---|---|---|---|---|---|---|---|
| 1 | 2 | 15 | 3 | 29 | 2 (False) | 43 | 4 |
| 2 | 2 (False) | 16 | 2 (False) | 30 | 2 | 44 | 4 |
| 3 | 3 | 17 | 1 | 31 | 4 | 45 | 2 |
| 4 | 4 | 18 | 4 | 32 | 2 (False) | 46 | 3 |
| 5 | 2 | 19 | 1 | 33 | 1 | 47 | 3 |
| 6 | 2, 3 | 20 | 2 | 34 | 2 | 48 | 1 (True) |
| 7 | 4 | 21 | 1, 3 | 35 | 4 | 49 | 2 (False) |
| 8 | 1 (True) | 22 | 1 | 36 | 1 | 50 | 2 |
| 9 | 3 | 23 | 3, 5 | 37 | 2 | 51 | 1 (True) |
| 10 | 4 | 24 | 1 | 38 | 1 | 52 | 2 |
| 11 | 2 (False) | 25 | 2 | 39 | 2 | 53 | ? |
| 12 | 3, 5 | 26 | 1 | 40 | 4 | 54 | 4 |
| 13 | 1 | 27 | 2 | 41 | 2 (False) | 55 | 2 |
| 14 | 1 | 28 | 3 | 42 | 1 | 56 | 3 |
