# Quotes #

The quotes API prices a booking without saving anything. It takes the same input as [Create a booking](#create-a-booking) and runs the same validation, availability check and cost calculation, so a quote returns the same cost and the same errors as a create with the same input, except that it does not check `customer_id`. A quote does not wait for other saves, so it never returns `503 woocommerce_bookings_rest_busy`. Nothing is reserved: a later create can still fail if the time is booked in between.

Requires `manage_woocommerce` and permission to create bookings.

## Get a quote ##

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/quotes</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type | Description |
|-----------|------|-------------|
| `product_id` | integer | Bookable product ID. <i class="label label-info">required</i> |
| `start` | string | Booking start, as an RFC 3339 date-time. Same rules as booking `start`. <i class="label label-info">required</i> |
| `end` | string | Booking end, as an RFC 3339 date-time. Same rules as booking `end`. <i class="label label-info">required</i> |
| `resource_id` | integer | Resource ID. Required for products whose customers choose a resource; not accepted with automatic assignment. |
| `persons` | object | Persons, in the booking [persons](#persons) envelope. In a query string, send it as nested parameters, for example `persons[types][0][id]=41&persons[types][0][count]=2`, or `persons[total]=2`. |
| `customer_id` | integer | WooCommerce Analytics customer ID. Accepted for parity with booking create; does not affect the quote. An unknown ID is not rejected here, but a create returns `400 woocommerce_bookings_rest_invalid_customer_id`. |

Missing or invalid parameters return the same errors as a booking create, for example `400 woocommerce_bookings_rest_invalid_booking` when `start` or `end` is missing, and `409 woocommerce_bookings_rest_unavailable` when the time is not available. With automatic resource assignment, the quote picks the first resource with availability, as a create would.

```shell
curl -G https://example.com/wp-json/wc-bookings/v2/quotes \
	-u consumer_key:consumer_secret \
	--data-urlencode "product_id=655" \
	--data-urlencode "resource_id=656" \
	--data-urlencode "start=2027-01-15T10:00:00-05:00" \
	--data-urlencode "end=2027-01-15T11:00:00-05:00" \
	--data-urlencode "persons[types][0][id]=41" \
	--data-urlencode "persons[types][0][count]=2" \
	--data-urlencode "persons[types][1][id]=42" \
	--data-urlencode "persons[types][1][count]=1"
```

> JSON response example:

```json
{
  "product_id": 655,
  "bookable_name": "Kayak tour",
  "type": "booking",
  "resource_id": 656,
  "start": "2027-01-15T10:00:00-05:00",
  "end": "2027-01-15T11:00:00-05:00",
  "persons": {
    "total": 3,
    "types": [
      { "id": 41, "count": 2 },
      { "id": 42, "count": 1 }
    ]
  },
  "cost": "90.00",
  "currency": "USD"
}
```

### Quote properties ###

| Attribute | Type | Description |
|-----------|------|-------------|
| `product_id` | integer | Bookable product ID. <i class="label label-info">read-only</i> |
| `bookable_name` | string | Product name. <i class="label label-info">read-only</i> |
| `type` | string | Product type. <i class="label label-info">read-only</i> |
| `resource_id` | integer | The requested resource, the one automatic assignment picked, or `0` when the product has no resources. <i class="label label-info">read-only</i> |
| `start` | string (date-time) | Quoted start, with the store offset. Day and month products return the stored whole-day form. <i class="label label-info">read-only</i> |
| `end` | string (date-time) | Quoted end, with the store offset. <i class="label label-info">read-only</i> |
| `persons` | object, null | Quoted persons in the booking `persons` response shape, or `null` when none were sent. <i class="label label-info">read-only</i> |
| `cost` | string | Cost as a decimal string: the same value a booking created with the same input stores. Includes tax on stores that enter prices including tax. <i class="label label-info">read-only</i> |
| `currency` | string | ISO 4217 code of the store currency. <i class="label label-info">read-only</i> |
