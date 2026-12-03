---
title: "Workload Identity Attributes"
abbrev: "Workload Identity Attributes"
category: std

docname: draft-heigh-wimse-workload-identity-metadata-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Workload Identity in Multi System Environments"
keyword:
 - workload identity
 - agent identity
 - identifier
 - attributes
 - delegation
venue:
  group: "Workload Identity in Multi System Environments"
  type: "Working Group"
  mail: "wimse@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/wimse/"
  github: "szh/draft-agent-identity-metadata"
  latest: "https://szh.github.io/draft-agent-identity-metadata/draft-heigh-wimse-workload-identity-metadata.html"

author:
 -
    ins: S. Heigh
    name: Shlomo Heigh
    organization: Palo Alto Networks
    email: sheigh@paloaltonetworks.com
 -
    ins: J. Salowey
    name: Joseph Salowey
    organization: Palo Alto Networks
    email: joe@salowey.net
 -
    ins: Y. Rosomakho
    name: Yaroslav Rosomakho
    organization: Zscaler
    email: yrosomakho@zscaler.com

normative:

informative:
  SPIFFE-JWT-SVID:
    title: "SPIFFE JWT-SVID"
    target: "https://github.com/spiffe/spiffe/blob/main/standards/JWT-SVID.md"
    author:
      - org: "SPIFFE Project"
  SPIFFE-X509-SVID:
    title: "SPIFFE X.509-SVID"
    target: "https://github.com/spiffe/spiffe/blob/main/standards/X509-SVID.md"
    author:
      - org: "SPIFFE Project"

...

--- abstract

This document specifies attributes associated with a workload's identity that are used for
auditing, authorization, accounting, and other purposes. It profiles existing claims for group
membership, roles, and entitlements, with delivery either in JWT-based Workload Identity Credentials
or through an authenticated workload attribute endpoint. The endpoint supports attribute retrieval for
workloads using JWT-based or X.509-based credentials and disclosure according to the caller's
authorization. An optional JWT claim or X.509 certificate extension identifies the attribute
endpoint for the credential's subject.

This document also defines the separation between identifier and attributes. It distinguishes workload
attributes and durable principal associations from per-request delegation and grants such as scopes,
and states the requirements that make the separation sound, including identifier uniqueness.

The document applies to workloads generally, including services, batch and continuous integration
jobs, serverless functions, and AI agents. Agentic use cases are discussed separately.

--- middle

# Introduction {#intro}

An identifier denotes a workload. Attributes describe it. These are different things with different
lifetimes, different authorities, and different exposure, and conflating them causes concrete harm.

Deployments that need to authorize on a workload's group, role, or owner commonly encode those
attributes in the identifier, producing identifiers of the form:

~~~
spiffe://example.com/ns/prod/team/payments/role/reconciler/service/reconciliation
~~~

Relying parties then parse the path and authorize on its components. This appears to work, and it
is the path of least resistance because the identifier is the one field guaranteed to reach the
relying party. It is nonetheless unsound, for reasons developed in {{pollution}}: the identifier
format does not promise parseable semantics, attributes and identifiers have different lifetimes,
and the identifier is the most widely exposed field in the system.

This document specifies the alternative. An identifier denotes the workload or workload instance
selected by the deployment's identity model; attributes are carried as Workload Attributes rather
than in its structure. This document profiles attributes carried in a JWT-based Workload Identity
Credential, such as a WIMSE Workload Identity Token {{!WIMSE-CREDS=I-D.ietf-wimse-workload-creds}}
or a JWT-SVID, or retrieved from an authenticated attribute endpoint. Both delivery methods use the
same attribute model and bind attributes to the complete Workload Identifier. The endpoint also
supports workloads authenticated using X.509 credentials, for which this document defines no in-band
attribute encoding. Either credential format can carry a reference to the attribute endpoint.

Where suitable claims already exist, this document profiles them rather than defining new ones. Group,
role, and entitlement claims are already registered {{!OAUTH-JWT=RFC9068}} with semantics drawn from SCIM
{{!SCIM-CORE=RFC7643}}, and delegation is already expressible {{?OAUTH-TOKEN-EXCHANGE=RFC8693}}.

The separation between identifiers and workload attributes applies across workload types. A replicated
service can change team membership without changing its identifier. A continuous integration (CI) job
or a batch job can have a role independent of the worker on which it runs. A serverless function can
retain its workload identifier across invocations, while a deployment requiring separate attribution
can assign identifiers to individual instances.

AI agents have the same needs, with additional considerations discussed in {{agentic}}.

## Scope

In scope:

* the separation between identifier and attributes, and requirements enforcing it;
* attributes for workload group, role, and entitlements, and consideration of durable principal
  associations;
* how attributes are carried in JWT-based identity credentials or retrieved through an
  authenticated API;
* endpoint location, request and response formats, and authorization-dependent disclosure;
* a JWT claim and an X.509 certificate extension for identifying the attribute endpoint;
* attributes asserted by a credential issuer that exchanges credentials across trust domains;
* the identifier uniqueness requirements that the separation depends on.

Out of scope:

* the identifier format itself, which is {{!WIMSE-IDENTIFIER=I-D.ietf-wimse-identifier}};
* defining new workload authentication mechanisms or selecting a mandatory-to-implement
  authentication binding;
* carrying the attributes themselves in X.509 credentials;
* independently signed attribute responses and their forwarding to other parties;
* how a relying party reaches an authorization decision from attributes;
* verification of the identity credentials, for which see
  {{Section 3 of WIMSE-CREDS}}, {{SPIFFE-JWT-SVID}}, and {{SPIFFE-X509-SVID}}.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

The terms Workload, Workload Instance, and Workload Identity Credential are used as defined in
{{Section 2 of ?WIMSE-ARCH=I-D.ietf-wimse-arch}}. Workload Identifier and Issuer are used as defined in
{{Section 3 of WIMSE-IDENTIFIER}}.

A workload can have multiple concurrent instances. A Workload Identifier can identify a logical
workload or a particular instance, according to deployment policy; this document does not require a
separate identifier for each process, replica, job, or invocation.

Workload Attributes:
: Attributes of the workload or workload instance denoted by a Workload Identifier, distinct from
  that identifier, asserted for authorization, audit, accounting, and similar purposes. Workload
  Attributes can change during the lifetime of the Workload Identifier they describe.

Credential issuer:
: The entity that issues a Workload Identity Credential, such as the Identity Server that issues a
  WIT ({{Section 5.1 of WIMSE-CREDS}}). It need not be the Issuer that assigns the Workload
  Identifier, nor the entity that determines Workload Attributes.

The Workload Identity Credentials discussed here include WIMSE Workload Identity Tokens (WITs) and
Workload Identity Certificates (WICs), defined in {{WIMSE-CREDS}}, and SPIFFE
JWT-SVIDs {{SPIFFE-JWT-SVID}} and X.509-SVIDs {{SPIFFE-X509-SVID}}. SPIFFE refers to these objects as
identity documents; this document uses "credential" throughout, consistent with WIMSE terminology.

# The Separation Principle {#separation}

## Why Attributes Are Not Encoded in Identifiers {#pollution}

The reasons below are independent: a solution that mitigates one still faces the others.

Path semantics are not guaranteed.
: {{Section 4.2 of WIMSE-IDENTIFIER}} states that path contents are "deployment-specific and
  are interpreted according to the scheme, policy of the trust domain, as implemented by the issuer or
  issuers authorized for that trust domain", and {{Section 4.3 of WIMSE-IDENTIFIER}} requires
  that consumers "MUST compare and authorize Workload Identifiers using the complete URI, rather than
  relying only on individual components such as the path". A relying party parsing path components to
  recover a role depends on a trust domain's naming policy, not on anything the identifier format
  guarantees.

Lifetimes differ.
: A Workload Identifier is stable; it is the thing audit records and authorization grants refer to over
  time. Attributes are mutable: a workload is reassigned to another team, its role narrows, its
  owner changes. Encoding a mutable attribute in a stable identifier forces a choice between two bad
  outcomes. Re-identifying the workload whenever an attribute changes breaks every grant and every
  historical audit record that named it. Leaving the identifier alone lets it assert something that is
  no longer true.

Cardinality multiplies.
: Encoding *n* attributes produces an identifier space that is their cross product. Every combination
  of group, role, and owner becomes a distinct identifier requiring its own registration, its own
  grants, and its own policy entries.

Authorization becomes string matching.
: Policy written against path prefixes couples authorization to a naming convention. Renaming a team
  silently changes who is authorized, and the coupling is invisible at both the policy and the naming
  end. {{Section 7.6 of WIMSE-IDENTIFIER}} advises consumers against exactly this, warning
  that prefix matching "may lead to incorrect authorization".

Exposure is maximal.
: The identifier is the most widely visible field in the system. It appears in audit logs across every
  component on the call path, in certificate subject alternative names transmitted during TLS
  handshakes, and in diagnostic output. Attributes embedded there are disclosed wherever the
  identifier travels, which is everywhere. {{Section 7.5 of WIMSE-IDENTIFIER}} raises the
  same concern for descriptive paths generally. It is most acute for human identity; see {{privacy}}.

Authority differs.
: The authority competent to assign an identifier is not necessarily the authority competent to assert
  a role or a principal association. Encoding both in one string requires a single issuer to be
  authoritative for all of it.

WIMSE has already applied this reasoning to a narrower case.
{{Section 4 of WIMSE-CREDS}} requires that where a deployment has several labels for
one runtime, additional correlation "MUST NOT be encoded as a second workload identifier", directing
deployments to additional claims instead. This document generalizes that reasoning from correlation data
to workload attributes.

PKIX addressed the same tension earlier, separating attributes from identity certificates into attribute
certificates {{?INET-CERT=RFC5755}}. The mechanism saw limited deployment, but the analysis holds and the
separation it describes is the one specified here.

## Content of the Workload Identifier {#identifier-role}

A Workload Identifier MUST unambiguously denote the workload or workload instance selected by the
deployment's identity model. Multiple instances MAY share an identifier when they are intended to be
treated as the same service for authentication, authorization, and auditing, as specified in
{{Section 4.2 of WIMSE-IDENTIFIER}}.

A relying party SHOULD obtain the subject's group, role, or principal association from Workload
Attributes rather than infer it from the identifier. If it is configured to obtain any of them from
Workload Attributes, it MUST NOT infer that attribute from the identifier, even when the attributes are
unavailable. Permissions and scopes are addressed in {{permissions}}.

An Issuer MAY use structured paths for administrative convenience, such as delegating naming
authority within a trust domain or making identifiers readable to operators. Any such structure is
defined by the trust domain's policy, not by the identifier format. A relying party SHOULD NOT base
an authorization decision on part of a Workload Identifier unless that policy explicitly defines what
the part means, consistent with {{Section 7.6 of WIMSE-IDENTIFIER}}.

## Content of the Workload Identity Credential {#document-role}

A Workload Identity Credential asserts a Workload Identifier and MAY assert Workload Attributes
describing the workload or workload instance that identifier denotes. Attributes in a Workload
Identity Credential is asserted by the credential issuer and inherits the credential's signature,
its validity period, and its trust path. That is what distinguishes it from an attribute the
workload asserts about itself at the application layer.

A Workload Identity Credential MAY also identify an attribute endpoint for its subject, using the
JWT claim in {{attribute-uri-claim}} or the X.509 extension in {{sanuri-attribute-endpoint}}. This
reference locates an API; it does not itself carry the attributes returned by that API.

## In-Band Attributes and API Retrieval {#in-band}

Attributes in a JWT-based Workload Identity Credential reach a relying party with the credential,
avoiding a separate API call and a dependency on an available attribute service at decision time.
However, additional claims increase token size (token bloat), are transmitted whenever that token
is presented, and reflect the attributes asserted at credential issuance. This document defines no
encoding for carrying these attribute claims in X.509 credentials ({{x509}}).

Retrieval through the API in {{attribute-endpoint}} keeps attributes out of the credential, supports
X.509-based deployments, and lets the service disclose different claims to different authorized
callers. Attributes can be updated without reissuing credentials. Retrieval adds a network request,
latency, and an availability dependency, and its freshness depends on the service's data sources
({{staleness}}). The service can obtain attributes from stored records or derive them from
authoritative information; this document does not require a separate pre-provisioned record for every
workload.

A deployment MAY use either method or both, for example carrying frequently used attributes in a
JWT and retrieving additional attributes when needed. Claim semantics are independent of delivery;
{{consistency}} addresses differences between the assertions a relying party receives.

# Workload Attributes {#attributes}

## Reuse of Existing Claims {#reuse}

This document does not define new claims for group, role, or permission where registered claims exist.
{{Section 7.2.1 of OAUTH-JWT}} registers `groups`, `roles`, and `entitlements` in the JSON Web Token
Claims registry, referring for their definitions to {{Section 4.1.2 of SCIM-CORE}}. A Workload Identity
Credential or attribute endpoint response expressing a workload's group, role, or entitlements MUST
use those claims with the same meanings and value encodings.

| Attribute | Claim | Source |
|---|---|---|
| Group membership | `groups` | {{OAUTH-JWT}}, {{SCIM-CORE}} |
| Role | `roles` | {{OAUTH-JWT}}, {{SCIM-CORE}} |
| Coarse entitlements | `entitlements` | {{OAUTH-JWT}}, {{SCIM-CORE}} |

Two aspects of this reuse need stating explicitly.

The subject is the workload.
: {{Section 2.2.3.1 of OAUTH-JWT}} motivates these claims in terms of the resource owner, citing
  "resource owner memberships in roles and groups" and "entitlements assigned to the resource owner",
  and {{SCIM-CORE}} defines them as attributes of a SCIM `User`. This document applies them to the subject of
  the Workload Identity Credential or attribute response, which is a workload or workload instance
  rather than a person.
  The registrations themselves are subject-neutral, so no conflict arises, but a relying party MUST
  interpret these claims as describing the workload or workload instance denoted by `sub` and
  MUST NOT interpret them as describing any associated principal ({{principal}}).

Value encoding is not fully determined.
: {{Section 8.7.1 of SCIM-CORE}} defines all three as multi-valued complex attributes whose elements
  carry `value`, `display`, `type`, and `primary` sub-attributes. They differ in content rather than
  structure. {{SCIM-CORE}} specifies no vocabulary or syntax for `roles` and `entitlements`,
  expecting a role value to be "a String or label representing a collection of entitlements". For
  `groups` it defines canonical types "direct" and "indirect" and ties `value` and `$ref` to SCIM
  `Group` resources, which have no counterpart here. {{Section 2.2.3.1 of OAUTH-JWT}} states that
  authorization servers "SHOULD encode the corresponding claim values according to the guidance
  defined in" {{SCIM-CORE}} and points to an example in which `groups` is an array of objects, but
  does not say whether an array of strings conforms. Until this is settled, credential issuers and
  attribute services SHOULD encode all three claims as arrays of strings, and a relying party SHOULD
  accept an array of objects bearing a `value` sub-attribute as equivalent to the array of those
  `value` strings. See {{open-issues}} item 2.

Values are otherwise trust-domain specific, and this document defines no vocabulary. A relying party
MUST treat an unrecognized value as conveying no authority rather than as a wildcard.

## Associated Principal {#principal}

A workload can have a durable association with a person, an organization, or another workload, such as
an owner or operator. It can also act on behalf of a principal for a particular request. These are
different relationships: an ownership or operational association does not itself confer authority to
act on that principal's behalf. Some workloads operate autonomously and have no delegated principal
for a request.

{{Section 4 of WIMSE-CREDS}} requires each Workload Identity Credential to carry
exactly one Workload Identifier, in `sub` for a WIT. An associated principal does not replace that
identifier. The credential identifies the workload, even when a separate authorization artifact
describes a delegation relationship.

Applying the distinction of {{permissions}}, per-request delegation belongs in the authorization
context, such as an OAuth access token, rather than in Workload Attributes. {{OAUTH-TOKEN-EXCHANGE}}
provides mechanisms for expressing delegation in tokens. The particular access-token claims depend
on the applicable authorization profile; the AI agent profile is discussed in {{agentic}}.

Whether a durable principal association is an attribute worth asserting as Workload Attributes,
and how it should be represented, remains open. This document defines no claim for that
association; see {{open-issues}} item 1. Where the associated principal is a person, asserting it is
subject to {{privacy}}.

## Permissions and Scopes {#permissions}

Deployments frequently want a workload's permissions in its Workload Identity Credential. This document
distinguishes two cases and treats them differently, because they are not the same kind of statement.

Attributes of the subject, such as group, role, and coarse entitlements, describe what the workload
is. They are relatively stable, they are meaningful independent of any particular relying party, and
the credential issuer is plausibly authoritative for them. These belong in the Workload Identity
Credential or an attribute endpoint response per {{reuse}}.

Grants, such as scopes and fine-grained permissions, describe what the workload may do at a given
resource at a given moment. They are relationship-specific, they change faster than an identity
credential's lifetime, and the authority for them is the resource owner or an authorization server,
not the credential issuer.

Accordingly, a Workload Identity Credential MAY carry coarse entitlements per {{reuse}}, but SHOULD NOT carry
resource-specific scopes or fine-grained permissions. Where a deployment carries them anyway, a relying
party MUST NOT treat them as authoritative for an authorization decision, and MUST obtain authorization
from its own policy or from an authorization server. {{capability}} gives the reasoning.

The same distinction applies to API responses. Retrieving attributes does not itself grant the target
workload permission to access a resource, and the caller's permission to retrieve attributes does not
confer authority to act as the target workload.

## Identifier Uniqueness {#uniqueness}

The separation principle depends on the identifier unambiguously denoting its subject at the
granularity selected by the deployment. Where workloads intended to be separately authorized,
revoked, or attributed share an identifier, attributes cannot restore the distinction: a relying party
cannot establish whether workload-specific attributes describe the caller or a co-tenant.

{{Section 4.3 of WIMSE-IDENTIFIER}} requires that issuers
"MUST ensure uniqueness of all Workload Identifiers they assign"; and
{{Section 4.5 of WIMSE-IDENTIFIER}} and {{Section 7.4 of WIMSE-IDENTIFIER}} advise
against reassigning a retired identifier. Sharing is permitted only where the instances "are intended to
be treated as the same workload for the purpose of authentication, authorization, and auditing"
({{Section 4.2 of WIMSE-IDENTIFIER}}). Replicas of a service can satisfy that condition;
workloads requiring separate authorization or attribution do not satisfy it merely because they share
an execution environment. If an identifier denotes a logical workload with multiple instances,
attributes bound only to that identifier MUST describe that workload, rather than properties of one
particular instance that do not apply to the others.

What none of these address is the case that makes the requirement hard to meet in practice:
platforms commonly issue a credential scoped to the execution environment rather than to the
workload, such as an execution role assumed by every workload in a deployment, so the only subject
available to a credential issuer is one shared by several workloads that require distinct
identities. Therefore:

A credential issuer MUST NOT use the subject of a platform-provided execution credential as a
Workload Identifier where that credential is, or may become, available to workloads or instances
that require distinct identities under the deployment's identity model.

Where the platform offers only such a credential, a credential issuer MUST determine which workload
or instance is requesting a credential, by a means the workload does not control, and MUST issue a
Workload Identity Credential asserting the corresponding Workload Identifier rather than passing the
shared execution credential through. The execution credential MAY be an input to that
determination as evidence of the execution environment; it MUST NOT be the sole input. These
requirements do not prohibit a shared credential for instances intentionally treated as the same
workload.

# Agentic Use Cases {#agentic}

AI agents are workloads to which the attribute model in this document applies. An agent may run as a
long-lived service, an ephemeral task, or multiple concurrent instances. Its group membership, roles,
and entitlements describe the agent identified by the credential. Per-request delegation is a
separate relationship, as discussed in {{principal}}.

Autonomous operation:
: An agent performing scheduled reconciliation can operate under its own workload identity and
  authorization. An owner or operator association, if asserted, does not imply that each action is
  performed on that principal's behalf.

Delegated operation:
: An assistant can act on behalf of a human or another workload for a particular request. Its
  Workload Identity Credential still identifies the agent, while a separate authorization context
  expresses the delegation. The agent's `groups` and `roles` do not become those of the delegating
  principal. {{Section 10.3 of ?WIMSE-AIMS=I-D.ietf-wimse-aims}} describes an OAuth profile in which the agent's
  identifier appears in the access token's `client_id`, and the user or system on whose behalf it
  acts appears in `sub`. That profile does not change the subject of the agent's Workload Identity
  Credential.

Shared execution environments:
: A platform can host several agents in the same process, container, or execution role. Agents that
  require separate authorization or attribution need distinct identifiers under {{uniqueness}};
  shared infrastructure alone does not establish that they are the same workload. Conversely,
  replicas or sessions intentionally treated as instances of the same agent need not acquire
  distinct identifiers solely because they are separate executions.

{{Section 6 of WIMSE-AIMS}} requires an agent participating in that framework to be assigned
exactly one WIMSE identifier. That requirement belongs to the agent framework; this document follows
the general workload and instance identity model of {{WIMSE-IDENTIFIER}}.

# Attributes and Endpoint References in Workload Identity Credentials {#carriage}

## JWT-Based Credentials {#jwt}

Attributes are carried as claims in the JWT {{!JWT=RFC7519}} claims set, using the claims in
{{reuse}}. No new mechanism is required, and the rules for doing so are already established:
{{Section 5.1.2 of WIMSE-CREDS}} permits additional claims in a WIT, requires that a recipient
ignore claims it does not understand, discourages private claim names, and requires that claims used
outside closed environments be registered with IANA. Because the claims in {{reuse}} are already
registered, a Workload Identity Credential expressing workload group, role, or entitlements
satisfies those rules without further action.

### Attribute URI Claim {#attribute-uri-claim}

This document defines the optional `attributes_uri` claim for JWT-based Workload Identity Credentials,
including WITs. Its value MUST be a single JSON string containing the URI of a workload attribute
API endpoint for the subject identified by the credential's `sub` claim. The URI MUST satisfy
{{endpoint-uri}}. It identifies an API endpoint, not a complete request URI: the client adds the
subject identifier as the `sub` query parameter according to {{attribute-request}}.

The claim is carried in the signed JWT claims set. A client MUST validate the credential according
to its applicable profile before using this claim for endpoint selection ({{endpoint-location}}).
The claim MAY appear whether or not the credential also carries Workload Attributes. Its absence
does not imply that attributes are unavailable; the other location mechanisms in {{endpoint-location}}
remain applicable. This document requests registration of the claim in {{iana-jwt}}.

### Examples {#attribute-uri-examples}

The following non-normative examples show Workload Identity Credentials for the reconciliation service
that {{intro}} names with an attribute-bearing identifier. Its replicas share a workload identifier and
the same Workload Attributes. In each example, the identifier is opaque and the attributes appear only
as claims.

A WIT, whose JOSE header carries `"typ": "wit+jwt"`:

~~~ json
{
  "iss": "https://issuer.example.com",
  "sub": "wimse://example.com/workload/a7f3c1a24b904d61",
  "attributes_uri": "https://attributes.example.net/workload-info",
  "iat": 1757894400,
  "exp": 1757898000,
  "jti": "e1f0c7d2a9b34c58",
  "cnf": {
    "jwk": {
      "alg": "ES256", "kty": "EC", "crv": "P-256",
      "x": "f83OJ3D2xF1Bg8vub9tLe1gHMzV76e8Tus9uPHvRVEU",
      "y": "x_FEzRu9m36HLN_tue659LNpXW6pCyStikYjKIWI5a0"
    }
  },
  "groups": ["team-payments"],
  "roles": ["reconciler"],
  "entitlements": ["ledger-read"]
}
~~~

The `cnf` claim is mandatory in a WIT and binds the credential to the workload's key; a WIT has no `aud`
claim and cannot be used as a bearer token
({{Section 5.1 of WIMSE-CREDS}}). The same workload's JWT-SVID {{SPIFFE-JWT-SVID}} is instead
audience-restricted and carries no confirmation claim:

~~~ json
{
  "sub": "spiffe://example.com/workload/a7f3c1a24b904d61",
  "aud": ["spiffe://example.com/service/ledger"],
  "attributes_uri": "https://attributes.example.net/workload-info",
  "iat": 1757894400,
  "exp": 1757898000,
  "groups": ["team-payments"],
  "roles": ["reconciler"],
  "entitlements": ["ledger-read"]
}
~~~

The attributes are identical across these two examples. Two properties illustrate what the separation
buys. Reassigning the workload to another team
changes `groups` and leaves `sub` untouched, so every existing grant and every historical audit record
that named the workload remains valid and remains accurate. And a relying party that is not authorized to
learn the workload's role can be issued a credential omitting `roles`, without changing the workload's
identifier, because the identifier no longer carries it.

Both examples also identify the same attribute endpoint. A client selecting that endpoint appends
the respective credential's complete `sub` value; it does not treat the two identifier schemes as
interchangeable.

## X.509-Based Credentials {#x509}

X.509 certificates have no JWT claims set. This document defines an extension for locating a
attribute endpoint, but no encoding for carrying the attributes themselves in X.509
credentials.

{{Section 6.1 of WIMSE-CREDS}} defines the Workload Identity Certificate, which carries the Workload
Identifier in a single URI SubjectAltName. Attributes cannot be carried in a second URI SAN:
{{Section 4 of WIMSE-CREDS}} requires that additional correlation "MUST NOT be encoded as a second
workload identifier in the same WIT or WIC". For an X.509-SVID the constraint is stronger still:
{{SPIFFE-X509-SVID}} requires a validator to reject any certificate bearing more than one URI SAN,
whatever its contents. Attributes must go somewhere a relying party will not mistake for an identifier.

### SubjectAltName URI Attribute Endpoint Extension {#sanuri-attribute-endpoint}

An X.509-based Workload Identity Credential MAY contain the SubjectAltName URI Attribute Endpoint
extension defined below. The extension identifies a workload attribute API endpoint for the workload
denoted by the certificate's single URI SubjectAltName. It is a separate certificate extension, not
an additional SubjectAltName entry, and does not change the Workload Identifier.

The extension MUST be non-critical, so clients that do not support attribute retrieval can ignore it
under the processing rules in {{Section 4.2 of !PKIX=RFC5280}}. The following ASN.1 uses the
`EXTENSION` information object class defined in {{!PKIX-ASN1=RFC5912}}:

~~~ asn.1
-- SubjectAltName URI Attribute Endpoint Certificate Extension

ext-SANURIattributeEndpoint EXTENSION ::= {
  SYNTAX AttributeEndpointURI
  IDENTIFIED BY id-pe-sanuri-attribute-endpoint }

-- SubjectAltName URI Attribute Endpoint Certificate Extension OID

id-pe-sanuri-attribute-endpoint OBJECT IDENTIFIER ::=
  { iso(1) identified-organization(3) dod(6) internet(1)
    security(5) mechanisms(5) pkix(7) id-pe(1) TBD }

-- SubjectAltName URI Attribute Endpoint Extension Syntax

AttributeEndpointURI ::= IA5String
-- Contains the URI of the workload attribute API endpoint
~~~

The `extnValue` OCTET STRING contains the DER encoding of `AttributeEndpointURI`, as required by
{{PKIX}}. The value MUST contain a single URI satisfying {{endpoint-uri}}. The URI is represented using
ASCII characters, as required by `IA5String`. The OID allocation is requested in {{iana-x509}};
`TBD` is a placeholder for that allocation.

A client MUST validate the credential according to its applicable profile before using this
extension for endpoint selection. The client uses the complete workload URI SAN value as the `sub`
query parameter according to {{attribute-request}}. The extension applies only to the subject of
the certificate containing it; it is not inherited from a CA certificate. This document defines no
mapping for certificates containing multiple URI SAN values.

### Example

The following illustrative certificate includes the optional endpoint reference:

~~~
X509v3 Basic Constraints: critical
    CA:FALSE
X509v3 Key Usage: critical
    Digital Signature
X509v3 Extended Key Usage:
    TLS Web Server Authentication, TLS Web Client Authentication
X509v3 Subject Alternative Name: critical
    URI:spiffe://example.com/workload/a7f3c1a24b904d61
SubjectAltName URI Attribute Endpoint:
    https://attributes.example.net/workload-info
~~~

After authenticating the workload using this certificate, a relying party can request attributes for
the complete URI SAN value from the endpoint in {{attribute-endpoint}}. It authenticates the attribute
request using its own workload credentials. A certificate without this extension can still be used
with an endpoint located through trusted configuration or the default URI in {{endpoint-location}}.

# Workload Attribute Endpoint {#attribute-endpoint}

The workload attribute endpoint is an HTTPS API that returns claims about a workload or workload
instance. The caller and the subject of the query are distinct roles: for example, workload B can
authenticate to the endpoint to retrieve attributes about workload A. The service authenticates B and
authorizes B's access to A's attributes. A caller MAY also request its own attributes, subject to the
same authorization checks.

The attribute service can be operated by a credential issuer or by a separate authority trusted to
provide attributes for the relevant workloads and claims. Knowledge of a Workload Identifier, or
possession of another workload's public credential, does not grant access to its attributes.

## Endpoint Location and Trust {#endpoint-location}

A client MUST select an attribute endpoint for the requested subject in the following order:

1. An endpoint URI explicitly configured out of band for that subject or its namespace.
2. The endpoint URI carried in a validated Workload Identity Credential for that subject, using
   `attributes_uri` ({{attribute-uri-claim}}) or the SubjectAltName URI Attribute Endpoint extension
   ({{sanuri-attribute-endpoint}}).
3. The default URI described below, when the conditions for its use are satisfied.

Credential validation precedes use of a credential-carried URI. When using such a URI, the subject
used in the request MUST be the complete Workload Identifier from that credential. Considerations
about the credential issuer's authority to nominate an attribute service are discussed in
{{credential-uri-security}}.

A deployment or trust domain MAY configure its workload attribute endpoint URI out of band. This
configuration MUST be obtained through a trusted mechanism and MUST associate the endpoint with the
Workload Identifier namespaces and claims for which it is authoritative. The endpoint can use a
different host from the trust domain, for example `https://attributes.example.net/workload-info`.
An explicitly configured URI takes precedence over both a credential-carried URI and the default URI.
A credential-carried URI can likewise identify an endpoint on a different host from the trust domain.

In the absence of both an explicitly configured URI and a URI in the validated credential being
used, a client MAY use the following default URI when the trust domain is a valid fully qualified
DNS name and deployment policy trusts that domain's HTTPS service to provide the requested Workload
Attributes:

~~~
https://<trust-domain>/.well-known/workload-attributes
~~~

The well-known URI uses HTTPS on its default port and follows {{!WELL-KNOWN=RFC8615}}. The client's
trust configuration MUST authorize this mapping before the client contacts the endpoint or presents
credentials. DNS resolution or a valid TLS certificate alone does not establish authority to assert
Workload Attributes. Where a trust domain is not a valid fully qualified DNS name, or this default
mapping is not trusted, a client without an explicitly configured or credential-carried URI MUST
treat the endpoint as unavailable. It MUST NOT derive an endpoint from the workload path or an
unvalidated credential.

A selected endpoint that is invalid, disallowed by local policy, or unavailable MUST NOT cause
automatic fallback to a lower-precedence location mechanism. If multiple validated credentials for
the same subject carry different endpoint URIs, the client MUST resolve the choice through explicit
local policy or treat the endpoint as unavailable.

The association with a namespace includes the Workload Identifier scheme. Identifiers using
different schemes MUST NOT be treated as interchangeable merely because their trust domains or
paths match. A service at the default URI can serve multiple authorized namespaces and distinguishes
them using the complete identifier in the request.

### Endpoint URI Requirements {#endpoint-uri}

Endpoint URIs, whether configured out of band or carried in a credential, MUST be absolute HTTPS
URIs without user information or a fragment. They MAY contain fixed query parameters, but MUST NOT
contain a `sub` parameter; the client adds that parameter for each request as described in
{{attribute-request}}. An endpoint URI MUST NOT contain credentials or other secrets.

Clients MUST authenticate the server using the configured trust anchors and expected server
identity for the endpoint. Clients MUST NOT automatically follow redirects. An alternative
endpoint requires updated trusted configuration or a newly validated credential, subject to the
precedence rules in {{endpoint-location}}.

## Authentication and Authorization {#attribute-auth}

The endpoint MUST authenticate the caller using WIMSE workload authentication before returning
attributes. This document does not select a mandatory authentication binding. Deployments can use
mutual TLS {{?WIMSE-MTLS=I-D.ietf-wimse-mutual-tls}}, HTTP Message Signatures
{{?WIMSE-HTTPSIG=I-D.ietf-wimse-http-signature}}, or a WIT with a Workload Proof Token
{{?WIMSE-WPT=I-D.ietf-wimse-wpt}}, according to deployment configuration.

The service MUST authorize disclosure for the authenticated caller, the requested subject, and
each claim it returns. The same request from different callers MAY return different subsets of claims.
The authorization policy and any grouping of claims into access levels are deployment-specific.

## Attribute Request {#attribute-request}

A client retrieves attributes using HTTP GET as defined in {{Section 9.3.1 of !HTTP=RFC9110}}. The
request MUST contain exactly one query parameter named `sub`, whose value is the complete Workload
Identifier of the subject. The client MUST percent-encode the value as a URI query parameter using
{{!URI=RFC3986}}. Only unreserved characters can remain unencoded in the value; percent signs already
present in the identifier are encoded as `%25`. If the endpoint has fixed query parameters, the
client appends `sub` to them using `&`; otherwise it starts the query with `?sub=`. The service decodes the
parameter value once to recover the identifier and MUST NOT interpret its path as a set of claims.
The client MUST NOT send request content with this GET request.

For example, a request for `wimse://example.com/workload/a7f3c1a24b904d61` uses the following request
target. The caller is authenticated using the configured WIMSE binding; authentication-specific
headers, if any, are omitted from this example.

~~~ http-message
GET /.well-known/workload-attributes?sub=wimse%3A%2F%2Fexample.com%2Fworkload%2Fa7f3c1a24b904d61 HTTP/1.1
Host: example.com
Accept: application/json
~~~

If the client instead selects `https://attributes.example.net/v1` from the WIT example in
{{jwt}}, its request uses the same subject parameter at that endpoint:

~~~ http-message
GET /workload-info?sub=wimse%3A%2F%2Fexample.com%2Fworkload%2Fa7f3c1a24b904d61 HTTP/1.1
Host: attributes.example.net
Accept: application/json
~~~

## Attribute Response {#attribute-response}

A successful response MUST use status code 200 and media type `application/json`. The response body
MUST be a UTF-8 JSON object {{!JSON=RFC8259}}, with claims directly at the top level and no wrapping
attribute object. Claim values retain their defined types, including arrays and objects where
applicable. Member names MUST be unique. The response MUST contain a string-valued `sub` exactly
equal to the complete identifier recovered from the request, using case-sensitive string comparison.
The client MUST verify this equality and MUST NOT use a response with a missing, invalid, or mismatched `sub`.

The remaining members are claims the caller is authorized to receive, using {{reuse}}. Clients
MUST ignore claims they do not understand. A claim that is unavailable or withheld MUST be omitted;
omission MUST NOT be interpreted as a negative assertion, an empty value, or deletion of a
previously received claim. For example, an omitted `groups` member does not assert that the workload
has no groups, whereas `"groups": []` asserts an empty group membership list. A response containing
only `sub` is permitted when the caller is authorized to learn that the subject exists but no other
claims are available for disclosure. Missing claims required by an authorization policy MUST NOT be
treated as satisfying that policy.

For a caller authorized to receive group membership and roles, a response might be:

~~~ http-message
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "sub": "wimse://example.com/workload/a7f3c1a24b904d61",
  "groups": ["team-payments"],
  "roles": ["reconciler"]
}
~~~

A different caller authorized to receive only group membership might receive:

~~~ http-message
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "sub": "wimse://example.com/workload/a7f3c1a24b904d61",
  "groups": ["team-payments"]
}
~~~

The missing `roles` member in the second response says nothing about the workload's roles. The
response is protected by the authenticated HTTPS exchange; it is not a signed assertion for
forwarding to another party and is not evidence that the subject participated in this exchange.
The relying party authenticates the subject separately when its application requires that proof.

## Errors and Caching {#attribute-errors}

Authentication failures are handled according to the selected WIMSE authentication binding. For
authenticated requests, the endpoint uses HTTP status codes as follows:

* 400 (Bad Request) for a missing, repeated, or invalid `sub` parameter;
* 403 (Forbidden) when the caller is not authorized to use the attribute endpoint at all;
* 404 (Not Found) when the subject is unknown or the caller is not authorized to learn whether it
  exists. These cases MUST NOT be distinguished in the response status or body;
* 503 (Service Unavailable) when a temporary failure prevents the service from obtaining the
  attributes needed to process the request.

Errors MUST NOT disclose withheld claims. Implementations SHOULD also avoid revealing subject
existence through differences in response timing. Other HTTP errors retain their meanings in
{{HTTP}}.

All HTTP responses from this endpoint, including errors, MUST include `Cache-Control: no-store`
({{Section 5.2.2.5 of !HTTP-CACHING=RFC9111}}). In addition to HTTP cache handling, clients MUST NOT
use retrieved attributes for any authorization decision other than the one for which it was obtained.
This does not preclude retaining records for audit purposes, subject to {{privacy}}.

# Consistency Across Delivery Methods {#consistency}

Claims have the same semantics whether carried in a JWT or returned by the attribute endpoint. The
same subject can have different disclosed claim subsets in different credentials and API responses.
That an X.509 credential carries no attributes does not mean JWTs or API responses for the same
subject must omit it. Different values can also reflect changes since a credential was issued.

A relying party using more than one source MUST apply an explicit policy identifying the trusted
authority and freshness requirements for each claim used in authorization. It MUST NOT assume that
an API response overrides a credential solely because it was received later, or combine claim
values from different assertions to obtain a more permissive result. Where conflicting assertions
cannot be resolved by that policy, the relying party MUST NOT use the conflicting claim to grant
access. Omission does not resolve a conflict or revoke a previously asserted value; nor does it make
an older value sufficiently fresh for the current decision. If required attributes cannot be obtained
from an acceptable source, access depending on those attributes MUST NOT be granted.

# Attributes Across Credential Exchange {#exchange}

A credential issuer can accept a Workload Identity Credential issued in another trust domain and
issue its own in exchange, for example a cross-platform authentication service that exchanges a
platform-provided X.509 credential for a credential in its own trust domain. For JWT-based
credentials, {{OAUTH-TOKEN-EXCHANGE}} defines one protocol for such an exchange.

The exchanging credential issuer MAY obtain attributes from the other trust domain, either from the
presented credential or from that trust domain's attribute endpoint. According to its own policy,
it MAY assert all, some, or none of those attributes, add claims, or modify values. It MAY make the
result available in a JWT-based credential it issues ({{jwt}}), through its own attribute endpoint,
or both.

Whatever their origin, attributes the exchanging credential issuer asserts are its own assertion and
carries its authority, not the other trust domain's ({{document-role}}). A relying party evaluates
it according to the trust it places in the exchanging credential issuer, under the source-selection
rules in {{consistency}}; it cannot infer what the other trust domain asserted. The exchanging
credential issuer accordingly takes on the obligations of a credential issuer in {{issuance}} and,
where it operates an attribute endpoint, those of an attribute service in {{attribute-security}}.

# Relationship to Other Work {#relationship}

The RFCs this document profiles are described where they are used. What follows locates it among the
drafts it neighbors.

{{WIMSE-IDENTIFIER}}:
: Defines the identifier. This document defines what does not go in it and where those attributes go
  instead. It introduces no new identifier syntax.

{{WIMSE-ARCH}}:
: Provides the architectural frame and the definitions of Workload, Workload Instance, and Workload
  Identity Credential used in this document.

{{WIMSE-CREDS}}:
: Normative. Defines the WIT and WIC used to authenticate workloads, fixes `sub` in a WIT as the
  Workload Identifier, and sets the rules for adding claims to a WIT that {{jwt}} profiles. Workloads
  authenticated using either credential format can be subjects of attribute retrieval.

{{WIMSE-MTLS}}, {{WIMSE-HTTPSIG}}, and {{WIMSE-WPT}}:
: Describe WIMSE authentication bindings that deployments can use for the attribute endpoint.
  {{attribute-auth}} leaves the selection of a binding to deployment configuration.

{{WIMSE-AIMS}}:
: The WIMSE framework for AI agent identity. It establishes identifier and OAuth authorization
  requirements for agents participating in that framework. This document defines attributes for
  workloads generally, including those agents; {{agentic}} describes the relationship without
  imposing the agent framework on other workloads.

# Security Considerations {#security}

## Dependence on Identifier Uniqueness {#binding}

Attributes are bound to their subject through the identifier asserted in the credential or API
response, so the reasoning here rests on {{uniqueness}}. Sharing an identifier among workloads or
instances that require distinct identities does two kinds of damage. Attributes can describe a
different subject from the caller, and grants made to the shared identifier can accrue to all its
holders. Instances intentionally sharing a workload identity are treated as the same subject;
attributes bound only to that identifier cannot distinguish them for authorization or attribution.

## Strength of the Issuance Decision {#issuance}

A credential issuer asserting attributes is making a claim it must be competent to make. If it
distinguishes workloads, or determines their group and role, on properties the workload controls (a
self-reported name, a command-line argument, a writable filesystem path, an executable name it can
choose), then any workload able to reach the credential issuer can obtain another workload's
identifier and attributes. This converts a shared-identifier problem into an impersonation problem,
which is worse, because the audit record then positively names the wrong workload.

A credential issuer MUST NOT determine a Workload Identifier or Workload Attributes solely from
properties the requesting workload self-reports. Beyond that, credential issuers SHOULD determine
both from properties the workload cannot alter within its own privilege level. This document does
not define what qualifies, since the available properties depend on the platform and range from
hardware-rooted attestation through kernel-observed process properties to orchestrator-asserted
labels not under the deployer's control. Whichever a credential issuer relies on is
security-relevant configuration and warrants the same review as policy.

That requirement constrains the workload, not its deployer. Where a credential issuer maps a
deployment-time record (such as an orchestrator label or workload annotation) to an
authorization-relevant attribute, permission to write that record is permission to grant that
attribute. Deployments SHOULD restrict such write access as tightly as the corresponding
authorization grant, or determine attributes from properties the deployer cannot write.

A deployer can place a workload only in execution environments the platform authorizes them to
access. The namespace a pod runs in, the project a cloud workload is deployed to, and the identity
pool from which it obtains a credential are all properties the platform assigns and the workload
cannot self-report. A credential issuer MAY use such properties as selectors from which to derive
Workload Attributes. Where a property is shared across workloads, it MUST NOT be the sole input to
identifier determination ({{uniqueness}}); it MAY inform which attributes the credential issuer
asserts for workloads that share the environment.

For finer granularity within a shared environment, platform-assigned execution environment
credentials (such as IAM execution roles, managed identities, or service accounts) can
distinguish individual workloads. A credential issuer MAY use such a credential as a selector for
attribute derivation; any use of its subject as a Workload Identifier MUST satisfy {{uniqueness}}.
Deployments SHOULD confirm that the privilege required to assign such a credential exceeds the
privilege required to deploy the workload.

## Attribute Service Authority and Request Protection {#attribute-security}

An attribute service MUST obtain authorization-relevant attributes from sources it is trusted to use
for the subject and claims concerned. It MUST NOT accept claims solely on the basis that a caller
or the subject workload self-reports them. The considerations about writable deployment records and
attribute derivation in {{issuance}} apply equally to attribute services. An authenticated response
establishes which service supplied the claims; it does not by itself establish that the service is
authoritative for them. Clients MUST apply the authority and source-selection policy in
{{consistency}} and verify the response subject in {{attribute-response}} before using returned claims.

The target identifier in a request is a lookup key, not a URI to fetch. A service MUST NOT
dereference that identifier to obtain attributes without a separately trusted configuration for the
source. Clients and services SHOULD apply network access restrictions appropriate to their
deployment to prevent attribute lookups from becoming a means of making requests to unintended
destinations. The configured endpoint precedence and redirect restrictions in {{endpoint-location}}
also prevent disclosure of credentials or query subjects to untrusted endpoints.

The WIMSE authentication binding and HTTPS transport MUST together protect the association between
the authenticated caller and the actual attribute request, including its method and target with the
`sub` query parameter. When an intermediary terminates authentication, the service MUST rely only on
a trusted binding of the original caller to that request. Forwarding an unauthenticated caller-identity
header is not such a binding. Rate limits and request-size limits SHOULD be applied to reduce enumeration and
denial-of-service risks.

## Credential-Carried Endpoint References {#credential-uri-security}

A validated credential authenticates the issuer's statement about the attribute endpoint for its
subject. Trust in an issuer for workload authentication does not by itself establish that the issuer
is competent to nominate an attribute service. Deployment policy can distinguish these roles and
determine which issuers can nominate sources for particular subjects and claims. An endpoint
reference in one credential does not establish the service's authority for an entire trust domain.

The credential's signature protects the endpoint reference, not the attributes subsequently returned
by the service. The latter is protected by the authenticated HTTPS exchange and evaluated under the
authority and freshness policy in {{consistency}}. The credential issuer and attribute service can
be different entities; a reference does not make the API response an assertion signed by the
credential issuer.

Even a signed URI can direct a client to an unintended destination if a credential issuer accepts
an arbitrary URI from a workload or its deployer. Issuance controls and client network access
policies help prevent server-side request forgery and disclosure of query subjects or caller
credentials. Validation of the subject's credential is not, on its own, a reason for the client to
present its own authentication material to any host named in that credential. The URI and redirect
restrictions in {{endpoint-uri}} complement these controls.

An endpoint reference remains visible to recipients of the credential and can expose deployment
structure, even when the attribute service restricts access to the attributes. Changing a reference
requires credential reissuance, whereas the attributes at that endpoint can change independently.
Deployments can keep an old endpoint available while credentials referring to it remain valid or
use an out-of-band override to direct clients to a replacement.

## Workload Identity Credentials as Capabilities {#capability}

Attributes that express authority convert an identity credential into a capability. Three consequences
motivate {{permissions}}. They hold whether or not the credential is a bearer token: a WIT is bound
to the workload's key and cannot be used as one ({{Section 5.1 of WIMSE-CREDS}}), while a JWT-SVID
is presented as one {{SPIFFE-JWT-SVID}}.

Lifetime mismatch:
: A permission revoked at the authorization server remains asserted by every unexpired credential
  carrying it. Workload Identity Credential lifetimes are chosen for identity freshness, not for permission
  freshness.

Two authorities:
: If both the Workload Identity Credential and the relying party's policy assert what a workload may do, the
  effective policy is whichever is consulted, and the deployment has two sources of truth for one
  decision.

Blast radius:
: An identity credential is presented to every relying party the workload contacts. A credential enumerating
  permissions discloses the workload's full authority to each of them, including those with no need to
  know it.

## Attribute Staleness {#staleness}

In-band attributes reflect the assertions made at credential issuance. A still-valid credential can
therefore carry an attribute that has since changed. Deployments requiring fresher attributes can
use shorter credential lifetimes or require retrieval from the attribute endpoint for the relevant
claims. Retrieval avoids waiting for credential renewal, but an attribute service can itself depend
on delayed or replicated data sources; `no-store` does not guarantee real-time updates at those
sources.

Deployments MUST establish acceptable freshness for claims used in authorization and MUST NOT use
data known to exceed those limits. If policy requires an API lookup and that lookup fails, the
relying party MUST NOT silently fall back to older in-band attributes. The source-selection and
conflict rules in {{consistency}} apply even when both the credential and endpoint response are
authentic. Retrieval does not renew, revoke, or establish the validity of a Workload Identity
Credential.

# Privacy Considerations {#privacy}

Asserting an associated human principal per {{principal}} can disclose a person's identifier to
relying parties and their audit systems. Credential issuers and attribute services SHOULD disclose
such associations only to parties that require them and SHOULD prefer opaque pseudonymous
identifiers to directly identifying values such as email addresses.

In-band attributes are exposed to each relying party to which the credential is presented. A
JWT-SVID can be narrowed by audience restriction, and {{SPIFFE-JWT-SVID}} recommends a single narrowly
scoped `aud` value. A WIT has no `aud` claim, so issuing different WITs does not itself enforce
recipient-specific disclosure. Deployments SHOULD omit sensitive attributes from credentials shared
across relying parties and use the attribute endpoint's authorization-dependent disclosure where
appropriate. This consideration also applies to organizational information such as group membership
and roles.

API retrieval reveals the queried workload identifier to the attribute service, allowing it to
observe which callers are interested in which workloads. With GET, identifiers also appear in
request URIs and can be retained in access logs by clients, servers, and intermediaries. Deployments
SHOULD minimize and protect such logs, including audit records of returned claims. HTTPS protects
the exchange in transit but does not conceal its contents from its endpoints or TLS-terminating
intermediaries. The subject-existence protections and `no-store` requirement in {{attribute-errors}}
limit additional disclosure through errors and caches.

# IANA Considerations

## JSON Web Token Claim Registration {#iana-jwt}

This document requests registration of the following entry in the "JSON Web Token Claims" registry
established by {{JWT}}:

Claim Name:
: `attributes_uri`

Claim Description:
: Workload attribute API endpoint URI for the subject identified by the token.

Change Controller:
: IETF

Reference:
: {{attribute-uri-claim}} of this document

## X.509 Certificate Extension Registration {#iana-x509}

This document requests an object identifier allocation in the "SMI Security for PKIX Certificate
Extension" registry, under the `id-pe` arc (`1.3.6.1.5.5.7.1`):

| Decimal | Description | Reference |
|---|---|---|
| TBD | id-pe-sanuri-attribute-endpoint | {{sanuri-attribute-endpoint}} of this document |

The allocated value replaces `TBD` in the ASN.1 definition in {{sanuri-attribute-endpoint}}.

## Well-Known URI Registration

This document requests registration of the following entry in the "Well-Known URIs" registry
established by {{WELL-KNOWN}}:

URI suffix:
: `workload-attributes`

Change controller:
: IETF

Specification document(s):
: {{attribute-endpoint}} of this document

Status:
: permanent

--- back

# Open Issues {#open-issues}
{:numbered="false"}

To be resolved with the working group, and removed before publication.

1. **Whether a durable principal association belongs in Workload Attributes
   ({{principal}}).** Per-request delegation is separate from Workload Attributes. What remains is
   whether ownership or operational associations with a person, organization, or another workload
   are attributes worth asserting, how to distinguish those relationships, and whether
   they justify new registered claims. Associations with people also require the privacy analysis in
   {{privacy}}.
2. **Value encoding for `groups`, `roles`, and `entitlements` ({{reuse}}).** {{SCIM-CORE}} defines
   all three as multi-valued complex attributes whose elements carry a `value` sub-attribute, and
   {{OAUTH-JWT}} defers to that encoding without saying whether an array of strings conforms. The
   interim rule in {{reuse}} (emit strings, accept objects with a `value` sub-attribute) departs from
   the object form {{OAUTH-JWT}} points to, and is in tension with the requirement in {{reuse}} to
   use the same value encodings as the registered claims. It needs either confirming or replacing,
   and the question may be better raised against {{OAUTH-JWT}} than answered here.
3. **Independently signed attribute responses.** The API response is currently protected by the
   authenticated HTTPS exchange. A separately signed object would need rules for issuer trust,
   subject binding, audience, lifetime, replay, and use by parties other than the original caller.
4. **Caching retrieved attributes.** Whether to allow bounded reuse, and how cache lifetimes, caller
   authorization changes, and different disclosed subsets would interact. This version uses
   `no-store` and does not allow reuse for later authorization decisions ({{attribute-errors}}).

# Document History
{:numbered="false"}

RFC Editor: please remove this section before publication.

## draft-heigh-wimse-workload-identity-metadata-01
{:numbered="false"}

* Renamed Workload Metadata to Workload Attributes, since the values can change during the
  lifetime of the identifier. This renames the JWT claim (`metadata_uri` to `attributes_uri`), the
  well-known URI (`workload-metadata` to `workload-attributes`), and the X.509 extension
  (`id-pe-sanuri-metadata` to `id-pe-sanuri-attribute-endpoint`). The draft name is unchanged.

## draft-heigh-wimse-workload-identity-metadata-00
{:numbered="false"}

* Initial version.

# Acknowledgments
{:numbered="false"}

This document restates for workload identity an argument the PKIX community made in {{INET-CERT}}, and that
{{WIMSE-IDENTIFIER}} already makes for workload identifiers. The authors thank the WIMSE
working group for the discussion that prompted it.

The authors thank Russ Housley for his guidance on the SubjectAltName URI Attribute Endpoint
certificate extension and its ASN.1 definition.
