# Diamonds 4 The Win

**Provider:** Push Gaming

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/diamonds-4-the-win-b28/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/diamonds-4-the-win-b28/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/diamonds-4-the-win-b28/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/diamonds-4-the-win-b28/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/diamonds-4-the-win-b28/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "diamonds-4-the-win-b28",
  "name": "Diamonds 4 The Win",
  "status": "active",
  "provider": {
    "slug": "push-gaming",
    "name": "Push Gaming"
  },
  "game_category": "video_slot",
  "rtp_default": "96.38",
  "rtp_variants": [
    {
      "rtp": "96.38",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "94.39",
      "variant": "operator_config",
      "is_default": false
    }
  ],
  "volatility": "low",
  "mechanic": "lines",
  "reels": 3,
  "rows": 3,
  "jackpot_type": "none",
  "has_bonus_buy": "no",
  "bonus_buys": [],
  "release_date": "2026-04-01",
  "themes": [
    {
      "slug": "classic",
      "name": "Classic"
    },
    {
      "slug": "gems",
      "name": "Gems"
    },
    {
      "slug": "money",
      "name": "Money"
    }
  ],
  "features": [
    {
      "slug": "respin",
      "name": "Respin"
    },
    {
      "slug": "symbol_collection",
      "name": "Symbol Collection"
    },
    {
      "slug": "wild",
      "name": "Wild"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/diamonds-4-the-win-b28/"
    }
  },
  "studio": {
    "slug": "reel-hot-games",
    "name": "Reel Hot Games"
  }
}
```

## Search Demand

`GET /api/v1/slots/diamonds-4-the-win-b28/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/diamonds-4-the-win-b28/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/diamonds-4-the-win-b28/
- **Public page:** https://i-gaming.tools/slot-games/diamonds-4-the-win-b28/
- **Full schema:** https://i-gaming.tools/api/docs/
