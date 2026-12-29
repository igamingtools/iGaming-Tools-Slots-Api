# AviaSpark

**Provider:** Dazaro Gaming

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/aviaspark-b33/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/aviaspark-b33/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/aviaspark-b33/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/aviaspark-b33/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/aviaspark-b33/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "aviaspark-b33",
  "name": "AviaSpark",
  "status": "active",
  "provider": {
    "slug": "dazaro-gaming",
    "name": "Dazaro Gaming"
  },
  "game_category": "crash",
  "rtp_default": "96.72",
  "rtp_variants": [
    {
      "rtp": "96.72",
      "variant": "default",
      "is_default": true
    }
  ],
  "volatility": "",
  "mechanic": "",
  "reels": null,
  "rows": null,
  "jackpot_type": "unknown",
  "has_bonus_buy": "no",
  "bonus_buys": [],
  "release_date": null,
  "themes": [
    {
      "slug": "aviation",
      "name": "Aviation"
    },
    {
      "slug": "sky",
      "name": "Sky"
    }
  ],
  "features": [
    {
      "slug": "cash-out",
      "name": "Cash Out"
    },
    {
      "slug": "multiplayer-round",
      "name": "Multiplayer Round"
    },
    {
      "slug": "partial-cashout",
      "name": "Partial Cashout"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/aviaspark-b33/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/aviaspark-b33/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/aviaspark-b33/demand/
```

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/aviaspark-b33/
- **Public page:** https://i-gaming.tools/slot-games/aviaspark-b33/
- **Full schema:** https://i-gaming.tools/api/docs/
