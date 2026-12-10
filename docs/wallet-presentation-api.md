# Wallet API documentation
## History 
- Version: 0.0.4 - Added clarifications as feedback from implementers
- Version: 0.0.3 - Fixes and typos
- Version: 0.0.2 - Update API based on experiences from LSPs 
- Version: 0.0.1 - Filip's first notices
## Introduction
Wallet API is new specific component developed by Bank iD for integration of Wallet functionality
for Czech market. This documentation for now describes only functionality required for POTENTIAL POC 
and does not reflect full scope of Wallet API

# API

## OpenID Configuration Discovery API

Exposed by the **Wallet API**. Authoritatively described in
[Wallet API](wallet-api/wallet-api.yaml). **Not authenticated**.

This endpoint provides information about OpenID Connect configuration.

**GET** `/.well-known/openid-configuration`
**GET** `/.well-known/oauth-authorization-server`

```json

{
  "issuer": "https://wallet.stage.bankid.cz",
  "authorization_endpoint": "https://wallet.stage.bankid.cz/oauth2/authorize",
  "pushed_authorization_request_endpoint": "https://wallet.stage.bankid.cz/oauth2/par",
  "device_authorization_endpoint": "https://wallet.stage.bankid.cz/oauth2/device_authorization",
  "token_endpoint": "https://wallet.stage.bankid.cz/oauth2/token",
  "token_endpoint_auth_methods_supported": [
    "client_secret_basic",
    "client_secret_post",
    "client_secret_jwt",
    "private_key_jwt",
    "tls_client_auth",
    "self_signed_tls_client_auth"
  ],
  "jwks_uri": "https://wallet.stage.bankid.cz/oauth2/jwks",
  "userinfo_endpoint": "https://wallet.stage.bankid.cz/userinfo",
  "end_session_endpoint": "https://wallet.stage.bankid.cz/connect/logout",
  "response_types_supported": [
    "code"
  ],
  "grant_types_supported": [
    "authorization_code",
    "client_credentials",
    "refresh_token",
    "urn:ietf:params:oauth:grant-type:device_code",
    "urn:ietf:params:oauth:grant-type:token-exchange"
  ],
  "revocation_endpoint": "https://wallet.stage.bankid.cz/oauth2/revoke",
  "revocation_endpoint_auth_methods_supported": [
    "client_secret_basic",
    "client_secret_post",
    "client_secret_jwt",
    "private_key_jwt",
    "tls_client_auth",
    "self_signed_tls_client_auth"
  ],
  "introspection_endpoint": "https://wallet.stage.bankid.cz/oauth2/introspect",
  "introspection_endpoint_auth_methods_supported": [
    "client_secret_basic",
    "client_secret_post",
    "client_secret_jwt",
    "private_key_jwt",
    "tls_client_auth",
    "self_signed_tls_client_auth"
  ],
  "code_challenge_methods_supported": [
    "S256"
  ],
  "tls_client_certificate_bound_access_tokens": true,
  "dpop_signing_alg_values_supported": [
    "RS256",
    "RS384",
    "RS512",
    "PS256",
    "PS384",
    "PS512",
    "ES256",
    "ES384",
    "ES512"
  ],
  "subject_types_supported": [
    "public"
  ],
  "id_token_signing_alg_values_supported": [
    "RS256"
  ],
  "scopes_supported": [
    "openid"
  ],
  "registration_endpoint": "https://wallet.stage.bankid.cz/connect/register"
}

```
## JWK Keys Discovery API

Exposed by the **Relying Part** and **Bank iD**. Authoritatively described in
[Wallet API](wallet-api/wallet-api.yaml). **Not authenticated**.

This endpoint returns JSON Web Keys to be used as public keys for verifying OIDC ID Tokens and 
responses, as well as for encrypting requests.

**GET** `/.well-known/jwks.json`

### Response 200 OK:

```json
{
  "keys": [
    {
      "alg": "RS256",
      "kid": "1603dfe0af8f4596",
      "key_ops": ["sign", "verify"],
      "use": "sig",
      "kty": "RSA",
      "x5c": "MIICUDCCAbmgAwIBAgIBADANBgkqhkiG9w0BAQsFADBFMQswCQYDVQQGEwJjejEOMAwGA1UECAwFUHJhaGExEDAOBgNVBAoMB0V4YW1wbGUxFDASBgNVBAMMC2V4YW1wbGUuY29tMB4XDTIwMDExNjE2NDExOFoXDTIxMDExNTE2NDExOFowRTELMAkGA1UEBhMCY3oxDjAMBgNVBAgMBVByYWhhMRAwDgYDVQQKDAdFeGFtcGxlMRQwEgYDVQQDDAtleGFtcGxlLmNvbTCBnzANBgkqhkiG9w0BAQEFAAOBjQAwgYkCgYEArOEYBRyBhcd6u3phrbU2xvTaBoy6W14CpqqfsBrfsUsuSB+JELBCj3a+zRIvy4EY9cnQbF7cPNxbXdCbGEokAUjIIuVBk/I6XhKRe01vlax82o+eFfIhUfl7Xb2Bx9U3m98Qbt3WNrv+VYJjjFP8HWSsWCHKCazj+yvozjuFXUsCAwEAAaNQME4wHQYDVR0OBBYEFN5SUrsStd4aLhBs+MWGRDxLeUP4MB8GA1UdIwQYMBaAFN5SUrsStd4aLhBs+MWGRDxLeUP4MAwGA1UdEwQFMAMBAf8wDQYJKoZIhvcNAQELBQADgYEAL59fE6itiRrck6Z7RCjwnOnebQJxpoB/L7TUC/aUIXss40mCviBVKD+Hl4+3sGyp4J2LlzzqhFcPgR9NyxQt0bkahJGH0UXvZETJe719UA0kGFrPMdt6ujwB6/rafT6TinzXN0lEEGikersTrh3BR9Hjw+v7nCQ0D5RfuDn6s5s="
    }
  ]
}
```

## Authorization endpoint
This GET endpoint is a starting point for OAuth2 and OpenID Connect authorization code flows.
This request authenticates the user and returns tokens to the client application 
as a part of the callback response.
Code challenge is used to protect against replay attacks and its use is RECOMMENDED.
Exposed by the **Wallet API**. Authoritatively described in [Wallet API](wallet-api/wallet-api.yaml). **Not authenticated**.

```http
GET /oauth2/authorize?
  redirect_uri=https://bankid.cz/callback
  &client_id=D40D25DB-C330
  &response_type=code
  &state=1234
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256
  &scope=openid%20profile.name%20profile.gender
Host: wallet.stage.bankid.cz
```

Valid auth request is processed into OpenID4VP request and depending on scopes following is done:
- scopes are transform one of three ways:
  - if bankid scopes are used, scopes are validated against registered scopes
  - if wallet scopes are used (form namespace:claim), scopes are not validated and are directly processed
  - if custom dcql query scope is used, it shall be only scope in request
- Please note that combining bankid scopes and wallet scopes is not supported right now
- after validation scopes are transformed into DCQL (or temporarily for LSPs Presentation Defintion, depends on profile used in auth request)
  - also signed JWT is created for request with identifier

### Response redirection:

```http
HTTP/1.1 302 Found
Location: https://service-provider.cz/callback?
  code=6a72a932a67cf859570a8fb986dcefce19c844995d30fe1ad32d1e5af5579eb2
  &state=1234
```

### Error redirection:

```http
HTTP/1.1 302 Found
Location: https://bankid.cz/callback?
  error=unauthorized_client
  &state=1234
```

Client's of Wallet API may also use Pushed Authorization Requests (PAR) to obtain authorization code with Rich Authorization Requests (RAR).
RAR is supported mainly for 
- Initiation of payment transaction
- Initiation of issuing flow using authorization_details instead of scopes
- Support of QES

PAR may be combined with DPoP for sender bounded E2E flows 

```http 
GET /oauth2/pushed-auth
Host: wallet.stage.bankid.cz
DPoP: <DPoP JWT token>

  redirect_uri=https://bankid.cz/callback
  &client_id=D40D25DB-C330
  &response_type=code
  &state=1234
  &scope=openid%20profile.name%20profile.gender

```
Authorization detail example: 
```http 
POST /oauth2/pushed-auth
Host: wallet.stage.bankid.cz
DPoP: <DPoP JWT token>

  redirect_uri=https://bankid.cz/callback
  &client_id=D40D25DB-C330
  &response_type=code
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256
  &state=1234
  &authorization_details=%5B%7B%22type%22%3A%20%22openid_credential%22%2C%20%22
    credential_configuration_id%22%3A%20%22UniversityDegreeCredential%22%7D%5D

```

Response from Pushed Authorization Request:
```http

HTTP/1.1 201 Created
Content-Type: application/json
Cache-Control: no-cache, no-store

{
  "request_uri": "urn:ietf:params:oauth:request_uri:6esc_11ACC5bwc014ltc14eY22c",
  "expires_in": 60
}
```
Subsequent call to /oauth2/authorize.
```http
GET /oauth2/authorize?
  request_uri=rn:ietf:params:oauth:request_uri:6esc_11ACC5bwc014ltc14eY22c
Host: wallet.stage.bankid.cz
```
Response is same as in regular authorization request.

## Service provider/Broswer API for handling Wallet interaction
This API are used by Service Provider and internal browser page to handle Wallet interaction.
Exposed by the **Wallet API**.

### GET /request.jwt/{reuqest_id}
API for getting JWT for Wallet interaction. Used by Service Provider to initiate Wallet interaction via DC API.
Please note that if isdcapi query parameters is ommited, response of such call is not usable for DC API initiation. 
```http
GET /request.jwt/1234?isdcapi=true HTTP/1.1
Host: wallet.stage.bankid.cz
Accept: application/oauth-authz-req+jwt

``` 

Response is following:
```http
HTTP/1.1 200 OK
Content-Type: application/oauth-authz-req+jwt
<Signed request JWT> 

``` 


### GET /request/status
Polling URL for checking status of Wallet interaction. 
If Wallet interaction is finished, status is DONE and redirect_uri is returned. 
This endpoint is used only in flow is cross/device flow in practice that means that user is going from browser to Wallet and back.
Technically it means that for cross-device flows client's redirect uri has https scheme.

```http
GET /request/status?state=1234&client_id=D40D25DB-C330
Host: wallet.stage.bankid.cz
```

Response is following: 

```http

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-cache, no-store

{
  "state": "1234",
  "status": "IN_PROGRESS"
}
```

If done 

```http

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-cache, no-store

{
  "state": "1234",
  "status": "DONE",
  "redirect_uri": "https://wallet.stage.bankid.cz/oauth2/authorize?... ",
}
```



### POST /callback
API serves as a reccievieng point for Wallet responses on Wallet API. Service provider must use this API 
for handling responses provided by DC API 

#### DC API callback example 

```http
POST /callback HTTP/1.1
Host: bankid.cz
Content-Type: application/x-www-form-urlencoded

state=<state from auth request>
&body=<encrypted JWT as response from DC API>
```

200 OK Response from Wallet API:

```http
HTTP/2 200 OK
Content-Type: application/json
Cache-Control: no-store
Pragma: no-cache
DPoP-nonce: 1234567890

{
  "redirect_uri": "https://wallet.stage.bankid.cz/oauth2/authorize?",
}

```
### Get /result 

REMOVED

## Token exchange API

The token endpoint is used by the client to obtain an access token by
presenting its authorization grant or refresh token.

Exposed by the **Wallet API**. Authoritatively described in [Wallet API](wallet-api/wallet-api.yaml). 
**Uses client credentials for authentication**.
DPoP is used for sender bounded E2E flows, and it SHOULD be used for Wallet initiated issuer flows.

**POST** `/token`

### Authorization code exchange request:

```http
POST /oauth2/token HTTP/1.1
Host: bankid.cz
Content-Type: application/x-www-form-urlencoded
DPoP: <DPoP JWT token>

grant_type=authorization_code
&code=8BFAC1DA-3F94-4BBD-A743-473080FB6073
&redirect_uri=https://serviceprovider.cz/callback
&client_id=D40D25DB-C330
&client_secret=368b8099c14c0964a4a9f958c8b5786c46845ec1
```
---
### Authorization code exchange response 200 OK:
```http
HTTP/2 200 OK
Content-Type: application/json;charset=utf-8
Cache-Control: no-store
Pragma: no-cache
DPoP-nonce: 1234567890
```
```json
{
  "access_token": "c03e997c-aa96-4b3f-ad0c-98626833145d",
  "token_type": "DPoP",
  "refresh_token": "1f703f5f-75da-4b58-a1b0-e315700e4227",
  "expires_in": 3600,
  "id_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c",
}
```


### Response 400 Request invalid:

```http
HTTP/2 400 Bad Request
Content-Type: application/json;charset=utf-8
Cache-Control: no-store
Pragma: no-cache
DPoP-nonce: 1234567890


{
  "error": "invalid_request",
  "error_description": "The request is missing a required parameter"
}
```
---

## GET /userinfo 
Userinfo endpoint is used to retrieve information send by Wallet to backend. 
Backend processes returned vp_token with disclosed presentations and transforms it to plain JSON structure. 
You may get the complete vp_token details from the `/vptoken` endpoint.
Authenticated by access_token from token endpoint.
Please note that currently endpoint does not return data as signed or encrypted JWT opposed to current Bank iD interface

```http
GET /userinfo HTTP/2
Host: bankid.cz
Accept: application/json
Authorization: Bearer c03e997c-aa96-4b3f-ad0c-98626833145d
```

### Response 200 OK
Returns Userinfo response with data. 
```http
HTTP/2 200 OK
Content-Type: application/json;charset=utf-8


{
  "given_name": "Bernd",
  "family_name": "Abt",
  "raw": {
    "eu.europa.ec.eudi.pid.1": {
      "given_name": "Bernd",
      "family_name": "Abt"
    }
  },
  "sub": "dummy",
  "txn": "52be9ce4-c16e-4b72-aaaf-549e1c75849d"
}
```

### Response 400
```html
HTTP/2 400 Bad Request
Content-Type: application/json;charset=utf-8
Cache-Control: no-store
Pragma: no-cache
DPoP-nonce: 1234567890


{
  "error": "invalid_request",
  "error_description": "The request is missing a required parameter"
}
```

## GET /vptoken
Returns decrypted presentations as JSON array, each element contains single presentation in mdoc or SD-JWT format. 
Authenticated by access_token from token endpoint. 

```http
GET /vptoken HTTP/2
Host: bankid.cz
Accept: application/json
Authorization: Bearer c03e997c-aa96-4b3f-ad0c-98626833145d
```
### Response 200 OK
Returns Userinfo response with data.
```http
HTTP/2 200 OK
Content-Type: application/json;charset=utf-8

[ "eyJ... ",
  "o2d2ZXJzaW9uYzEuMGlk..."
]
```


## POST /api/v1/validate
Endpoint that validates an external token.
Returns namespaces and values from parsed token.

```http
GET /api/v1/validate HTTP/2
Host: bankid.cz
Accept: application/json
Authorization: Bearer c03e997c-aa96-4b3f-ad0c-98626833145d
```
```json
{
  "vp_tokens": [ "", "..." ],
  "transaction_data": [ "", "..." ]
}
```

### Response 200 OK
Returns parsed data from token
```http
HTTP/2 200 OK
Content-Type: application/json;charset=utf-8


{
  "namespaces": {
    "some-test-namespace": {...},
    "the-second-namespace": {...},
  }
}
```


## POST /{issuerId}/revoke
Endpoint for revocation issued credentials with jtis or with status list uri and idxs.
Returns revoked credential jtis or status list uri with idx.

### Request
| `type` value     | Variant                                        |
|------------------|------------------------------------------------|
| `jtis`           | [ByJtis](#byjtis)                    |
| `status_list_uri`| [ByStatusListUri](#bystatuslisturi)    |

#### ByJtis
Used for revocation with `jtis`.

| Field       | Type   | Required | Description  |
|-------------|--------|----------|--------------|
| `jtis` | `string[]` | yes    | jti   |

```http
POST /{issuerId}/revoke HTTP/2
Host: bankid.cz
Accept: application/json
Authorization: Bearer c03e997c-aa96-4b3f-ad0c-98626833145d
```
```json
{
  "jtis": ["..."]
}
```

#### ByStatusListUri

Used for revocation with `status_list_uri` and `idx`.

| Field           | Type   | Required | Description     |
|-----------------|--------|----------|-----------------|
| `status_list_uri` | `string` | yes      | status list uri  |
| `idx`           | `long[]` | yes | indexes in status list

```http
POST /{issuerId}/revoke HTTP/2
Host: bankid.cz
Accept: application/json
Authorization: Bearer c03e997c-aa96-4b3f-ad0c-98626833145d
```
```json
{
  "status_list_uri": "https://....",
  "idx": []
}
```

### Responses
| Status | Description     | Body          |
|--------|-----------------|---------------|
| 200    | Revocation successful | [RevokeResult](#revokeresult) |
| 400    |  Bad request    |               |
| 401    | Unauthorized request|       |
| 404    | Not found, cant find issued credentials with current request | |


### RevokeResult
Revoke response.

| `type` value  | Variant         |
|---------------|-----------------|
| `Jtis`        | [Jtis](#jtis)   |
| `StatusList`  | [StatusList](#statuslist) |


#### Jtis
| Field     | Type      | Description    |
|-----------|-----------|----------------|
| `jti`    | `string[]` | List of jtis |

```json
{
  "jti": ["..."]
}
```

#### StatusList
| Field     | Type      | Description    |
|-----------|-----------|----------------|
| `status_list`| `string[]` | List of status list uri |
| `idxs` | `long[]` | List of indexes from status list |

```json
{
  "status_list": ["..."],
  "idxs": []
}
```