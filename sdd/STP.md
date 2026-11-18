# Software Test Plan (STP) — Persona DB

The planned tests of Persona DB. The service is not implemented. This project has no SRS: it has no functional test and no integration test.

## 1. Unit tests

None.

## 2. Component tests

| Test | Description | API |
| --- | --- | --- |
| **MISSING:** a component test of `POST /identify` | Calls `POST /identify` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `POST /identify` |
| **MISSING:** a component test of `POST /identities` | Calls `POST /identities` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `POST /identities` |
| **MISSING:** a component test of `POST /identities/{id}/samples` | Calls `POST /identities/{id}/samples` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `POST /identities/{id}/samples` |
| **MISSING:** a component test of `GET /identities` | Calls `GET /identities` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `GET /identities` |
| **MISSING:** a component test of `GET /identities/{id}` | Calls `GET /identities/{id}` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `GET /identities/{id}` |
| **MISSING:** a component test of `PUT /identities/{id}/metadata` | Calls `PUT /identities/{id}/metadata` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `PUT /identities/{id}/metadata` |
| **MISSING:** a component test of `GET /identities/{id}/samples/{sample}` | Calls `GET /identities/{id}/samples/{sample}` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `GET /identities/{id}/samples/{sample}` |
| **MISSING:** a component test of `POST /identities/{id}/merge` | Calls `POST /identities/{id}/merge` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `POST /identities/{id}/merge` |
| **MISSING:** a component test of `DELETE /identities/{id}` | Calls `DELETE /identities/{id}` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `DELETE /identities/{id}` |
| **MISSING:** a component test of `GET /` | Calls `GET /` with valid input and with each error case of section 6.1.1. Expected: the answer of each case as section 6.1.1 gives it. | `GET /` |

## 3. Functional tests

None.

## 4. Integration tests

None.

## 5. QAS tests

None.

## 6. Manual tests

None.
