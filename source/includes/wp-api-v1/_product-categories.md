# Product categories #

The product categories API allows you to list all categories which have published bookable products, and to create, read, update, and delete individual categories. The categories are WooCommerce's own, and the operations are those of the WooCommerce REST API [product categories](https://woocommerce.github.io/woocommerce-rest-api-docs/#product-categories), with two differences:

* The list holds only the categories of published bookable products.
* A category that no bookable product uses is returned as an empty array (`[]`) by [Retrieve a product category](#retrieve-a-product-category).

## Product category properties ##

| Attribute     | Type    | Description                                                                                                      |
|---------------|---------|------------------------------------------------------------------------------------------------------------------|
| `id`          | integer | Unique identifier for the category. <i class="label label-info">read-only</i> |
| `name`        | string  | Category name. <i class="label label-info">required on create</i> |
| `slug`        | string  | An alphanumeric identifier for the category unique to its type. |
| `parent`      | integer | The ID for the parent of the category. |
| `description` | string  | HTML description of the category. |
| `display`     | string  | Category archive display type. Options: `default`, `products`, `subcategories` and `both`. Default is `default`. |
| `image`       | object  | Image data. |
| `menu_order`  | integer | Menu order, used to custom sort the category. |
| `count`       | integer | Number of published products for the resource. <i class="label label-info">read-only</i> |

## List all product categories ##

This API lets you retrieve all product categories which have bookable products. It takes the WooCommerce [category list parameters](https://woocommerce.github.io/woocommerce-rest-api-docs/#list-all-product-categories).

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products/categories</h6>
	</div>
</div>

```shell
curl https://example.com/wp-json/wc-bookings/v1/products/categories \
	-u consumer_key:consumer_secret
```

> JSON response example:

```json
[
    {
        "id": 45,
        "name": "Bookings",
        "slug": "bookings",
        "parent": 0,
        "description": "",
        "display": "default",
        "image": null,
        "menu_order": 0,
        "count": 1,
        "_links": {
            "self": [
                {
                    "href": "https://example.com/wp-json/wc-bookings/v1/products/categories/45"
                }
            ],
            "collection": [
                {
                    "href": "https://example.com/wp-json/wc-bookings/v1/products/categories"
                }
            ]
        }
    }
]
```

## Retrieve a product category ##

This API lets you retrieve a product category by ID.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-get">GET</i>
		<h6>/wp-json/wc-bookings/v1/products/categories/&lt;id&gt;</h6>
	</div>
</div>

## Create a product category ##

This API helps you to create a new product category.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v1/products/categories</h6>
	</div>
</div>

## Update a product category ##

This API lets you make changes to a product category.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-put">PUT</i>
		<h6>/wp-json/wc-bookings/v1/products/categories/&lt;id&gt;</h6>
	</div>
</div>

## Delete a product category ##

This API helps you delete a product category. Categories have no trash: a request without `force=true` returns `501`. The default product category cannot be deleted.

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-delete">DELETE</i>
		<h6>/wp-json/wc-bookings/v1/products/categories/&lt;id&gt;</h6>
	</div>
</div>

#### Available parameters ####

| Parameter | Type    | Description |
|-----------|---------|-------------|
| `force`   | boolean | Must be `true`. |

## Batch update product categories ##

This API helps you to create, update and delete several product categories in one [batch request](#batch-requests).

### HTTP request ###

<div class="api-endpoint">
	<div class="endpoint-data">
		<i class="label label-post">POST</i>
		<h6>/wp-json/wc-bookings/v1/products/categories/batch</h6>
	</div>
</div>
