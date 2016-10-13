# Relational Data

This project use SQL relational database. You can find the migration scripts [here](https://github.com/yafithekid/order-transaction/tree/master/database/migrations)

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

* `id`- primary key
* `coupon_id` - integer. applied coupon. can be null. 
* `shipping_id` - string. "nomor resi"
* `customer_id` - integer. related customer.
* `payment_url` - string. payment proof url. can be null if not given yet
* `customer_name` - string
* `phone` - string
* `email` - string
* `address` - string
* `submitted` - boolean

### Transaction Status

* `id` - primary key
* `transaction_id` - integer. related transaction
* `status` - string
* `description` - string. additional description

### Transaction Products

* `id` - primary key
* `transaction_id`- integer. related transaction.
* `product_id` - integer. related product bought.
* `quantity` - integer. how many the product bought.

