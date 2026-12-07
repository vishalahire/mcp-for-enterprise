# Enterprise MCP authentication and authorization

Research reviewed 7 December 2026. This guide uses the MCP 2026-07-28 profile as its reference and identifies where product combinations need tenant validation. The patterns are architectural recommendations grounded in published documentation.

## Start with identity at each boundary

For each route record **who requests the action, who signs the access token, which resource accepts it, whose permissions govern downstream execution, and who may approve it**. Keep the user, OAuth client, workload, business approver and execution principal distinct in policy and audit.

| Boundary | Identity and enforcement |
| --- | --- |
| User → host | Enterprise or vendor sign-in. OIDC or SAML can authenticate the person to the host. |
| MCP client → remote MCP resource | The resource's trusted authorization server issues an access token for that resource. The server evaluates caller, client, tenant and permitted operation. |
| Gateway → MCP server | Either preserve the original resource boundary with a transparent proxy, or authenticate afresh to a separately protected backend. |
| MCP server → domain API | Obtain a separate API credential with the right audience. Use delegation when the API should enforce the user's entitlements, or an explicitly authorized workload identity. |
| Approval → executor | A trusted approval service records the business decision for a specific operation. The executor verifies the decision and current entitlements. |

**Enterprise SSO and token issuance can belong to different parties.** Entra can authenticate a user through federation while Glean or Tableau handles the OAuth grant for its hosted MCP service. Use the issuer advertised for the actual endpoint and verify audience, tenant/site and effective permissions. An ID token, login cookie or token issued for a different API gives no authority at the MCP endpoint.

## Select the mechanism

| Mechanism | Use | Deployment checks |
| --- | --- | --- |
| OAuth authorization code with PKCE | Interactive per-user access from an IDE, enterprise agent app or managed connector | Match the actual redirect URI, supported registration method, resource indicator, scopes and consent policy. Test expiry, refresh, revocation and step-up. |
| Pre-registered OAuth client, CIMD or DCR | Register or identify the OAuth client for a user flow | Pre-register for fixed enterprise controls where practical. 2026-07-28 recommends Client ID Metadata Documents (CIMD) and keeps deprecated Dynamic Client Registration (DCR) for compatibility. Some products still depend on DCR. Qualify the intersection. Use public clients for desktop tools where supported. Keep confidential credentials at a secure server-side boundary. |
| Entra On-Behalf-Of (OBO) or approved token exchange | Preserve delegated access from a middle tier to a supporting downstream API | Entra OBO requires a user access token addressed to the exchanging middle tier, plus downstream permissions and consent. Exchange for a new API token. Cross-issuer exchange requires explicit trust and support from the receiving provider. |
| Client credentials or federated workload identity | Scheduled, event-triggered or service-to-service execution | Verify support for the MCP OAuth Client Credentials extension or the agreed deployment profile. Prefer short-lived credentials backed by federation, managed identity or asymmetric client authentication where supported. Assign app permissions by workload, tenant and environment. A GKE workload identity can reach Google Cloud APIs with IAM grants, while the inbound MCP caller can still authenticate through Entra. |
| Enterprise-Managed Authorization | Centrally provision user access across compatible MCP hosts and servers | The stable optional extension uses cross-app access (XAA). Verify support and configuration across host, authorization servers and resource. Test assignment and revocation. VS Code documents XAA support, which does not establish support for a given tenant or vendor endpoint. |
| API key, vendor PAT, signed vendor JWT or static bearer | A documented vendor requirement or a bounded legacy integration | Establish the actual subject, privileges, expiry and rotation. Store secrets in a vault or managed connector, separate them by workload and environment, and limit available tools. Treat shared credentials as a shared execution identity. Signed vendor assertions such as Tableau UAT have vendor-specific exchange and scope rules. |
| mTLS and private networking | Authenticate workloads at a network boundary and restrict reachability | Use alongside operation-level authorization. A private route or certificate does not establish the initiating user's entitlements. |
| Local stdio | A trusted local subprocess on a developer machine or runner | The MCP HTTP OAuth profile does not apply. Use the vendor's supported local credential mechanism, constrain the OS identity and environment, and review binaries and workspace config. Downstream API calls still need credentials. |

OAuth user consent authorizes a grant. Approval to load an MCP server authorizes a client configuration. Execution policy determines whether a concrete action is allowed.

## Scenario matrix

| Route | Recommended flow | What to qualify |
| --- | --- | --- |
| VS Code or Claude Code → enterprise gateway → internal MCP | Enterprise OAuth with a client registration matched to the IDE. Terminate at the logical MCP resource, then use delegated exchange or a scoped workload credential for each separately protected backend. | Discovery and callback through the public consumer URL. Client policy across local, remote and noninteractive sessions. Entitlements and denial at the action boundary. |
| VS Code or Claude Code → internal MCP directly | Same enterprise OAuth and business policy at the MCP server or its ingress. | Server owns metadata, access validation, per-tool and per-object enforcement, rate limits, auditing and disablement. Validate reachability from the actual editor or shell environment. |
| VS Code or Claude Code → vendor-hosted MCP directly | Vendor-supported user OAuth, often with enterprise SSO upstream of the vendor issuer. | Supported client and callback, tenant selection, user-level data access, approved tools, logging, revocation and alternate write paths. |
| Glean → enterprise gateway or direct internal MCP | Configure Glean as the OAuth client. Prefer per-user OAuth when access differs by person. Use the exact Glean callback and register a confidential web client where required. | Glean documents managed OAuth setup, DCR and manual OAuth alternatives for custom servers. Test server reachability from Glean, availability of the chosen auth method, Entra registration and resource selection, per-user versus shared grants, and behavior in scheduled runs. |
| Glean → vendor-hosted MCP | Use the specific connector's documented OAuth registration and credential mode. Prefer per-user grants for user-scoped data. | Built-in and custom configurations can differ. Check provider approval of the redirect, tool selection, site mapping, and the identity actually used for background runs. |
| Any host → enterprise gateway → vendor-hosted MCP | Use either transparent proxying that preserves the vendor's resource contract, or explicit brokering with separate enterprise ingress and a vendor grant for egress. | Verify vendor policy, discovery, audience mapping, redirect ownership, refresh and revocation. If the vendor only supports approved clients or direct callbacks, qualify a direct read route or use an enterprise adapter over the supported API. |
| Enterprise host → vendor package self-hosted | Protect MCP ingress with enterprise OAuth if the package supports the issuer. Configure the package's downstream vendor auth separately. | Validate what subject the vendor API sees, including whether the package uses a separate PAT, UAT or service account. |
| Scheduler or event worker → MCP | Use a dedicated workload grant and explicit triggering identity where auditable. For governed writes, submit a proposal and resume via a durable workflow using a narrowly authorized execution identity. | Test disabled workloads, tenant isolation, missed approvals, revoked approvals and lost responses. |
| Agent → agent → MCP | Identify the receiving agent as a separate client. Propagate requester context through a trusted channel and obtain a new resource-bound grant when delegation is required. | Recheck delegation and authorization after handoff. A conversation message or forwarded bearer token does not establish delegated authority. |
| Partner or multi-tenant service → enterprise MCP | Bind the caller to an approved tenant, client and entitlement mapping. Partition token caches, catalogs, credentials and audit by tenant and environment. | Test guests and B2B accounts, subject collisions, offboarding, vendor-site mismatches and replay against another tenant. |

### Gateway models

1. **Transparent proxy.** The upstream server remains the OAuth resource. Preserve the resource identifier, discovery and authorization semantics end to end. A routing alias, path rewrite or custom hostname can break this contract. Validate with the actual client.
2. **Terminating gateway.** The gateway acts as the resource for inbound requests. It validates the token and acquires a separate grant for any distinct backend resource. If the backend is a private component of the same logical resource, authenticate the service hop and propagate minimal identity context through a trusted mechanism. Reject client-supplied identity headers.
3. **Vendor credential broker.** Maintain authorized vendor grants keyed by tenant/site, user or workload, issuer and client. Route each operation under a grant that matches its authorization model. When the vendor cannot preserve needed user entitlements, use a different supported route or restrict the capability.

In every model, validate token issuer, audience, tenant, time and scope or app role using trusted keys or introspection as applicable. Cache credentials by authorization boundary. Do not forward a token addressed to another resource. Treat session or request identifiers as correlation data. Enforce tool invocation independently of catalog visibility, and keep required restrictions in place on alternate routes.

### Product-specific starting points

- **VS Code.** The MCP configuration reference documents a pre-registered OAuth client ID, and VS Code's extension guidance describes CIMD, DCR and static registration options. Confirm the exact VS Code version, redirect contract, tenant policy and where a local process or network request runs in desktop, remote or container contexts. [Configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) · [Extension guidance](https://code.visualstudio.com/api/extension-guides/ai/mcp) · [XAA release notes](https://code.visualstudio.com/updates/v1_123)
- **Claude Code.** The product documents remote HTTP OAuth, CIMD, DCR and preconfigured client credentials, including fixed loopback ports. It also documents managed MCP configuration and differences in project-server prompts across execution modes. Qualify CLI separately from hosted Claude connectors and verify managed restrictions in CI or headless runs. [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)
- **Glean consuming MCP.** Glean's inbound-to-platform connector configuration is distinct from Glean's own published MCP server. Documentation covers per-user sign-in, admin-managed keys or credentials and callback failures. Verify which mode the selected custom server or built-in connector provides, and whether a private endpoint is reachable by the managed runtime. [Connector credential troubleshooting](https://docs.glean.com/troubleshooting/error-codes/tools/mcp-server-auth-rejected) · [Callback handling](https://docs.glean.com/troubleshooting/error-codes/tools/mcp-dcr-redirect-uri-rejected) · [Vendor requirements](https://docs.glean.com/administration/tools/vendor-specific-mcp-authentication)
- **Glean serving MCP.** Glean can issue the MCP OAuth token while delegating user authentication to the configured enterprise IdP. It documents restricted DCR, admin-created OAuth clients and an enterprise IdP authorization-server option. Confirm which mode is configured in the tenant and supported by the host. [Glean authorization server](https://docs.glean.com/administration/oauth/authorization-server) · [Server setup](https://docs.glean.com/administration/platform/mcp/enable-mcp-servers) · [Authentication guidance](https://docs.glean.com/administration/platform/mcp/best-practices)
- **Tableau hosted and self-hosted.** Hosted Tableau MCP uses OAuth and documents calling Tableau REST APIs as the authorizing user. Verify the Tableau Cloud site and its SSO configuration. Self-hosted Tableau MCP documents an external issuer and separate downstream auth choices. If it validates Entra OAuth at ingress and uses UAT or PAT downstream, inspect the configured Tableau subject and permissions before exposing it to multiple users. Qualify read and authoring surfaces separately. [Hosted Tableau MCP](https://tableau.github.io/tableau-mcp/docs/hosted-tableau-mcp) · [Self-hosted OAuth](https://tableau.github.io/tableau-mcp/docs/configuration/mcp-config/oauth) · [UAT](https://tableau.github.io/tableau-mcp/docs/configuration/mcp-config/authentication/uat)

## Release evidence

Record the exact client build, protocol profile, transport, endpoint, gateway mode, issuer and registration, callback, audiences, tenant/site, grant mode, scope/role mapping, downstream identity, available tools and approval enforcement point. Test the route end to end with synthetic data.

- Exercise first login, refresh, expiry, revocation, offboarding and Conditional Access or provider-required step-up. Confirm a wrong issuer, audience, tenant, scope or callback fails in the expected place.
- Verify that two users with different entitlements see different authorized results. Confirm a shared credential never silently replaces failed delegation.
- Verify that direct routing and headless execution cannot bypass restrictions on governed tools. Exercise inspection of a single audit trail from initiator through client, approval and executor to the vendor response without recording tokens.
- Exercise rotation, incident disablement, vendor outages and grant-store recovery. Verify refresh tokens remain isolated by client, tenant and user or workload.

See [governed actions](governed-actions.md) for enforcement after authentication and the [server review template](../templates/server-review.md) for deployment evidence.

## Primary standards and infrastructure sources

- [MCP HTTP authorization, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) and [MCP security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- [MCP OAuth Client Credentials extension](https://modelcontextprotocol.io/extensions/auth/oauth-client-credentials) and [Enterprise-Managed Authorization](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/)
- [Entra OBO](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow) and [Azure API Management MCP security](https://learn.microsoft.com/en-us/azure/api-management/secure-mcp-servers)
- [Workload Identity Federation for GKE](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity)
