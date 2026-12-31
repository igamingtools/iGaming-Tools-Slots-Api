# Queen of Gold Scratchcard

**Provider:** Pragmatic Play

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/queen-of-gold-scratchcard-b7/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/queen-of-gold-scratchcard-b7/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/queen-of-gold-scratchcard-b7/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/queen-of-gold-scratchcard-b7/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/queen-of-gold-scratchcard-b7/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "queen-of-gold-scratchcard-b7",
  "name": "Queen of Gold Scratchcard",
  "status": "active",
  "provider": {
    "slug": "pragmatic-play",
    "name": "Pragmatic Play"
  },
  "game_category": "scratch",
  "rtp_default": "76.50",
  "rtp_variants": [
    {
      "rtp": "76.50",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "85.00",
      "variant": "default",
      "is_default": false
    }
  ],
  "volatility": "",
  "mechanic": "",
  "reels": null,
  "rows": null,
  "jackpot_type": "none",
  "has_bonus_buy": "no",
  "bonus_buys": [],
  "release_date": "2020-01-01",
  "themes": [
    {
      "slug": "egyptian",
      "name": "Egyptian"
    },
    {
      "slug": "luxury",
      "name": "Luxury"
    }
  ],
  "features": [],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/queen-of-gold-scratchcard-b7/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/queen-of-gold-scratchcard-b7/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/queen-of-gold-scratchcard-b7/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/queen-of-gold-scratchcard-b7/
- **Public page:** https://i-gaming.tools/slot-games/queen-of-gold-scratchcard-b7/
- **Full schema:** https://i-gaming.tools/api/docs/
