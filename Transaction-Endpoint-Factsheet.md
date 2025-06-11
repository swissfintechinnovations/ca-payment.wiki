## Purpose

This endpoint allows clients to retrieve transaction data for a specific account.

It supports the following capabilities:

- Access to finalized end-of-day bookings (camt.053 report logic)
- Retrieval of intraday (in-process) transaction activity (camt.052 logic)
- Filtering by date and booking status
- Pagination for handling large result sets

The design follows the principles of the SPS Implementation Guidelines for Cash Management.

---

## Functional Overview

The API returns a single `AccountTransactionReport` object containing:

- A list of transaction entries and their transaction details
- Account identifiers
- Optional links to related account or balance resources


> [!WARNING]  
> ### Transaction Details
>
> Transaction details are defined as optional in the schema, as they are not applicable to every transaction type.  
> However, all available information **must be delivered** if present for a given transaction.

The endpoint supports both **finalized** and **intraday** use cases, depending on the query parameters provided.

---

## Date Parameter Behavior

The `dateFrom` and `dateTo` parameters control the date range for returned transaction data according to the `bookingDate` of the entries.

| Use Case             | dateFrom   | dateTo     | Response | Description                                                                 |
|----------------------|------------|------------|----------|-----------------------------------------------------------------------------|
| Intraday activity    | (empty)    | (empty)    | 200      | Returns transactions since the last completed booking day. May include pending entries. |
| Today's date only    | Today      | Today      | 202      | Booking day not finalized yet. No data returned. Retry later.              |
| Past to today        | Past date  | Today      | 200      | Returns finalized transactions up to the last completed booking day. Today’s data is excluded if not yet finalized. |
| Historical range     | Past date  | Past date  | 200      | Returns transactions from finalized booking days within the range.         |
| No available data    | Invalid or purged date range | Any | 204 | No data available and none will be provided for this range.                |

---

## Entry Status Filtering

Use the `entryStatus` query parameter to filter the type of transactions:

- `booked`: Only finalized bookings
- `pending`: Only pending/in-process entries (e.g., intraday)
- `both`: All available entries (default behavior if omitted)

---

## Pagination Support

The endpoint supports cursor-based pagination for handling large result sets.

- Results are sorted by `bookingDate` descending, then `entryId` descending.
- If pagination is required, the server includes a base64-encoded, opaque cursor in the `X-Next-Cursor` header.
- This cursor identifies a specific position in the sorted result set and is internally derived from this key combination.
- Clients must pass this value unchanged in the `cursor` parameter of the next request to retrieve subsequent pages.

### Query Parameters

- `limit` *(optional)*: Maximum number of entries to return
- `cursor` *(optional)*: Opaque token to continue pagination

### Response Header

- `X-Next-Cursor`: If present, more results are available. Pass its value in the next request’s `cursor` parameter.

If not present, the full result set has been returned.

All providers must implement the same sorting logic to ensure consistent behavior and cross-bank interoperability.

---

## Response Codes

| Code | Meaning                                                                 |
|------|-------------------------------------------------------------------------|
| 200  | Success. Transaction data returned (can be empty).                      |
| 202  | Booking day not completed. Try again later.                             |
| 204  | No data exists or will be available for the requested range.            |
| 400–503 | Standard error codes (see OpenAPI definition).                        |
