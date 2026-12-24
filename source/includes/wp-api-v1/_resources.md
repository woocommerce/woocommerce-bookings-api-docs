# Resources #

The resources API allows you to create, view, update, and delete individual Bookings resources as well as list all of them.

## Resource properties ##

| Attribute      | Type    | Description |
|----------------|---------|-------------|
| `id`           | integer | Unique identifier for the resource. <i class="label label-info">read-only</i> |
| `availability` | array   | Array of availability rules. Writing it replaces every rule; an empty array removes them. See [availability properties](#resource-availability-properties). |
| `base_cost`    | number  | The base cost of the resource. <i class="label label-info">read-only</i> |
| `block_cost`   | number  | The block cost of the resource. <i class="label label-info">read-only</i> |
| `name`         | string  | The given name for the resource. <i class="label label-info">required on create</i> |
| `parent_id`    | integer | The ID of the parent bookable product. <i class="label label-info">read-only</i> |
| `qty`          | integer | The available quantity of resource, `0` or more. Default is `1`. |
| `sort_order`   | integer | Determines the sort order. |

`base_cost`, `block_cost` and `parent_id` belong to a resource within one product. This API reads a resource on its own, so all three are `0`. The costs a product adds for each resource are in the product's `resource_base_costs` and `resource_block_costs`.

### Resource availability properties ###

| Attribute   | Type              | Description |
|-------------|-------------------|-------------|
| `type`      | string            | Type of availability rule. <i class="label label-info">required</i> |
| `bookable`  | string            | Whether the rule makes its range bookable: `yes` or `no`. <i class="label label-info">required</i> |
| `priority`  | integer           | Priority value of availability rule. A lower number overrides a higher one. Default is `10`. |
| `from`      | string or integer | Start of the range. Returned as a string. <i class="label label-info">required</i> |
| `to`        | string or integer | End of the range, inclusive. Returned as a string. <i class="label label-info">required</i> |
| `from_date` | string            | First day, as `YYYY-MM-DD`. Only for `time:range` and `custom:daterange`, where it is required. |
| `to_date`   | string            | Last day, as `YYYY-MM-DD`. Only for `time:range` and `custom:daterange`, where it is required. |

A rule accepts no other keys. `type` sets the format of `from` and `to`:

| `type`                         | Range                      | `from` and `to` |
|--------------------------------|----------------------------|-----------------|
| `custom`                       | Dates                      | `YYYY-MM-DD` |
| `months`                       | Months                     | `1` (January) to `12` |
| `weeks`                        | Weeks of the year          | `1` to `53` |
| `days`                         | Days of the week           | `1` (Monday) to `7` (Sunday) |
| `time`                         | Hours on every day         | `HH:MM` |
| `time:1` to `time:7`           | Hours on one day of the week, `time:1` being Monday | `HH:MM` |
| `time:range`                   | The same hours on every day from `from_date` to `to_date` | `HH:MM` |
| `custom:daterange`             | One span, from `from` on `from_date` to `to` on `to_date` | `HH:MM` |

In a time, `00:00` as `to` means the end of the day.

## List all resources ##

This API helps you to list all the resources that have been created. It takes the parameters of [List all bookings](#list-all-bookings).

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/resources</h6>
	</div>
</div>

## Retrieve a resource ##

This API lets you retrieve and view a specific resource by ID.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/resources/&lt;id&gt;</h6>
	</div>
</div>

## Create a resource ##

This API helps you to create a new resource. It returns the resource with the status `201`.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v1/resources</h6>
	</div>
</div>

> Example of creating a resource:

```shell
curl -X POST https://example.com/wp-json/wc-bookings/v1/resources \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "name": "Meeting room",
  "qty": 3,
  "sort_order": 2,
  "availability": [
    { "type": "days", "from": 1, "to": 5, "bookable": "yes", "priority": 10 },
    { "type": "time", "from": "09:00", "to": "17:00", "bookable": "yes", "priority": 10 }
  ]
}'
```

> JSON response example:

```json
{
    "id": 99,
    "availability": [
        {
            "type": "days",
            "from": "1",
            "to": "5",
            "bookable": "yes",
            "priority": 10
        },
        {
            "type": "time",
            "from": "09:00",
            "to": "17:00",
            "bookable": "yes",
            "priority": 10
        }
    ],
    "base_cost": 0,
    "block_cost": 0,
    "name": "Meeting room",
    "parent_id": 0,
    "qty": 3,
    "sort_order": 2,
    "_links": {
        "self": [
            {
                "href": "https://example.com/wp-json/wc-bookings/v1/resources/99"
            }
        ],
        "collection": [
            {
                "href": "https://example.com/wp-json/wc-bookings/v1/resources"
            }
        ]
    }
}
```

## Update a resource ##

This API lets you make changes to a resource. Properties you leave out keep their values.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-put">PUT</i>
		<h6>/wp-json/wc-bookings/v1/resources/&lt;id&gt;</h6>
	</div>
</div>

## Delete a resource ##

This API helps you to delete a resource. Resources have no trash: a request without `force=true` returns `501`. A resource with a booking that is unpaid, pending confirmation, confirmed, paid, complete or in a cart cannot be deleted and returns `409` (`woocommerce_rest_resource_has_bookings`).

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-delete">DELETE</i>
		<h6>/wp-json/wc-bookings/v1/resources/&lt;id&gt;</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type    | Description |
|-----------|---------|-------------|
| `force`   | boolean | Must be `true`. |

## Batch update resources ##

This API helps you to create, update and delete several resources in one [batch request](#batch-requests).

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v1/resources/batch</h6>
	</div>
</div>
