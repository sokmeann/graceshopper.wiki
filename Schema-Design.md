# **Schema Design for GraceShopper**

#PRODUCT MODEL
* Name
* Popularity (overall / count add to carts)
* Current Price
* Price History (json array with date-like string and price key-value pair)
* Category
* Tags (Related products)
* Sale status (on sale, discount, percentage off)
* Qty / inventory
* Image URLs (array)?
* Brand
* Country
* Weight
* Dimensions
* Styles / Colors / etc
* Selling Fast (sales in recent timeframe, last 1-2 days)

#USER MODEL
* First name
* Last name
* email
* shipping address
* Password
* Status (guest, registered, admin)
* (ALL CAN BE NULL until checkout, except Status)

#ORDERS MODEL
* Date created
* Date Fulfilled
* Total price (or derive from all products)
* Get Status Getter Method: Status (pending / created added to cart, processing, fulfilled / completed, cancelled)
* Date Processing
* Date Cancelled
* Date Completed / Fulfilled



**Need to ensure we can get the correct price from the correct time. These are some options**

#ORDER-PRODUCT
* Defined join table for orders and products (order has many product through order-product)
* Automatically includes orderId, productId 
* Final / Sold price (null until order status is processing -- current price for pending orders can use current product price)
* Quantity

#PURCHASED ITEMS
* Product id
* Quantity
* Price at purchase time

#REVIEWS MODEL
* Title
* Description
* Rating 

#ASSOCIATIONS
* User has many orders
* User belongs to many orders
* Order has many products
* Order has many purchased items
* Review belongs to users
* Review belongs to products
* Product has many reviews
