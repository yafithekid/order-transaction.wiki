# Abstraction Layers

There are some kind of classes used in this project:

1. The **Repo** contains data abstraction layer that interacts with database.
2. The **Model** represents the record in database.
3. The **Controllers** contains controller that serves HTTP requests.
4. The **Services** contains methods each doing specific job.

### Repo

There are 2 kind of classes:

* Interfaces, located at [https://github.com/yafithekid/order-transaction/tree/master/app/Domains/Repos](https://github.com/yafithekid/order-transaction/tree/master/app/Domains/Repos)
* Concrete Classes, located at [https://github.com/yafithekid/order-transaction/tree/master/app/Domains/Repos/Impls](https://github.com/yafithekid/order-transaction/tree/master/app/Domains/Repos/Impls)

You can find the documentation by reading the **interfaces**.

### Model

Each class of model represent one table in the databases. Located at [https://github.com/yafithekid/order-transaction/tree/master/app/Models](https://github.com/yafithekid/order-transaction/tree/master/app/Models)

You can find the documentation by reading each class.

### Controllers

Located at [https://github.com/yafithekid/order-transaction/tree/master/app/Http/Controllers/Api/V1](https://github.com/yafithekid/order-transaction/tree/master/app/Http/Controllers/Api/V1)

You can find the documentation by reading each class.

### Services

There are two kinds of classes:

* Interfaces, located at [https://github.com/yafithekid/order-transaction/tree/master/app/Domains/Services](https://github.com/yafithekid/order-transaction/tree/master/app/Domains/Services)
* Concrete classes, located at [https://github.com/yafithekid/order-transaction/tree/master/app/Domains/Services/Impls](https://github.com/yafithekid/order-transaction/tree/master/app/Domains/Services/Impls)





