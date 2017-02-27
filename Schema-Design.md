# **Schema Design for GraceShopper**

#PRODUCT MODEL
* Name
* Review (text)
* Rating
* Popularity (overall / count add to carts)
* Price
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
* Admin / Super user
* (ALL CAN BE NULL until checkout)

#ORDERS MODEL
* Date created
* Date Fulfilled
* Status (pending / created, processing, fulfilled / completed, cancelled)

#ASSOCIATIONS
* User has many orders
* User belongs to many orders
* Order has many products
