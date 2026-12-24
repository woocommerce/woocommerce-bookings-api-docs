# Operations #

Every path below follows `/wp-json/wc-bookings/v1`. A `GET` on that path returns the routes and arguments of the installed version.

| Operation | Method and path | Access |
|-----------|-----------------|--------|
| [List all bookings](#list-all-bookings) | `GET /bookings` | `read_private_wc_bookings` |
| [Retrieve a booking](#retrieve-a-booking) | `GET /bookings/<id>` | `read_private_wc_bookings` |
| [Create a booking](#create-a-booking) | `POST /bookings` | `publish_wc_bookings` |
| [Update a booking](#update-a-booking) | `PUT /bookings/<id>` | May edit the booking |
| [Delete a booking](#delete-a-booking) | `DELETE /bookings/<id>` | May delete the booking |
| [Batch update bookings](#batch-update-bookings) | `POST /bookings/batch` | `edit_others_wc_bookings` |
| [List all resources](#list-all-resources) | `GET /resources` | `read_private_bookable_resources` |
| [Retrieve a resource](#retrieve-a-resource) | `GET /resources/<id>` | `read_private_bookable_resources` |
| [Create a resource](#create-a-resource) | `POST /resources` | `publish_bookable_resources` |
| [Update a resource](#update-a-resource) | `PUT /resources/<id>` | May edit the resource |
| [Delete a resource](#delete-a-resource) | `DELETE /resources/<id>` | May delete the resource |
| [Batch update resources](#batch-update-resources) | `POST /resources/batch` | `edit_others_bookable_resources` |
| [List all bookable products](#list-all-bookable-products) | `GET /products` | Public |
| [Retrieve a bookable product](#retrieve-a-bookable-product) | `GET /products/<id>` | Public |
| [Create a bookable product](#create-a-bookable-product) | `POST /products` | `publish_products` |
| [Update a bookable product](#update-a-bookable-product) | `PUT /products/<id>` | May edit the product |
| [Delete a bookable product](#delete-a-bookable-product) | `DELETE /products/<id>` | May delete the product |
| [Batch update bookable products](#batch-update-bookable-products) | `POST /products/batch` | `edit_others_products` |
| [List related products](#list-related-products) | `GET /products/<id>/related` | Public |
| [List suggested products](#list-suggested-products) | `GET /products/suggested-products` | Public, but products are returned only with `read_private_products` |
| [Duplicate a bookable product](#duplicate-a-bookable-product) | `POST /products/<id>/duplicate` | `publish_products` |
| [List all product categories](#list-all-product-categories) | `GET /products/categories` | `manage_product_terms` |
| [Retrieve a product category](#retrieve-a-product-category) | `GET /products/categories/<id>` | `manage_product_terms` |
| [Create a product category](#create-a-product-category) | `POST /products/categories` | `edit_product_terms` |
| [Update a product category](#update-a-product-category) | `PUT /products/categories/<id>` | `edit_product_terms` |
| [Delete a product category](#delete-a-product-category) | `DELETE /products/categories/<id>` | `delete_product_terms` |
| [Batch update product categories](#batch-update-product-categories) | `POST /products/categories/batch` | `edit_product_terms` |
| [List all booking product slots](#list-all-booking-product-slots) | `GET /products/slots` | Public |
| [List slots in batches](#list-slots-in-batches) | `GET /products/slots/batch` | Public. Needs a WooCommerce Bookings version later than 3.20.1 |
| [Check the slots cache](#check-the-slots-cache) | `GET /products/slots/cache` | `manage_woocommerce`, and may edit the product |
| [Retrieve the store time zone](#retrieve-the-store-time-zone) | `GET /products/slots/timezone` | Public |

Access names the WordPress capability the authenticated user needs. "May edit" and "May delete" are WordPress's per-item checks (`edit_post`, `delete_post`). Bookings gives the booking and resource capabilities to shop managers and administrators. Public operations need no authentication, but what they return depends on the product: see [Bookable products](#bookable-products) and [Booking slots](#booking-slots).
