# **Schema Design for GraceShopper**

#PRODUCT MODEL
* Name
* Review (text)
* Rating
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
* Status (pending / created, processing, fulfilled / completed, cancelled)

#REVIEWS MODEL
* Title
* Description
* Rating 

#ASSOCIATIONS
* User has many orders
* User belongs to many orders
* Order has many products
* Review belongs to users
* Review belongs to products
* Product has many reviews
