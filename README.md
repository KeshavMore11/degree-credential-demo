# Verifiable Degree Credential Demo

Issue a university degree credential and verify it with selective disclosure, using **Credo-TS** and the **CREDEBL Agent Controller** (AnonCreds over DIDComm).

Built on the CREDEBL Agent Controller (https://github.com/credebl/agent-controller). The original README is kept as `README.upstream.md`. My own work is the demo flow, request bodies, example config (`samples/uniConfig.example.json`) and findings below.

## What it demonstrates
- A university issues a degree credential to a student.
- The student holds it in their own wallet.
- The university verifies the degree **without seeing the name, CGPA or graduation year** (selective disclosure).
- The holder must explicitly approve before anything is shared.

## Stack
Credo-TS, CREDEBL Agent Controller (REST + Swagger), AnonCreds (CL signatures), Postgres wallet storage, ngrok tunnel, BCovrin test ledger.

## Roles
| Tenant | Role |
|---|---|
| Pune University | Issuer and verifier |
| Student | Holder (software wallet, a second tenant) |

## Flow
**Setup**
1. Create the University tenant and register its DID on the ledger.
2. Create schema `UniversityDegree` (`student_name`, `degree`, `cgpa`, `graduation_year`).
3. Publish a credential definition for the schema.
4. Create the Student tenant.

**Connection**
5. University: `POST /didcomm/oob/create-invitation`
6. Student: `POST /didcomm/oob/receive-invitation-url`
7. University: `GET /didcomm/connections` shows `completed`

**Issuance**
8. University: `POST /didcomm/credentials/create-offer`
9. Student: `GET /didcomm/credentials` shows `done`

**Verification**
10. University: `POST /didcomm/proofs/request-proof` (degree only)
11. Student: `GET /didcomm/proofs` shows `request-received`
12. Student: `POST /didcomm/proofs/{id}/accept-request` (consent step)
13. University: `GET /didcomm/proofs` shows `done` and `isVerified: true`

## Example request bodies

Create invitation:
```json
{
  "label": "Pune University",
  "handshake": true,
  "handshakeProtocols": [
    "https://didcomm.org/didexchange/1.x",
    "https://didcomm.org/connections/1.x"
  ]
}
```

Receive invitation (Student):
```json
{
  "label": "Student",
  "invitationUrl": "<invitationUrl from the University>"
}
```

Credential offer:
```json
{
  "protocolVersion": "v2",
  "credentialFormats": {
    "anoncreds": {
      "credentialDefinitionId": "<your credential definition id>",
      "attributes": [
        { "name": "student_name", "value": "Keshav More" },
        { "name": "degree", "value": "B.Tech Computer Engineering" },
        { "name": "cgpa", "value": "9.1" },
        { "name": "graduation_year", "value": "2026" }
      ]
    }
  },
  "connectionId": "<University connection id>",
  "autoAcceptCredential": "always"
}
```

Proof request (degree only):
```json
{
  "protocolVersion": "v2",
  "comment": "Please share your degree for verification",
  "connectionId": "<University connection id>",
  "proofFormats": {
    "anoncreds": {
      "name": "Degree verification",
      "version": "1.0",
      "requested_attributes": {
        "degreeAttr": {
          "name": "degree",
          "restrictions": [{ "cred_def_id": "<your credential definition id>" }]
        }
      }
    }
  },
  "autoAcceptProof": "always"
}
```

Student accept: `POST /didcomm/proofs/{proofRecordId}/accept-request` with `{ "comment": "Sharing my degree" }`.

## Result
The University's proof record reached `state: done` with `isVerified: true`, and the request asked only for `degree`.

## How secure sharing works
- The credential is never copied or emailed; only a cryptographic proof travels.
- The proof is sent over an encrypted DIDComm channel.
- The holder approves on their own side before anything is sent.
- The verifier checks the issuer's signature against the public credential definition on the ledger, so it does not contact the issuer.

## Findings and limitations
- **Mobile wallet:** the Sovio wallet rejected the invitation ("invalid QR"), so a second Credo-TS tenant acted as holder. The protocol steps are the same.
- **Predicate proofs:** a proof of "CGPA >= 8" failed with `Value by key 'cgpa' has invalid format`, because CGPA was issued as the text "9.1". AnonCreds predicates need integers, so a real deployment should store CGPA as a scaled integer such as 91.
- **Free ngrok domain:** the public endpoint is baked into every invitation, so invitations break if the tunnel URL changes.

## Configuration
`samples/uniConfig.example.json` is the agent configuration with all secrets replaced by `CHANGE_ME`. The real `uniConfig.json` is excluded from this repo.
