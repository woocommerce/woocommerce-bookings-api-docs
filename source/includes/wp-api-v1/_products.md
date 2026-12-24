# Bookable products #

The products API allows you to create, read, update, and delete individual bookable products as well as list all bookable products. Its operations and its product object are those of the WooCommerce REST API [products](https://woocommerce.github.io/woocommerce-rest-api-docs/#products), limited to the `booking` product type. This section covers what Bookings adds or changes.

Lists and single reads are public, within limits:

* A list returns the products that are published, not hidden from the catalog and not password-protected, plus the products the user may edit.
* A single product can be read when its status is public and it has no password, or when the user may edit it.
* A user who may not edit a product receives only `id`, `name`, `permalink`, `price_html`, `images`, `duration`, `duration_unit`, `duration_type`, `has_persons`, `has_resources`, `has_restricted_days`, `restricted_days`, `min_duration` and `max_duration`.

## Bookable product properties ##

A bookable product has the WooCommerce [product properties](https://woocommerce.github.io/woocommerce-rest-api-docs/#product-properties) and the ones below.

| Attribute                    | Type    | Description |
|------------------------------|---------|-------------|
| `apply_adjacent_buffer`      | boolean | Use adjacent buffering for calculating availability. |
| `availability`               | array   | List of custom availability rules. See [availability properties](#bookable-product-availability-properties). |
| `block_cost`                 | number  | Block cost of the bookable product. |
| `buffer_period`              | integer | Buffer to apply between bookings, in the product's duration unit. |
| `calendar_display_mode`      | string  | Calendar display mode on the product page. Options: `always_visible`, `date_dropdown` and an empty string. |
| `cancel_limit_unit`          | string  | The unit type for the cancellation limit. Options: `month`, `day`, `hour` and `minute`. |
| `cancel_limit`               | integer | The length of the cancellation limit. |
| `check_start_block_only`     | boolean | Check availability only from the starting block. |
| `cost`                       | number  | The base cost of the bookable product. |
| `default_date_availability`  | string  | `available` or an empty string: every date is bookable unless a rule blocks it. `non-available`: no date is bookable unless a rule opens it. |
| `display_cost`               | string  | String override for the booking display cost. |
| `duration_type`              | string  | The product's block duration. Options: `fixed` and `customer`. |
| `duration_unit`              | string  | The product's block duration unit type. Options: `month`, `day`, `hour` and `minute`. |
| `duration`                   | integer | The value of the block duration unit. |
| `enable_range_picker`        | boolean | Enable date range selection on product pages. |
| `first_block_time`           | string  | Set a beginning time in which availability is calculated, as `HH:MM`. |
| `has_person_cost_multiplier` | boolean | Multiply booking costs by number of persons. |
| `has_person_qty_multiplier`  | boolean | Treat each person as a booking. |
| `has_person_types`           | boolean | Enable person types for the product. |
| `has_persons`                | boolean | Enable persons for the product. |
| `has_resources`              | boolean | Enable resources for the product. |
| `has_restricted_days`        | boolean | Limit the days of the week a booking can start on to `restricted_days`. Returned as `"1"` or an empty string. |
| `has_shared_resource_qty`    | boolean | Share `qty` between all resources of the product. |
| `max_date`                   | object  | `max_date_value` and `max_date_unit`, as `value` and `unit`. Left out of the response to a write and of `context=edit`. <i class="label label-info">read-only</i> |
| `max_date_value`             | integer | How far into the future a booking can start, in `max_date_unit`. |
| `max_date_unit`              | string  | Options: `month`, `week`, `day`, `hour` and `minute`. |
| `max_duration`               | integer | Maximum number of blocks per booking. |
| `max_persons`                | integer | Maximum number of persons per booking. |
| `min_date`                   | object  | `min_date_value` and `min_date_unit`, as `value` and `unit`. Left out of the response to a write and of `context=edit`. <i class="label label-info">read-only</i> |
| `min_date_value`             | integer | How far into the future a booking must start at least, in `min_date_unit`. |
| `min_date_unit`              | string  | Options: `month`, `week`, `day`, `hour` and `minute`. |
| `min_duration`               | integer | Minimum number of blocks per booking. |
| `min_persons`                | integer | Minimum number of persons per booking. |
| `person_types`               | object  | The person types attached to product, linked by ID. The values are empty objects. <i class="label label-info">read-only</i> |
| `pricing`                    | array   | List of custom cost rules. See [pricing properties](#bookable-product-pricing-properties). |
| `qty`                        | integer | Maximum bookings per block. |
| `requires_confirmation`      | boolean | Require admin confirmation for bookings of this product. |
| `resource_label`             | string  | Label shown on product page for resource selection. <i class="label label-info">read-only</i> |
| `resource_base_costs`        | object  | The base cost per resource attached to product, linked by ID. <i class="label label-info">read-only</i> |
| `resource_block_costs`       | object  | The block cost per resource attached to product, linked by ID. <i class="label label-info">read-only</i> |
| `resource_ids`               | array   | The IDs of the resources attached to product. To change them, write `booking_resources`. <i class="label label-info">read-only</i> |
| `resources_assignment`       | string  | How resources are chosen, either `automatic` or `customer`. <i class="label label-info">read-only</i> |
| `restricted_days`            | array   | The days of the week a booking can start on, as numbers from `0` (Sunday) to `6`. Applies when `has_restricted_days` is true. Days saved in the admin are returned as an object of strings. The value is an empty string when no days are saved. |
| `can_be_cancelled`           | boolean | Allow customer cancellation of bookings. |
| `show_daily_capacity`        | boolean | Show how many spots remain on dates for day-based bookings. |
| `user_can_cancel`            | boolean | The stored value behind `can_be_cancelled`. <i class="label label-info">read-only</i> |

Bookings also adds the fields below to every product in the WooCommerce REST API, including `wc/v3/products`. They are `null` on a product that is not bookable.

| Attribute               | Type    | Description |
|-------------------------|---------|-------------|
| `booking_location`      | string  | Booking location. |
| `booking_location_type` | string  | Booking location type. Options: `in-person` and `online`. An empty string until it is set. |
| `booking_duration`      | integer | The same value as `duration`. |
| `booking_duration_unit` | string  | The same value as `duration_unit`. |
| `booking_buffer`        | integer | The same value as `buffer_period`. |
| `booking_cost`          | number  | The same value as `cost`. |
| `booking_resources`     | array   | The IDs of the resources attached to product. Writing it replaces the list and sets `has_resources`. An ID that is not a resource returns `400` (`woocommerce_rest_invalid_booking_resources`). |

### Bookable product availability properties ###

Rules have the `type`, `from`, `to`, `from_date`, `to_date`, `bookable` and `priority` of [resource availability rules](#resource-availability-properties), with `from` and `to` as strings, and one more property. This API does not check the format of a product's rules.

| Attribute  | Type    | Description |
|------------|---------|-------------|
| `capacity` | integer | Maximum bookings per block starting in this range, `1` or more. Needs a WooCommerce Bookings version later than 3.20.1. |

### Bookable product pricing properties ###

| Attribute       | Type    | Description |
|-----------------|---------|-------------|
| `type`          | string  | The custom pricing rule type: an availability rule `type`, `persons` (person count) or `blocks` (block count). |
| `from`          | string  | Minimum value to apply cost rule. |
| `to`            | string  | Maximum value to apply cost rule. |
| `from_date`     | string  | First day, when `from` is a time. |
| `to_date`       | string  | Last day, when `to` is a time. |
| `modifier`      | string  | Modifier type for calculating block cost. Options: `plus`, `minus`, `times`, `divide` and `equals`. An empty string and `+` mean `plus`. |
| `cost`          | number  | Custom block cost. |
| `base_modifier` | string  | Modifier type for calculating base cost. Same options as `modifier`. |
| `base_cost`     | number  | Custom base cost. |
| `priority`      | integer | Priority of the rule. |

Rules saved in the admin return `cost` and `base_cost` as strings.

## List all bookable products ##

This API helps you to view all the bookable products.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products</h6>
	</div>
</div>

#### Available parameters ####

The WooCommerce [product list parameters](https://woocommerce.github.io/woocommerce-rest-api-docs/#list-all-products) apply, with these changes and additions:

| Parameter                      | Type   | Description |
|--------------------------------|--------|-------------|
| `status`                       | string | Limit result set to products assigned a specific status. Options: `any`, `future`, `trash`, `draft`, `pending`, `private` and `publish`. Default is `publish`. A user who may not edit products gets `401` or `403` for any other status; `any` then returns published products. |
| `type`                         | string | `booking`, the default and the only option. |
| `resource`                     | array  | Limit result set to products attached to any of these resource IDs. |
| `booking_resource_ids`         | array  | Limit result set to products attached to any of these resource IDs. Also works on `wc/v3/products`. |
| `exclude_booking_resource_ids` | array  | Exclude products attached to any of these resource IDs. Also works on `wc/v3/products`. |

## Retrieve a bookable product ##

This API lets you retrieve and view a specific bookable product by ID.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products/&lt;id&gt;</h6>
	</div>
</div>

## Create a bookable product ##

This API helps you to create a new bookable product. Leave `type` out, or send `booking`.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v1/products</h6>
	</div>
</div>

## Update a bookable product ##

This API lets you make changes to a bookable product.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-put">PUT</i>
		<h6>/wp-json/wc-bookings/v1/products/&lt;id&gt;</h6>
	</div>
</div>

> Example of updating a bookable product:

```shell
curl -X PUT https://example.com/wp-json/wc-bookings/v1/products/655 \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "requires_confirmation": true,
  "has_restricted_days": true,
  "restricted_days": [1, 2, 3, 4, 5],
  "booking_resources": [656, 657]
}'
```

> JSON response example, without the WooCommerce product properties:

```json
{
    "id": 655,
    "name": "Fitness Photo Shoot",
    "type": "booking",
    "status": "publish",
    "apply_adjacent_buffer": false,
    "availability": [],
    "block_cost": 0,
    "buffer_period": 30,
    "calendar_display_mode": "always_visible",
    "cancel_limit_unit": "month",
    "cancel_limit": 1,
    "check_start_block_only": false,
    "cost": 200,
    "default_date_availability": "available",
    "display_cost": "",
    "duration_type": "fixed",
    "duration_unit": "minute",
    "duration": 90,
    "enable_range_picker": false,
    "first_block_time": "",
    "has_person_cost_multiplier": false,
    "has_person_qty_multiplier": false,
    "has_person_types": false,
    "has_persons": true,
    "has_resources": true,
    "has_restricted_days": "1",
    "has_shared_resource_qty": false,
    "max_date_value": 6,
    "max_date_unit": "month",
    "max_duration": 1,
    "max_persons": 2,
    "min_date_value": 0,
    "min_date_unit": "month",
    "min_duration": 1,
    "min_persons": 1,
    "person_types": [],
    "pricing": [
        {
            "type": "persons",
            "cost": "",
            "modifier": "",
            "base_cost": "60",
            "base_modifier": "",
            "from": "2",
            "to": "2"
        }
    ],
    "qty": 1,
    "requires_confirmation": true,
    "resource_label": "Shoot Location",
    "resource_base_costs": {
        "656": "",
        "657": "50"
    },
    "resource_block_costs": {
        "656": "",
        "657": ""
    },
    "resource_ids": [
        656,
        657
    ],
    "resources_assignment": "customer",
    "restricted_days": [
        1,
        2,
        3,
        4,
        5
    ],
    "can_be_cancelled": false,
    "show_daily_capacity": false,
    "user_can_cancel": false,
    "booking_location": "Studio 2",
    "booking_location_type": "in-person",
    "booking_duration": 90,
    "booking_duration_unit": "minute",
    "booking_buffer": 30,
    "booking_cost": 200,
    "booking_resources": [
        656,
        657
    ]
}
```

## Delete a bookable product ##

This API helps you delete a bookable product.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-delete">DELETE</i>
		<h6>/wp-json/wc-bookings/v1/products/&lt;id&gt;</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type    | Description |
|-----------|---------|-------------|
| `force`   | boolean | Use `true` to permanently delete the product. Default is `false`, which moves it to the trash. |

## Batch update bookable products ##

This API helps you to create, update and delete several bookable products in one [batch request](#batch-requests).

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v1/products/batch</h6>
	</div>
</div>

## List related products ##

This API returns the IDs of the products WooCommerce relates to a bookable product, as `{ "related_ids": [ … ] }`. Access is that of [Retrieve a bookable product](#retrieve-a-bookable-product).

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products/&lt;id&gt;/related</h6>
	</div>
</div>

## List suggested products ##

This API returns the products WooCommerce suggests for a set of categories and tags. WooCommerce supplies it unchanged, with two effects:

* A product is returned only to a user with the `read_private_products` capability, so a request without authentication gets an empty list.
* A suggestion that is not a bookable product makes the whole request return `400`. Send `type=booking` to keep to bookable products.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products/suggested-products</h6>
	</div>
</div>

#### Available parameters ####

| Parameter    | Type    | Description |
|--------------|---------|-------------|
| `categories` | array   | Limit result set to specific product category IDs. |
| `tags`       | array   | Limit result set to specific product tag IDs. |
| `exclude`    | array   | Ensure result set excludes specific IDs. |
| `limit`      | integer | Maximum number of suggested products. Default is `5`. |

## Duplicate a bookable product ##

This API creates a copy of a bookable product. The copy is a draft named after the original with ` (Copy)` added. Properties sent in the body, as for an update, are set on the copy. The response is the copy's stored data, whose keys differ from the product object: for example `category_ids` instead of `categories`.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v1/products/&lt;id&gt;/duplicate</h6>
	</div>
</div>
