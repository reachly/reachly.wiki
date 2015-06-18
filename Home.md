#Reach.ly API doc V.0.11

This is Reach.ly API documentation which allows retail shop owners and developers provide data to Reach.ly behavioural targeting platform.

API has two methods to consume data. Application endpoints for customer interaction tracking and Webhooks for back-end information changes.

Endpoints are read by Reach.ly Javascript tracker while site visitors are browsing the site and doesn't contain any information beyond particular visitors interaction history.

Webhooks are used to track changes in application installation, order state and other backend operations which could affect data precision.

Authorisation is used for all information which could be considered sensitive like product lists and pricing, personal information and e-mails.

## Endpoints
Reach.ly tracking code consumes information from two endpoints - Cart and Products.

### /reachly_api/cart.json
Reachly extension should add `/reachly_api/cart.json` endpoint.
``` javascript
{
  "cart_token":"ca8b43e0e8a5ff39c21936dd36bad546", //  generated cart_id
  "total_price":0, // total price of items in cart
  "item_count":0, // total count of items in cart
  "items": [
  {
    "id": "bs8b43e0e8a5ff39c21896dd36bad546",
    "price": "15.50",
    "product_id": "hs8b43e05vcer839c21896dd36bad546",
    "title": "Spoke Aero Wheel (front) - White"
  }
  ]
}
```
This endpoint should represent current customers cart state.

If new user enters the store and adds some product to his cart, *new `cart_token` is generated* and `/reachly_api/cart.json` should show new state of cart and new `cart_token`. Cart token needs to be saved internaly so we can reference it with `Order` and `Checkout`.

New `cart_token` should be regenerated after `order` creation, and after `timeout` of *two weeks*.

### /reachly_api/products.json
This endpoint should respond to GET requests from Reachly and provide list of all shops `Products`.
Request signature should be validated as it is described in (Authorization)[Authorization] section.
Data should be wrapped in `webhook`, and data should contain list of `Product` data entities.

TODO: timeout, pagination, product last update

## Webhooks


[API Swagger Docs](https://bh.reach.ly/apidocs/)

Reachly api service processes following webhook events:

| Endpoint | Topic |
|----------|:------:|
|app	 |uninstalled|
|checkout	|create/delete/update|
|collection	|create/update/delete|
|order	|create/delete/cancelled|
|product	|create/update/delete|

All of the enpoints right now accepts only POST requests with `webhook` payload. Each request should contain Authorization header with app_id and `HMAC SHA256` signature.

## Authorization
Reachly API endpoints uses custom HTTP authorization schema using HMAC ([borrowed from AWS](http://docs.aws.amazon.com/AmazonS3/latest/dev/RESTAuthentication.html)). To authorize a request, you first concatenate selected elements of the request to form a string. You then use your Reachly secret access key to calculate the HMAC of that string. Informally, we call this process "signing the request," and we call the output of the HMAC algorithm the signature, because it simulates the security properties of a real signature. Finally, you add this signature as a parameter of the request by using the syntax described in this section.

### Signature creation
```
Authorization = APP_ID + ":" + Signature;

Signature = Base64( HMAC-SHA1( YourSecretAccessKeyID, UTF-8-Encoding-Of( StringToSign ) ) );

StringToSign = MD5-of-request-content;
```

### Authorization header format
Authorization header contains shops unique `APP_ID` and `signature`, seperated with `':'`.
```
POST /order/create HTTP/1.1
Host: example.shop.com
Date: Mon, 26 Mar 2015 19:37:58 +0000

Authorization: <app_id>:<signature>
```

## Shop data entities
Reachly extension should geather following data entities from shop:
  * App
  * Checkout
  * Order
  * Collection
  * Product

### App
App doesn't contain any data. If server receives webhook with `app/uninstalled` topic, shop will be set as uninstalled.

### Checkout
When Customer enters checkout stage, new `Checkout` should be created and `checkouts/create` webhook sent to `/checkout` endpoint. It should reference `cart_token` of the user. If user updates checkout information, extension should send `checkouts/update` webhook.
Checkout update should occur while user goes from one stage (e.g. payment card input) to another (e.g. shipment form), and at the checkout finalisation.

### Order
When Customer has finished `Checkout`, new `Order` should be created and `orders/create` webhook sent to `/order` endpoint. It should reference both `cart_token` and `checkout_token`. If shop updates order information, extension should send `orders/update` webhook to appropriate enpoint.

### Product
When Shop owner `creates` or `updates` shops products, webhook should be sent to `/product` endpoint with corresponding topic.

### Collection
When Shop owner `creates` or `updates` shops collection, webhook should be sent to `/collection` endpoint with corresponding topic.

## Webhook properties
Each Request is wrapped in Webhook data.

| Propertie | Attributes | Description |
|-----------|------------|-------------|
|address|```{ "address" : "http://apple.com/uninstall" }```|The URI where the webhook should send the POST request when the event occurs.|
|created_at|```{ "created_at" : "2012-09-28T11:50:07-04:00" }```|The date and time when the webhook was created. The API returns this value in ISO 8601 format.|
|id|```{ "id" : "901431826" }```|The unique numeric identifier for the webhook.|
|topic|```{ "topic" : "app/uninstalled" }```|The event that will trigger the webhook.|
|updated_at|```{ "updated_at" : "2012-09-28T11:50:07-04:00" }```|The date and time when the webhook was updated. The API returns this value in ISO 8601 format.|
|data|```{}```|One of App, Checkout, Order, Collection, Product payloads|

### Topic values
| Topic |
|:-----:|
|orders/create|
|orders/canceled|
|orders/deleted|
|checkouts/create|
|checkouts/update|
|app/uninstalled|
|products/create|
|products/update|
|products/delete|
|collections/create|
|collections/update|
|collections/delete|

## JS Tracker integration
Extension should add following javascript to main template `head` or `body` elements.  It should be included in all pages.

```javascript
(function(r,e,a,c,h,_,l,y){
r[a]=r[a]||function(){(r[a].q=r[a].q||[]).push(arguments);}
;r[a].t=1*new Date();r[a].k=_;l=e.createElement(c);
l.async=1;l.src=h;y=e.getElementsByTagName(c)[0];
y.parentNode.insertBefore(l,y);
})(window,document,'Reachly','script',
'//b.reach.ly/t.js','{{ APP_ID }}');
```

Following function needs to be called on each page
```javascript
Reachly({
    page: {
        pageType: 'home'
    }
});
```

`pageType` says what type of page is currently showing for customer.

| Page types | Description |
|:----------:|:-----------:|
|`collection`|Cataloge view|
|`product`|Single product view|
|`basket`|Cart/Basket view|
|`info`|Shipping, About Us, etc.|
|`checkout`|Checkout view|
