# Date overrides #

Store-wide opening hours for specific dates, replacing the [weekly schedule](#weekly-schedule) on those dates. Each override is identified by its date (`YYYY-MM-DD`) and lists its open `time_slots`. An override with no time slots closes the store all day.

Requires `manage_woocommerce`.

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/wp-json/wc-bookings/v2/date-overrides` | List date overrides. |
| `POST` | `/wp-json/wc-bookings/v2/date-overrides` | Create or replace a date override. |
| `GET` | `/wp-json/wc-bookings/v2/date-overrides/<date>` | Retrieve one date. |
| `PUT`, `PATCH` | `/wp-json/wc-bookings/v2/date-overrides/<date>` | Replace one date's time slots, creating the override if needed. |
| `DELETE` | `/wp-json/wc-bookings/v2/date-overrides/<date>` | Remove a date override. |

### Date override properties ###

| Attribute | Type | Description |
|-----------|------|-------------|
| `id` | string | Date in `YYYY-MM-DD` format. |
| `time_slots` | array | Open time slots on that date. Empty when the store is closed all day. |
| `time_slots[].start` | string | Start time in `HH:MM` format, store time. |
| `time_slots[].end` | string | End time in `HH:MM` format, store time. |

Time slots follow the same rules and errors as the [weekly schedule](#update-a-day).

## List date overrides ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/date-overrides</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | integer | Current page of the collection. Default is `1`. |
| `per_page` | integer | Maximum number of items per page, up to `100`. Default is `10`. |

```shell
curl https://example.com/wp-json/wc-bookings/v2/date-overrides \
	-u consumer_key:consumer_secret
```

> JSON response example:

```json
[
  { "id": "2027-01-01", "time_slots": [] },
  { "id": "2027-01-06", "time_slots": [ { "start": "10:00", "end": "14:00" } ] }
]
```

## Create a date override ##

Creates the override for a date, replacing any existing override for that date. The response is `201 Created`. Both `id` and `time_slots` are required (`400 missing_date` or `400 missing_time_slots`).

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v2/date-overrides</h6>
	</div>
</div>

```shell
curl -X POST https://example.com/wp-json/wc-bookings/v2/date-overrides \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "id": "2027-01-06",
  "time_slots": [
    { "start": "10:00", "end": "14:00" }
  ]
}'
```

> JSON response example:

```json
{
  "id": "2027-01-06",
  "time_slots": [
    { "start": "10:00", "end": "14:00" }
  ]
}
```

## Retrieve a date override ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/date-overrides/&lt;date&gt;</h6>
	</div>
</div>

```shell
curl https://example.com/wp-json/wc-bookings/v2/date-overrides/2027-01-06 \
	-u consumer_key:consumer_secret
```

The response has the same shape as the create response. A date without an override, or one closed all day, returns an empty `time_slots` array.

## Update a date override ##

Replaces the time slots of a date. If the date has no override yet, it is created and the response is `201 Created`.

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-put">PUT</i>
		<h6>/wp-json/wc-bookings/v2/date-overrides/&lt;date&gt;</h6>
	</div>
</div>

```shell
curl -X PUT https://example.com/wp-json/wc-bookings/v2/date-overrides/2027-01-06 \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{ "time_slots": [] }'
```

> JSON response example:

```json
{
  "id": "2027-01-06",
  "time_slots": []
}
```

## Delete a date override ##

Removes the override, so the date follows the weekly schedule again. Returns `404 date_not_found` when the date has no override.

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-delete">DELETE</i>
		<h6>/wp-json/wc-bookings/v2/date-overrides/&lt;date&gt;</h6>
	</div>
</div>

```shell
curl -X DELETE https://example.com/wp-json/wc-bookings/v2/date-overrides/2027-01-06 \
	-u consumer_key:consumer_secret
```

> JSON response example:

```json
{
  "deleted": true,
  "previous": {
    "id": "2027-01-06",
    "time_slots": [
      { "start": "10:00", "end": "14:00" }
    ]
  }
}
```
