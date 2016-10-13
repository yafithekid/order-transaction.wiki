# Relational Data

This project use SQL relational database.

The tables are as follow:

### Admin

* `id` - primary key
* `name` - string
* `token` - string

### Customer

* `id` - primary key
* `name` - string
* `email` - string
* `address` - string
* `token` - string
* `phone` - string

### Coupon

* `id` - primary key
* `code` - string
* `quantity` - integer. How many left can be used.
* `percentage_cut` - double. How many percentage discounted to the transaction
* `paid_cut` - integer. How many value discounted
* `valid_from` - datetime. When this coupon becomes available
* `valid_to` - datetime. When this coupon becomes expired

### Product

* `id` - primary key
* `name` - string
* `price` - integer. How much the product costs.
* `quantity` - integer. How much the product left.

### Transaction


