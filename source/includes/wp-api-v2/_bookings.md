# Bookings #

The bookings API lets you list, retrieve, create, update, trash and delete bookings, and run batch changes. Creating and moving a booking checks the product's availability and capacity, and a new booking is priced like the storefront unless you send a `cost`.

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/wp-json/wc-bookings/v2/bookings` | List bookings. |
| `POST` | `/wp-json/wc-bookings/v2/bookings` | Create a booking. |
| `GET` | `/wp-json/wc-bookings/v2/bookings/<id>` | Retrieve a booking. |
| `POST`, `PUT`, `PATCH` | `/wp-json/wc-bookings/v2/bookings/<id>` | Update a booking. |
| `DELETE` | `/wp-json/wc-bookings/v2/bookings/<id>` | Trash or permanently delete a booking. |
| `POST`, `PUT`, `PATCH` | `/wp-json/wc-bookings/v2/bookings/batch` | Batch create, update and delete bookings. |

Access follows WooCommerce's booking post type capabilities, as in v1: reads need `read_private_wc_bookings`, creates need `publish_wc_bookings`, and updates and deletes are checked against the specific booking (`edit_wc_booking`, `delete_wc_booking`). Batch requests need `edit_others_wc_bookings`. Linking a booking to an order also needs permission to edit that order.

## Booking properties ##

| Attribute | Type | Context | Description |
|-----------|------|---------|-------------|
| `id` | integer | view, edit, embed | Unique identifier for the booking. <i class="label label-info">read-only</i> |
| `start` | string (date-time) | view, edit, embed | Booking start, as an RFC 3339 date-time with the store offset. Must be before `end`. See [Dates and times](#dates-and-times). |
| `end` | string (date-time) | view, edit, embed | Booking end, as an RFC 3339 date-time with the store offset. All-day bookings end at `23:59:59` on their last day. Day and month products also accept `00:00:00` on the day after the last day. |
| `all_day` | boolean | view, edit | Whether the booking covers whole days (start at `00:00:00`, end at `23:59:59`) rather than a time range. Derived from the product's duration unit. <i class="label label-info">read-only</i> |
| `status` | string | view, edit, embed | Booking status. Options: `unpaid`, `pending-confirmation`, `confirmed`, `paid`, `complete`, `in-cart`, `cancelled`, plus any status added by extensions. Trashed bookings report `trash`, which cannot be written: use `DELETE` to trash a booking. |
| `is_reschedulable` | boolean | view, edit | Whether the booking's product and status allow an admin to reschedule it. Slot availability is checked when rescheduling. <i class="label label-info">read-only</i> |
| `is_cancellable` | boolean | view, edit | Whether the booking's status, the product's cancellation setting and the cancellation deadline allow cancellation. Does not check whether a customer account exists or owns the booking. <i class="label label-info">read-only</i> |
| `cost` | string | view, edit | Cost of the booking, as a decimal string. |
| `currency` | string | view, edit | ISO 4217 currency code of `cost`: the order currency, or the store currency when there is no order. <i class="label label-info">read-only</i> |
| `customer_id` | integer | view, edit | WooCommerce Analytics customer ID of the booking. |
| `user_id` | integer | view, edit | WordPress user ID of the booking's customer. <i class="label label-info">read-only</i> |
| `customer_name` | string | view, edit | Customer display name, as in the admin bookings list. See [Display fields](#display-fields). <i class="label label-info">read-only</i> |
| `product_id` | integer | view, edit, embed | ID of the bookable product. |
| `product_name` | string | view, edit | Title of the bookable product. <i class="label label-info">read-only</i> |
| `product_image` | string, null | view, edit | Featured image URL of the product, or `null` when it has none. <i class="label label-info">read-only</i> |
| `resource_id` | integer | view, edit | ID of the booked resource, or `0` when there is none. |
| `resource_name` | string | view, edit | Title of the booked resource, or an empty string when there is none. <i class="label label-info">read-only</i> |
| `date_created` | string (date-time) | view, edit | When the booking was created, with the store offset. <i class="label label-info">read-only</i> |
| `date_modified` | string (date-time) | view, edit | When the booking was last modified, with the store offset. <i class="label label-info">read-only</i> |
| `date_cancelled` | string (date-time), null | view, edit | When the booking was cancelled, with the store offset, or `null` unless the booking is currently cancelled. <i class="label label-info">read-only</i> |
| `google_calendar_event_id` | string | view, edit | ID of the linked Google Calendar event. <i class="label label-info">read-only</i> |
| `order_id` | integer | view, edit | ID of the order the booking belongs to. |
| `order_item_id` | integer | view, edit | ID of the order line item the booking belongs to. |
| `parent_id` | integer | view, edit | ID of the parent booking, or `0` when there is none. <i class="label label-info">read-only</i> |
| `persons` | object, null | view, edit, embed | Persons on the booking, or `null` when it has no person data. See [Persons](#persons). |
| `local_timezone` | string | view, edit | The customer's local timezone. |
| `note` | string | view, edit | Booking note. |
| `attendance_status` | string | view, edit | Attendance status. Options: `attended`, `unattended`. |

`meta_data` is not part of the v2 booking schema.

### Display fields ###

`customer_name`, `product_name`, `product_image` and `resource_name` save a lookup when you display a booking:

* `product_name` and `resource_name` are the raw post titles, without "Private:" or "Protected:" prefixes. They are empty strings when there is no product or resource.
* `product_image` is the product's featured image in the `woocommerce_thumbnail` size, or `null`.
* `customer_name` matches the admin bookings list. With an order, it is the billing first and last name, followed by ` (Guest)` for a guest order, or `(Guest)` alone for a guest order without a billing name. Without an order, or when the booking was reassigned to another user, it is that user's full name, else their display name. It is an empty string when no name is found.

### Persons ###

`persons` is an envelope with a `total` and a `types` list:

| Attribute | Type | Description |
|-----------|------|-------------|
| `total` | integer | Total number of persons. Always equals the sum of `types[].count` in responses. |
| `types` | array | Person counts per person type. |
| `types[].id` | integer | Person type ID, matching `booking_person_types[].id` on the product. `0` for untyped persons. |
| `types[].count` | integer | Number of persons of this type. |

> Persons in a response:

```json
{
  "persons": {
    "total": 3,
    "types": [
      { "id": 41, "count": 2 },
      { "id": 42, "count": 1 }
    ]
  }
}
```

**Responses**

* `persons` is `null` when the booking has no person data.
* Untyped persons are listed under `id` `0`, so `total` always equals the sum of the counts.

**Requests**

* Products without person types: send `{ "total": <int> }`.
* Products with person types: send `{ "types": [ { "id": <int>, "count": <int> } ] }`. An optional `total` must equal the sum of the counts.
* Sending `persons` back exactly as read is always accepted, even if the product's person types or limits have changed since.
* `null`, or leaving `persons` out, keeps the stored persons. When `product_id` changes, the stored persons must also be valid for the new product, otherwise send `persons` for it.
* Products without persons accept only the stored persons unchanged, or all-zero counts such as `{ "total": 0, "types": [] }` to clear them. Moving a booking to a product without persons clears its persons.
* Counts must be non-negative integers and are checked against the product's minimum and maximum persons, both overall and per type. The limits also apply when you send an explicit `cost`.

**Persons errors** are `400` with a `woocommerce_bookings_rest_persons_` code. Some include machine-readable `data.details`:

| Code | Meaning | `data.details` |
|------|---------|----------------|
| `woocommerce_bookings_rest_persons_invalid_shape` | `persons` is not an object, or `total`, `types` or an entry is malformed. | |
| `woocommerce_bookings_rest_persons_expected_types` | The product uses person types, but no `types` list was sent. | `allowed_ids` |
| `woocommerce_bookings_rest_persons_untyped_product` | The product has no person types, but `types` lists a type. | `type_id` |
| `woocommerce_bookings_rest_persons_unknown_type` | A person type does not belong to the product. | `type_id`, `allowed_ids` |
| `woocommerce_bookings_rest_persons_duplicate_type` | A person type is listed more than once. | `type_id` |
| `woocommerce_bookings_rest_persons_total_mismatch` | `total` does not equal the sum of the counts. | `total`, `sum` |
| `woocommerce_bookings_rest_persons_unsupported` | The product does not accept persons. | |
| `woocommerce_bookings_rest_persons_min_not_met` | Fewer persons than the product minimum. | `min` |
| `woocommerce_bookings_rest_persons_max_exceeded` | More persons than the product maximum. | `max` |
| `woocommerce_bookings_rest_persons_type_min_not_met` | Fewer persons of a type than its minimum. | `type_id`, `min` |
| `woocommerce_bookings_rest_persons_type_max_exceeded` | More persons of a type than its maximum. | `type_id`, `max` |
| `woocommerce_bookings_rest_persons_invalid` | Any other persons validation failure. | |

> Persons error example:

```json
{
  "code": "woocommerce_bookings_rest_persons_unknown_type",
  "message": "Person type 99 does not belong to this product.",
  "data": {
    "status": 400,
    "details": {
      "type_id": 99,
      "allowed_ids": [41, 42]
    }
  }
}
```

### Links ###

Each booking includes HAL `_links`:

| Relation | Target |
|----------|--------|
| `self` | `/wc-bookings/v2/bookings/<id>`, with `targetHints.allow` listing the allowed methods. For a trashed booking, that is only `GET` and `DELETE`, since updates return `410`. |
| `collection` | `/wc-bookings/v2/bookings`. |
| `wc-bookings:product` | `/wc/v3/products/<product_id>`, when the booking has a product. |
| `wc-bookings:order` | `/wc/v3/orders/<order_id>`, when the booking has an order. |
| `wc-bookings:resource` | `/wc-bookings/v1/resources/<id>`, when the booking has a resource. |

The product, order and resource links are not embeddable, so `_embed` does not expand them.

## Create a booking ##

This API creates a booking. The request is checked like a storefront booking: the product's start days and times, duration rules, booking window, persons limits and capacity across every block of the range.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v2/bookings</h6>
	</div>
</div>

* `start`, `end` and `product_id` are required.
* `resource_id` is required when the product's customers choose a resource, and must be one of the product's published resources. Products with automatic assignment do not accept it: the first resource with availability is assigned. Products without resources do not accept it either.
* Without `cost`, the booking is priced by the product's cost rules, the same value [Quotes](#quotes) returns. With `cost`, that value is stored as given, and capacity is still checked.
* Without `order_id` and `order_item_id`, a new order with a line item for the booking is created, using the customer's addresses when `customer_id` matches a customer. Sending `order_id` and `order_item_id` links the booking to an existing order line instead. Sending only `order_id` adds a new line item for the booking to that order.
* `status` defaults to `unpaid`. `trash` cannot be written.
* `start` must not be in the past. For day and month products, today is allowed, unless a day product's same-day cutoff time has passed (`409 woocommerce_bookings_rest_unavailable`).
* The response is `201 Created` with the booking.

> Example of creating a booking:

```shell
curl -X POST https://example.com/wp-json/wc-bookings/v2/bookings \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "product_id": 655,
  "resource_id": 656,
  "start": "2027-01-15T10:00:00-05:00",
  "end": "2027-01-15T11:00:00-05:00",
  "customer_id": 12,
  "status": "confirmed",
  "persons": {
    "types": [
      { "id": 41, "count": 2 },
      { "id": 42, "count": 1 }
    ]
  },
  "note": "Window seat, please."
}'
```

> JSON response example:

```json
{
  "id": 701,
  "start": "2027-01-15T10:00:00-05:00",
  "end": "2027-01-15T11:00:00-05:00",
  "all_day": false,
  "status": "confirmed",
  "is_reschedulable": true,
  "is_cancellable": true,
  "cost": "90.00",
  "currency": "USD",
  "customer_id": 12,
  "user_id": 3,
  "customer_name": "Jane Doe",
  "product_id": 655,
  "product_name": "Kayak tour",
  "product_image": "https://example.com/wp-content/uploads/2026/05/kayak-300x300.jpg",
  "resource_id": 656,
  "resource_name": "Guide: Alex",
  "date_created": "2026-12-21T09:30:12-05:00",
  "date_modified": "2026-12-21T09:30:12-05:00",
  "date_cancelled": null,
  "google_calendar_event_id": "0",
  "order_id": 702,
  "order_item_id": 88,
  "parent_id": 0,
  "persons": {
    "total": 3,
    "types": [
      { "id": 41, "count": 2 },
      { "id": 42, "count": 1 }
    ]
  },
  "local_timezone": "",
  "note": "Window seat, please.",
  "attendance_status": "unattended",
  "_links": {
    "self": [
      {
        "href": "https://example.com/wp-json/wc-bookings/v2/bookings/701",
        "targetHints": {
          "allow": ["GET", "POST", "PUT", "PATCH", "DELETE"]
        }
      }
    ],
    "collection": [
      { "href": "https://example.com/wp-json/wc-bookings/v2/bookings" }
    ],
    "wc-bookings:product": [
      { "href": "https://example.com/wp-json/wc/v3/products/655" }
    ],
    "wc-bookings:order": [
      { "href": "https://example.com/wp-json/wc/v3/orders/702" }
    ],
    "wc-bookings:resource": [
      { "href": "https://example.com/wp-json/wc-bookings/v1/resources/656" }
    ]
  }
}
```

> Example of an all-day booking for a day product (end given as the next midnight):

```shell
curl -X POST https://example.com/wp-json/wc-bookings/v2/bookings \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "product_id": 660,
  "start": "2027-01-20T00:00:00-05:00",
  "end": "2027-01-22T00:00:00-05:00",
  "persons": { "total": 2 }
}'
```

The response returns `"start": "2027-01-20T00:00:00-05:00"`, `"end": "2027-01-21T23:59:59-05:00"` and `"all_day": true`.

## Retrieve a booking ##

This API retrieves a booking, including a trashed one (its `status` is `trash`).

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/bookings/&lt;id&gt;</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type | Description |
|-----------|------|-------------|
| `context` | string | Scope of the response. Options: `view`, `edit`, `embed`. Default is `view`. |

```shell
curl "https://example.com/wp-json/wc-bookings/v2/bookings/701?context=embed" \
	-u consumer_key:consumer_secret
```

> JSON response example:

```json
{
  "id": 701,
  "start": "2027-01-15T10:00:00-05:00",
  "end": "2027-01-15T11:00:00-05:00",
  "status": "confirmed",
  "product_id": 655,
  "persons": {
    "total": 3,
    "types": [
      { "id": 41, "count": 2 },
      { "id": 42, "count": 1 }
    ]
  },
  "_links": {
    "self": [
      {
        "href": "https://example.com/wp-json/wc-bookings/v2/bookings/701",
        "targetHints": {
          "allow": ["GET", "POST", "PUT", "PATCH", "DELETE"]
        }
      }
    ],
    "collection": [
      { "href": "https://example.com/wp-json/wc-bookings/v2/bookings" }
    ],
    "wc-bookings:product": [
      { "href": "https://example.com/wp-json/wc/v3/products/655" }
    ],
    "wc-bookings:order": [
      { "href": "https://example.com/wp-json/wc/v3/orders/702" }
    ],
    "wc-bookings:resource": [
      { "href": "https://example.com/wp-json/wc-bookings/v1/resources/656" }
    ]
  }
}
```

The default `view` context returns every field, as in the create response above.

## List all bookings ##

This API lists bookings. By default it returns bookings in every status except `trash` and `in-cart`. Use `booking_status=in-cart` to list in-cart bookings. Trashed bookings cannot be listed: retrieve them by ID.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/bookings</h6>
	</div>
</div>

```shell
curl "https://example.com/wp-json/wc-bookings/v2/bookings?product=655&start_date_after=2027-01-01T00:00:00-05:00&orderby=start_date&order=asc" \
	-u consumer_key:consumer_secret
```

The response is an array of bookings, as in [Retrieve a booking](#retrieve-a-booking), with `X-WP-Total` and `X-WP-TotalPages` headers.

#### Available parameters ####

| Parameter | Type | Description |
|-----------|------|-------------|
| `context` | string | Scope of the response. Options: `view`, `edit`, `embed`. Default is `view`. |
| `page` | integer | Current page of the collection. Default is `1`. |
| `per_page` | integer | Maximum number of items per page, up to `100`. Default is `10`. |
| `offset` | integer | Offset the result set by a specific number of items. |
| `search` | string | Limit results to bookings matching a string, using the admin bookings search. |
| `include` | array | Limit results to specific booking IDs. |
| `exclude` | array | Exclude specific booking IDs. |
| `after` | string | Limit to bookings created after an ISO 8601 date. |
| `before` | string | Limit to bookings created before an ISO 8601 date. |
| `modified_after` | string | Limit to bookings modified after an ISO 8601 date. |
| `modified_before` | string | Limit to bookings modified before an ISO 8601 date. |
| `dates_are_gmt` | boolean | Read `after`, `before`, `modified_after` and `modified_before` without an offset as UTC rather than store time. Default is `false`. |
| `order` | string | Sort direction. Options: `asc`, `desc`. Default is `desc`. |
| `orderby` | string | Sort by. Options: `date`, `id`, `include`, `title`, `slug`, `modified`, `start_date`, `cost`. Default is `date` (creation date). |
| `product` | array | Limit to bookings of these product IDs. |
| `product_exclude` | array | Exclude bookings of these product IDs. |
| `customer` | array | Limit to bookings of these WooCommerce Analytics customer IDs. |
| `customer_exclude` | array | Exclude bookings of these WooCommerce Analytics customer IDs. |
| `user` | array | Limit to bookings of these WordPress user IDs. |
| `user_exclude` | array | Exclude bookings of these WordPress user IDs. |
| `resource` | array | Limit to bookings of these resource IDs. |
| `resource_exclude` | array | Exclude bookings of these resource IDs. |
| `order_id` | array | Limit to bookings of these order IDs. A legacy booking whose order item belongs to another order is not returned for that item's order; filter by `order_item_id` to find it. |
| `order_item_id` | array | Limit to bookings of these order line item IDs. |
| `start_date` | string | Limit to bookings that start at this minute. RFC 3339 date-time; without an offset, store time is assumed. |
| `start_date_before` | string | Limit to bookings that start before this date-time. |
| `start_date_after` | string | Limit to bookings that start after this date-time. |
| `booking_status` | array | Limit to bookings with these statuses. |
| `booking_status_exclude` | array | Exclude bookings with these statuses. |
| `cost` | number or array | Limit by cost. For `between`, send two values, for example `cost=50,100`. |
| `cost_operator` | string | How to compare `cost`. Options: `is`, `isNot`, `lessThan`, `greaterThan`, `lessThanOrEqual`, `greaterThanOrEqual`, `between`. Default is `is`. |
| `attendance_status` | string | Limit by attendance status. Options: `attended`, `unattended`. |

Send several values of an array parameter as repeated brackets, for example `product[]=655&product[]=660`.

The date filters (`start_date`, `start_date_before`, `start_date_after`, `after`, `before`, `modified_after` and `modified_before`) return `400 rest_invalid_date` for a date-time the store clock cannot place, such as `2027-02-30T10:00:00` or a skipped DST time without an offset.

## Update a booking ##

This API updates a booking. Send only the fields you want to change.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-put">PUT</i>
		<h6>/wp-json/wc-bookings/v2/bookings/&lt;id&gt;</h6>
	</div>
</div>

* **Cost is kept.** An update keeps the stored `cost` unless you send `cost`, even when the booking moves or its persons change. The order line is the price, so change the order separately if needed.
* **Moving checks availability.** Changing `start`, `end`, `product_id`, `resource_id` or `persons` checks the new range and capacity, leaving the booking itself out. A change that is not available returns `409 woocommerce_bookings_rest_unavailable`. Fewer persons in the same slot are always accepted.
* **Reactivating checks availability.** Changing `status` from one that does not hold a place, such as `cancelled`, to one that does, such as `confirmed`, checks the booking's range and capacity again and can return `409 woocommerce_bookings_rest_unavailable`.
* **Start rules apply only when the start moves.** An update that keeps its product and start is not rejected because the start is now in the past or inside the product's lead time. Changing `start` or `product_id` applies the same rules as a create.
* **`all_day` is derived.** It is set from the product's duration unit whenever the range or product changes: minute and hour products book times, day and month products book whole days.
* A resource or persons value sent back unchanged is kept, even if the product no longer lists that resource or person type.
* `status` cannot be set to `trash`: use `DELETE`.
* Changing `order_id` without `order_item_id` sets `order_item_id` to `0`. The previous line item stays on its order.
* Trashed bookings cannot be updated: the response is `410 woocommerce_bookings_rest_booking_trashed`.
* Updating a booking that does not exist returns `400 woocommerce_rest_wc_booking_invalid_id`.

> Example of moving a booking one hour later:

```shell
curl -X PUT https://example.com/wp-json/wc-bookings/v2/bookings/701 \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "start": "2027-01-15T11:00:00-05:00",
  "end": "2027-01-15T12:00:00-05:00"
}'
```

The response is the updated booking, as in [Create a booking](#create-a-booking), with `cost` unchanged.

> Example of a move into a time that is fully booked:

```json
{
  "code": "woocommerce_bookings_rest_unavailable",
  "message": "There are a maximum of 0 places remaining",
  "data": {
    "status": 409,
    "details": {
      "start": "2027-01-15T11:00:00-05:00",
      "end": "2027-01-15T12:00:00-05:00",
      "resource_id": 656
    }
  }
}
```

## Delete a booking ##

This API moves a booking to the trash, or deletes it permanently with `force=true`.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-delete">DELETE</i>
		<h6>/wp-json/wc-bookings/v2/bookings/&lt;id&gt;</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type | Description |
|-----------|------|-------------|
| `force` | boolean | Permanently delete the booking instead of trashing it. Default is `false`. |

* The response is the booking in the `edit` context, as it was when deleted. A trashed booking reports `"status": "trash"` and its `self` link allows only `GET` and `DELETE`.
* Trashing a booking that is already in the trash returns `410 woocommerce_rest_already_trashed`. Use `force=true` to delete it permanently.

```shell
curl -X DELETE https://example.com/wp-json/wc-bookings/v2/bookings/701 \
	-u consumer_key:consumer_secret
```

> JSON response example (fields and links shortened):

```json
{
  "id": 701,
  "start": "2027-01-15T11:00:00-05:00",
  "end": "2027-01-15T12:00:00-05:00",
  "all_day": false,
  "status": "trash",
  "cost": "90.00",
  "currency": "USD",
  "product_id": 655,
  "resource_id": 656,
  "_links": {
    "self": [
      {
        "href": "https://example.com/wp-json/wc-bookings/v2/bookings/701",
        "targetHints": {
          "allow": ["GET", "DELETE"]
        }
      }
    ],
    "collection": [
      { "href": "https://example.com/wp-json/wc-bookings/v2/bookings" }
    ]
  }
}
```

## Batch update bookings ##

This API creates, updates and deletes up to 100 bookings in one request. Each item follows the same rules and returns the same errors as the single-item request. Batch deletes are permanent.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v2/bookings/batch</h6>
	</div>
</div>

```shell
curl -X POST https://example.com/wp-json/wc-bookings/v2/bookings/batch \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "update": [
    { "id": 701, "status": "paid" },
    { "id": 703, "attendance_status": "attended" }
  ],
  "delete": [ 699 ]
}'
```

> JSON response example (booking fields shortened):

```json
{
  "update": [
    { "id": 701, "status": "paid", "cost": "90.00", "currency": "USD" },
    {
      "id": 703,
      "error": {
        "code": "woocommerce_bookings_rest_booking_trashed",
        "message": "The booking is in the trash and cannot be updated.",
        "data": { "status": 410 }
      }
    }
  ],
  "delete": [
    { "id": 699, "status": "unpaid", "cost": "45.00", "currency": "USD" }
  ]
}
```

A `503 woocommerce_bookings_rest_busy` error for one item is reported in that item's `error`. Retry that item.
