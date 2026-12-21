# Google Calendar #

Read and manage the store's Google Calendar connection and the calendar bookings sync to. Requires `manage_options`.

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/wp-json/wc-bookings/v2/google-calendar/connection` | Read the connection status. |
| `DELETE` | `/wp-json/wc-bookings/v2/google-calendar/connection` | Disconnect Google Calendar. |
| `GET` | `/wp-json/wc-bookings/v2/google-calendar/calendars` | List the account's writable calendars. |
| `GET` | `/wp-json/wc-bookings/v2/google-calendar/settings` | Read the selected calendar. |
| `PUT`, `PATCH`, `POST` | `/wp-json/wc-bookings/v2/google-calendar/settings` | Select a calendar. |

## Connection ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/google-calendar/connection</h6>
	</div>
</div>

To connect or renew consent, open `connect_url` in a browser, then read the connection again to check `connected`.

```shell
curl https://example.com/wp-json/wc-bookings/v2/google-calendar/connection \
	-u consumer_key:consumer_secret
```

> JSON response example:

```json
{
  "connected": true,
  "connect_url": "https://example.com/connect-url-for-google-consent"
}
```

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-delete">DELETE</i>
		<h6>/wp-json/wc-bookings/v2/google-calendar/connection</h6>
	</div>
</div>

Disconnects the store. A failure returns `500 rest_google_calendar_disconnect_failed` and can be retried.

> JSON response example:

```json
{
  "success": true,
  "connected": false,
  "message": "Successfully disconnected from Google Calendar."
}
```

## Calendars ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/google-calendar/calendars</h6>
	</div>
</div>

Lists the calendars the connected account can write to. An empty list means no writable calendars were found.

```shell
curl https://example.com/wp-json/wc-bookings/v2/google-calendar/calendars \
	-u consumer_key:consumer_secret
```

> JSON response example:

```json
{
  "calendars": [
    { "id": "jane@example.com", "name": "Jane Doe", "primary": true },
    { "id": "bookings@group.calendar.example.com", "name": "Bookings", "primary": false }
  ]
}
```

| Status | Code | Meaning |
|--------|------|---------|
| `400` | `rest_google_calendar_not_connected` | Google Calendar is not connected. |
| `400` | `rest_google_calendar_authorization_failed` | Google rejected authorization. Read the connection again, and reconnect if needed. |
| `502` | `rest_google_calendar_list_failed` | Google Calendar could not be reached. |

## Settings ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/google-calendar/settings</h6>
	</div>
</div>

> JSON response example:

```json
{
  "calendar_id": "bookings@group.calendar.example.com"
}
```

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-put">PUT</i>
		<h6>/wp-json/wc-bookings/v2/google-calendar/settings</h6>
	</div>
</div>

| Parameter | Type | Description |
|-----------|------|-------------|
| `calendar_id` | string | ID of the calendar to sync bookings to, from the calendars list. <i class="label label-info">required</i> |

```shell
curl -X PUT https://example.com/wp-json/wc-bookings/v2/google-calendar/settings \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{ "calendar_id": "bookings@group.calendar.example.com" }'
```

> JSON response example:

```json
{
  "success": true,
  "calendar_id": "bookings@group.calendar.example.com",
  "message": "Settings saved successfully."
}
```

A failure returns `500 rest_google_calendar_settings_update_failed`.
