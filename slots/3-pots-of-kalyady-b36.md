# 3 Pots of Kalyady

**Provider:** Riddec Games

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/3-pots-of-kalyady-b36/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/3-pots-of-kalyady-b36/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/3-pots-of-kalyady-b36/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/3-pots-of-kalyady-b36/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/3-pots-of-kalyady-b36/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "3-pots-of-kalyady-b36",
  "name": "3 Pots of Kalyady",
  "status": "active",
  "provider": {
    "slug": "riddec-games",
    "name": "Riddec Games"
  },
  "game_category": "video_slot",
  "rtp_default": "95.02",
  "rtp_variants": [
    {
      "rtp": "95.02",
      "variant": "default",
      "is_default": true
    }
  ],
  "volatility": "high",
  "mechanic": "lines",
  "reels": 5,
  "rows": 4,
  "jackpot_type": "fixed",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "Hold & Win: 1 Feature",
      "cost": "80.00",
      "is_default": true
    },
    {
      "label": "Hold & Win: 3 Features",
      "cost": "300.00",
      "is_default": false
    }
  ],
  "release_date": "2026-12-17",
  "themes": [
    {
      "slug": "christmas",
      "name": "Christmas"
    },
    {
      "slug": "devils",
      "name": "Devils"
    },
    {
      "slug": "winter",
      "name": "Winter"
    }
  ],
  "features": [
    {
      "slug": "ante_bet",
      "name": "Ante Bet"
    },
    {
      "slug": "hold-and-spin",
      "name": "Hold and Spin"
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
      "page_url": "https://i-gaming.tools/slot-games/3-pots-of-kalyady-b36/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/3-pots-of-kalyady-b36/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/3-pots-of-kalyady-b36/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/3-pots-of-kalyady-b36/
- **Public page:** https://i-gaming.tools/slot-games/3-pots-of-kalyady-b36/
- **Full schema:** https://i-gaming.tools/api/docs/
