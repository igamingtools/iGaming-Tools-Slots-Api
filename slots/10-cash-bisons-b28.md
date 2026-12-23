# 10 Cash Bisons

**Provider:** Push Gaming

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/10-cash-bisons-b28/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/10-cash-bisons-b28/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/10-cash-bisons-b28/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/10-cash-bisons-b28/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/10-cash-bisons-b28/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "10-cash-bisons-b28",
  "name": "10 Cash Bisons",
  "status": "active",
  "provider": {
    "slug": "push-gaming",
    "name": "Push Gaming"
  },
  "game_category": "video_slot",
  "rtp_default": "96.29",
  "rtp_variants": [
    {
      "rtp": "96.29",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "96.43",
      "variant": "bonus_buy",
      "is_default": false
    },
    {
      "rtp": "94.37",
      "variant": "operator_config",
      "is_default": false
    }
  ],
  "volatility": "med_low",
  "mechanic": "lines",
  "reels": 5,
  "rows": null,
  "jackpot_type": "fixed",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "Random Free Spins",
      "cost": "85.00",
      "is_default": true
    }
  ],
  "release_date": "2025-08-27",
  "themes": [
    {
      "slug": "animals",
      "name": "Animals"
    },
    {
      "slug": "buffalo",
      "name": "Buffalo"
    }
  ],
  "features": [
    {
      "slug": "adjustable-grid",
      "name": "Adjustable Grid"
    },
    {
      "slug": "adjustable-paylines",
      "name": "Adjustable Paylines"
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
      "page_url": "https://i-gaming.tools/slot-games/10-cash-bisons-b28/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/10-cash-bisons-b28/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/10-cash-bisons-b28/demand/
```

**12-month volume (illustrative):** 460 · **trend:** growing · YoY +170.6%

> Illustrative snapshot — query the live endpoint for current values.

| Country | 12-month volume | Trend |
|---|---|---|
| Canada | 60 | growing |
| Germany | 50 | declining |
| Greece | 40 | flat |
| Italy | 40 | declining |
| Denmark | 30 | flat |
| Netherlands | 30 | declining |
| Finland | 20 | flat |
| India | 20 | flat |
| Latvia | 20 | flat |
| New Zealand | 20 | flat |

> Full per-country breakdown (21 markets) via the /demand/ endpoint.

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/10-cash-bisons-b28/
- **Public page:** https://i-gaming.tools/slot-games/10-cash-bisons-b28/
- **Full schema:** https://i-gaming.tools/api/docs/
