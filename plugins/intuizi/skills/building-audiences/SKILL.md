---
name: building-audiences
description: Use when working with Intuizi audiences, cohorts or activations - building or sizing an audience, growing one with a lookalike, previewing a frequency range, or delivering an audience to a destination. Covers the order the Intuizi tools are meant to be called in and the points where the user has to confirm.
---

# Building and activating Intuizi audiences

Intuizi work is asynchronous and metered. A build consumes the organization's data-scan
allowance, and in an organization billed in credits it costs credits. An activation delivers real
data to a partner destination. So the order of operations and the confirmation points matter.

## The sequence

1. **Resolve names to ids with `lookup_reference`.** Never guess an id. Brands, POI categories,
   apps, CTV channels, merchants and countries all come from reference catalogs. Call
   `tools/list` if unsure which dataset and catalog pair to use. For a SKUs dataset the keys
   come from `lookup_reference` with `dataset` `skus`: `catalog` `merchants` (one list, with an
   optional `search`), `catalog` `brands` (about 21,000 brands, paged, so pass `search` with
   the brand name; `categories` narrows them), `catalog` `categories` (a tree: `search` finds a
   name at any level, at most 100 rows; `parent_id` lists one level) and `catalog`
   `device-values` (`field` `type`, `os`, `make` or `model`; at most 500 rows). Two more SKUs
   catalogs help before a build: `catalog` `insights` shows what sells (pass `dimension`
   `brand`, `merchant`, `category` or `total`, and optionally `period` 7, 30 or 90, a
   `category` id, a `merchant` key and `limit`): use it to pick brands, merchants or
   categories with real volume. `catalog` `coverage` says which days the data covers.
2. **Size before building with `estimate_audience_size`.** It takes the same body as
   `create_audience` and creates nothing. Read its response before you poll: it may already hold
   the finished estimate (`data[0].status` `completed`, figures in `data[0].estimate`), and then
   there is nothing to poll. A fast answer has `method` `sketch` and `as_of` for when its data was
   read. Call `get_audience_estimate` with `data[0].id` only while the status is `pending` or
   `processing`, in the same turn, and repeat until it is `completed`, `blocked` or `failed`. If it
   still answers `pending` after about 8 calls (about 2 minutes), stop, tell the user the estimate
   is still running, give them `data[0].id` and read it again later. A `blocked` result explains
   why, often a date window outside coverage. When the organization is billed in credits (the
   tools list includes `quote_audience`), an estimate costs 0.1 credits: the first of every 10 is
   charged 1 credit, which pays for the next 9 too. Tell the user before you estimate. An estimate
   that shares the run of an identical recent one (`data[0].reused_from`) costs nothing, and one
   that fails or is blocked gives its place back.
3. **Quote the price when the organization is billed in credits.** The tools list then includes
   `quote_audience`. Call it with the exact body you will send to `create_audience`: it validates
   the same way, creates nothing and is free. `data[0].credits` is the price and
   `data[0].available_after` the credits left after the run. `quote_lookalike_audience` does the
   same for `create_lookalike_audience`. Without these tools the organization is not billed in
   credits, so skip this step.
4. **Confirm, then build.** Report the estimate, and the price when there is one, and ask the user
   before calling `create_audience`. Then poll `get_audience` until `data[0].status.id` is `104`
   (Completed), the only terminal success state.
5. **Preview before activating.** `preview_activation` returns the exact count a frequency range
   keeps, plus a `filter_hash`. Pass that hash with `freq_limit: true` to `create_activation` to
   activate exactly the previewed range.
6. **Confirm, then activate.** Ask the user before calling `create_activation`. Delivered data
   lands at the destination configured on the endpoint connection; the API returns no delivery URI.

## Things that trip agents up

- **Responses wrap data in a one-element array.** Read `data[0]`, not `data`.
- **Only some estimates answer at once.** A single-dataset POI estimate at country or state level
  usually comes back `completed` in the `estimate_audience_size` response itself: a fast answer.
  A single-dataset Transactions (type `Transactions`) estimate by brands or categories,
  optionally with states and channels, usually comes back at once too. So does a single-dataset
  CTV estimate that filters only by countries, states and signal providers, optionally with vendors
  or with up to 8 different channel names. A fast answer does not count toward the build budget
  and is still metered on the bytes it reads. For a POI, Transactions or CTV dataset a fast answer
  equals a full estimate run on the same data, and a full estimate run later can differ a little
  as new data arrives. A fast Transactions answer leaves `transactions`, `amount`,
  `online_transactions` and the four ratios (the average amount and the average number of
  transactions per purchasing account, `avg_transaction_value` and `online_share`) `null` in
  `data[0].estimate.totals`, not `0`: the sketches hold no amounts. Other estimates, and the few
  POI, Transactions and CTV estimates that fall back, are answered by a worker and can take
  minutes, for example AND, OR, NOTIN, and city, DMA or ZIP requests. A SKUs estimate is always
  answered by a worker, never a fast answer: poll it with `get_audience_estimate` like any other
  worker estimate.
- **The Transactions dataset is type `Transactions`, reference group `transactions`.** Its
  activation limits are `transactions_spend_limit` / `_min` / `_max` and `transactions_txn_limit` /
  `_min` / `_max`. An audience built from the retired merchant-level dataset reads as type
  `TransactionsLegacy`, which `create_audience` rejects.
- **A SKUs dataset (type `SKUs`) is online purchases at product level.** It holds the devices
  seen on the home networks of online purchases of a product brand or category, or from a
  merchant, in a period. The data comes from a panel of affiliate-tracked orders and is
  strongest at large US retailers, and the devices are those seen on the home network the
  purchase click came from, so an order with no tracked click adds no device. Treat its counts
  as a panel, not as a merchant's sales. It is available on request: an organization without it
  reads every SKUs catalog empty and gets a 422 on `type`.
  - A block names `merchants`, `brands` or `categories`, at least one of the three. The values
    of one list are alternatives, and the lists narrow each other on the same order line: a
    brand with a merchant is that brand bought from that merchant, and a brand with a category
    is that brand bought in that category.
  - Send each item's `value`, never its `text`: a value is matched exactly, case included.
    `categories` takes integer ids, and the device values are upper case (`MOBILE`, `IOS`,
    `APPLE`, `IPHONE`). The SKUs `brands` are not the `transactions` brands: never use
    a value of one catalog on the other type.
  - `categories` are the Google Product Taxonomy with finer levels, and a category includes
    every category under it. Resolve a name with `search`, then send that row's `value`; a name
    such as Accessories sits under several parents, so pick the row by its `path`.
  - `device_types`, `device_oses`, `device_makes` and `device_models` filter the orders by the
    device of the purchase click, with values from `catalog` `device-values`. The audience is
    still every device seen on that home network.
  - Spend filters, all optional: `item_price_min` / `item_price_max` keep order lines whose
    item price (USD) is in range. `spend_min` / `spend_max` and `orders_min` / `orders_max`
    keep home networks whose total spend (USD) or order count in the matching purchases over
    the dates is in range. `spend_top_percent` (`50`, `25`, `10`, `5` or `1`) ranks every home
    network with a matching purchase by spend and keeps that top share, ties kept; the bounds
    then narrow the kept networks. Amounts are numbers from 0 to 1e9 with at most 6 decimal
    places, orders whole numbers from 1 to 1,000,000, and a minimum above its maximum is
    refused. A home network is the network of the purchase click, not a person: describe a
    result as "home networks that spent", never as people or households identified.
  - Check `catalog` `coverage` before you pick dates: purchases start on `first_day`, the days
    in `empty_days` and `thin_days` hold no or few purchases, purchases after `settled_day`
    are still arriving, and a purchase after `newest_device_day` adds no device yet. Tell the
    user when their dates touch any of these, because the audience will be smaller.
  - Read `insights` figures as panel counts. Rows with fewer than 10 home networks or 10
    orders are not listed, home networks and devices are approximate, and the shares of
    brands can add up to more than 100% (an order with two brands counts under both).
  - `start_date` and `end_date` are the purchase dates. `location.countries` (ISO-3) and
    `location.states` are optional; without a country every country is read. It takes no
    `signal_providers`, and `location.cities`, `zipcodes` and `dmas` are rejected.
  - `max_devices_per_ip` is the Match Strictness: how closely a device must match the home
    network of the purchase click, from `1` (Very Strict, fewest devices) to `5` (More Reach,
    every device seen on that network), default `3` (Recommended). Leave it out unless the user asks for precision or reach.
  - Never combine a SKUs dataset with a Cohorts, Demographics, Origin, Connectivity or
    Deidentified dataset, and add no additional analyses (`analyses`, `crossvisitation`,
    `crosspurchase`) and no `refine` (the Audience Modifier) to an audience with a SKUs dataset.
    These shapes are refused. A SKUs dataset can still be combined with one other dataset,
    such as POI; with a Competitors dataset, put the Competitors dataset first.
- **A lookalike seed must be completed, non-lookalike and large enough** (1,000 devices by
  default). `cancel_lookalike` stops a run that is still going.
- **Check `get_usage` before a large build** if the organization is near its data-scan limit; a
  build is refused once the limit is reached. In an organization billed in credits, its `credits`
  block also shows the credits left.
- **A failed, cancelled or empty run gets its credits back.** `credits_charged` on `get_audience`
  shows what a run cost after any refund.
- **Rate limits are 120 reads and 30 writes per minute.** On HTTP 429, respect `Retry-After`.
- **Deletes are permanent.** `delete_audience`, `delete_activation`, `delete_cohort` and
  `delete_poi_submission` are annotated destructive for a reason; always confirm first.

## Reading the docs

The server publishes its own documentation as MCP resources. Call `resources/list`, then read the
response-envelope, async-model, errors and idempotency pages before improvising a request shape.
