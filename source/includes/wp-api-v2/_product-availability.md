# Product availability #

Returns a bookable product's free slots between two dates, grouped by month and day, with the number of free places in each slot.

Shoppers can read availability for published booking products that are not password protected, without authentication. Users who can edit the product can also read it in other statuses.

## Retrieve product availability ##

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/products/&lt;id&gt;/availability</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_date` | string | Start of the range, as a date-time such as `2027-01-15T00:00:00`. Must not be before today. <i class="label label-info">required</i> |
| `end_date` | string | End of the range, as a date-time. Must be after `start_date`. <i class="label label-info">required</i> |
| `resource_id` | integer | Resource ID. Required for products whose customers choose a resource, and must be a published resource of the product. Not accepted with automatic assignment. Ignored for products without resources. |
| `timezone_offset` | integer | Customer timezone offset in hours, from `-12` to `12`. Shifts the range, and shifts the returned slot times when the store displays times in the customer's timezone. Default is `0`. |

The range is capped at 366 days from `start_date`, and at the end of the product's maximum booking window.

```shell
curl "https://example.com/wp-json/wc-bookings/v2/products/655/availability?resource_id=656&start_date=2027-01-15T00:00:00&end_date=2027-01-17T00:00:00"
```

> JSON response example:

```json
{
  "product_id": 655,
  "resource_id": 656,
  "start_date": "2027-01-15T00:00:00",
  "end_date": "2027-01-17T00:00:00",
  "timezone_offset": 0,
  "availability": {
    "2027-01": {
      "2027-01-15": {
        "09:00:00": 2,
        "10:00:00": 1,
        "11:00:00": 2
      },
      "2027-01-16": {
        "09:00:00": 2
      }
    }
  }
}
```

### Response properties ###

| Attribute | Type | Description |
|-----------|------|-------------|
| `product_id` | integer | Product ID. |
| `resource_id` | integer | Resource ID used, or `0`. |
| `start_date` | string | `start_date` as sent. |
| `end_date` | string | `end_date` as sent. |
| `timezone_offset` | integer | Timezone offset used. |
| `availability` | object | Free slots keyed by month (`YYYY-MM`), then day (`YYYY-MM-DD`), then slot start time (`HH:MM:SS`, store time), with the number of free places as the value. |

### Errors ###

| Status | Code | Meaning |
|--------|------|---------|
| `400` | `woocommerce_bookings_rest_invalid_product_id` | The product is not a bookable product. |
| `400` | `woocommerce_bookings_rest_invalid_start` | `start_date` is before today. |
| `400` | `woocommerce_bookings_rest_invalid_end` | `end_date` is not after `start_date`. |
| `400` | `woocommerce_bookings_rest_invalid_resource_id` | `resource_id` is missing or invalid, or sent for a product with automatic assignment. |
| `400` | `woocommerce_bookings_rest_invalid_timezone_offset` | `timezone_offset` is outside `-12` to `12`. |
