# Twenty Atlantis Riches

**Provider:** Dazaro Gaming

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/twenty-atlantis-riches-b33/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/twenty-atlantis-riches-b33/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/twenty-atlantis-riches-b33/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/twenty-atlantis-riches-b33/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/twenty-atlantis-riches-b33/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "twenty-atlantis-riches-b33",
  "name": "Twenty Atlantis Riches",
  "status": "active",
  "provider": {
    "slug": "dazaro-gaming",
    "name": "Dazaro Gaming"
  },
  "game_category": "video_slot",
  "rtp_default": "96.50",
  "rtp_variants": [
    {
      "rtp": "96.50",
      "variant": "default",
      "is_default": true
    }
  ],
  "volatility": "med_high",
  "mechanic": "lines",
  "reels": 5,
  "rows": 3,
  "jackpot_type": "unknown",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "10 Free Spins, all wins x5",
      "cost": "100.00",
      "is_default": true
    }
  ],
  "release_date": "2026-07-01",
  "themes": [
    {
      "slug": "mythology",
      "name": "Mythology"
    },
    {
      "slug": "ocean",
      "name": "Ocean"
    },
    {
      "slug": "treasure",
      "name": "Treasure"
    }
  ],
  "features": [
    {
      "slug": "ante_bet",
      "name": "Ante Bet"
    },
    {
      "slug": "expanding_wild",
      "name": "Expanding Wild"
    },
    {
      "slug": "free_spins",
      "name": "Free Spins"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/twenty-atlantis-riches-b33/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/twenty-atlantis-riches-b33/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/twenty-atlantis-riches-b33/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/twenty-atlantis-riches-b33/
- **Public page:** https://i-gaming.tools/slot-games/twenty-atlantis-riches-b33/
- **Full schema:** https://i-gaming.tools/api/docs/
