=== OGOship for WooCommerce ===
Contributors: ogoship
Tags: ogoship, fulfillment, 3PL, logistics, shipment tracking
Requires at least: 6.5
Tested up to: 7.1.4
Requires PHP: 8.1
Stable tag: 1.1.3
License: MIT
License URI: https://opensource.org/licenses/MIT

Companion plugin for the OGOship fulfillment service. Adds OGOship product fields, pickup points at checkout and shipment tracking.

== Description ==

OGOship is a third-party logistics service that stores and ships your products for you.

OGOship connects to your shop through the WooCommerce REST API, so orders, stock levels and fulfillment flow between the two without a plugin. This plugin adds what that connection cannot provide on its own.

**OGOship product fields**

A dedicated OGOship tab on the product screen for the warehouse and customs information WooCommerce does not have a field for:

* EAN code, used by the warehouse to identify the item when picking
* Supplier name and supplier code
* Purchase price, for stock valuation
* Product group, for warehouse reporting
* Customs description, country of origin and HS code, for customs declarations on shipments outside the EU
* A "do not send to OGOship" flag for digital goods and services

The same fields are available on individual variations. Leave a variation field blank and it inherits the parent product's value, so you only fill in what genuinely differs — a different EAN per size, for example.

**Shipment tracking for your customers**

Once OGOship ships an order, the tracking number, tracking link and delivery status appear:

* on the order page in My Account
* on the order confirmation page
* in your WooCommerce order emails, both the HTML and the plain-text versions

**Pickup points at checkout**

An OGOship shipping method for your shipping zones. At checkout it lists the pickup points nearest to the customer's address as shipping options — one option per pickup point, with its address — followed by any home delivery options. The carriers, prices, free-shipping thresholds and which options show where are set in myOGO, so there is no separate pickup point plugin to install or keep in step with OGOship. The order arrives at OGOship with the chosen pickup point already filled in.

Works with both the classic and the block-based checkout.

**For your OGOship support team**

A read-only panel at WooCommerce → Status → OGOship shows whether OGOship is actually reaching your store, when it last did, and which order was most recently given tracking. It stores no credentials.

== Upgrading from "Ogoship API for WooCommerce" ==

This plugin replaces the older *Ogoship API for WooCommerce* (version 3.x), which sent orders to OGOship from your shop. That is no longer how OGOship works: OGOship now reads orders from your store directly.

Your existing product data carries across untouched — both plugins store it in exactly the same place, so there is nothing to migrate and nothing to re-enter.

Install this plugin and connect your store at WooCommerce → OGOship, then deactivate the old one. Keep the old plugin active until the store is connected, because it sends your orders to OGOship until then. While both are active this plugin stays out of the way to avoid showing you two copies of every field, and once the store is connected it offers a button to deactivate the old plugin for you.

== Frequently Asked Questions ==

= Do I need this plugin to use OGOship? =

No. OGOship works without it. Install it if you want to enter EAN codes, customs data and supplier details from WooCommerce, or to show your customers their tracking.

= Does it send my orders to OGOship? =

No. OGOship reads orders from your store over the WooCommerce REST API. The only things this plugin sends to OGOship are the shipping method's rate request at checkout and, on the WooCommerce → OGOship screen, a short-lived sign-in for the OGOship page shown there (see External services). It stores no OGOship credentials of its own.

= How do I show pickup points at checkout? =

Connect the store to OGOship, set up the delivery methods and prices in myOGO (Integrations → your store → Pickup points at checkout), then add the OGOship shipping method to your shipping zones under WooCommerce → Settings → Shipping. The options appear once the customer has entered an address. If OGOship cannot be reached, the OGOship options are left out and your zone's other shipping methods still show.

= Are the pickup point prices with or without tax? =

Set the method's Tax status in the zone. Taxable (the default) treats the prices from myOGO as excluding tax, as WooCommerce does for its own flat rates; None adds no tax.

= Where does the tracking information come from? =

OGOship writes it onto the order when the shipment leaves the warehouse. This plugin only displays it.

= My customers cannot see any tracking. =

Check WooCommerce → Status → OGOship. If the panel shows no recent API activity, OGOship is not reaching your store, and the REST API key may have been revoked under WooCommerce → Settings → Advanced → REST API. If it shows activity but no tracking, the order has not shipped yet.

= Does it work with High-Performance Order Storage? =

Yes, with HPOS on or off, and with both the classic and block-based checkout.

== External services ==

The OGOship shipping method connects to OGOship's API (https://api.ogoship.com) while a customer is at the cart or checkout, to get the shipping options to show. It sends the shipping destination (country, postcode, city and street address), the total weight and value of the items being shipped, the store currency, the shipping zone, and the store's address; nothing about the customer beyond the shipping destination. The request is signed with the REST API key OGOship was given when you connected the store. Nothing is sent until you add the OGOship method to a shipping zone.

Once the store is connected, the WooCommerce → OGOship screen shows the store's OGOship page (https://my2.ogoship.com/woo/) in a frame: your order counts, the delivery options offered at checkout and your OGOship account. The page is loaded only when a store manager opens that screen. To call OGOship it gets a session token from WordPress that names the store, the REST API key's last characters and the WordPress user id, valid for two minutes and signed with the REST API key OGOship was given when you connected the store; the key itself is not sent.

The service is provided by OGOship: [privacy policy](https://ogoship.com/privacy-policy/).

== Screenshots ==

1. The OGOship tab on the product edit screen.
2. The connection status panel at WooCommerce → Status → OGOship.
3. Tracking as the customer sees it on the order page.
4. Pickup points at checkout, nearest first, with the carrier and the distance.
5. The OGOship page at WooCommerce → OGOship: order counts and the delivery options offered at checkout.
6. The OGOship shipping method in a WooCommerce shipping zone.

== Changelog ==

= 1.1.3 =
* Listing: how to move from the old plugin (connect the store first), and captions for the pickup point, OGOship page and shipping method screenshots.
* Tested with WooCommerce 11.2.2.

= 1.1.2 =
* Moving from the old plugin: the button that deactivates it appears once the store is connected, because the old plugin sends the orders until then.

= 1.1.1 =
* Added the OGOship page to WooCommerce → OGOship once the store is connected: order counts, the delivery options at checkout with a tester, and the OGOship account.
* Added the OGOship shipping method: pickup points and home delivery at checkout, with the carriers and prices set in myOGO.

= 1.0.0 =
* First release of the rewritten plugin.
* Added OGOship fields to individual product variations, inheriting from the parent when left blank.
* Fixed: tracking added by OGOship did not appear on the My Account order page. The previous plugin only recognised tracking it had fetched itself, so shops using the current OGOship integration showed customers nothing.
* Fixed: the tracking link was missing from plain-text order emails.
* Added a tracking column and panel to the admin orders screens.
* Added the WooCommerce → Status → OGOship connection panel.
* Removed order sending, stock updating and product export. OGOship does all of this directly now.

== Upgrade Notice ==

= 1.1.3 =
No code changes: updated description and tested with WooCommerce 11.2.2.

= 1.1.2 =
Moving from the old plugin: connect your store before deactivating it.

= 1.1.1 =
Adds the OGOship shipping method, with pickup points at checkout, and the OGOship page under WooCommerce → OGOship.

= 1.0.0 =
Replaces "Ogoship API for WooCommerce" 3.x. Your product data carries across untouched. Install this, then deactivate the old plugin.
