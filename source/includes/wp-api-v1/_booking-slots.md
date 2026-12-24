# Booking slots #

The Booking Slots API allows you to query booking product slots.

A request without authentication gets the slots of products that are published, not hidden from the catalog and not password-protected. A user who may edit a product also gets its slots when it is unpublished or password-protected. A product hidden from the catalog has no slots.

## Booking slot properties ##

| Attribute       | Type    | Description |
|-----------------|---------|-------------|
| `date`          | string  | The start of the booking slot in the store's local time, as `YYYY-MM-DDTHH:MM`. <i class="label label-info">read-only</i> |
| `duration`      | integer | The duration of the booking slot, in the product's duration unit. <i class="label label-info">read-only</i> |
| `available`     | integer | The number of bookings the slot can still take. <i class="label label-info">read-only</i> |
| `booked`        | integer | The number of bookings already in the slot. <i class="label label-info">read-only</i> |
| `product_id`    | integer | Unique identifier for the product linked to the booking slot. <i class="label label-info">read-only</i> |
| `duration_unit` | string  | The product's duration unit. Only in [batches](#list-slots-in-batches). <i class="label label-info">read-only</i> |

## List all booking product slots ##

This API helps you to view booking product slots via query arguments. The response holds `records`, sorted by date, and `count`, the number of records before paging.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products/slots</h6>
	</div>
</div>

```shell
curl "https://example.com/wp-json/wc-bookings/v1/products/slots?product_ids=655&min_date=2027-01-11&max_date=2027-01-13&page=1&limit=2"
```

> JSON response example:

```json
{
    "records": [
        {
            "date": "2027-01-11T12:00",
            "duration": 90,
            "available": 1,
            "booked": 0,
            "product_id": 655
        },
        {
            "date": "2027-01-11T14:00",
            "duration": 90,
            "available": 0,
            "booked": 1,
            "product_id": 655
        }
    ],
    "count": 12
}
```

#### Available parameters ####

| Parameter          | Type    | Description |
|--------------------|---------|-------------|
| `product_ids`      | string  | Comma-separated list of product ids to search, 1000 at most. Default is every bookable product. |
| `category_ids`     | string  | Comma-separated list of product category ids, 100 at most. A product must be in one of them. |
| `resource_ids`     | string  | Comma-separated list of resource ids to search, 100 at most. |
| `min_date`         | string  | Set a minimum start date for booking slots retrieval, in the store's local time, for example `2027-01-11` or `2027-01-11T09:00`. Default is today. A product's own minimum bookable date applies when it is later. |
| `max_date`         | string  | Slots must start before this date. Default is tomorrow. A product's own maximum bookable date applies when it is earlier. |
| `get_past_times`   | string  | Use `true` to include times that have passed when slots are generated. |
| `hide_unavailable` | string  | Use `true` to leave out slots with nothing available. |
| `page`             | integer | Page of records to return. Without it, the response holds every record. |
| `limit`            | integer | Records per page when `page` is set. Default is `10`. |

A selection over these limits, or one that would generate too many slots, returns `400` (`woocommerce_bookings_slots_request_too_large`). Select fewer products, shorten the date range or [list slots in batches](#list-slots-in-batches).

## List slots in batches ##

This API returns the slots of a large selection in bounded requests: one response covers up to 24 products and up to `window_days` days. It needs a WooCommerce Bookings version later than 3.20.1.

To read a whole range:

1. Send `min_date` and `max_date`.
2. Repeat the request with the returned `next_offset` and `next_resource_offset` until `next_offset` is `null`.
3. Send the returned `window_end` as `min_date` and both offsets as `0`. Repeat from step 2 until `window_end` equals `max_date`.

The response holds `records`, `count`, `next_offset`, `next_resource_offset` and `window_end`.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products/slots/batch</h6>
	</div>
</div>

#### Available parameters ####

`product_ids`, `category_ids`, `resource_ids`, `get_past_times` and `hide_unavailable` work as in [List all booking product slots](#list-all-booking-product-slots). `page` and `limit` do not apply.

| Parameter         | Type    | Description |
|-------------------|---------|-------------|
| `min_date`        | string  | Start of the range in the store's local time, as `YYYY-MM-DDTHH:MM:SS`. <i class="label label-info">required</i> |
| `max_date`        | string  | End of the range, in the same format and later than `min_date`. <i class="label label-info">required</i> |
| `window_days`     | integer | Days one response covers, counted from 00:00 on the day of `min_date`. From `1` to `7`. Default is `1`. |
| `offset`          | integer | Number of products to skip. Default is `0`. |
| `resource_offset` | integer | Number of resources to skip in the first product. Default is `0`. |

## Check the slots cache ##

This API tells you whether the response of [List all booking product slots](#list-all-booking-product-slots) for one product is cached, and until when. It generates no slots and changes nothing. Send the `min_date`, `max_date`, `get_past_times` and `hide_unavailable` of the slots request exactly: any other value checks a different cache entry.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products/slots/cache</h6>
	</div>
</div>

#### Available parameters ####

| Parameter          | Type    | Description |
|--------------------|---------|-------------|
| `product_id`       | integer | The bookable product. <i class="label label-info">required</i> |
| `resource_id`      | integer | A resource attached to the product. The user must be allowed to edit it. |
| `min_date`         | string  | `YYYY-MM-DD`, `YYYY-MM-DDTHH:MM` or `YYYY-MM-DDTHH:MM:SS`. <i class="label label-info">required</i> |
| `max_date`         | string  | Same formats. Later than `min_date`, by 31 days at most. <i class="label label-info">required</i> |
| `get_past_times`   | string  | `true` or `false`. Default is `false`. |
| `hide_unavailable` | string  | `true` or `false`. Default is `false`. |

`product_ids`, `resource_ids` and `category_ids` are not accepted and return `400`.

#### Response properties ####

| Attribute    | Type    | Description |
|--------------|---------|-------------|
| `timezone`   | string  | The site's time zone. |
| `cached`     | boolean | Whether the slots are in the cache. |
| `expires_at` | string  | When the cache entry expires, as an RFC 3339 date-time in UTC, or `unknown`. |
| `request`    | object  | The `min_date`, `max_date`, `get_past_times` and `hide_unavailable` that were checked. |

## Retrieve the store time zone ##

This API returns the time zone and the clock that slot dates and booking timestamps follow.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products/slots/timezone</h6>
	</div>
</div>

#### Response properties ####

| Attribute       | Type   | Description |
|-----------------|--------|-------------|
| `timezone`      | string | The site's time zone: a name such as `Europe/Paris`, or a UTC offset such as `+05:30`. |
| `slot_timezone` | string | The time zone Bookings uses for slot dates. It is always a name, also when the site uses a UTC offset. |
| `current_time`  | string | The current time as an RFC 3339 date-time with its UTC offset. |
