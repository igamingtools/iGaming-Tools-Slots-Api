# Tome of Mystery

**Provider:** Urgent Games

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/tome-of-mystery-b35/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/tome-of-mystery-b35/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/tome-of-mystery-b35/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/tome-of-mystery-b35/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/tome-of-mystery-b35/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "tome-of-mystery-b35",
  "name": "Tome of Mystery",
  "status": "active",
  "provider": {
    "slug": "urgent-games",
    "name": "Urgent Games"
  },
  "game_category": "video_slot",
  "rtp_default": "96.27",
  "rtp_variants": [
    {
      "rtp": "96.27",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "84.98",
      "variant": "bonus_buy",
      "is_default": false
    }
  ],
  "volatility": "high",
  "mechanic": "lines",
  "reels": 5,
  "rows": 3,
  "jackpot_type": "none",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "10 Free Spins with one expanding symbol",
      "cost": "19.04",
      "is_default": true
    }
  ],
  "release_date": "2026-12-24",
  "themes": [
    {
      "slug": "adventure",
      "name": "Adventure"
    },
    {
      "slug": "egyptian",
      "name": "Egyptian"
    }
  ],
  "features": [
    {
      "slug": "expanding-symbols",
      "name": "Expanding Symbols"
    },
    {
      "slug": "free_spins",
      "name": "Free Spins"
    },
    {
      "slug": "retrigger",
      "name": "Retrigger"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/tome-of-mystery-b35/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/tome-of-mystery-b35/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/tome-of-mystery-b35/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/tome-of-mystery-b35/
- **Public page:** https://i-gaming.tools/slot-games/tome-of-mystery-b35/
- **Full schema:** https://i-gaming.tools/api/docs/
