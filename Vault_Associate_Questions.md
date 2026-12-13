# HashiCorp Vault Associate — Practice Questions

Cəmi: 56 sual. Hər sualda düzgün variant ✅ ilə işarələnib. Altında qısa izah var.
Qeyd: ⚠️ işarəli suallarda şəkil bulanıq idi, cavab ehtimala əsaslanır.

---

## 1. Transit datakey policy

Your application development team wants to use Vault to retrieve a generated data key from the transit engine for a shopping cart payment service. Which policy best meets this requirement for the application to retrieve a key?

1. `path "transit/datakey/paymentservice" { capabilities = ["read"] }`
2. `path "transit/datakey/paymentservice" { capabilities = ["create", "update", "delete", "list"] }` ✅
3. `path "transit/datakey/paymentservice" { capabilities = ["create", "list"] }`
4. `path "transit/datakey/paymentservice" { capabilities = ["create", "read", "update", "delete", "list"] }`

**İzah:** `POST transit/datakey/...` üçün `update` lazımdır. `update` 2 və 4-də var. 2-ci variantda lazımsız `read` yoxdur, ona görə ən az icazə prinsipinə o uyğun gəlir.

---

## 2. Transit key rotation

Rotating a transit encryption key results in a loss of access to previously encrypted data.

1. True
2. False ✅

**İzah:** Köhnə versiyalar keyring-də qalır, köhnə data deşifrə olunur. Yalnız `min_decryption_version` qaldırılsa əlçatmaz olar.

---

## 3. Scheduler — track & revoke access

Your organization would like to use a scheduler to track & revoke access granted to a job (by Vault) at completion. What auth-associated Vault object should be tracked to enable this behavior?

1. Authentication method
2. Lease ID
3. Token accessor ✅
4. Token ID

**İzah:** Accessor ilə token-i açmadan lookup/renew/revoke etmək olur, amma onunla login olmaq olmur.

---

## 4. Policy creation error

When creating a policy, an error was thrown (screenshot in Exhibit). How do you fix this issue?

1. You must remove the wildcard (`*`) in the path.
2. Replace `write` with `put` in the capabilities list.
3. `sudo` is not a capability and must be removed.
4. Replace `write` with `create` in the capabilities list. ✅

**İzah:** `write` capability yoxdur. Mövcud olanlar: `create, read, update, patch, delete, list, sudo, deny`.

---

## 5. HTTP header

Which header should you use to make an authenticated request via the Vault HTTP API?

1. `X-Vault-Namespace`
2. `X-Vault-Token` ✅
3. `X-Vault-Request`
4. `Content-Type`

---

## 6. KV v2 read (2 cavab)

Which commands access the secret named `my-secret` from the KV V2 secrets engine mounted at `secret/`? *(Pick 2)*

1. `vault read kv/my-secret`
2. `vault read secret/data/my-secret` ✅
3. `vault kv get secret/my-secret` ✅
4. `vault read kv/secret/my-secret`
5. `vault kv get secret my-secret`

**İzah:** KV v2-də ümumi `read` əmri ilə `data/` prefiksi yazılmalıdır. `vault kv get` onu özü əlavə edir.

---

## 7. Enable AppRole

Which command implements the AppRole authentication method?

1. `vault enable approle`
2. `vault mount enable approle`
3. `vault mount approle`
4. `vault auth enable approle` ✅

---

## 8. Vault Secrets Operator

Vault Secrets Operator can transform secret data to a format compatible with your application.

1. True ✅
2. False

**İzah:** VSO-da `transformation` / `SecretTransformation` (Go templates) var.

---

## 9. List endpoints

You need to give a role the ability to output all of the endpoints under the `secrets/apps/*` path. Which capability would work?

1. `update`
2. `read`
3. `list` ✅
4. `sudo`
5. None of these capabilities are correct.

---

## 10. Manually created Azure SQL credentials

You manually created some usernames and passwords for a Microsoft SQL database on Azure, and need to store these credentials in Vault. What secrets engine should you use for this?

1. Transit secrets engine
2. MSSQL database secrets engine
3. Azure secrets engine
4. Key/Value secrets engine version 2 ✅

**İzah:** Bunlar statik, əl ilə yaradılmış credential-lardır, sadəcə saxlanmalıdır. Ona görə KV istifadə olunur.

---

## 11. `*` wildcard

The `*` wildcard character allows you to denote any number of characters within a single path segment. (Exhibit: `path "secret/*/*/teamb"`)

1. True
2. False ✅

**İzah:** Tək seqment üçün `+` istifadə olunur. `*` yalnız path-in sonunda glob kimi işləyir.

---

## 12. Vault policies (2 cavab)

Which are true about Vault policies? *(Pick 2)*

1. Vault must be restarted in order for a policy change to take an effect.
2. The default policy can not be modified.
3. Policies deny by default (an empty policy grants no permission). ✅
4. You must use YAML to define policies.
5. Policies provide a declarative way to grant or forbid access to certain paths and operations in Vault. ✅

**İzah:** Dəyişiklik dərhal tətbiq olunur. `default` policy dəyişdirilə bilər. Policy HCL/JSON ilə yazılır.

---

## 13. Secret `bar` — UI error ⚠️

You click on the secret `bar` in Image 1. Next, you see the message displayed in Image 2. What went wrong?

1. Your policy does not grant access to `read` this secret. ✅
2. Your policy does not grant access to `update` this secret.
3. The secret has no contents.
4. None of these describe the problem.

**İzah:** Secret siyahıda görünür (`list` var), amma açılmır (`read` yoxdur).

---

## 14. Auth method for DBAs

You are a database administrator. You need to use Vault to give other database administrators access to generate their own privileged database credentials. Corporate requirements state passwords must be frequently rotated, and manual configuration for new users inside Vault must be minimal. Which authentication method meets these requirements?

1. LDAP ✅
2. PKI
3. AppRole
4. Username and password

**İzah:** İstifadəçilər insanlardır və korporativ hesabla daxil olurlar, Vault-da əl ilə konfiqurasiya tələb olunmur. AppRole isə maşınlar üçündür.

---

## 15. LDAP login CLI

A screenshot is displayed in the Exhibit (UI: Method LDAP, mount path `ldap-mo`, username `slartibartfast`). Which CLI command corresponds to the UI settings?

1. `vault -method=ldap -path=ldap-mo username=slartibartfast`
2. `vault login ldap -mount=ldap-mo username=slartibartfast`
3. `vault login -method=ldap -path=ldap-mo username=slartibartfast` ✅
4. `vault login -method=ldap -path=ldap-mo --username=slartibartfast`

---

## 16. `vault lease renew`

The `vault lease renew` command renews leases for dynamic secrets and tokens in Vault.

1. True
2. False ✅

**İzah:** Token-lər `vault token renew` ilə yenilənir.

---

## 17. Danielle — KV v1 permission denied

Danielle needs to retrieve a secret from the KV v1 secrets engine stored in `secret/devteam/creds` using the Vault API. Oliver created the policy in the Exhibit (`path "secret/data/devteam/creds" { capabilities = ["read"] }`). When Danielle attempts to read the secret, she receives a permission denied error. What can Oliver do to the policy?

1. Update the policy path to `"secret/devteam/creds"` to support the KV v1 secrets engine. ✅
2. Update the capabilities to `["read", "list"]` to support the API listing the secret.
3. Create a role in the userpass auth method and attach the policy to the role instead of to Danielle's username.
4. Create a new policy and update the capabilities to `["get"]` to support the Vault API.

**İzah:** `data/` prefiksi yalnız KV v2-də olur.

---

## 18. Revoke Azure SQL dynamic credential

A DBA requested a credential via `vault read azuresql/creds/dba_access`. The DBA has completed their work and would like to proactively remove the credential now. Which command should the DBA execute?

1. `vault delete azuresql/creds/dba_access`
2. `vault delete azuresql/creds/dba_access/2e5b1e0b-a081-c7e1-5622-39f58e79a719`
3. `vault lease revoke v-token-dba_access-...` (username)
4. `vault lease revoke azuresql/creds/dba_access/2e5b1e0b-a081-c7e1-5622-39f58e79a719` ✅

---

## 19. Dynamic vs static secrets engine

Which statement best describes how a dynamic secrets engine differs from a static secrets engine?

1. Dynamic secrets engines can generate short-lived credentials on demand, and can automatically revoke the credentials. ✅
2. You can configure a dynamic secrets engine faster than you can configure a static secrets engine.
3. Dynamic secrets engines store information in plain text, but static secrets engines encrypt information.
4. You can access a dynamic secrets engine without the need for an authentication method.

---

## 20. Encryption at rest

Which of these encrypts Vault data at rest?

1. Vault key
2. Encryption key ✅
3. Root key
4. Unseal key

**İzah:** Encryption key datanı şifrələyir, root key encryption key-i şifrələyir, unseal key-lər isə root key-i açır.

---

## 21. Seal configuration (2 cavab)

Where do you set the Vault seal configuration? *(Pick 2)*

1. Environment variables ✅
2. Vault API
3. Vault configuration file ✅
4. Cloud Provider KMS
5. Vault CLI

---

## 22. Auto-auth & caching

Which of the following has auto authentication and Vault Agent Caching features?

1. Vault Agent ✅
2. Vault's in-memory database
3. The HashiCorp Consul storage backend
4. Vault server

---

## 23. Dynamic secrets benefits (2 cavab)

Which statements about the benefits of using dynamic or static secrets are true? *(Pick 2)*

1. Dynamic secrets are more complex than static secrets.
2. Dynamic secrets can be versioned.
3. Dynamic secrets can be revoked immediately after they are used. ✅
4. Dynamic secrets are pre-provisioned.
5. Dynamic secrets can be assigned a maximum time to live (TTL). ✅

---

## 24. Lease renewal increment

Vault leases can be renewed based on what increment of time?

1. Seconds ✅
2. Minutes
3. Hours
4. Days

---

## 25. AppRole `max_lease_ttl` 2880h

The AppRole auth mount tune shows `default_lease_ttl = 768h`, `max_lease_ttl = 768h`. A new application requires a `max_lease_ttl` of 2880 hours. What does the operations team need to do?

1. Create a new role with a `max_lease_ttl` of 2880 hours.
2. Update the `max_lease_ttl` on the auth mount. ✅
3. The maximum lease duration is 768 hours.
4. Allow the lease to be renewed 3 additional times.

**İzah:** Mount limiti role-dakı dəyəri məhdudlaşdırır. Həll: `vault auth tune -max-lease-ttl=2880h approle/`

---

## 26. Two clusters — flag vs env var

You manage two Vault clusters. `VAULT_ADDR` points to cluster-2, but you run the command with `-address` set to cluster-1. Why was the second attempt successful?

1. Flags take precedence over environment variables ✅
2. `VAULT_CLUSTER_ADDR` needs to be provided
3. Vault listener is misconfigured
4. Environment variables take precedence over flags

---

## 27. `sudo` capability

What is the purpose of adding the `sudo` capability in a Vault policy?

1. Provides access to the `root` token.
2. Grants access to root-protected paths. ✅
3. Allows access to any path, regardless of any other defined `deny` capabilities.
4. Allows access to subscribe to events.

---

## 28. Policy path matching

How do you write a policy that matches any part of a secret path?

1. Use `+` to match any part of the path, including the end of the path.
2. Use `*` to match any part of the path, and `+` at the end of the path.
3. Use `+` to match any part of the path, and `*` at the end of the path. ✅
4. Use `*` to match any part of the path, including the end of the path.

---

## 29. Orphan tokens

You can create orphan tokens using the Vault CLI, API, and UI.

1. True
2. False ✅ ⚠️

**İzah:** CLI (`-orphan`) və API (`auth/token/create-orphan`) ilə olur. UI-da token yaratmaq üçün forma yoxdur.

---

## 30. NOT a benefit of dynamic secrets

Which of these is **not** a benefit of dynamic secrets?

1. Minimizes damage of credentials leaking.
2. Ensures that administrators can see every password used. ✅
3. Replaces cumbersome password rotation tools and practices.
4. Supports systems which do not natively provide a method of expiring credentials.

---

## 31. Wrapped token login error

You were given CLI output containing `wrapping_token`, `wrapping_accessor`, `wrapping_token_ttl`... When you try to log into Vault, you receive `permission denied` (403 on `auth/token/lookup-self`). What is the most likely cause?

1. The policy attached to the token does not allow logins.
2. You need to select the correct auth method for the token.
3. The token TTL has expired.
4. You need to unwrap the token. ✅

---

## 32. Orphan batch tokens

Orphan batch tokens can only be used on the cluster where it was created.

1. True
2. False ✅

**İzah:** Orphan batch token-lər performance secondary-də də işləyir. Yalnız yarandığı cluster-də işləyən non-orphan batch token-lərdir.

---

## 33. Purpose of auth methods

What is the primary purpose and functionality of authentication methods in Vault?

1. A mechanism to validate the identity of a client. ✅
2. Multi-factor Authentication (MFA) access to Vault paths.
3. Models for how to configure modern applications to use encryption as a service.
4. Vault authentication methods add all of these functionalities.

---

## 34. Entity alias ⚠️

An entity cannot have more than one ______ for a particular authentication backend.

1. group
2. alias ✅
3. batch token
4. All of the above are correct

---

## 35. Secrets engine functions

Which of these functions can a secrets engine in Vault perform?

1. Encrypt data
2. Store secrets
3. Assign identity
4. All of the above can be performed by a secrets engine in Vault ✅

**İzah:** Transit (encrypt), KV (store), Identity secrets engine (identity).

---

## 36. Batch tokens

Which is true about batch tokens?

1. Batch tokens allow a client some functionality while not requiring storage in Vault. ✅
2. Batch tokens support all features such as renewal, revocation, creating child tokens, and more.
3. Batch tokens are heavier weight compared to service tokens.
4. All of the above are true.

---

## 37. Token TTL expires

What happens when a token's time-to-live (TTL) expires?

1. The token reverts to the parent token's TTL.
2. The token is no longer valid. ✅
3. The token's TTL switches to the `max_ttl` setting.
4. The token is automatically renewed.
5. The token becomes read-only, and other permissions are revoked.

---

## 38. Least relevant ACL question

You are gathering requirements from an application owner for a Vault ACL policy. Which question is the least relevant to designing the policy?

1. Which programming language does your team use to build the application? ✅
2. Does your application need to create or renew its own tokens?
3. What secrets paths does your application read at runtime?
4. Does your application need to generate dynamic database credentials?

---

## 39. Root token permissions ⚠️

Which of the following best describes the permissions of a root token?

1. Has no permission within Vault
2. Can perform any operation within Vault ✅
3. Enables authentication methods
4. Generates another root token
5. Seals Vault

---

## 40. Transit — NOT true

Which of these is **not** true of Vault's transit secrets engine?

1. It doesn't store the data sent to the secrets engine.
2. It is able to act as a source of random bytes.
3. It is able to sign and verify data, generate hashes, and HMACs of data.
4. It requires developers to embed cryptographic libraries into their applications. ✅

---

## 41. Unsealing a cluster

Unsealing a single Vault node in a cluster automatically unseals all other servers in the cluster.

1. True
2. False ✅

---

## 42. Shamir unseal keys

When unsealing Vault, each Shamir's unseal key **should** be entered:

1. By different administrators, each connecting from different computers. ✅
2. Sequentially, from one system that all of the administrators are in front of.
3. At the command line, in one single command.
4. While encrypted, with each administrator's PGP key.

---

## 43. Static credentials risk

Which risk of using static, long-lived secrets can be mitigated by using Vault dynamic secrets engines?

1. Static credentials generate too much network traffic and slow API response times.
2. Static credentials are too complex for human operators to recall.
3. Static credentials can only be used once before a new one must be requested.
4. Static credentials can get shared, stored in code, or remain active long after needed. ✅

---

## 44. Token with 30m TTL, no max TTL

Which flag creates a non-root token with time-to-live (TTL) set to 30 minutes, but with no max TTL?

1. `-explicit-max-ttl=0`
2. `-ttl=30m`
3. `-orphan`
4. None of these is the correct flag ✅

**İzah:** Lazım olan periodic token-dir, o da `-period=30m` ilə yaradılır.

---

## 45. Integrated Storage data loss

What Vault feature helps recover from potential data loss when using Integrated Storage?

1. Cluster node health check
2. Snapshot ✅
3. Enabling audit devices
4. Dead server cleanup

---

## 46. Protect a secret from a trusted entity

Which will protect a secret provided by a trusted entity?

1. Logging
2. Event handling
3. Response wrapping ✅
4. Randomization

---

## 47. AppRole login command ⚠️

A command is displayed in the Exhibit (`vault write auth/approle/login role_id=... secret_id=...`, output trimmed). Which statement describes what occurs during this operation?

1. Configures the AppRole auth method with a token that can not be renewed.
2. Authenticates the client using the AppRole auth method and provides a batch token.
3. Authenticates the client using the AppRole auth method and provides a service token. ✅
4. Configures the AppRole auth method with user-specified role ID and secret ID.

**İzah:** Token `hvs.` ilə başlayır və `token_accessor` var, deməli service token-dir. (`hvb.` batch token olardı.)

---

## 48. HCP base namespace

The base namespace for HCP Vault Dedicated clusters is `admin`.

1. True ✅
2. False

---

## 49. HCP DR replication

HCP Vault Dedicated automatically enables cross-region disaster recovery replication.

1. True
2. False ✅

---

## 50. Machine-oriented auth

Which of these is a machine-oriented Vault authentication backend?

1. GitHub
2. AppRole ✅
3. Okta
4. Transit

---

## 51. Required parameters ⚠️

Vault ACL policies allow you to specify required parameters for a given path.

1. True ✅
2. False

**İzah:** `required_parameters`, `allowed_parameters`, `denied_parameters`.

---

## 52. `vault lease revoke -prefix aws/`

What effect will the Vault command below have when trying to revoke a lease? `vault lease revoke -prefix aws/`

1. Disables all dynamic secrets that are configured for AWS from issuing new leases.
2. Removes all leases that are prefixed with `aws/`. ✅
3. Fails because it does not contain a list of lease IDs.
4. Removes all leases that are prefixed with `aws/`, if a list of lease IDs is provided.

---

## 53. AppRole configuration from screenshot ⚠️ (cavab müəyyən deyil)

A screenshot is shown in the Exhibit. Which statement describes this AppRole auth method configuration?

1. Generates batch tokens with TTL set to 5 minutes.
2. Enabled at the `auth_approle_f23dd79f` path.
3. Generates multiple tokens with TTL set to 5 minutes.
4. Enabled at the `App1` path.
5. Generates token with the `approle` policy attached.

**İzah:** Exhibit oxunmadı. 2-ci variant demək olar ki, yanlışdır, çünki `auth_approle_...` path yox, accessor-dur. Dəqiq cavab üçün UI-dakı Token Type / TTL / Path / Policies sahələrinə baxmaq lazımdır.

---

## 54. Performance replication

What benefit does performance replication offer in Vault?

1. Allows bursting to HCP Vault Dedicated when additional performance is required.
2. Automatic failover to a secondary cluster when the primary cluster fails.
3. Increases read throughput within the primary cluster by taking advantage of resources on standby nodes.
4. Provides localized read and write access to Vault data for scaling. ✅

**İzah:** 2-ci variant DR replication-dır, 3-cü variant Performance Standby node-larıdır.

---

## 55. Enable versioned KV at `my-secrets`

Which CLI command would enable a versioned key value store secrets engine in Vault at path `my-secrets`?

1. `vault secrets enable -version=2 kv`
2. `vault secrets enable -path="my-secrets" kv-v2` ✅
3. `vault secrets enable -path="my-secrets" kv`
4. `vault auth enable userpass`

---

## 56. AWS RDS settings management

You're a Vault admin and are asked to recommend a method to provide credentials for users to manage the settings for an AWS RDS (Amazon Web Services Relational Database Service) instance.
- Users must be able to manage the RDS instance size and type, but not access the data.
- Credentials must be automatically revoked after a specified period.

Which secrets engine meets these requirements?

1. Use the Cubbyhole secrets engine to share AWS access and secret key.
2. Use the K/V secrets engine to share AWS access and secret key.
3. Use the AWS secrets engine to generate dynamic credentials and provide a TTL. ✅
4. Use the Database secrets engine to generate dynamic credentials and provide a TTL.

**İzah:** Lazım olan DB daxilində giriş yox, AWS API (IAM) səviyyəsində icazədir.

---

## Cavab açarı (qısa)

| # | Cavab | # | Cavab | # | Cavab | # | Cavab |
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
