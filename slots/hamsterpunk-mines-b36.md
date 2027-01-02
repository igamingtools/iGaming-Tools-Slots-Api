# Hamsterpunk Mines

**Provider:** Riddec Games

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/hamsterpunk-mines-b36/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/hamsterpunk-mines-b36/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/hamsterpunk-mines-b36/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/hamsterpunk-mines-b36/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/hamsterpunk-mines-b36/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "hamsterpunk-mines-b36",
  "name": "Hamsterpunk Mines",
  "status": "active",
  "provider": {
    "slug": "riddec-games",
    "name": "Riddec Games"
  },
  "game_category": "crash",
  "rtp_default": "95.00",
  "rtp_variants": [
    {
      "rtp": "95.00",
      "variant": "default",
      "is_default": true
    }
  ],
  "volatility": "medium",
  "mechanic": "",
  "reels": null,
  "rows": null,
  "jackpot_type": "none",
  "has_bonus_buy": "no",
  "bonus_buys": [],
  "release_date": "2025-05-26",
  "themes": [
    {
      "slug": "animals",
      "name": "Animals"
    },
    {
      "slug": "gems",
      "name": "Gems"
    },
    {
      "slug": "mining",
      "name": "Mining"
    }
  ],
  "features": [
    {
      "slug": "adjustable-grid",
      "name": "Adjustable Grid"
    },
    {
      "slug": "batch-reveal",
      "name": "Batch Reveal"
    },
    {
      "slug": "cash-out",
      "name": "Cash Out"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/hamsterpunk-mines-b36/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/hamsterpunk-mines-b36/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/hamsterpunk-mines-b36/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/hamsterpunk-mines-b36/
- **Public page:** https://i-gaming.tools/slot-games/hamsterpunk-mines-b36/
- **Full schema:** https://i-gaming.tools/api/docs/
