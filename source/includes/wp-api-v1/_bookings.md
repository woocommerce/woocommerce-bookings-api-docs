# Bookings #

The Bookings API allows you to create, read, update, and delete individual bookings as well as list multiple bookings.

<aside class="warning">
	Writes are incomplete in v1. Create and update set only <code>resource_id</code> and <code>meta_data</code>, so a created booking has the status <code>unpaid</code> and no product, dates or cost.
</aside>

## Booking properties ##

| Attribute                  | Type    | Description |
|----------------------------|---------|-------------|
| `id`                       | integer | Unique identifier for the resource. <i class="label label-info">read-only</i> |
| `all_day`                  | boolean | A boolean describing if the booking is for an entire day. <i class="label label-info">read-only</i> |
| `cost`                     | string  | Total booking cost, as a decimal number. <i class="label label-info">read-only</i> |
| `customer_id`              | integer | ID of customer that purchased the booking. <i class="label label-info">read-only</i> |
| `date_created`             | integer | Timestamp of the time the booking was created. <i class="label label-info">read-only</i> |
| `date_modified`            | integer | Timestamp of the time the booking was last updated. <i class="label label-info">read-only</i> |
| `end`                      | integer | Timestamp of the end time of the booking. For an all-day booking, 23:59:59 on the last day. <i class="label label-info">read-only</i> |
| `google_calendar_event_id` | string  | A unique ID of a synced booking event to Google Calendar. <i class="label label-info">read-only</i> |
| `order_id`                 | integer | The order ID linked to the booking. <i class="label label-info">read-only</i> |
| `order_item_id`            | integer | The unique order line item ID of the booking. <i class="label label-info">read-only</i> |
| `parent_id`                | integer | The unique item ID of the parent post. <i class="label label-info">read-only</i> |
| `person_counts`            | array   | The number of persons by person type within the booking: keyed by person type ID, or a single count when the product has no person types. <i class="label label-info">read-only</i> |
| `product_id`               | integer | The unique product ID linked to the booking. <i class="label label-info">read-only</i> |
| `resource_id`              | integer | The unique resource ID linked to the booking. |
| `start`                    | integer | Timestamp of the start time of the booking. For an all-day booking, midnight on the first day. <i class="label label-info">read-only</i> |
| `status`                   | string  | The current status of the booking, for example `unpaid`, `pending-confirmation`, `confirmed`, `paid`, `complete` or `cancelled`. <i class="label label-info">read-only</i> |
| `local_timezone`           | string  | The local timezone used when the booking was purchased. <i class="label label-info">read-only</i> |
| `meta_data`                | array   | Booking meta to save, as objects with `key`, `value` and, to change an existing entry, `id`. <i class="label label-info">write-only</i> |

Timestamps are Unix timestamps of the store's local time, read as if it were UTC. A booking that starts at 18:00 store time on 3 May 2020 has the `start` `1588528800`, which is `2020-05-03T18:00:00Z`, whatever the store's time zone.

## List all bookings ##

This API lets you retrieve and view all bookings made on the site. Bookings in the cart (`in-cart`, `was-in-cart`) and in the trash are left out.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/bookings</h6>
	</div>
</div>

#### Available parameters ####

| Parameter         | Type    | Description |
|-------------------|---------|-------------|
| `context`         | string  | Scope under which the request is made. Options: `view` and `edit`. Default is `view`. |
| `page`            | integer | Current page of the collection. Default is `1`. |
| `per_page`        | integer | Maximum number of items to be returned in result set, up to `100`. Default is `10`. |
| `offset`          | integer | Offset the result set by a specific number of items. |
| `search`          | string  | Limit results to those matching a string. |
| `after`           | string  | Limit response to bookings created after a given ISO8601 compliant date. |
| `before`          | string  | Limit response to bookings created before a given ISO8601 compliant date. |
| `modified_after`  | string  | Limit response to bookings modified after a given ISO8601 compliant date. |
| `modified_before` | string  | Limit response to bookings modified before a given ISO8601 compliant date. |
| `dates_are_gmt`   | boolean | Whether the four date parameters above are in GMT. Default is `false`. |
| `exclude`         | array   | Ensure result set excludes specific IDs. |
| `include`         | array   | Limit result set to specific IDs. |
| `order`           | string  | Order sort attribute ascending or descending. Options: `asc` and `desc`. Default is `desc`. |
| `orderby`         | string  | Sort collection by object attribute. Options: `date`, `id`, `include`, `title`, `slug` and `modified`. Default is `date`. |

## Retrieve a booking ##

This API helps you to view an existing booking.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/bookings/&lt;id&gt;</h6>
	</div>
</div>

> Example of viewing a specific booking:

```shell
curl https://example.com/wp-json/wc-bookings/v1/bookings/678 \
	-u consumer_key:consumer_secret
```

> JSON response example:

```json
{
    "id": 678,
    "all_day": false,
    "cost": "200",
    "customer_id": 1,
    "date_created": 1587634157,
    "date_modified": 1587634168,
    "end": 1588534200,
    "google_calendar_event_id": "0",
    "order_id": 679,
    "order_item_id": 573,
    "parent_id": 0,
    "person_counts": [
        1
    ],
    "product_id": 655,
    "resource_id": 656,
    "start": 1588528800,
    "status": "paid",
    "local_timezone": "Europe/Berlin",
    "_links": {
        "self": [
            {
                "href": "https://example.com/wp-json/wc-bookings/v1/bookings/678"
            }
        ],
        "collection": [
            {
                "href": "https://example.com/wp-json/wc-bookings/v1/bookings"
            }
        ]
    }
}
```

## Create a booking ##

This API creates an empty booking: see the warning at the top of this section. It returns the new booking with the status `201`.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v1/bookings</h6>
	</div>
</div>

## Update a booking ##

This API lets you change the `resource_id` of a booking or save `meta_data` on it.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-put">PUT</i>
		<h6>/wp-json/wc-bookings/v1/bookings/&lt;id&gt;</h6>
	</div>
</div>

## Delete a booking ##

This API helps you to delete an existing booking. It returns the booking as it was before the delete.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-delete">DELETE</i>
		<h6>/wp-json/wc-bookings/v1/bookings/&lt;id&gt;</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type    | Description |
|-----------|---------|-------------|
| `force`   | boolean | Use `true` to permanently delete the booking. Default is `false`, which moves it to the trash. |

## Batch update bookings ##

This API helps you to create, update and delete several bookings in one [batch request](#batch-requests).

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v1/bookings/batch</h6>
	</div>
</div>
