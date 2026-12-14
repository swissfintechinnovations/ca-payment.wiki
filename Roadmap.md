Please **do not** modify the name of this page ('Roadmap'). SFTI's GitHub infrastructure automations for API versioning releases rely on the structure of this page and its name. For more details see [SFTI GitHub Actions](https://github.com/swissfintechinnovations/.github/wiki/Github-Actions).

---

## API Release Roadmap AIS/PSS
```mermaid
timeline
   v1
       : v1.2.0
       : v1.2.1 (28.10.22)
       : v1.3.0 (9.2.23)
       : v1.4.0 (27.3.23)
       : v1.5.0 (30.6.23)
       : v1.5.2 (21.7.23)
       : v1.6.0 (8.12.23)
   v4
       : v4.0.0 (23.2.24)
       : v4.0.1 (23.2.24)
       : v4.1.0 (21.6.24)
       : v4.1.1 (4.11.24)
   v5
       : v5.0.0 (21.2.25)
       : v5.1.0 (24.6.25)
   v6
       : v6.0.0 (9.12.25)
   v7
       : v7.0.0 (14.12.26)
```

---

## 2026

- v7.0.0 - 14. Dec 26 : covers all required and discussed changes for the next major version in 2027 (for more details see below)


### Release v7.0.0 -- latest

This major version aligns the account and payment APIs with SPS 2026 and the bLink API specification and introduces the Notification API for AIS and PSS.

- AIS (accountAPI) - Remove response body for HTTP 202 on balance and transactions endpoints (issue #197) [#205](https://github.com/swissfintechinnovations/ca-payment/pull/205)
- AIS (accountAPI) - Alignment of remittanceInformation with SPS 2026 (issue #180) [#201](https://github.com/swissfintechinnovations/ca-payment/pull/201)
- PSS (paymentAPI) - Status alignment with SPS status report (issue #173) [#188](https://github.com/swissfintechinnovations/ca-payment/pull/188)/[#196](https://github.com/swissfintechinnovations/ca-payment/pull/196)
- PSS (paymentAPI) - Alignment with SPS and SFTI mapping table (issue #199) [#203](https://github.com/swissfintechinnovations/ca-payment/pull/203)
- PSS (paymentAPI) - Remove Location header and make submissionId mandatory (issue #204) [#208](https://github.com/swissfintechinnovations/ca-payment/pull/208)
- AIS/PSS (accountAPI/paymentAPI) - Add Notification API (issue #171) [#190](https://github.com/swissfintechinnovations/ca-payment/pull/190)
- AIS/PSS (accountAPI/paymentAPI) - Alignment of SFTI with bLink API specification (issue #189) [#191](https://github.com/swissfintechinnovations/ca-payment/pull/191)
- AIS/PSS (accountAPI/paymentAPI) - Remove stale webhook specification files [#198](https://github.com/swissfintechinnovations/ca-payment/pull/198)
- AIS/PSS (accountAPI/paymentAPI) - Clarify limit parameter behavior when requested limit exceeds provider maximum (issue #206) [#209](https://github.com/swissfintechinnovations/ca-payment/pull/209)
- AIS/PSS (accountAPI/paymentAPI) - Fix id description in event notification webhook schemas (issue #210) [#211](https://github.com/swissfintechinnovations/ca-payment/pull/211)
- AIS/PSS (accountAPI/paymentAPI) - v7 review corrections for Notification API and date-time wording (issue #212) [#215](https://github.com/swissfintechinnovations/ca-payment/pull/215)
- AIS/PSS (accountAPI/paymentAPI) - Delete unused schema files (issue #214) [#216](https://github.com/swissfintechinnovations/ca-payment/pull/216)
- AIS/PSS (accountAPI/paymentAPI) - v7 review corrections, payment status and typos (issue #213) [#217](https://github.com/swissfintechinnovations/ca-payment/pull/217)


---

## 2025

- v6.0.0 - 09. Dec 25 : covers all required and discussed changes for the next major version in 2026 (for more details see below)
- v5.1.0 - 24. Jun 25 : necessary corrections supporting introduction of v5 supporting the multibanking use case (for more details see below)
- v5.0.0 - 21. Feb 25 : covers all required and discussed changes for the next major version (for more details see below)


### Release v6.0.0

This major version covers all features to further improve the existing account and payment APIs and also covers enhancements out of the latest SPS version.

- AIS (accountAPI) - Update descriptions with behavior for empty results in list endpoints (issue #176) [#177](https://github.com/swissfintechinnovations/ca-payment/pull/177)
- AIS (accountAPI) - adaptation of AccountTransactionStructuredAddress object (issue #166) [PR #174](https://github.com/swissfintechinnovations/ca-payment/pull/174)
- AIS (accountAPI) - Alignment with SPS (issue #172) [#178](https://github.com/swissfintechinnovations/ca-payment/pull/178)
- PSS (paymentAPI) - SinglepaymentSubmissionRequest correction (issue #169) [#170](https://github.com/swissfintechinnovations/ca-payment/pull/170)
- AIS/PSS (accountAPI/paymentAPI) - add operationId (issue #167) [#168](https://github.com/swissfintechinnovations/ca-payment/pull/168)


### Release v5.1.0

- AIS (accountAPI) - Correction of pagination handling in GET /accounts/{accountId}/transactions endpoint [PR #159](https://github.com/swissfintechinnovations/ca-payment/pull/159)
- AIS (accountAPI) - Correction of the BalanceCurrencyAmount schema so that negative values are also supported [PR #161](https://github.com/swissfintechinnovations/ca-payment/issues/161)
- AIS (accountAPI) - Clarification of the description of the GET /iso20022/statements endpoint and the two attributes entryID and transactionId [PR #163](https://github.com/swissfintechinnovations/ca-payment/issues/163)


### Release v5.0.0

This major version covers all features to further improve the existing account and payment APIs and also covers enhancements out of the latest SPS version. 

- AIS (accountAPI) - accountTypeCode set to mandatory [PR #105](https://github.com/swissfintechinnovations/ca-payment/pull/105)
- AIS (accountAPI) - designation set to mandatory [PR #106](https://github.com/swissfintechinnovations/ca-payment/pull/106)
- AIS (accountAPI) - transcationId replaced with entryId [PR #107](https://github.com/swissfintechinnovations/ca-payment/pull/107)
- AIS (accountAPI) - Iso20022ReportReference object adaptations [PR #116](https://github.com/swissfintechinnovations/ca-payment/pull/116)
- AIS (accountAPI) - enhance transactions with booking state [PR #130](https://github.com/swissfintechinnovations/ca-payment/pull/130)
- AIS (accountAPI) - add endpoints for camt052 reports and camt054 notifications [PR #131](https://github.com/swissfintechinnovations/ca-payment/pull/131)
- AIS (accountAPI) - enhance request of transactions in json with date ranges [PR #134](https://github.com/swissfintechinnovations/ca-payment/pull/134)
- AIS (accountAPI) - PaymentRemittanceInformation correction [PR #142](https://github.com/swissfintechinnovations/ca-payment/pull/142)
- AIS (accountAPI) - Enhancement of several attributes from SPS [PR #144](https://github.com/swissfintechinnovations/ca-payment/pull/144)
- PSS (paymentAPI) - move submissionID from header to body [PR #135](https://github.com/swissfintechinnovations/ca-payment/pull/135)
- PSS (paymentAPI) - add "X-PSU-Accept-Lang" header [PR #136](https://github.com/swissfintechinnovations/ca-payment/pull/136)
- PSS (paymentAPI) - Adjustments to SPS 2025 Implementation Guidelines [PR #143](https://github.com/swissfintechinnovations/ca-payment/pull/143)
- AIS/PSS (accountAPI/paymentAPI) - CommonErrorResponse object adaptation [PR #117](https://github.com/swissfintechinnovations/ca-payment/pull/117)
- AIS/PSS (accountAPI/paymentAPI) - content-type correction [PR #118](https://github.com/swissfintechinnovations/ca-payment/pull/118)
- AIS/PSS (accountAPI/paymentAPI) - refactor pagination [PR #125](https://github.com/swissfintechinnovations/ca-payment/pull/125)

---

## 2024


- v4.1.1 - 4. Nov 24 : string pattern correction and description adjustment
- v4.1.0 - 21. Jun 24 : implementation of non-breaking naming conventions and more detailed description of `GET /accounts/{accountId}/balance` endpoint 
- v4.0.1 - 23. Feb 24 : minor correction of status code 204 definition 
- v4.0.0 - 23. Feb 24 : covers all required changes to support first version of multibanking and ensures version aligment with SIX bLink


### Release v4.1.1

- string pattern corrections to comply with OpenAPI Specification definitions [PR #133](https://github.com/swissfintechinnovations/ca-payment/pull/133)
- adapt description to be more detailed [PR #132](https://github.com/swissfintechinnovations/ca-payment/pull/132)


### Release v4.1.0

- implementation of non-breaking naming convention corrections [PR #94](https://github.com/swissfintechinnovations/ca-payment/pull/94)
- amend/adapt description of `GET /accounts/{accountId}/balance` endpoint [PR #90](https://github.com/swissfintechinnovations/ca-payment/pull/90)


### Release v4.0.1

- minor correction of status code 204 definition to be compliant with [RFC specification](https://www.rfc-editor.org/rfc/rfc9110.html#name-204-no-content) [PR #82](https://github.com/swissfintechinnovations/ca-payment/pull/82)


### Release v4.0.0

This major version skips all versions until v4.0.0 for compatibility reasons with SIX. As of this release SIX will adapt the versioning of SFTI and thus API versions are aligned and easier to compare/reference.  

- adapted description of location header [PR #78](https://github.com/swissfintechinnovations/ca-payment/pull/78)
- various adjustments to the explanations to make the specification clearer [PR #73](https://github.com/swissfintechinnovations/ca-payment/pull/73)
- adapt iso20022ReportReference response [PR #72](https://github.com/swissfintechinnovations/ca-payment/pull/72)
- add new account type code property [PR #71](https://github.com/swissfintechinnovations/ca-payment/pull/71)
- adapted description for account designation property [PR #70](https://github.com/swissfintechinnovations/ca-payment/pull/70)
- allign account item to deliver the same information (accountOwner, allowedCurrencies) [PR #53](https://github.com/swissfintechinnovations/ca-payment/pull/53)


--- 

## 2023

- v1.6.0 -  8. Dez 23 : regex exchange rate adjustment
- v1.5.2 - 21. Jul 23 : bugfix response code examples
- v1.5.1 - 21. Jul 23 : infrastructure
- v1.5.0 - 30. Jun 23 : feature improvement
- v1.4.0 - 27. Mar 23 : major release
- v1.3.0 - 09. Feb 23 : feature improvement


### Release v1.6.0

- Adjustment regex exchange rate
- fix release pipeline (wiki page naming)


### Release v1.5.2

- fix status code examples


### Release v1.5.1

No API Spec changes. This release introduces only structural and infrastructure improvements.

- move GitHub Action yamllint locally to repo, config stays globally stored at _[.github](https://github.com/swissfintechinnovations/.github/blob/main/.github/.yamllint)_ repo
- initialize release GitHub Action for further releases and define release process


### Release v1.5.0

- add _RCVD_ select option to paymentSubmissionStatus
- make _additionalEntryInformation_ mandatory
- remove GET /payments/{submissionId} endpoint
- added more response examples


### Release v1.4.0

- Add 202 and 204 http response code
- Add Examples to 400, 404 and 501 responses


### Release v1.3.0 

- Style improvements according to guidelines
- align APIs with SIX bLink
- Add /payment and /standing-order GET endpoints


---

## 2022

- v1.2.1 - 28. Oct 22 : bugfix
- v1.2.0 - 29. Jul 22 : minor release


### Release v1.2.1

- move ISO 20022 Statement endpoints to XS2A


### Release v1.2.0

First release of CA-Payment repo in 2022.

- paymentAPI.yaml changced
- accountAPI.yaml changed


---