# `provider` Submodule <a name="`provider` Submodule" id="@cdktn/provider-github.provider"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### GithubProvider <a name="GithubProvider" id="@cdktn/provider-github.provider.GithubProvider"></a>

- *Implements:* github.com/aws/constructs-go/constructs/v10.IConstruct, github.com/aws/constructs-go/constructs/v10.IDependable

Represents a {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs | github}.

#### Initializers <a name="Initializers" id="@cdktn/provider-github.provider.GithubProvider.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-github-go/github/v19/provider"

provider.NewGithubProvider(scope Construct, id *string, config GithubProviderConfig) GithubProvider
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.scope">scope</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.id">id</a></code> | <code>*string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig">GithubProviderConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.id"></a>

- *Type:* *string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Optional</sup> <a name="config" id="@cdktn/provider-github.provider.GithubProvider.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-github.provider.GithubProviderConfig">GithubProviderConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.toHclTerraform">ToHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetAlias">ResetAlias</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetAppAuth">ResetAppAuth</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetBaseUrl">ResetBaseUrl</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetCachePath">ResetCachePath</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetInsecure">ResetInsecure</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetLegacyClient">ResetLegacyClient</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetMaxPerPage">ResetMaxPerPage</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetMaxRetries">ResetMaxRetries</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetOrganization">ResetOrganization</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetOwner">ResetOwner</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetParallelRequests">ResetParallelRequests</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetReadDelayMs">ResetReadDelayMs</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetRetryableErrors">ResetRetryableErrors</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetRetryDelayMs">ResetRetryDelayMs</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetToken">ResetToken</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.resetWriteDelayMs">ResetWriteDelayMs</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-github.provider.GithubProvider.toString"></a>

```go
func ToString() *string
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-github.provider.GithubProvider.with"></a>

```go
func With(mixins ...IMixin) IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-github.provider.GithubProvider.with.parameter.mixins"></a>

- *Type:* ...github.com/aws/constructs-go/constructs/v10.IMixin

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-github.provider.GithubProvider.addOverride"></a>

```go
func AddOverride(path *string, value interface{})
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-github.provider.GithubProvider.addOverride.parameter.path"></a>

- *Type:* *string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-github.provider.GithubProvider.addOverride.parameter.value"></a>

- *Type:* interface{}

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-github.provider.GithubProvider.overrideLogicalId"></a>

```go
func OverrideLogicalId(newLogicalId *string)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-github.provider.GithubProvider.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* *string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-github.provider.GithubProvider.resetOverrideLogicalId"></a>

```go
func ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-github.provider.GithubProvider.toHclTerraform"></a>

```go
func ToHclTerraform() interface{}
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-github.provider.GithubProvider.toMetadata"></a>

```go
func ToMetadata() interface{}
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-github.provider.GithubProvider.toTerraform"></a>

```go
func ToTerraform() interface{}
```

Adds this resource to the terraform JSON output.

##### `ResetAlias` <a name="ResetAlias" id="@cdktn/provider-github.provider.GithubProvider.resetAlias"></a>

```go
func ResetAlias()
```

##### `ResetAppAuth` <a name="ResetAppAuth" id="@cdktn/provider-github.provider.GithubProvider.resetAppAuth"></a>

```go
func ResetAppAuth()
```

##### `ResetBaseUrl` <a name="ResetBaseUrl" id="@cdktn/provider-github.provider.GithubProvider.resetBaseUrl"></a>

```go
func ResetBaseUrl()
```

##### `ResetCachePath` <a name="ResetCachePath" id="@cdktn/provider-github.provider.GithubProvider.resetCachePath"></a>

```go
func ResetCachePath()
```

##### `ResetInsecure` <a name="ResetInsecure" id="@cdktn/provider-github.provider.GithubProvider.resetInsecure"></a>

```go
func ResetInsecure()
```

##### `ResetLegacyClient` <a name="ResetLegacyClient" id="@cdktn/provider-github.provider.GithubProvider.resetLegacyClient"></a>

```go
func ResetLegacyClient()
```

##### `ResetMaxPerPage` <a name="ResetMaxPerPage" id="@cdktn/provider-github.provider.GithubProvider.resetMaxPerPage"></a>

```go
func ResetMaxPerPage()
```

##### `ResetMaxRetries` <a name="ResetMaxRetries" id="@cdktn/provider-github.provider.GithubProvider.resetMaxRetries"></a>

```go
func ResetMaxRetries()
```

##### `ResetOrganization` <a name="ResetOrganization" id="@cdktn/provider-github.provider.GithubProvider.resetOrganization"></a>

```go
func ResetOrganization()
```

##### `ResetOwner` <a name="ResetOwner" id="@cdktn/provider-github.provider.GithubProvider.resetOwner"></a>

```go
func ResetOwner()
```

##### `ResetParallelRequests` <a name="ResetParallelRequests" id="@cdktn/provider-github.provider.GithubProvider.resetParallelRequests"></a>

```go
func ResetParallelRequests()
```

##### `ResetReadDelayMs` <a name="ResetReadDelayMs" id="@cdktn/provider-github.provider.GithubProvider.resetReadDelayMs"></a>

```go
func ResetReadDelayMs()
```

##### `ResetRetryableErrors` <a name="ResetRetryableErrors" id="@cdktn/provider-github.provider.GithubProvider.resetRetryableErrors"></a>

```go
func ResetRetryableErrors()
```

##### `ResetRetryDelayMs` <a name="ResetRetryDelayMs" id="@cdktn/provider-github.provider.GithubProvider.resetRetryDelayMs"></a>

```go
func ResetRetryDelayMs()
```

##### `ResetToken` <a name="ResetToken" id="@cdktn/provider-github.provider.GithubProvider.resetToken"></a>

```go
func ResetToken()
```

##### `ResetWriteDelayMs` <a name="ResetWriteDelayMs" id="@cdktn/provider-github.provider.GithubProvider.resetWriteDelayMs"></a>

```go
func ResetWriteDelayMs()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.isTerraformProvider">IsTerraformProvider</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a GithubProvider resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-github.provider.GithubProvider.isConstruct"></a>

```go
import "github.com/cdktn-io/cdktn-provider-github-go/github/v19/provider"

provider.GithubProvider_IsConstruct(x interface{}) *bool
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

- *Type:* interface{}

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-github.provider.GithubProvider.isTerraformElement"></a>

```go
import "github.com/cdktn-io/cdktn-provider-github-go/github/v19/provider"

provider.GithubProvider_IsTerraformElement(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-github.provider.GithubProvider.isTerraformElement.parameter.x"></a>

- *Type:* interface{}

---

##### `IsTerraformProvider` <a name="IsTerraformProvider" id="@cdktn/provider-github.provider.GithubProvider.isTerraformProvider"></a>

```go
import "github.com/cdktn-io/cdktn-provider-github-go/github/v19/provider"

provider.GithubProvider_IsTerraformProvider(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-github.provider.GithubProvider.isTerraformProvider.parameter.x"></a>

- *Type:* interface{}

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport"></a>

```go
import "github.com/cdktn-io/cdktn-provider-github-go/github/v19/provider"

provider.GithubProvider_GenerateConfigForImport(scope Construct, importToId *string, importFromId *string, provider TerraformProvider) ImportableResource
```

Generates CDKTN code for importing a GithubProvider resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport.parameter.importToId"></a>

- *Type:* *string

The construct id used in the generated config for the GithubProvider to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport.parameter.importFromId"></a>

- *Type:* *string

The id of the existing GithubProvider that should be imported.

Refer to the {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-github.provider.GithubProvider.generateConfigForImport.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

? Optional instance of the provider where the GithubProvider to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.node">Node</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.cdktfStack">CdktfStack</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.metaAttributes">MetaAttributes</a></code> | <code>*map[string]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.terraformResourceType">TerraformResourceType</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.terraformProviderSource">TerraformProviderSource</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.alias">Alias</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.aliasInput">AliasInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.appAuthInput">AppAuthInput</a></code> | <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.baseUrlInput">BaseUrlInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.cachePathInput">CachePathInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.insecureInput">InsecureInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.legacyClientInput">LegacyClientInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.maxPerPageInput">MaxPerPageInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.maxRetriesInput">MaxRetriesInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.organizationInput">OrganizationInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.ownerInput">OwnerInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.parallelRequestsInput">ParallelRequestsInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.readDelayMsInput">ReadDelayMsInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.retryableErrorsInput">RetryableErrorsInput</a></code> | <code>*[]*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.retryDelayMsInput">RetryDelayMsInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.tokenInput">TokenInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.writeDelayMsInput">WriteDelayMsInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.appAuth">AppAuth</a></code> | <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.baseUrl">BaseUrl</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.cachePath">CachePath</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.insecure">Insecure</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.legacyClient">LegacyClient</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.maxPerPage">MaxPerPage</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.maxRetries">MaxRetries</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.organization">Organization</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.owner">Owner</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.parallelRequests">ParallelRequests</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.readDelayMs">ReadDelayMs</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.retryableErrors">RetryableErrors</a></code> | <code>*[]*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.retryDelayMs">RetryDelayMs</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.token">Token</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.writeDelayMs">WriteDelayMs</a></code> | <code>*f64</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-github.provider.GithubProvider.property.node"></a>

```go
func Node() Node
```

- *Type:* github.com/aws/constructs-go/constructs/v10.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-github.provider.GithubProvider.property.cdktfStack"></a>

```go
func CdktfStack() TerraformStack
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-github.provider.GithubProvider.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-github.provider.GithubProvider.property.friendlyUniqueId"></a>

```go
func FriendlyUniqueId() *string
```

- *Type:* *string

---

##### `MetaAttributes`<sup>Required</sup> <a name="MetaAttributes" id="@cdktn/provider-github.provider.GithubProvider.property.metaAttributes"></a>

```go
func MetaAttributes() *map[string]interface{}
```

- *Type:* *map[string]interface{}

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-github.provider.GithubProvider.property.terraformResourceType"></a>

```go
func TerraformResourceType() *string
```

- *Type:* *string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-github.provider.GithubProvider.property.terraformGeneratorMetadata"></a>

```go
func TerraformGeneratorMetadata() TerraformProviderGeneratorMetadata
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata

---

##### `TerraformProviderSource`<sup>Optional</sup> <a name="TerraformProviderSource" id="@cdktn/provider-github.provider.GithubProvider.property.terraformProviderSource"></a>

```go
func TerraformProviderSource() *string
```

- *Type:* *string

---

##### `Alias`<sup>Optional</sup> <a name="Alias" id="@cdktn/provider-github.provider.GithubProvider.property.alias"></a>

```go
func Alias() *string
```

- *Type:* *string

---

##### `AliasInput`<sup>Optional</sup> <a name="AliasInput" id="@cdktn/provider-github.provider.GithubProvider.property.aliasInput"></a>

```go
func AliasInput() *string
```

- *Type:* *string

---

##### `AppAuthInput`<sup>Optional</sup> <a name="AppAuthInput" id="@cdktn/provider-github.provider.GithubProvider.property.appAuthInput"></a>

```go
func AppAuthInput() GithubProviderAppAuth
```

- *Type:* <a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a>

---

##### `BaseUrlInput`<sup>Optional</sup> <a name="BaseUrlInput" id="@cdktn/provider-github.provider.GithubProvider.property.baseUrlInput"></a>

```go
func BaseUrlInput() *string
```

- *Type:* *string

---

##### `CachePathInput`<sup>Optional</sup> <a name="CachePathInput" id="@cdktn/provider-github.provider.GithubProvider.property.cachePathInput"></a>

```go
func CachePathInput() *string
```

- *Type:* *string

---

##### `InsecureInput`<sup>Optional</sup> <a name="InsecureInput" id="@cdktn/provider-github.provider.GithubProvider.property.insecureInput"></a>

```go
func InsecureInput() interface{}
```

- *Type:* interface{}

---

##### `LegacyClientInput`<sup>Optional</sup> <a name="LegacyClientInput" id="@cdktn/provider-github.provider.GithubProvider.property.legacyClientInput"></a>

```go
func LegacyClientInput() interface{}
```

- *Type:* interface{}

---

##### `MaxPerPageInput`<sup>Optional</sup> <a name="MaxPerPageInput" id="@cdktn/provider-github.provider.GithubProvider.property.maxPerPageInput"></a>

```go
func MaxPerPageInput() *f64
```

- *Type:* *f64

---

##### `MaxRetriesInput`<sup>Optional</sup> <a name="MaxRetriesInput" id="@cdktn/provider-github.provider.GithubProvider.property.maxRetriesInput"></a>

```go
func MaxRetriesInput() *f64
```

- *Type:* *f64

---

##### `OrganizationInput`<sup>Optional</sup> <a name="OrganizationInput" id="@cdktn/provider-github.provider.GithubProvider.property.organizationInput"></a>

```go
func OrganizationInput() *string
```

- *Type:* *string

---

##### `OwnerInput`<sup>Optional</sup> <a name="OwnerInput" id="@cdktn/provider-github.provider.GithubProvider.property.ownerInput"></a>

```go
func OwnerInput() *string
```

- *Type:* *string

---

##### `ParallelRequestsInput`<sup>Optional</sup> <a name="ParallelRequestsInput" id="@cdktn/provider-github.provider.GithubProvider.property.parallelRequestsInput"></a>

```go
func ParallelRequestsInput() interface{}
```

- *Type:* interface{}

---

##### `ReadDelayMsInput`<sup>Optional</sup> <a name="ReadDelayMsInput" id="@cdktn/provider-github.provider.GithubProvider.property.readDelayMsInput"></a>

```go
func ReadDelayMsInput() *f64
```

- *Type:* *f64

---

##### `RetryableErrorsInput`<sup>Optional</sup> <a name="RetryableErrorsInput" id="@cdktn/provider-github.provider.GithubProvider.property.retryableErrorsInput"></a>

```go
func RetryableErrorsInput() *[]*f64
```

- *Type:* *[]*f64

---

##### `RetryDelayMsInput`<sup>Optional</sup> <a name="RetryDelayMsInput" id="@cdktn/provider-github.provider.GithubProvider.property.retryDelayMsInput"></a>

```go
func RetryDelayMsInput() *f64
```

- *Type:* *f64

---

##### `TokenInput`<sup>Optional</sup> <a name="TokenInput" id="@cdktn/provider-github.provider.GithubProvider.property.tokenInput"></a>

```go
func TokenInput() *string
```

- *Type:* *string

---

##### `WriteDelayMsInput`<sup>Optional</sup> <a name="WriteDelayMsInput" id="@cdktn/provider-github.provider.GithubProvider.property.writeDelayMsInput"></a>

```go
func WriteDelayMsInput() *f64
```

- *Type:* *f64

---

##### `AppAuth`<sup>Optional</sup> <a name="AppAuth" id="@cdktn/provider-github.provider.GithubProvider.property.appAuth"></a>

```go
func AppAuth() GithubProviderAppAuth
```

- *Type:* <a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a>

---

##### `BaseUrl`<sup>Optional</sup> <a name="BaseUrl" id="@cdktn/provider-github.provider.GithubProvider.property.baseUrl"></a>

```go
func BaseUrl() *string
```

- *Type:* *string

---

##### `CachePath`<sup>Optional</sup> <a name="CachePath" id="@cdktn/provider-github.provider.GithubProvider.property.cachePath"></a>

```go
func CachePath() *string
```

- *Type:* *string

---

##### `Insecure`<sup>Optional</sup> <a name="Insecure" id="@cdktn/provider-github.provider.GithubProvider.property.insecure"></a>

```go
func Insecure() interface{}
```

- *Type:* interface{}

---

##### `LegacyClient`<sup>Optional</sup> <a name="LegacyClient" id="@cdktn/provider-github.provider.GithubProvider.property.legacyClient"></a>

```go
func LegacyClient() interface{}
```

- *Type:* interface{}

---

##### `MaxPerPage`<sup>Optional</sup> <a name="MaxPerPage" id="@cdktn/provider-github.provider.GithubProvider.property.maxPerPage"></a>

```go
func MaxPerPage() *f64
```

- *Type:* *f64

---

##### `MaxRetries`<sup>Optional</sup> <a name="MaxRetries" id="@cdktn/provider-github.provider.GithubProvider.property.maxRetries"></a>

```go
func MaxRetries() *f64
```

- *Type:* *f64

---

##### `Organization`<sup>Optional</sup> <a name="Organization" id="@cdktn/provider-github.provider.GithubProvider.property.organization"></a>

```go
func Organization() *string
```

- *Type:* *string

---

##### `Owner`<sup>Optional</sup> <a name="Owner" id="@cdktn/provider-github.provider.GithubProvider.property.owner"></a>

```go
func Owner() *string
```

- *Type:* *string

---

##### `ParallelRequests`<sup>Optional</sup> <a name="ParallelRequests" id="@cdktn/provider-github.provider.GithubProvider.property.parallelRequests"></a>

```go
func ParallelRequests() interface{}
```

- *Type:* interface{}

---

##### `ReadDelayMs`<sup>Optional</sup> <a name="ReadDelayMs" id="@cdktn/provider-github.provider.GithubProvider.property.readDelayMs"></a>

```go
func ReadDelayMs() *f64
```

- *Type:* *f64

---

##### `RetryableErrors`<sup>Optional</sup> <a name="RetryableErrors" id="@cdktn/provider-github.provider.GithubProvider.property.retryableErrors"></a>

```go
func RetryableErrors() *[]*f64
```

- *Type:* *[]*f64

---

##### `RetryDelayMs`<sup>Optional</sup> <a name="RetryDelayMs" id="@cdktn/provider-github.provider.GithubProvider.property.retryDelayMs"></a>

```go
func RetryDelayMs() *f64
```

- *Type:* *f64

---

##### `Token`<sup>Optional</sup> <a name="Token" id="@cdktn/provider-github.provider.GithubProvider.property.token"></a>

```go
func Token() *string
```

- *Type:* *string

---

##### `WriteDelayMs`<sup>Optional</sup> <a name="WriteDelayMs" id="@cdktn/provider-github.provider.GithubProvider.property.writeDelayMs"></a>

```go
func WriteDelayMs() *f64
```

- *Type:* *f64

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProvider.property.tfResourceType">TfResourceType</a></code> | <code>*string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-github.provider.GithubProvider.property.tfResourceType"></a>

```go
func TfResourceType() *string
```

- *Type:* *string

---

## Structs <a name="Structs" id="Structs"></a>

### GithubProviderAppAuth <a name="GithubProviderAppAuth" id="@cdktn/provider-github.provider.GithubProviderAppAuth"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-github.provider.GithubProviderAppAuth.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-github-go/github/v19/provider"

&provider.GithubProviderAppAuth {
	Id: *string,
	InstallationId: *string,
	PemFile: *string,
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth.property.id">Id</a></code> | <code>*string</code> | The GitHub App's identifier. This can also be set by the `GITHUB_APP_ID` environment variable. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth.property.installationId">InstallationId</a></code> | <code>*string</code> | The GitHub App's installation identifier. This can also be set by the `GITHUB_APP_INSTALLATION_ID` environment variable. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth.property.pemFile">PemFile</a></code> | <code>*string</code> | The GitHub App's PEM file content; |

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-github.provider.GithubProviderAppAuth.property.id"></a>

```go
Id *string
```

- *Type:* *string

The GitHub App's identifier. This can also be set by the `GITHUB_APP_ID` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#id | GithubProvider#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `InstallationId`<sup>Required</sup> <a name="InstallationId" id="@cdktn/provider-github.provider.GithubProviderAppAuth.property.installationId"></a>

```go
InstallationId *string
```

- *Type:* *string

The GitHub App's installation identifier. This can also be set by the `GITHUB_APP_INSTALLATION_ID` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#installation_id | GithubProvider#installation_id}

---

##### `PemFile`<sup>Required</sup> <a name="PemFile" id="@cdktn/provider-github.provider.GithubProviderAppAuth.property.pemFile"></a>

```go
PemFile *string
```

- *Type:* *string

The GitHub App's PEM file content;

`\n` can be used for newlines. This can also be set by the `GITHUB_APP_PEM_FILE` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#pem_file | GithubProvider#pem_file}

---

### GithubProviderConfig <a name="GithubProviderConfig" id="@cdktn/provider-github.provider.GithubProviderConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-github.provider.GithubProviderConfig.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-github-go/github/v19/provider"

&provider.GithubProviderConfig {
	Alias: *string,
	AppAuth: github.com/cdktn-io/cdktn-provider-github-go/github/v19.provider.GithubProviderAppAuth,
	BaseUrl: *string,
	CachePath: *string,
	Insecure: interface{},
	LegacyClient: interface{},
	MaxPerPage: *f64,
	MaxRetries: *f64,
	Organization: *string,
	Owner: *string,
	ParallelRequests: interface{},
	ReadDelayMs: *f64,
	RetryableErrors: *[]*f64,
	RetryDelayMs: *f64,
	Token: *string,
	WriteDelayMs: *f64,
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.alias">Alias</a></code> | <code>*string</code> | Alias name. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.appAuth">AppAuth</a></code> | <code><a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a></code> | app_auth block. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.baseUrl">BaseUrl</a></code> | <code>*string</code> | The base URL for the GitHub API; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.cachePath">CachePath</a></code> | <code>*string</code> | The path to the cache directory for persisting GitHub API requests between runs; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.insecure">Insecure</a></code> | <code>interface{}</code> | Allow insecure server connections when using SSL. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.legacyClient">LegacyClient</a></code> | <code>interface{}</code> | Use the legacy GitHub client implementation; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.maxPerPage">MaxPerPage</a></code> | <code>*f64</code> | The maximum number of results per page for paginated API requests; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.maxRetries">MaxRetries</a></code> | <code>*f64</code> | The maximum number of retries for failed requests; this defaults to `3`. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.organization">Organization</a></code> | <code>*string</code> | GitHub organization to manage. This can also be set by the `GITHUB_ORGANIZATION` environment variable. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.owner">Owner</a></code> | <code>*string</code> | GitHub organization or user account to manage; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.parallelRequests">ParallelRequests</a></code> | <code>interface{}</code> | Allow the provider to make parallel API calls; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.readDelayMs">ReadDelayMs</a></code> | <code>*f64</code> | The delay in milliseconds between read operations; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.retryableErrors">RetryableErrors</a></code> | <code>*[]*f64</code> | List of HTTP status codes that should be retried; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.retryDelayMs">RetryDelayMs</a></code> | <code>*f64</code> | The delay in milliseconds between retry attempts; |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.token">Token</a></code> | <code>*string</code> | GitHub OAuth or Personal Access Token (PAT) to use for authentication. |
| <code><a href="#@cdktn/provider-github.provider.GithubProviderConfig.property.writeDelayMs">WriteDelayMs</a></code> | <code>*f64</code> | The delay in milliseconds between write operations; |

---

##### `Alias`<sup>Optional</sup> <a name="Alias" id="@cdktn/provider-github.provider.GithubProviderConfig.property.alias"></a>

```go
Alias *string
```

- *Type:* *string

Alias name.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#alias | GithubProvider#alias}

---

##### `AppAuth`<sup>Optional</sup> <a name="AppAuth" id="@cdktn/provider-github.provider.GithubProviderConfig.property.appAuth"></a>

```go
AppAuth GithubProviderAppAuth
```

- *Type:* <a href="#@cdktn/provider-github.provider.GithubProviderAppAuth">GithubProviderAppAuth</a>

app_auth block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#app_auth | GithubProvider#app_auth}

---

##### `BaseUrl`<sup>Optional</sup> <a name="BaseUrl" id="@cdktn/provider-github.provider.GithubProviderConfig.property.baseUrl"></a>

```go
BaseUrl *string
```

- *Type:* *string

The base URL for the GitHub API;

this defaults to the GitHub API URL. If you are using GitHub Enterprise Server (GHES) or GitHub Enterprise Cloud with Data Residency (GHEC-DR), this is required. This can also be set by the `GITHUB_BASE_URL` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#base_url | GithubProvider#base_url}

---

##### `CachePath`<sup>Optional</sup> <a name="CachePath" id="@cdktn/provider-github.provider.GithubProviderConfig.property.cachePath"></a>

```go
CachePath *string
```

- *Type:* *string

The path to the cache directory for persisting GitHub API requests between runs;

if not set there will be no caching between runs. This can also be set by the `GITHUB_CACHE_PATH` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#cache_path | GithubProvider#cache_path}

---

##### `Insecure`<sup>Optional</sup> <a name="Insecure" id="@cdktn/provider-github.provider.GithubProviderConfig.property.insecure"></a>

```go
Insecure interface{}
```

- *Type:* interface{}

Allow insecure server connections when using SSL.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#insecure | GithubProvider#insecure}

---

##### `LegacyClient`<sup>Optional</sup> <a name="LegacyClient" id="@cdktn/provider-github.provider.GithubProviderConfig.property.legacyClient"></a>

```go
LegacyClient interface{}
```

- *Type:* interface{}

Use the legacy GitHub client implementation;

if set to `false`, the new client implementation is used. This can also be set by the `GITHUB_LEGACY_CLIENT` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#legacy_client | GithubProvider#legacy_client}

---

##### `MaxPerPage`<sup>Optional</sup> <a name="MaxPerPage" id="@cdktn/provider-github.provider.GithubProviderConfig.property.maxPerPage"></a>

```go
MaxPerPage *f64
```

- *Type:* *f64

The maximum number of results per page for paginated API requests;

this defaults to `100`. This can also be set by the `GITHUB_MAX_PER_PAGE` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#max_per_page | GithubProvider#max_per_page}

---

##### `MaxRetries`<sup>Optional</sup> <a name="MaxRetries" id="@cdktn/provider-github.provider.GithubProviderConfig.property.maxRetries"></a>

```go
MaxRetries *f64
```

- *Type:* *f64

The maximum number of retries for failed requests; this defaults to `3`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#max_retries | GithubProvider#max_retries}

---

##### `Organization`<sup>Optional</sup> <a name="Organization" id="@cdktn/provider-github.provider.GithubProviderConfig.property.organization"></a>

```go
Organization *string
```

- *Type:* *string

GitHub organization to manage. This can also be set by the `GITHUB_ORGANIZATION` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#organization | GithubProvider#organization}

---

##### `Owner`<sup>Optional</sup> <a name="Owner" id="@cdktn/provider-github.provider.GithubProviderConfig.property.owner"></a>

```go
Owner *string
```

- *Type:* *string

GitHub organization or user account to manage;

this is required when authenticating using a GitHub App. If the owner is not provided and a token is provided, the provider will attempt to auto-detect the owner associated with the token. This can also be set by the `GITHUB_OWNER` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#owner | GithubProvider#owner}

---

##### `ParallelRequests`<sup>Optional</sup> <a name="ParallelRequests" id="@cdktn/provider-github.provider.GithubProviderConfig.property.parallelRequests"></a>

```go
ParallelRequests interface{}
```

- *Type:* interface{}

Allow the provider to make parallel API calls;

this is experimental and may cause concurrency and rate limiting issues. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation is designed to safely handle parallel requests.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#parallel_requests | GithubProvider#parallel_requests}

---

##### `ReadDelayMs`<sup>Optional</sup> <a name="ReadDelayMs" id="@cdktn/provider-github.provider.GithubProviderConfig.property.readDelayMs"></a>

```go
ReadDelayMs *f64
```

- *Type:* *f64

The delay in milliseconds between read operations;

this defaults to `0`. This can be used to mitigate rate limiting issues when performing a large number of read operations. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation is GitHub rate limit aware.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#read_delay_ms | GithubProvider#read_delay_ms}

---

##### `RetryableErrors`<sup>Optional</sup> <a name="RetryableErrors" id="@cdktn/provider-github.provider.GithubProviderConfig.property.retryableErrors"></a>

```go
RetryableErrors *[]*f64
```

- *Type:* *[]*f64

List of HTTP status codes that should be retried;

if not set this uses the provider defaults. This setting only applies when `max_retries` is greater than `0`. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation handles the retry logic.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#retryable_errors | GithubProvider#retryable_errors}

---

##### `RetryDelayMs`<sup>Optional</sup> <a name="RetryDelayMs" id="@cdktn/provider-github.provider.GithubProviderConfig.property.retryDelayMs"></a>

```go
RetryDelayMs *f64
```

- *Type:* *f64

The delay in milliseconds between retry attempts;

this defaults to `1000`. This setting only applies when `max_retries` is greater than `0`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#retry_delay_ms | GithubProvider#retry_delay_ms}

---

##### `Token`<sup>Optional</sup> <a name="Token" id="@cdktn/provider-github.provider.GithubProviderConfig.property.token"></a>

```go
Token *string
```

- *Type:* *string

GitHub OAuth or Personal Access Token (PAT) to use for authentication.

This can also be set by the `GITHUB_TOKEN` environment variable.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#token | GithubProvider#token}

---

##### `WriteDelayMs`<sup>Optional</sup> <a name="WriteDelayMs" id="@cdktn/provider-github.provider.GithubProviderConfig.property.writeDelayMs"></a>

```go
WriteDelayMs *f64
```

- *Type:* *f64

The delay in milliseconds between write operations;

this defaults to `1000`. This is used to mitigate the GitHub API's abuse rate limits when writing. Note that **ALL** requests to the GraphQL API are implemented as `POST` requests under the hood, so this setting affects those calls as well. This is ignored for the REST API when `legacy_client` is `false` since the new client implementation is GitHub rate limit aware.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/integrations/github/6.13.0/docs#write_delay_ms | GithubProvider#write_delay_ms}

---



