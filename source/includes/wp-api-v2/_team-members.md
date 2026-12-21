# Team members #

Team members are people who can be booked as a product's resource, with their own contact details, product assignments and availability.

Access follows WooCommerce's team member post type capabilities. Readers without edit access to a team member receive only its public fields: `id`, `status`, `name`, `image_url` and `description`. Changing `product_booking_ids` also requires edit access to every product added or removed.

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/wp-json/wc-bookings/v2/resources/team-members` | List team members. |
| `POST` | `/wp-json/wc-bookings/v2/resources/team-members` | Create a team member. |
| `GET` | `/wp-json/wc-bookings/v2/resources/team-members/<id>` | Retrieve a team member. |
| `PUT`, `PATCH` | `/wp-json/wc-bookings/v2/resources/team-members/<id>` | Update a team member. |
| `DELETE` | `/wp-json/wc-bookings/v2/resources/team-members/<id>` | Trash a team member, or delete it permanently with `force=true`. |
| `POST`, `PUT`, `PATCH` | `/wp-json/wc-bookings/v2/resources/team-members/batch` | Batch create, update and delete team members. |

### Team member properties ###

| Attribute | Type | Description |
|-----------|------|-------------|
| `id` | integer | Unique identifier for the team member. <i class="label label-info">read-only</i> |
| `status` | string | Status. Options: `publish`, `trash`. |
| `name` | string | Name. Required on create and cannot be empty. |
| `qty` | integer | How many bookings the team member can take at the same time. Must not be negative. |
| `role` | string | Role or job title. |
| `email` | string | Email address. |
| `phone_number` | string | Phone number. |
| `image_id` | integer | Attachment ID of the team member's image. |
| `image_url` | string | URL of the image (`large` size), or an empty string. <i class="label label-info">read-only</i> |
| `description` | string | Public description. |
| `note` | string | Private note. |
| `availability_source` | string | Which weekly schedule applies. Options: `team_member` (the team member's own `weekly_schedule`), `store` (the store's [weekly schedule](#weekly-schedule)). |
| `availability` | object | Availability rules. See below. |
| `product_booking_ids` | array | IDs of the bookable products the team member is assigned to. Sending it replaces the full list. |

`availability` has two lists:

| Attribute | Type | Description |
|-----------|------|-------------|
| `weekly_schedule` | array | Seven days, `id` `1` (Monday) to `7` (Sunday), each with the `time_slots` when the team member is **available**. A day with no time slots is unavailable. |
| `date_overrides` | array | Dates (`id`, `YYYY-MM-DD`), each with the `time_slots` when the team member is **not available**. An empty `time_slots` array blocks the whole day. |

Time slots use `HH:MM` and follow the same rules as the [weekly schedule](#update-a-day). Note that `date_overrides` lists blocked time, unlike the store's [date overrides](#date-overrides), which list open time.

* With `availability_source` set to `store`, only `date_overrides` are kept: a sent `weekly_schedule` is ignored and `weekly_schedule` reads back with empty days.
* Switching `availability_source` to `team_member` without sending `availability` makes the team member unavailable every day until a `weekly_schedule` is set, unless it already has one.

## List all team members ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/resources/team-members</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type | Description |
|-----------|------|-------------|
| `context` | string | Scope of the response. Options: `view`, `edit`. Default is `view`. |
| `page` | integer | Current page of the collection. Default is `1`. |
| `per_page` | integer | Maximum number of items per page, up to `100`. Default is `10`. |
| `offset` | integer | Offset the result set by a specific number of items. |
| `search` | string | Limit results to those matching a string. |
| `include` | array | Limit results to specific IDs. |
| `exclude` | array | Exclude specific IDs. |
| `after`, `before` | string | Limit to team members created after or before an ISO 8601 date. |
| `modified_after`, `modified_before` | string | Limit to team members modified after or before an ISO 8601 date. |
| `dates_are_gmt` | boolean | Read the date filters as UTC. Default is `false`. |
| `order` | string | Sort direction. Options: `asc`, `desc`. Default is `desc`. |
| `orderby` | string | Sort by. Options: `date`, `id`, `include`, `title`, `slug`, `modified`. Default is `date`. |
| `include_status` | array | Limit to these statuses. Options: `publish`, `trash`. Default is `["publish"]`. |
| `exclude_status` | array | Exclude these statuses. Options: `publish`, `trash`. |

```shell
curl https://example.com/wp-json/wc-bookings/v2/resources/team-members \
	-u consumer_key:consumer_secret
```

The response is an array of team members, as in [Create a team member](#create-a-team-member).

## Create a team member ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v2/resources/team-members</h6>
	</div>
</div>

```shell
curl -X POST https://example.com/wp-json/wc-bookings/v2/resources/team-members \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "name": "Jane Doe",
  "role": "Massage therapist",
  "email": "jane@example.com",
  "qty": 1,
  "availability_source": "team_member",
  "availability": {
    "weekly_schedule": [
      { "id": 1, "time_slots": [ { "start": "09:00", "end": "17:00" } ] },
      { "id": 2, "time_slots": [ { "start": "09:00", "end": "17:00" } ] }
    ],
    "date_overrides": [
      { "id": "2027-01-11", "time_slots": [ { "start": "12:00", "end": "14:00" } ] }
    ]
  },
  "product_booking_ids": [655]
}'
```

> JSON response example:

```json
{
  "id": 810,
  "status": "publish",
  "name": "Jane Doe",
  "qty": 1,
  "role": "Massage therapist",
  "email": "jane@example.com",
  "phone_number": "",
  "image_id": 0,
  "image_url": "",
  "description": "",
  "note": "",
  "availability_source": "team_member",
  "availability": {
    "weekly_schedule": [
      { "id": 1, "time_slots": [ { "start": "09:00", "end": "17:00" } ] },
      { "id": 2, "time_slots": [ { "start": "09:00", "end": "17:00" } ] },
      { "id": 3, "time_slots": [] },
      { "id": 4, "time_slots": [] },
      { "id": 5, "time_slots": [] },
      { "id": 6, "time_slots": [] },
      { "id": 7, "time_slots": [] }
    ],
    "date_overrides": [
      { "id": "2027-01-11", "time_slots": [ { "start": "12:00", "end": "14:00" } ] }
    ]
  },
  "product_booking_ids": [655],
  "_links": {
    "self": [
      { "href": "https://example.com/wp-json/wc-bookings/v2/resources/team-members/810" }
    ],
    "collection": [
      { "href": "https://example.com/wp-json/wc-bookings/v2/resources/team-members" }
    ]
  }
}
```

> Public response for a reader without edit access:

```json
{
  "id": 810,
  "status": "publish",
  "name": "Jane Doe",
  "image_url": "",
  "description": ""
}
```

## Retrieve, update and delete a team member ##

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v2/resources/team-members/&lt;id&gt;</h6>
	</div>
</div>

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-put">PUT</i>
		<h6>/wp-json/wc-bookings/v2/resources/team-members/&lt;id&gt;</h6>
	</div>
</div>

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-delete">DELETE</i>
		<h6>/wp-json/wc-bookings/v2/resources/team-members/&lt;id&gt;</h6>
	</div>
</div>

Updates take the same fields as create. `availability` replaces the stored rules, and `product_booking_ids` replaces the full assignment list. `DELETE` trashes the team member, or deletes it permanently with `force=true`, and returns it as it was.

```shell
curl -X PUT https://example.com/wp-json/wc-bookings/v2/resources/team-members/810 \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{ "phone_number": "+1 555 0100", "product_booking_ids": [655, 660] }'
```

Validation errors return `400` with a `woocommerce_bookings_resources_rest_` code, for example `woocommerce_bookings_resources_rest_invalid_name`, `woocommerce_bookings_resources_rest_invalid_qty`, `woocommerce_bookings_resources_rest_invalid_image_id`, `woocommerce_bookings_resources_rest_invalid_product_ids` or `woocommerce_bookings_resources_rest_invalid_weekly_schedule_day`. Missing edit access to an assigned product returns `woocommerce_bookings_resources_rest_cannot_edit_product` with `401` or `403`.
