# `provider` Submodule <a name="`provider` Submodule" id="@cdktn/provider-github.provider"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### GithubProvider <a name="GithubProvider" id="@cdktn/provider-github.provider.GithubProvider"></a>

- *Implements:* software.constructs.IConstruct, software.constructs.IDependable

Represents a {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs | github}.

#### Initializers <a name="Initializers" id="@cdktn/provider-github.provider.GithubProvider.Initializer"></a>

```java
import io.cdktn.providers.github.provider.GithubProvider;

GithubProvider.Builder.create(Construct scope, java.lang.String id)
//  .alias(java.lang.String)
//  .appAuth(GithubProviderAppAuth)
//  .baseUrl(java.lang.String)
//  .cachePath(java.lang.String)
//  .insecure(java.lang.Boolean|IResolvable)
//  .legacyClient(java.lang.Boolean|IResolvable)
//  .maxPerPage(java.lang.Number)
//  .maxRetries(java.lang.Number)
//  .organization(java.lang.String)
//  .owner(java.lang.String)
//  .parallelRequests(java.lang.Boolean|IResolvable)
//  .readDelayMs(java.lang.Number)
//  .retryableErrors(java.util.List<java.lang.Number>)
//  .retryDelayMs(java.lang.Number)
//  .token(java.lang.String)
//  .writeDelayMs(java.lang.Number)
    .build();
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.scope">scope</a></code> | <code>software.constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.id">id</a></code> | <code>java.lang.String</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.alias">alias</a></code> | <code>java.lang.String</code> | Alias name. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.appAuth">appAuth</a></code> | <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a></code> | app_auth block. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.baseUrl">baseUrl</a></code> | <code>java.lang.String</code> | The base URL for the GitHub API; |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.cachePath">cachePath</a></code> | <code>java.lang.String</code> | The path to the cache directory for persisting GitHub API requests between runs; |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.insecure">insecure</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Allow insecure server connections when using SSL. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.legacyClient">legacyClient</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Use the legacy GitHub client implementation; |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.maxPerPage">maxPerPage</a></code> | <code>java.lang.Number</code> | The maximum number of results per page for paginated API requests; |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.maxRetries">maxRetries</a></code> | <code>java.lang.Number</code> | The maximum number of retries for failed requests; this defaults to `3`. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.organization">organization</a></code> | <code>java.lang.String</code> | GitHub organization to manage. This can also be set by the `GITHUB_ORGANIZATION` environment variable. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.owner">owner</a></code> | <code>java.lang.String</code> | GitHub organization or user account to manage; |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.parallelRequests">parallelRequests</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Allow the provider to make parallel API calls; |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.readDelayMs">readDelayMs</a></code> | <code>java.lang.Number</code> | The delay in milliseconds between read operations; |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.retryableErrors">retryableErrors</a></code> | <code>java.util.List<java.lang.Number></code> | List of HTTP status codes that should be retried; |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.retryDelayMs">retryDelayMs</a></code> | <code>java.lang.Number</code> | The delay in milliseconds between retry attempts; |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.token">token</a></code> | <code>java.lang.String</code> | GitHub OAuth or Personal Access Token (PAT) to use for authentication. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.writeDelayMs">writeDelayMs</a></code> | <code>java.lang.Number</code> | The delay in milliseconds between write operations; |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.scope"></a>

- *Type:* software.constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.id"></a>

- *Type:* java.lang.String

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `alias`<sup>Optional</sup> <a name="alias" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.alias"></a>

- *Type:* java.lang.String

Alias name.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#alias | GithubProvider#alias}

---

##### `appAuth`<sup>Optional</sup> <a name="appAuth" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.appAuth"></a>

- *Type:* <a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a>

app_auth block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#app_auth | GithubProvider#app_auth}

---

##### `baseUrl`<sup>Optional</sup> <a name="baseUrl" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.baseUrl"></a>

- *Type:* java.lang.String

The base URL for the GitHub API;

this defaults to the GitHub API URL. If you are using GitHub Enterprise Server (GHES) or GitHub Enterprise Cloud with Data Residency (GHEC-DR), this is required. This can also be set by the `GITHUB_BASE_URL` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#base_url | GithubProvider#base_url}

---

##### `cachePath`<sup>Optional</sup> <a name="cachePath" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.cachePath"></a>

- *Type:* java.lang.String

The path to the cache directory for persisting GitHub API requests between runs;

if not set there will be no caching between runs. This can also be set by the `GITHUB_CACHE_PATH` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#cache_path | GithubProvider#cache_path}

---

##### `insecure`<sup>Optional</sup> <a name="insecure" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.insecure"></a>

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Allow insecure server connections when using SSL.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#insecure | GithubProvider#insecure}

---

##### `legacyClient`<sup>Optional</sup> <a name="legacyClient" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.legacyClient"></a>

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Use the legacy GitHub client implementation;

if set to `false`, the new client implementation is used. This can also be set by the `GITHUB_LEGACY_CLIENT` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#legacy_client | GithubProvider#legacy_client}

---

##### `maxPerPage`<sup>Optional</sup> <a name="maxPerPage" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.maxPerPage"></a>

- *Type:* java.lang.Number

The maximum number of results per page for paginated API requests;

this defaults to `100`. This can also be set by the `GITHUB_MAX_PER_PAGE` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#max_per_page | GithubProvider#max_per_page}

---

##### `maxRetries`<sup>Optional</sup> <a name="maxRetries" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.maxRetries"></a>

- *Type:* java.lang.Number

The maximum number of retries for failed requests; this defaults to `3`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#max_retries | GithubProvider#max_retries}

---

##### `organization`<sup>Optional</sup> <a name="organization" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.organization"></a>

- *Type:* java.lang.String

GitHub organization to manage. This can also be set by the `GITHUB_ORGANIZATION` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#organization | GithubProvider#organization}

---

##### `owner`<sup>Optional</sup> <a name="owner" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.owner"></a>

- *Type:* java.lang.String

GitHub organization or user account to manage;

this is required when authenticating using a GitHub App. If the owner is not provided and a token is provided, the provider will attempt to auto-detect the owner associated with the token. This can also be set by the `GITHUB_OWNER` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#owner | GithubProvider#owner}

---

##### `parallelRequests`<sup>Optional</sup> <a name="parallelRequests" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.parallelRequests"></a>

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Allow the provider to make parallel API calls;

this is experimental and may cause concurrency and rate limiting issues. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation is designed to safely handle parallel requests.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#parallel_requests | GithubProvider#parallel_requests}

---

##### `readDelayMs`<sup>Optional</sup> <a name="readDelayMs" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.readDelayMs"></a>

- *Type:* java.lang.Number

The delay in milliseconds between read operations;

this defaults to `0`. This can be used to mitigate rate limiting issues when performing a large number of read operations. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation is GitHub rate limit aware.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#read_delay_ms | GithubProvider#read_delay_ms}

---

##### `retryableErrors`<sup>Optional</sup> <a name="retryableErrors" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.retryableErrors"></a>

- *Type:* java.util.List<java.lang.Number>

List of HTTP status codes that should be retried;

if not set this uses the provider defaults. This setting only applies when `max_retries` is greater than `0`. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation handles the retry logic.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#retryable_errors | GithubProvider#retryable_errors}

---

##### `retryDelayMs`<sup>Optional</sup> <a name="retryDelayMs" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.retryDelayMs"></a>

- *Type:* java.lang.Number

The delay in milliseconds between retry attempts;

this defaults to `1000`. This setting only applies when `max_retries` is greater than `0`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#retry_delay_ms | GithubProvider#retry_delay_ms}

---

##### `token`<sup>Optional</sup> <a name="token" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.token"></a>

- *Type:* java.lang.String

GitHub OAuth or Personal Access Token (PAT) to use for authentication.

This can also be set by the `GITHUB_TOKEN` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#token | GithubProvider#token}

---

##### `writeDelayMs`<sup>Optional</sup> <a name="writeDelayMs" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.writeDelayMs"></a>

- *Type:* java.lang.Number

The delay in milliseconds between write operations;

this defaults to `1000`. This is used to mitigate the GitHub API's abuse rate limits when writing. Note that **ALL** requests to the GraphQL API are implemented as `POST` requests under the hood, so this setting affects those calls as well. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation is GitHub rate limit aware.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#write_delay_ms | GithubProvider#write_delay_ms}

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.toHclTerraform">toHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetAlias">resetAlias</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetAppAuth">resetAppAuth</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetBaseUrl">resetBaseUrl</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetCachePath">resetCachePath</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetInsecure">resetInsecure</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetLegacyClient">resetLegacyClient</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetMaxPerPage">resetMaxPerPage</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetMaxRetries">resetMaxRetries</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetOrganization">resetOrganization</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetOwner">resetOwner</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetParallelRequests">resetParallelRequests</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetReadDelayMs">resetReadDelayMs</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetRetryableErrors">resetRetryableErrors</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetRetryDelayMs">resetRetryDelayMs</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetToken">resetToken</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetWriteDelayMs">resetWriteDelayMs</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-github.provider.GithubProvider.toString"></a>

```java
public java.lang.String toString()
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-github.provider.GithubProvider.with"></a>

```java
public IConstruct with(IMixin... mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-github.provider.GithubProvider.with.parameter.mixins"></a>

- *Type:* software.constructs.IMixin...

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-github.provider.GithubProvider.addOverride"></a>

```java
public void addOverride(java.lang.String path, java.lang.Object value)
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-github.provider.GithubProvider.addOverride.parameter.path"></a>

- *Type:* java.lang.String

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-github.provider.GithubProvider.addOverride.parameter.value"></a>

- *Type:* java.lang.Object

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-github.provider.GithubProvider.overrideLogicalId"></a>

```java
public void overrideLogicalId(java.lang.String newLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-github.provider.GithubProvider.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* java.lang.String

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-github.provider.GithubProvider.resetOverrideLogicalId"></a>

```java
public void resetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-github.provider.GithubProvider.toHclTerraform"></a>

```java
public java.lang.Object toHclTerraform()
```

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-github.provider.GithubProvider.toMetadata"></a>

```java
public java.lang.Object toMetadata()
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-github.provider.GithubProvider.toTerraform"></a>

```java
public java.lang.Object toTerraform()
```

Adds this resource to the terraform JSON output.

##### `resetAlias` <a name="resetAlias" id="@cdktn/provider-github.provider.GithubProvider.resetAlias"></a>

```java
public void resetAlias()
```

##### `resetAppAuth` <a name="resetAppAuth" id="@cdktn/provider-github.provider.GithubProvider.resetAppAuth"></a>

```java
public void resetAppAuth()
```

##### `resetBaseUrl` <a name="resetBaseUrl" id="@cdktn/provider-github.provider.GithubProvider.resetBaseUrl"></a>

```java
public void resetBaseUrl()
```

##### `resetCachePath` <a name="resetCachePath" id="@cdktn/provider-github.provider.GithubProvider.resetCachePath"></a>

```java
public void resetCachePath()
```

##### `resetInsecure` <a name="resetInsecure" id="@cdktn/provider-github.provider.GithubProvider.resetInsecure"></a>

```java
public void resetInsecure()
```

##### `resetLegacyClient` <a name="resetLegacyClient" id="@cdktn/provider-github.provider.GithubProvider.resetLegacyClient"></a>

```java
public void resetLegacyClient()
```

##### `resetMaxPerPage` <a name="resetMaxPerPage" id="@cdktn/provider-github.provider.GithubProvider.resetMaxPerPage"></a>

```java
public void resetMaxPerPage()
```

##### `resetMaxRetries` <a name="resetMaxRetries" id="@cdktn/provider-github.provider.GithubProvider.resetMaxRetries"></a>

```java
public void resetMaxRetries()
```

##### `resetOrganization` <a name="resetOrganization" id="@cdktn/provider-github.provider.GithubProvider.resetOrganization"></a>

```java
public void resetOrganization()
```

##### `resetOwner` <a name="resetOwner" id="@cdktn/provider-github.provider.GithubProvider.resetOwner"></a>

```java
public void resetOwner()
```

##### `resetParallelRequests` <a name="resetParallelRequests" id="@cdktn/provider-github.provider.GithubProvider.resetParallelRequests"></a>

```java
public void resetParallelRequests()
```

##### `resetReadDelayMs` <a name="resetReadDelayMs" id="@cdktn/provider-github.provider.GithubProvider.resetReadDelayMs"></a>

```java
public void resetReadDelayMs()
```

##### `resetRetryableErrors` <a name="resetRetryableErrors" id="@cdktn/provider-github.provider.GithubProvider.resetRetryableErrors"></a>

```java
public void resetRetryableErrors()
```

##### `resetRetryDelayMs` <a name="resetRetryDelayMs" id="@cdktn/provider-github.provider.GithubProvider.resetRetryDelayMs"></a>

```java
public void resetRetryDelayMs()
```

##### `resetToken` <a name="resetToken" id="@cdktn/provider-github.provider.GithubProvider.resetToken"></a>

```java
public void resetToken()
```

##### `resetWriteDelayMs` <a name="resetWriteDelayMs" id="@cdktn/provider-github.provider.GithubProvider.resetWriteDelayMs"></a>

```java
public void resetWriteDelayMs()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.isTerraformProvider">isTerraformProvider</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a GithubProvider resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-github.provider.GithubProvider.isConstruct"></a>

```java
import io.cdktn.providers.github.provider.GithubProvider;

GithubProvider.isConstruct(java.lang.Object x)
```

Checks if `x` is a construct.

Use this method instead of `instanceof` to properly detect `Construct`
instances, even when the construct library is symlinked.

Explanation: in JavaScript, multiple copies of the `constructs` library on
disk are seen as independent, completely different libraries. As a
consequence, the class `Construct` in each copy of the `constructs` library
is seen as a different class, and an instance of one class will not test as
`instanceof` the other class. `npm install` will not create installations
like this, but users may manually symlink construct libraries together or
use a monorepo tool: in those cases, multiple copies of the `constructs`
library can be accidentally installed, and `instanceof` will behave
unpredictably. It is safest to avoid using `instanceof`, and using
this type-testing method instead.

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-github.provider.GithubProvider.isConstruct.parameter.x"></a>

- *Type:* java.lang.Object

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-github.provider.GithubProvider.isTerraformElement"></a>

```java
import io.cdktn.providers.github.provider.GithubProvider;

GithubProvider.isTerraformElement(java.lang.Object x)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-github.provider.GithubProvider.isTerraformElement.parameter.x"></a>

- *Type:* java.lang.Object

---

##### `isTerraformProvider` <a name="isTerraformProvider" id="@cdktn/provider-github.provider.GithubProvider.isTerraformProvider"></a>

```java
import io.cdktn.providers.github.provider.GithubProvider;

GithubProvider.isTerraformProvider(java.lang.Object x)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-github.provider.GithubProvider.isTerraformProvider.parameter.x"></a>

- *Type:* java.lang.Object

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport"></a>

```java
import io.cdktn.providers.github.provider.GithubProvider;

GithubProvider.generateConfigForImport(Construct scope, java.lang.String importToId, java.lang.String importFromId),GithubProvider.generateConfigForImport(Construct scope, java.lang.String importToId, java.lang.String importFromId, TerraformProvider provider)
```

Generates CDKTN code for importing a GithubProvider resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport.parameter.scope"></a>

- *Type:* software.constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport.parameter.importToId"></a>

- *Type:* java.lang.String

The construct id used in the generated config for the GithubProvider to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport.parameter.importFromId"></a>

- *Type:* java.lang.String

The id of the existing GithubProvider that should be imported.

Refer to the {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport.parameter.provider"></a>

- *Type:* io.cdktn.cdktn.TerraformProvider

? Optional instance of the provider where the GithubProvider to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.node">node</a></code> | <code>software.constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.cdktfStack">cdktfStack</a></code> | <code>io.cdktn.cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.metaAttributes">metaAttributes</a></code> | <code>java.util.Map<java.lang.String, java.lang.Object></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.terraformResourceType">terraformResourceType</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>io.cdktn.cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.terraformProviderSource">terraformProviderSource</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.alias">alias</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.aliasInput">aliasInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.appAuthInput">appAuthInput</a></code> | <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.baseUrlInput">baseUrlInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.cachePathInput">cachePathInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.insecureInput">insecureInput</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.legacyClientInput">legacyClientInput</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.maxPerPageInput">maxPerPageInput</a></code> | <code>java.lang.Number</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.maxRetriesInput">maxRetriesInput</a></code> | <code>java.lang.Number</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.organizationInput">organizationInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.ownerInput">ownerInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.parallelRequestsInput">parallelRequestsInput</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.readDelayMsInput">readDelayMsInput</a></code> | <code>java.lang.Number</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.retryableErrorsInput">retryableErrorsInput</a></code> | <code>java.util.List<java.lang.Number></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.retryDelayMsInput">retryDelayMsInput</a></code> | <code>java.lang.Number</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.tokenInput">tokenInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.writeDelayMsInput">writeDelayMsInput</a></code> | <code>java.lang.Number</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.appAuth">appAuth</a></code> | <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.baseUrl">baseUrl</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.cachePath">cachePath</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.insecure">insecure</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.legacyClient">legacyClient</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.maxPerPage">maxPerPage</a></code> | <code>java.lang.Number</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.maxRetries">maxRetries</a></code> | <code>java.lang.Number</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.organization">organization</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.owner">owner</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.parallelRequests">parallelRequests</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.readDelayMs">readDelayMs</a></code> | <code>java.lang.Number</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.retryableErrors">retryableErrors</a></code> | <code>java.util.List<java.lang.Number></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.retryDelayMs">retryDelayMs</a></code> | <code>java.lang.Number</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.token">token</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.writeDelayMs">writeDelayMs</a></code> | <code>java.lang.Number</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-github.provider.GithubProvider.property.node"></a>

```java
public Node getNode();
```

- *Type:* software.constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-github.provider.GithubProvider.property.cdktfStack"></a>

```java
public TerraformStack getCdktfStack();
```

- *Type:* io.cdktn.cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-github.provider.GithubProvider.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-github.provider.GithubProvider.property.friendlyUniqueId"></a>

```java
public java.lang.String getFriendlyUniqueId();
```

- *Type:* java.lang.String

---

##### `metaAttributes`<sup>Required</sup> <a name="metaAttributes" id="@cdktn/provider-github.provider.GithubProvider.property.metaAttributes"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getMetaAttributes();
```

- *Type:* java.util.Map<java.lang.String, java.lang.Object>

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-github.provider.GithubProvider.property.terraformResourceType"></a>

```java
public java.lang.String getTerraformResourceType();
```

- *Type:* java.lang.String

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-github.provider.GithubProvider.property.terraformGeneratorMetadata"></a>

```java
public TerraformProviderGeneratorMetadata getTerraformGeneratorMetadata();
```

- *Type:* io.cdktn.cdktn.TerraformProviderGeneratorMetadata

---

##### `terraformProviderSource`<sup>Optional</sup> <a name="terraformProviderSource" id="@cdktn/provider-github.provider.GithubProvider.property.terraformProviderSource"></a>

```java
public java.lang.String getTerraformProviderSource();
```

- *Type:* java.lang.String

---

##### `alias`<sup>Optional</sup> <a name="alias" id="@cdktn/provider-github.provider.GithubProvider.property.alias"></a>

```java
public java.lang.String getAlias();
```

- *Type:* java.lang.String

---

##### `aliasInput`<sup>Optional</sup> <a name="aliasInput" id="@cdktn/provider-github.provider.GithubProvider.property.aliasInput"></a>

```java
public java.lang.String getAliasInput();
```

- *Type:* java.lang.String

---

##### `appAuthInput`<sup>Optional</sup> <a name="appAuthInput" id="@cdktn/provider-github.provider.GithubProvider.property.appAuthInput"></a>

```java
public GithubProviderAppAuth getAppAuthInput();
```

- *Type:* <a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a>

---

##### `baseUrlInput`<sup>Optional</sup> <a name="baseUrlInput" id="@cdktn/provider-github.provider.GithubProvider.property.baseUrlInput"></a>

```java
public java.lang.String getBaseUrlInput();
```

- *Type:* java.lang.String

---

##### `cachePathInput`<sup>Optional</sup> <a name="cachePathInput" id="@cdktn/provider-github.provider.GithubProvider.property.cachePathInput"></a>

```java
public java.lang.String getCachePathInput();
```

- *Type:* java.lang.String

---

##### `insecureInput`<sup>Optional</sup> <a name="insecureInput" id="@cdktn/provider-github.provider.GithubProvider.property.insecureInput"></a>

```java
public java.lang.Boolean|IResolvable getInsecureInput();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `legacyClientInput`<sup>Optional</sup> <a name="legacyClientInput" id="@cdktn/provider-github.provider.GithubProvider.property.legacyClientInput"></a>

```java
public java.lang.Boolean|IResolvable getLegacyClientInput();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `maxPerPageInput`<sup>Optional</sup> <a name="maxPerPageInput" id="@cdktn/provider-github.provider.GithubProvider.property.maxPerPageInput"></a>

```java
public java.lang.Number getMaxPerPageInput();
```

- *Type:* java.lang.Number

---

##### `maxRetriesInput`<sup>Optional</sup> <a name="maxRetriesInput" id="@cdktn/provider-github.provider.GithubProvider.property.maxRetriesInput"></a>

```java
public java.lang.Number getMaxRetriesInput();
```

- *Type:* java.lang.Number

---

##### `organizationInput`<sup>Optional</sup> <a name="organizationInput" id="@cdktn/provider-github.provider.GithubProvider.property.organizationInput"></a>

```java
public java.lang.String getOrganizationInput();
```

- *Type:* java.lang.String

---

##### `ownerInput`<sup>Optional</sup> <a name="ownerInput" id="@cdktn/provider-github.provider.GithubProvider.property.ownerInput"></a>

```java
public java.lang.String getOwnerInput();
```

- *Type:* java.lang.String

---

##### `parallelRequestsInput`<sup>Optional</sup> <a name="parallelRequestsInput" id="@cdktn/provider-github.provider.GithubProvider.property.parallelRequestsInput"></a>

```java
public java.lang.Boolean|IResolvable getParallelRequestsInput();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `readDelayMsInput`<sup>Optional</sup> <a name="readDelayMsInput" id="@cdktn/provider-github.provider.GithubProvider.property.readDelayMsInput"></a>

```java
public java.lang.Number getReadDelayMsInput();
```

- *Type:* java.lang.Number

---

##### `retryableErrorsInput`<sup>Optional</sup> <a name="retryableErrorsInput" id="@cdktn/provider-github.provider.GithubProvider.property.retryableErrorsInput"></a>

```java
public java.util.List<java.lang.Number> getRetryableErrorsInput();
```

- *Type:* java.util.List<java.lang.Number>

---

##### `retryDelayMsInput`<sup>Optional</sup> <a name="retryDelayMsInput" id="@cdktn/provider-github.provider.GithubProvider.property.retryDelayMsInput"></a>

```java
public java.lang.Number getRetryDelayMsInput();
```

- *Type:* java.lang.Number

---

##### `tokenInput`<sup>Optional</sup> <a name="tokenInput" id="@cdktn/provider-github.provider.GithubProvider.property.tokenInput"></a>

```java
public java.lang.String getTokenInput();
```

- *Type:* java.lang.String

---

##### `writeDelayMsInput`<sup>Optional</sup> <a name="writeDelayMsInput" id="@cdktn/provider-github.provider.GithubProvider.property.writeDelayMsInput"></a>

```java
public java.lang.Number getWriteDelayMsInput();
```

- *Type:* java.lang.Number

---

##### `appAuth`<sup>Optional</sup> <a name="appAuth" id="@cdktn/provider-github.provider.GithubProvider.property.appAuth"></a>

```java
public GithubProviderAppAuth getAppAuth();
```

- *Type:* <a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a>

---

##### `baseUrl`<sup>Optional</sup> <a name="baseUrl" id="@cdktn/provider-github.provider.GithubProvider.property.baseUrl"></a>

```java
public java.lang.String getBaseUrl();
```

- *Type:* java.lang.String

---

##### `cachePath`<sup>Optional</sup> <a name="cachePath" id="@cdktn/provider-github.provider.GithubProvider.property.cachePath"></a>

```java
public java.lang.String getCachePath();
```

- *Type:* java.lang.String

---

##### `insecure`<sup>Optional</sup> <a name="insecure" id="@cdktn/provider-github.provider.GithubProvider.property.insecure"></a>

```java
public java.lang.Boolean|IResolvable getInsecure();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `legacyClient`<sup>Optional</sup> <a name="legacyClient" id="@cdktn/provider-github.provider.GithubProvider.property.legacyClient"></a>

```java
public java.lang.Boolean|IResolvable getLegacyClient();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `maxPerPage`<sup>Optional</sup> <a name="maxPerPage" id="@cdktn/provider-github.provider.GithubProvider.property.maxPerPage"></a>

```java
public java.lang.Number getMaxPerPage();
```

- *Type:* java.lang.Number

---

##### `maxRetries`<sup>Optional</sup> <a name="maxRetries" id="@cdktn/provider-github.provider.GithubProvider.property.maxRetries"></a>

```java
public java.lang.Number getMaxRetries();
```

- *Type:* java.lang.Number

---

##### `organization`<sup>Optional</sup> <a name="organization" id="@cdktn/provider-github.provider.GithubProvider.property.organization"></a>

```java
public java.lang.String getOrganization();
```

- *Type:* java.lang.String

---

##### `owner`<sup>Optional</sup> <a name="owner" id="@cdktn/provider-github.provider.GithubProvider.property.owner"></a>

```java
public java.lang.String getOwner();
```

- *Type:* java.lang.String

---

##### `parallelRequests`<sup>Optional</sup> <a name="parallelRequests" id="@cdktn/provider-github.provider.GithubProvider.property.parallelRequests"></a>

```java
public java.lang.Boolean|IResolvable getParallelRequests();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `readDelayMs`<sup>Optional</sup> <a name="readDelayMs" id="@cdktn/provider-github.provider.GithubProvider.property.readDelayMs"></a>

```java
public java.lang.Number getReadDelayMs();
```

- *Type:* java.lang.Number

---

##### `retryableErrors`<sup>Optional</sup> <a name="retryableErrors" id="@cdktn/provider-github.provider.GithubProvider.property.retryableErrors"></a>

```java
public java.util.List<java.lang.Number> getRetryableErrors();
```

- *Type:* java.util.List<java.lang.Number>

---

##### `retryDelayMs`<sup>Optional</sup> <a name="retryDelayMs" id="@cdktn/provider-github.provider.GithubProvider.property.retryDelayMs"></a>

```java
public java.lang.Number getRetryDelayMs();
```

- *Type:* java.lang.Number

---

##### `token`<sup>Optional</sup> <a name="token" id="@cdktn/provider-github.provider.GithubProvider.property.token"></a>

```java
public java.lang.String getToken();
```

- *Type:* java.lang.String

---

##### `writeDelayMs`<sup>Optional</sup> <a name="writeDelayMs" id="@cdktn/provider-github.provider.GithubProvider.property.writeDelayMs"></a>

```java
public java.lang.Number getWriteDelayMs();
```

- *Type:* java.lang.Number

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.tfResourceType">tfResourceType</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-github.provider.GithubProvider.property.tfResourceType"></a>

```java
public java.lang.String getTfResourceType();
```

- *Type:* java.lang.String

---

## Structs <a name="Structs" id="Structs"></a>

### GithubProviderAppAuth <a name="GithubProviderAppAuth" id="@cdktn/provider-github.provider.GithubProviderAppAuth"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-github.provider.GithubProviderAppAuth.Initializer"></a>

```java
import io.cdktn.providers.github.provider.GithubProviderAppAuth;

GithubProviderAppAuth.builder()
    .id(java.lang.String)
    .installationId(java.lang.String)
    .pemFile(java.lang.String)
    .build();
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth.property.id">id</a></code> | <code>java.lang.String</code> | The GitHub App's identifier. This can also be set by the `GITHUB_APP_ID` environment variable. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth.property.installationId">installationId</a></code> | <code>java.lang.String</code> | The GitHub App's installation identifier. This can also be set by the `GITHUB_APP_INSTALLATION_ID` environment variable. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth.property.pemFile">pemFile</a></code> | <code>java.lang.String</code> | The GitHub App's PEM file content; |

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-github.provider.GithubProviderAppAuth.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

The GitHub App's identifier. This can also be set by the `GITHUB_APP_ID` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#id | GithubProvider#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `installationId`<sup>Required</sup> <a name="installationId" id="@cdktn/provider-github.provider.GithubProviderAppAuth.property.installationId"></a>

```java
public java.lang.String getInstallationId();
```

- *Type:* java.lang.String

The GitHub App's installation identifier. This can also be set by the `GITHUB_APP_INSTALLATION_ID` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#installation_id | GithubProvider#installation_id}

---

##### `pemFile`<sup>Required</sup> <a name="pemFile" id="@cdktn/provider-github.provider.GithubProviderAppAuth.property.pemFile"></a>

```java
public java.lang.String getPemFile();
```

- *Type:* java.lang.String

The GitHub App's PEM file content;

`\n` can be used for newlines. This can also be set by the `GITHUB_APP_PEM_FILE` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#pem_file | GithubProvider#pem_file}

---

### GithubProviderConfig <a name="GithubProviderConfig" id="@cdktn/provider-github.provider.GithubProviderConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-github.provider.GithubProviderConfig.Initializer"></a>

```java
import io.cdktn.providers.github.provider.GithubProviderConfig;

GithubProviderConfig.builder()
//  .alias(java.lang.String)
//  .appAuth(GithubProviderAppAuth)
//  .baseUrl(java.lang.String)
//  .cachePath(java.lang.String)
//  .insecure(java.lang.Boolean|IResolvable)
//  .legacyClient(java.lang.Boolean|IResolvable)
//  .maxPerPage(java.lang.Number)
//  .maxRetries(java.lang.Number)
//  .organization(java.lang.String)
//  .owner(java.lang.String)
//  .parallelRequests(java.lang.Boolean|IResolvable)
//  .readDelayMs(java.lang.Number)
//  .retryableErrors(java.util.List<java.lang.Number>)
//  .retryDelayMs(java.lang.Number)
//  .token(java.lang.String)
//  .writeDelayMs(java.lang.Number)
    .build();
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.alias">alias</a></code> | <code>java.lang.String</code> | Alias name. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.appAuth">appAuth</a></code> | <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a></code> | app_auth block. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.baseUrl">baseUrl</a></code> | <code>java.lang.String</code> | The base URL for the GitHub API; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.cachePath">cachePath</a></code> | <code>java.lang.String</code> | The path to the cache directory for persisting GitHub API requests between runs; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.insecure">insecure</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Allow insecure server connections when using SSL. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.legacyClient">legacyClient</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Use the legacy GitHub client implementation; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.maxPerPage">maxPerPage</a></code> | <code>java.lang.Number</code> | The maximum number of results per page for paginated API requests; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.maxRetries">maxRetries</a></code> | <code>java.lang.Number</code> | The maximum number of retries for failed requests; this defaults to `3`. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.organization">organization</a></code> | <code>java.lang.String</code> | GitHub organization to manage. This can also be set by the `GITHUB_ORGANIZATION` environment variable. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.owner">owner</a></code> | <code>java.lang.String</code> | GitHub organization or user account to manage; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.parallelRequests">parallelRequests</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Allow the provider to make parallel API calls; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.readDelayMs">readDelayMs</a></code> | <code>java.lang.Number</code> | The delay in milliseconds between read operations; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.retryableErrors">retryableErrors</a></code> | <code>java.util.List<java.lang.Number></code> | List of HTTP status codes that should be retried; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.retryDelayMs">retryDelayMs</a></code> | <code>java.lang.Number</code> | The delay in milliseconds between retry attempts; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.token">token</a></code> | <code>java.lang.String</code> | GitHub OAuth or Personal Access Token (PAT) to use for authentication. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.writeDelayMs">writeDelayMs</a></code> | <code>java.lang.Number</code> | The delay in milliseconds between write operations; |

---

##### `alias`<sup>Optional</sup> <a name="alias" id="@cdktn/provider-github.provider.GithubProviderConfig.property.alias"></a>

```java
public java.lang.String getAlias();
```

- *Type:* java.lang.String

Alias name.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#alias | GithubProvider#alias}

---

##### `appAuth`<sup>Optional</sup> <a name="appAuth" id="@cdktn/provider-github.provider.GithubProviderConfig.property.appAuth"></a>

```java
public GithubProviderAppAuth getAppAuth();
```

- *Type:* <a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a>

app_auth block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#app_auth | GithubProvider#app_auth}

---

##### `baseUrl`<sup>Optional</sup> <a name="baseUrl" id="@cdktn/provider-github.provider.GithubProviderConfig.property.baseUrl"></a>

```java
public java.lang.String getBaseUrl();
```

- *Type:* java.lang.String

The base URL for the GitHub API;

this defaults to the GitHub API URL. If you are using GitHub Enterprise Server (GHES) or GitHub Enterprise Cloud with Data Residency (GHEC-DR), this is required. This can also be set by the `GITHUB_BASE_URL` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#base_url | GithubProvider#base_url}

---

##### `cachePath`<sup>Optional</sup> <a name="cachePath" id="@cdktn/provider-github.provider.GithubProviderConfig.property.cachePath"></a>

```java
public java.lang.String getCachePath();
```

- *Type:* java.lang.String

The path to the cache directory for persisting GitHub API requests between runs;

if not set there will be no caching between runs. This can also be set by the `GITHUB_CACHE_PATH` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#cache_path | GithubProvider#cache_path}

---

##### `insecure`<sup>Optional</sup> <a name="insecure" id="@cdktn/provider-github.provider.GithubProviderConfig.property.insecure"></a>

```java
public java.lang.Boolean|IResolvable getInsecure();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Allow insecure server connections when using SSL.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#insecure | GithubProvider#insecure}

---

##### `legacyClient`<sup>Optional</sup> <a name="legacyClient" id="@cdktn/provider-github.provider.GithubProviderConfig.property.legacyClient"></a>

```java
public java.lang.Boolean|IResolvable getLegacyClient();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Use the legacy GitHub client implementation;

if set to `false`, the new client implementation is used. This can also be set by the `GITHUB_LEGACY_CLIENT` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#legacy_client | GithubProvider#legacy_client}

---

##### `maxPerPage`<sup>Optional</sup> <a name="maxPerPage" id="@cdktn/provider-github.provider.GithubProviderConfig.property.maxPerPage"></a>

```java
public java.lang.Number getMaxPerPage();
```

- *Type:* java.lang.Number

The maximum number of results per page for paginated API requests;

this defaults to `100`. This can also be set by the `GITHUB_MAX_PER_PAGE` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#max_per_page | GithubProvider#max_per_page}

---

##### `maxRetries`<sup>Optional</sup> <a name="maxRetries" id="@cdktn/provider-github.provider.GithubProviderConfig.property.maxRetries"></a>

```java
public java.lang.Number getMaxRetries();
```

- *Type:* java.lang.Number

The maximum number of retries for failed requests; this defaults to `3`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#max_retries | GithubProvider#max_retries}

---

##### `organization`<sup>Optional</sup> <a name="organization" id="@cdktn/provider-github.provider.GithubProviderConfig.property.organization"></a>

```java
public java.lang.String getOrganization();
```

- *Type:* java.lang.String

GitHub organization to manage. This can also be set by the `GITHUB_ORGANIZATION` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#organization | GithubProvider#organization}

---

##### `owner`<sup>Optional</sup> <a name="owner" id="@cdktn/provider-github.provider.GithubProviderConfig.property.owner"></a>

```java
public java.lang.String getOwner();
```

- *Type:* java.lang.String

GitHub organization or user account to manage;

this is required when authenticating using a GitHub App. If the owner is not provided and a token is provided, the provider will attempt to auto-detect the owner associated with the token. This can also be set by the `GITHUB_OWNER` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#owner | GithubProvider#owner}

---

##### `parallelRequests`<sup>Optional</sup> <a name="parallelRequests" id="@cdktn/provider-github.provider.GithubProviderConfig.property.parallelRequests"></a>

```java
public java.lang.Boolean|IResolvable getParallelRequests();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Allow the provider to make parallel API calls;

this is experimental and may cause concurrency and rate limiting issues. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation is designed to safely handle parallel requests.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#parallel_requests | GithubProvider#parallel_requests}

---

##### `readDelayMs`<sup>Optional</sup> <a name="readDelayMs" id="@cdktn/provider-github.provider.GithubProviderConfig.property.readDelayMs"></a>

```java
public java.lang.Number getReadDelayMs();
```

- *Type:* java.lang.Number

The delay in milliseconds between read operations;

this defaults to `0`. This can be used to mitigate rate limiting issues when performing a large number of read operations. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation is GitHub rate limit aware.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#read_delay_ms | GithubProvider#read_delay_ms}

---

##### `retryableErrors`<sup>Optional</sup> <a name="retryableErrors" id="@cdktn/provider-github.provider.GithubProviderConfig.property.retryableErrors"></a>

```java
public java.util.List<java.lang.Number> getRetryableErrors();
```

- *Type:* java.util.List<java.lang.Number>

List of HTTP status codes that should be retried;

if not set this uses the provider defaults. This setting only applies when `max_retries` is greater than `0`. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation handles the retry logic.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#retryable_errors | GithubProvider#retryable_errors}

---

##### `retryDelayMs`<sup>Optional</sup> <a name="retryDelayMs" id="@cdktn/provider-github.provider.GithubProviderConfig.property.retryDelayMs"></a>

```java
public java.lang.Number getRetryDelayMs();
```

- *Type:* java.lang.Number

The delay in milliseconds between retry attempts;

this defaults to `1000`. This setting only applies when `max_retries` is greater than `0`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#retry_delay_ms | GithubProvider#retry_delay_ms}

---

##### `token`<sup>Optional</sup> <a name="token" id="@cdktn/provider-github.provider.GithubProviderConfig.property.token"></a>

```java
public java.lang.String getToken();
```

- *Type:* java.lang.String

GitHub OAuth or Personal Access Token (PAT) to use for authentication.

This can also be set by the `GITHUB_TOKEN` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#token | GithubProvider#token}

---

##### `writeDelayMs`<sup>Optional</sup> <a name="writeDelayMs" id="@cdktn/provider-github.provider.GithubProviderConfig.property.writeDelayMs"></a>

```java
public java.lang.Number getWriteDelayMs();
```

- *Type:* java.lang.Number

The delay in milliseconds between write operations;

this defaults to `1000`. This is used to mitigate the GitHub API's abuse rate limits when writing. Note that **ALL** requests to the GraphQL API are implemented as `POST` requests under the hood, so this setting affects those calls as well. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation is GitHub rate limit aware.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#write_delay_ms | GithubProvider#write_delay_ms}

---



