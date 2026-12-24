# WooCommerce Bookings REST API Docs #

Repository of documentation for the WooCommerce Bookings plugin REST API. The built site is at <https://woocommerce.github.io/woocommerce-bookings-api-docs/>.

This project is based on [Slate](https://github.com/slatedocs/slate).

## Sources ##

- `source/index.html.md` and `source/wp-api-v1.html.md` are the pages. Both show the same reference: `includes:` in their front matter lists its sections, so change the two lists together.
- `source/includes/wp-api-v1/` holds one file per section. Slate joins them into one page, so a link to `#batch-requests` reaches that heading from any section.
- The other folders under `source/` are the Slate theme.

The reference describes the routes WooCommerce Bookings registers in the `wc-bookings/v1` namespace. When the plugin changes a route, parameter or property, change its section, and the table in `_operations.md` when an operation is added or removed.

## Usage ##

To generate docs run:

```bash
./build.sh
```

The script needs Docker. It runs the `slatedocs/slate` image and writes the site to `build/`, which Git ignores. Open `build/index.html` to check the result.

To publish, merge to `trunk`. The workflow in `.github/workflows/deploy.yml` then runs `./build.sh` and deploys `build/` to GitHub Pages. It runs only in the `woocommerce` organization, so a fork publishes nothing.
