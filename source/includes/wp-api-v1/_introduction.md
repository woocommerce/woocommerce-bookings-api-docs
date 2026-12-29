# Introduction #

WooCommerce Bookings is fully integrated with the WordPress [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer) API. This allows Bookings data to be read using requests in JSON format and using WordPress REST API Authentication methods and standard HTTP verbs which are understood by most HTTP clients.

The current WP REST API integration version is `v1` which takes a first-order position in endpoints. 

A `v2` namespace is also available. See the [WP REST API v2 reference](wp-api-v2.html).

## Requirements ##

To use the Bookings REST API you must be using:

* WordPress 7.1+.
* WooCommerce 11.3+.
* PHP 7.4+.
* Pretty permalinks in `Settings > Permalinks` so that the custom endpoints are supported. __Default permalinks will not work.__
* You may access the API over either HTTP or HTTPS, but *HTTPS is recommended where possible*.

These are the minimums in the plugin header of WooCommerce Bookings 3.20.1, the version this reference describes.

If you use ModSecurity and see `501 Method Not Implemented` errors, see [this issue](https://github.com/woocommerce/woocommerce/issues/9838) for details.

## Request/Response format ##

The default response format is JSON. Requests with a message-body use plain JSON to set or update resource attributes. Successful requests will return a `200 OK` HTTP status, or `201 Created` for a create.

* Update and batch operations accept `POST`, `PUT` and `PATCH`. This reference shows `PUT` for updates and `POST` for batches.
* Date and money formats differ between resources. Each property table gives the format.

## Errors ##

Errors return both an appropriate HTTP status code and response object which contains a `code`, `message` and `data` attribute.

| Error Code                  | Error Type                                                                 |
|-----------------------------|----------------------------------------------------------------------------|
| `400 Bad Request`           | Invalid request, e.g. a missing or invalid parameter                       |
| `401 Unauthorized`          | Authentication error, e.g. incorrect API keys, or no authentication where a capability is needed |
| `403 Forbidden`             | The authenticated user lacks the capability                                |
| `404 Not Found`             | Requests to resources that don't exist or are missing                      |
| `409 Conflict`              | Deleting a resource that still has bookings                                |
| `413 Payload Too Large`     | A batch of more than 100 items                                             |
| `500 Internal Server Error` | Server error                                                               |
| `501 Not Implemented`       | A delete without `force=true` where there is no trash (resources, categories) |

> WooCommerce REST API error example:

```json
{
  "code": "woocommerce_rest_cannot_view",
  "message": "Sorry, you cannot list resources.",
  "data": {
    "status": 401
  }
}
```

One error has another shape: product and slot operations answer `400` with the bare JSON string `"Not a bookable product"` when a product in the request is not bookable.

## Pagination ##

Requests that return multiple items will be paginated to 10 items by default. The items per page can be specified with the `?per_page` parameter, up to 100:

`GET /bookings?per_page=15`

You can specify further pages with the `?page` parameter:

`GET /bookings?page=2`

You may also specify the offset from the first resource using the `?offset` parameter:

`GET /bookings?offset=5`

Page number is 1-based and omitting the `?page` parameter will return the first page.

The total number of resources and pages are always included in the `X-WP-Total` and `X-WP-TotalPages` HTTP headers. The `Link` header holds the URLs of the `next` and `prev` pages.

[Booking slots](#booking-slots) page in their own way.

## Batch requests ##

Bookings, resources, products and product categories each have a `batch` operation. Its body holds up to three lists: `create` (objects to create), `update` (objects with an `id`) and `delete` (IDs). The lists may hold 100 items in total.

The response has a key for each list sent. Each entry is the resulting object or, for an item that failed, its `id` and an `error` object with `code`, `message` and `data`. Batch deletes are permanent, as with `force=true`.

> Example of a batch request:

```shell
curl -X POST https://example.com/wp-json/wc-bookings/v1/resources/batch \
	-u consumer_key:consumer_secret \
	-H "Content-Type: application/json" \
	-d '{
  "create": [ { "name": "Room B", "qty": 2 } ],
  "update": [ { "id": 99, "qty": 4 } ],
  "delete": [ 98 ]
}'
```
