# Derby Rush

**Provider:** BGaming

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/derby-rush-b10/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/derby-rush-b10/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/derby-rush-b10/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/derby-rush-b10/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/derby-rush-b10/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "derby-rush-b10",
  "name": "Derby Rush",
  "status": "active",
  "provider": {
    "slug": "bgaming",
    "name": "BGaming"
  },
  "game_category": "video_slot",
  "rtp_default": "97.20",
  "rtp_variants": [
    {
      "rtp": "97.20",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "97.20",
      "variant": "ante_bet",
      "is_default": false
    },
    {
      "rtp": "97.20",
      "variant": "bonus_buy",
      "is_default": false
    }
  ],
  "volatility": "medium",
  "mechanic": "lines",
  "reels": 5,
  "rows": 5,
  "jackpot_type": "none",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "Super Bonus: Free Spins with multipliers up to x10",
      "cost": "75.00",
      "is_default": true
    },
    {
      "label": "Mega Bonus: Free Spins with multipliers up to x25",
      "cost": "150.00",
      "is_default": false
    }
  ],
  "release_date": "2026-04-15",
  "themes": [
    {
      "slug": "horse-racing",
      "name": "Horse Racing"
    },
    {
      "slug": "horses",
      "name": "Horses"
    },
    {
      "slug": "sports",
      "name": "Sports"
    }
  ],
  "features": [
    {
      "slug": "ante_bet",
      "name": "Ante Bet"
    },
    {
      "slug": "free_spins",
      "name": "Free Spins"
    },
    {
      "slug": "money-collect",
      "name": "Money Collect"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/derby-rush-b10/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/derby-rush-b10/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/derby-rush-b10/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/derby-rush-b10/
- **Public page:** https://i-gaming.tools/slot-games/derby-rush-b10/
- **Full schema:** https://i-gaming.tools/api/docs/
