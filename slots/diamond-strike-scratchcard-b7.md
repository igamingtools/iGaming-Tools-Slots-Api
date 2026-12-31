# Diamond Strike Scratchcard

**Provider:** Pragmatic Play

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/diamond-strike-scratchcard-b7/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/diamond-strike-scratchcard-b7/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/diamond-strike-scratchcard-b7/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/diamond-strike-scratchcard-b7/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/diamond-strike-scratchcard-b7/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "diamond-strike-scratchcard-b7",
  "name": "Diamond Strike Scratchcard",
  "status": "active",
  "provider": {
    "slug": "pragmatic-play",
    "name": "Pragmatic Play"
  },
  "game_category": "scratch",
  "rtp_default": "76.55",
  "rtp_variants": [
    {
      "rtp": "76.55",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "85.06",
      "variant": "default",
      "is_default": false
    }
  ],
  "volatility": "",
  "mechanic": "",
  "reels": null,
  "rows": null,
  "jackpot_type": "fixed",
  "has_bonus_buy": "unknown",
  "bonus_buys": [],
  "release_date": "2020-02-01",
  "themes": [
    {
      "slug": "gems",
      "name": "Gems"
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
      "page_url": "https://i-gaming.tools/slot-games/diamond-strike-scratchcard-b7/"
    }
  },
  "series": {
    "slug": "diamond-strike",
    "name": "Diamond Strike"
  }
}
```

## Search Demand

`GET /api/v1/slots/diamond-strike-scratchcard-b7/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/diamond-strike-scratchcard-b7/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/diamond-strike-scratchcard-b7/
- **Public page:** https://i-gaming.tools/slot-games/diamond-strike-scratchcard-b7/
- **Full schema:** https://i-gaming.tools/api/docs/
