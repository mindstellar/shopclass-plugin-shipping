# Changelog

## 0.3.5

### Fixed
- Shopclass 7.2 shows a product's weight and shipping class only while this plugin is on.

## 0.3.4

### Changed
- Tested with Shopclass 7.2.

## 0.3.3

### Changed
- Admin pages are under Plugins → Shipping.

## 0.3.2

### Fixed
- The cart no longer promises free delivery that checkout then charges for: before the address is known, the meter shows only a threshold every zone agrees on.
- The edit screen title shows once.

## 0.3.1

### Changed
- Zone prices show as orders do, such as €4.90, through `CurrencyService::money()`.

## 0.3.0

### New
- Weights follow the shop's unit from Billing settings: ounces and pounds on an imperial shop, priced per started pound.

### Changed
- The postcode wording is neutral, with no country-specific terms.

## 0.2.1

### Changed
- The admin order screen suggests the set-up couriers in its Carrier box.

## 0.2.0

### New
- Shipping class charges per zone, such as bulky = 200 for each bulky item. Items in the class "free" ship free.

## 0.1.1

### Changed
- Free-over, address problems and tracking links use core's typed cart events.

## 0.1.0

### New
- Delivery zones by country, state or PIN code start; the most exact zone wins.
- Standard and Express delivery per zone, with a flat price plus a price per extra kilo.
- Free delivery over an amount, per zone, shown in the cart's free-delivery meter.
- Delivery dates at checkout, such as "Tomorrow" or a range of dates.
- An address no zone serves is refused with "We do not deliver to this PIN code yet.", or falls back to the standard rate.
- A zone for the cart before the shopper gives an address.
- An address still missing the PIN or state its country's zones need is not refused yet.
- Courier tracking links for the tracking number an admin enters on a shipped order.
- Zones screen under Settings, and a Shipping settings page.
