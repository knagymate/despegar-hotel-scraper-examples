# Output fields of the Despegar Hotel Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.

| Field | Type | Description | Example |
|---|---|---|---|
| `propertyId` | string | Despegar ID of the property | `7279010` |
| `name` | string | Property name | `Hotel Histórico San Telmo` |
| `url` | string | Property page for your dates and guests | `https://www.us.despegar.com/accommodations/detail/7279010/20…` |
| `accommodationCategory` | string | `hotel` or `vacation_rental` | `hotel` |
| `propertyType` | string | Type of the property, in the language of the country site. A few types come as a short code, such as `RSR` | `Hotel` |
| `image` | string | Main photo | `https://media.staticontent.com/media/pictures/8e0dd796-5cf1-…` |
| `images` | array | Photo links in the search results | `https://media.staticontent.com/media/pictures/8e0dd796-5cf1-…` |
| `address` | object | Address of the property |  |
| `address.street` | string | Street and number | `342 Estados Unidos` |
| `address.zone` | string | Neighborhood | `San Telmo` |
| `address.city` | string | City | `Buenos Aires` |
| `address.country` | string | Country | `Argentina` |
| `address.countryCode` | string | Two-letter country code | `AR` |
| `location` | object | Coordinates |  |
| `location.latitude` | number | Latitude | `-34.618507` |
| `location.longitude` | number | Longitude | `-58.370773` |
| `distanceFromCenter` | string | Distance from downtown, as shown on the site | `1.10 mi from downtown` |
| `searchArea` | string | Wider region that was searched, empty if the search was not widened |  |
| `stars` | number | Star class from 1 to 5, empty if unrated | `3` |
| `reviewScore` | number | Guest score out of 10 | `9.6` |
| `reviewScoreText` | string | Label of the guest score | `Excellent` |
| `reviewCount` | integer | Number of guest reviews | `5` |
| `amenities` | array | Main services | `Free Wi-Fi in common areas` |
| `guestsCapacity` | string | Vacation rentals: number of guests, often empty |  |
| `bedrooms` | string | Vacation rentals: bedrooms, often empty |  |
| `bathrooms` | string | Vacation rentals: bathrooms, often empty |  |
| `size` | string | Vacation rentals: size, often empty |  |
| `pricePerNight` | number | Price per night for all rooms, rounded | `28` |
| `totalPrice` | number | Price of the whole stay for all rooms | `86` |
| `originalPricePerNight` | number | Price per night before the discount, empty without one | `35.33` |
| `originalTotalPrice` | number | Price of the stay before the discount, empty without one | `106` |
| `discountPercent` | number | Discount in percent. Can be empty although `originalTotalPrice` is set | `10` |
| `priceCurrency` | string | Currency of all prices | `USD` |
| `priceDescription` | string | What the price covers: nights and guests | `3 nights, 2 people` |
| `taxInfo` | string | Tax note of the country site | `Taxes included` |
| `freeCancellation` | boolean | Whether free cancellation is offered | `true` |
| `payAtProperty` | boolean | Whether you can pay at the property | `true` |
| `isRecommendedDeal` | boolean | Whether Despegar highlights the offer | `false` |
| `position` | integer | Rank in the search results, from 1 | `1` |
| `checkIn` | string | Check-in date | `2027-03-10` |
| `checkOut` | string | Check-out date | `2027-03-13` |
| `nights` | integer | Number of nights | `3` |
| `rooms` | integer | Rooms searched | `1` |
| `adults` | integer | Adults searched | `2` |
| `childrenAges` | array | Ages of the children searched | `4` |
| `countrySite` | string | Country site of the data | `US` |
| `scrapedAt` | string | Time of scraping (UTC) | `2026-12-23T22:14:04Z` |
