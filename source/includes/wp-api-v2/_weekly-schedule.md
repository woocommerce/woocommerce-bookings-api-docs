# Weekly schedule #

The store's weekly opening hours, used by products that follow the store availability. Each day is identified by `id` `1` (Monday) to `7` (Sunday) and lists its open `time_slots`. A day with no time slots is closed all day.

Requires `manage_woocommerce`.

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/wp-json/wc-bookings/v2/weekly-schedule` | List all seven days. |
| `GET` | `/wp-json/wc-bookings/v2/weekly-schedule/<day>` | Retrieve one day (`1` to `7`). |
| `PUT`, `PATCH` | `/wp-json/wc-bookings/v2/weekly-schedule/<day>` | Replace one day's time slots. |

### Schedule day properties ###

| Attribute | Type | Description |
|-----------|------|-------------|
| `id` | integer | Day of the week: `1` (Monday) to `7` (Sunday). <i class="label label-info">read-only</i> |
| `time_slots` | array | Open time slots for the day. |
| `time_slots[].start` | string | Start time in `HH:MM` format, store time. |
| `time_slots[].end` | string | End time in `HH:MM` format, store time. |

## List the weekly schedule ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/weekly-schedule</h6>
	</div>
</div>

```shell
curl https://example.com/wp-json/wc-bookings/v2/weekly-schedule \
	-u consumer_key:consumer_secret
```

> JSON response example:

```json
[
  { "id": 1, "time_slots": [ { "start": "09:00", "end": "12:00" }, { "start": "13:00", "end": "17:00" } ] },
  { "id": 2, "time_slots": [ { "start": "09:00", "end": "17:00" } ] },
  { "id": 3, "time_slots": [ { "start": "09:00", "end": "17:00" } ] },
  { "id": 4, "time_slots": [ { "start": "09:00", "end": "17:00" } ] },
  { "id": 5, "time_slots": [ { "start": "09:00", "end": "15:00" } ] },
  { "id": 6, "time_slots": [] },
  { "id": 7, "time_slots": [] }
]
```

## Retrieve a day ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/weekly-schedule/&lt;day&gt;</h6>
	</div>
</div>

```shell
curl https://example.com/wp-json/wc-bookings/v2/weekly-schedule/1 \
	-u consumer_key:consumer_secret
```

> JSON response example:

```json
{
  "id": 1,
  "time_slots": [
    { "start": "09:00", "end": "12:00" },
    { "start": "13:00", "end": "17:00" }
  ]
}
```

## Update a day ##

Replaces all time slots of one day. Send an empty `time_slots` array to close the day. Time slots must use `HH:MM`, start before they end, and not overlap.

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-put">PUT</i>
		<h6>/wp-json/wc-bookings/v2/weekly-schedule/&lt;day&gt;</h6>
	</div>
</div>

```shell
curl -X PUT https://example.com/wp-json/wc-bookings/v2/weekly-schedule/6 \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "time_slots": [
    { "start": "10:00", "end": "14:00" }
  ]
}'
```

> JSON response example:

```json
{
  "id": 6,
  "time_slots": [
    { "start": "10:00", "end": "14:00" }
  ]
}
```

Validation errors return `400` with one of these codes: `invalid_time_slots`, `missing_time_fields`, `invalid_start_time`, `invalid_end_time`, `invalid_time_range` or `overlapping_time_slots`.
