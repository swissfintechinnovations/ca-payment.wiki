Please **do not** modify the name of this page ('Roadmap'). SFTI's GitHub infrastructure automations for API versioning releases rely on the structre of this page and its name. For more details see [SFTI GitHub Actions](https://github.com/swissfintechinnovations/.github/wiki/Github-Actions).

---

## 2024

![Roadmap](https://github.com/swissfintechinnovations/.github/assets/116151702/e1581e60-988b-4e31-8e49-3463001de545)
(Example, to be defined and aligned with SPS, Release Cycle FI)

- v4.0.0 - dd. mmm yy : version aligment with SIX bLink


### Release v4.0.0

This Version skips all versions until v4.0.0 for compatibility reasons with SIX. As of this release SIX will adapt the versioning of SFTI and thus API versions are aligned and easier to compare/reference.  

- make _designation_ field mandatory [PR #39](https://github.com/swissfintechinnovations/ca-payment/pull/39)
- merge endpoints /accounts and /consents [PR #23](https://github.com/swissfintechinnovations/ca-payment/pull/23)
- add healthcheck endpoints [PR #1](https://github.com/swissfintechinnovations/ca-payment/pull/1)


--- 

## 2023

![Roadmap](https://github.com/swissfintechinnovations/.github/assets/116151702/e1581e60-988b-4e31-8e49-3463001de545)
(Example)

- v1.6.0 -  8. Dez 23 : regex exchange rate adjustment
- v1.5.2 - 21. Jul 23 : bugfix response code examples
- v1.5.1 - 21. Jul 23 : infrastructure
- v1.5.0 - 30. Jun 23 : feature improvement
- v1.4.0 - 27. Mar 23 : major release
- v1.3.0 - 09. Feb 23 : feature improvement


### Release v1.6.0 -- latest

- Adjustment regex exchange rate
- fix release pipeline (wiki page naming)


### Release v1.5.2

- fix status code examples


### Release v1.5.1

No API Spec changes. This release introduces only structural and infrastructure improvements.

- move GitHub Action yamllint locally to repo, config stays globally stored at _[.github](https://github.com/swissfintechinnovations/.github/blob/main/workflows/.yamllint)_ repo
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

![Roadmap](https://github.com/swissfintechinnovations/.github/assets/116151702/e1581e60-988b-4e31-8e49-3463001de545)
(Example)

- v1.2.1 - 28. Oct 22 : bugfix
- v1.2.0 - 29. Jul 22 : minor release


### Release v1.2.1

- move ISO 20022 Statement endpoints to XS2A


### Release v1.2.0

First release of CA-Payment repo in 2022.

- paymentAPI.yaml changced
- accountAPI.yaml changed


---