# Natal Cats

**Provider:** Riddec Games

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/natal-cats-hold-win-b36/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/natal-cats-hold-win-b36/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/natal-cats-hold-win-b36/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/natal-cats-hold-win-b36/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/natal-cats-hold-win-b36/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "natal-cats-hold-win-b36",
  "name": "Natal Cats",
  "status": "active",
  "provider": {
    "slug": "riddec-games",
    "name": "Riddec Games"
  },
  "game_category": "video_slot",
  "rtp_default": "95.00",
  "rtp_variants": [
    {
      "rtp": "95.00",
      "variant": "default",
      "is_default": true
    }
  ],
  "volatility": "medium",
  "mechanic": "lines",
  "reels": 5,
  "rows": 3,
  "jackpot_type": "fixed",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "Free Spins",
      "cost": "40.00",
      "is_default": true
    },
    {
      "label": "Natal Respins",
      "cost": "40.00",
      "is_default": false
    }
  ],
  "release_date": "2026-02-13",
  "themes": [
    {
      "slug": "cats",
      "name": "Cats"
    },
    {
      "slug": "fortune-telling",
      "name": "Fortune Telling"
    },
    {
      "slug": "witchcraft",
      "name": "Witchcraft"
    }
  ],
  "features": [
    {
      "slug": "free_spins",
      "name": "Free Spins"
    },
    {
      "slug": "hold-and-spin",
      "name": "Hold and Spin"
    },
    {
      "slug": "prize-symbols",
      "name": "Prize Symbols"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/natal-cats-hold-win-b36/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/natal-cats-hold-win-b36/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/natal-cats-hold-win-b36/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/natal-cats-hold-win-b36/
- **Public page:** https://i-gaming.tools/slot-games/natal-cats-hold-win-b36/
- **Full schema:** https://i-gaming.tools/api/docs/
