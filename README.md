# Nipponhomes Hackathon Partner API

## Base URL

```text
https://nipponhomes.com
```

## API Key

Use the partner API key through the `x-api-key` header.

### macOS/Linux

```bash
export NIPPONHOMES_API_KEY="95fb0e1fdbf29d28bc5f125a02a60316"
export NIPPONHOMES_API_BASE_URL="https://nipponhomes.com"
```

### PowerShell

```powershell
$env:NIPPONHOMES_API_KEY = "95fb0e1fdbf29d28bc5f125a02a60316"
$env:NIPPONHOMES_API_BASE_URL = "https://nipponhomes.com"
```

## Converted Partner API Endpoints

### 1. Latest Scraped Listings From The Last 24 Hours

```http
GET /api/listings/latest-scraped?limit=50
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/listings/latest-scraped?limit=50" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

Each listing has:

```ts
category: "new_listing"
imageLinks: string[]
images: Array<{
  id: number
  sourceUrl: string
  cloudfrontUrl: string
  isMain: boolean
  s3BucketName: string
  s3Key: string
}>
```

Pagination:

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/listings/latest-scraped?limit=50&offset=50" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

### 2. Latest Price Drops From The Last 24 Hours

```http
GET /api/listings/price-drops?limit=50
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/listings/price-drops?limit=50" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

Each listing has:

```ts
category: "price_drop"
imageLinks: string[]
images: Array<{
  id: number
  sourceUrl: string
  cloudfrontUrl: string
  isMain: boolean
  s3BucketName: string
  s3Key: string
}>
previous_price
change_amount
change_percentage
```

Pagination:

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/listings/price-drops?limit=50&offset=50" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

### 3. Aggregate Location Insights

```http
GET /api/location-insights/by-location?lat=35.6895&lng=139.6917
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/location-insights/by-location?lat=35.6895&lng=139.6917" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

### 4. Market Analytics By Location

```http
GET /api/analytics/by-location?lat=35.6895&lng=139.6917&listing_type=House
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/analytics/by-location?lat=35.6895&lng=139.6917&listing_type=House" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

### 5. Market Analytics By JIS Code

```http
GET /api/analytics/by-jis?jis_code=13104
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/analytics/by-jis?jis_code=13104" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

### 6. Market Analytics Map Overlay

```http
GET /api/analytics/ordinance?minLat=35.60&maxLat=35.75&minLng=139.60&maxLng=139.85
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/analytics/ordinance?minLat=35.60&maxLat=35.75&minLng=139.60&maxLng=139.85" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

### 7. Airbnb Market By Location

```http
GET /api/airbnb-insights/markets/by-location?lat=35.6895&lng=139.6917
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/airbnb-insights/markets/by-location?lat=35.6895&lng=139.6917" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

### 8. Airbnb Market Map Overlay

```http
GET /api/airbnb-insights/markets?minLat=35.60&maxLat=35.75&minLng=139.60&maxLng=139.85
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/airbnb-insights/markets?minLat=35.60&maxLat=35.75&minLng=139.60&maxLng=139.85" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

### 9. Market Comparables

```http
GET /api/comparables?listingId=LISTING_ID
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/comparables?listingId=LISTING_ID" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

## Already Protected By The Same Partner API Key

### 10. Listing Details

```http
GET /api/listings/LISTING_ID
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/listings/LISTING_ID" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

### 11. Nearby Listings

```http
GET /api/listings/nearby?lat=35.6895&lng=139.6917&limit=20
```

```bash
curl -s "$NIPPONHOMES_API_BASE_URL/api/listings/nearby?lat=35.6895&lng=139.6917&limit=20" \
  -H "x-api-key: $NIPPONHOMES_API_KEY"
```

## Not Exposed

The following API groups should stay private because they involve accounts, payments, owner/admin workflows, saved user data, or write actions:

```text
/api/admin/*
/api/auth/*
/api/my-*
/api/notifications/*
/api/owner/*
/api/saved-*
/api/stripe/*
/api/user/*
```
