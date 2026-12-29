# Introduction #

The WooCommerce Bookings WP REST API v2 lives under the `wc-bookings/v2` namespace:

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2</h6>
	</div>
</div>

It adds booking writes with availability checks, quotes, persons and RFC 3339 dates. The [v1 API](index.html) is unchanged and stays available alongside it.

## Requirements ##

* A WooCommerce Bookings version that includes the v2 routes.
* Pretty permalinks in `Settings > Permalinks`. __Default permalinks will not work.__
* HTTPS is recommended for every request.

## Authentication ##

v2 uses the same authentication as v1 and the WooCommerce REST API: WooCommerce REST API keys over HTTPS (HTTP Basic Auth), or a logged-in WordPress session with a REST nonce. See [Authentication](index.html#authentication) in the v1 reference for how to generate and use keys.

```shell
curl https://example.com/wp-json/wc-bookings/v2/bookings \
	-u consumer_key:consumer_secret
```

Each route checks the capabilities of the authenticated user. The required capability is listed with each resource. Requests without the required capability receive `401 Unauthorized` (not logged in) or `403 Forbidden` (logged in).

| Route | Access |
|-------|--------|
| `/bookings` | WooCommerce booking post type capabilities, the same checks as v1 bookings. See [Bookings](#bookings). |
| `/quotes` | `manage_woocommerce` and permission to create bookings. |

## Request/Response format ##

Requests with a body use JSON (`Content-Type: application/json`). Responses are JSON.

* Resource IDs are integers.
* Money amounts, such as `cost`, are decimal strings with the store's price decimals, for example `"90.00"`, together with an ISO 4217 `currency` code.
* Nullable fields are returned as `null` rather than omitted.

## Dates and times ##

Booking times are stored as the store's local wall-clock time. v2 exposes them as [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) date-times.

* **Output** always carries the store's UTC offset in force at that time, for example `2027-01-15T10:00:00-05:00` for a store in New York.
* **Input** accepts any RFC 3339 date-time. A time without an offset, or with the offset the store uses at that time, is kept as given. Any other offset is converted to the store's time, so `2027-01-15T15:00:00Z` is stored as `10:00` for a store in New York.
* **Store time.** Times describe the store's clock, not the customer's. Read the store timezone from `GET /wp-json/wc-bookings/v1/products/slots/timezone` if you need it.
* **Daylight saving time.** A time skipped by a clock change (for example `02:30` on the spring-forward day) does not exist on the store clock. Without an explicit offset it is rejected with `400`. In output, such a stored time is shown with the offset in force before the change, and a time repeated in the autumn is shown with the offset of its first occurrence.
* **Impossible dates** such as `2027-02-30` or `24:00` are rejected rather than rolled over.
* **Whole-day products.** Products with a duration unit of days or months book whole days. `start` must be `00:00:00`, and `end` is `23:59:59` on the last day. You may also send `end` as `00:00:00` on the day after the last day: it is stored and returned as `23:59:59` on the last day. Month products must also start on the 1st and end on the last day of a month.
* `date_created`, `date_modified` and `date_cancelled` are real instants, returned with the store offset.

## Errors ##

Errors return an HTTP status code and a JSON body with `code`, `message` and `data`. Booking-specific errors use the `woocommerce_bookings_rest_` prefix.

| Status | Code | Meaning |
|--------|------|---------|
| `400 Bad Request` | `rest_invalid_param`, `rest_invalid_date` | A parameter failed validation. |
| `400 Bad Request` | `woocommerce_bookings_rest_invalid_booking` | The booking request is invalid: missing or malformed `start`/`end`, end before start, a start in the past, a start day or time the product does not allow, or a range that does not match the product's duration rules. |
| `400 Bad Request` | `woocommerce_bookings_rest_invalid_product_id`, `woocommerce_bookings_rest_invalid_resource_id`, `woocommerce_bookings_rest_invalid_customer_id`, `woocommerce_bookings_rest_invalid_order_id`, `woocommerce_bookings_rest_invalid_order_item_id`, `woocommerce_bookings_rest_invalid_status` | A referenced object or value is invalid for this booking. |
| `400 Bad Request` | `woocommerce_bookings_rest_persons_*` | The `persons` value is invalid. See [Persons](#persons). |
| `400 Bad Request` | `woocommerce_rest_wc_booking_exists` | A create request included an `id`. |
| `400 Bad Request` | `woocommerce_rest_wc_booking_invalid_id` | An update targets a booking that does not exist. |
| `401 Unauthorized` / `403 Forbidden` | `woocommerce_rest_cannot_view`, `woocommerce_rest_cannot_create`, `woocommerce_rest_cannot_edit`, `woocommerce_rest_cannot_delete`, `woocommerce_rest_cannot_batch`, `woocommerce_bookings_rest_cannot_edit_order` | Not authenticated, or missing the required capability. |
| `404 Not Found` | `rest_no_route`, `woocommerce_rest_wc_booking_invalid_id` | The route does not exist, or the booking to retrieve or delete does not exist. |
| `409 Conflict` | `woocommerce_bookings_rest_unavailable` | The request is valid but the time, resource or capacity is not available. |
| `410 Gone` | `woocommerce_bookings_rest_booking_trashed`, `woocommerce_rest_already_trashed` | The booking is in the trash: it cannot be updated, or trashed again. |
| `413 Request Entity Too Large` | `woocommerce_rest_request_entity_too_large` | A batch request has more than 100 items. |
| `503 Service Unavailable` | `woocommerce_bookings_rest_busy` | Another booking for the same product is being saved. Retry after the number of seconds in the `Retry-After` header. |

> Validation error example:

```json
{
  "code": "woocommerce_bookings_rest_invalid_booking",
  "message": "Start date cannot be in the past.",
  "data": {
    "status": 400
  }
}
```

> Availability error example:

```json
{
  "code": "woocommerce_bookings_rest_unavailable",
  "message": "Requested time is not available.",
  "data": {
    "status": 409,
    "details": {
      "start": "2027-01-15T10:00:00-05:00",
      "end": "2027-01-15T11:00:00-05:00",
      "resource_id": 0,
      "available": 0
    }
  }
}
```

A `409 woocommerce_bookings_rest_unavailable` error always includes `data.details` with the requested `start`, `end` and `resource_id`. `details.available` is included only when the number of free places is known, for example `0` when the time is closed or outside the booking window. Capacity failures omit it. The `message` depends on the reason, so check the `code` rather than the message.

A `503 woocommerce_bookings_rest_busy` response includes a `Retry-After: 1` header. Retry the same request: a different time is not needed.

```
HTTP/1.1 503 Service Unavailable
Retry-After: 1
```

## Contexts ##

Booking reads accept a `context` parameter:

| Context | Description |
|---------|-------------|
| `view`  | Default. All fields, with the values WooCommerce and extensions may filter for display. |
| `edit`  | All fields, with the raw stored values. Create, update and delete responses use this context. |
| `embed` | A reduced set of fields: `id`, `start`, `end`, `status`, `product_id` and `persons`. Values are read as in `view`. |

Each property table lists the contexts a field appears in.

## Pagination ##

Collections are paginated like the WooCommerce REST API. Use `page` (default `1`) and `per_page` (default `10`, maximum `100`). Collections that support it also accept `offset`. The `X-WP-Total` and `X-WP-TotalPages` headers return the totals, and the `Link` header contains `prev` and `next` URLs where they apply.

`GET /bookings?per_page=20&page=2`

## Batch requests ##

Bookings support batch requests at `POST /bookings/batch` with up to 100 items in total across `create`, `update` and `delete`. More items return `413 woocommerce_rest_request_entity_too_large`. Each item gets its own result. An item that fails returns `{ "id": ..., "error": { "code", "message", "data" } }` in place of the object, and the other items still run. Batch deletes are permanent: they skip the trash.
