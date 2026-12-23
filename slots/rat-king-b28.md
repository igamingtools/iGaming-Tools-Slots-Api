# Rat King

**Provider:** Push Gaming

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/rat-king-b28/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/rat-king-b28/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/rat-king-b28/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/rat-king-b28/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/rat-king-b28/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "rat-king-b28",
  "name": "Rat King",
  "status": "active",
  "provider": {
    "slug": "push-gaming",
    "name": "Push Gaming"
  },
  "game_category": "video_slot",
  "rtp_default": "96.30",
  "rtp_variants": [
    {
      "rtp": "96.30",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "96.34",
      "variant": "ante_bet",
      "is_default": false
    },
    {
      "rtp": "96.58",
      "variant": "bonus_buy",
      "is_default": false
    }
  ],
  "volatility": "medium",
  "mechanic": "cluster",
  "reels": 6,
  "rows": 6,
  "jackpot_type": "none",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "3 Scatters",
      "cost": "100.00",
      "is_default": true
    },
    {
      "label": "4 Scatters",
      "cost": "250.00",
      "is_default": false
    }
  ],
  "release_date": "2023-07-27",
  "themes": [
    {
      "slug": "arcade",
      "name": "Arcade"
    },
    {
      "slug": "rats",
      "name": "Rats"
    },
    {
      "slug": "sweets",
      "name": "Sweets"
    }
  ],
  "features": [
    {
      "slug": "ante_bet",
      "name": "Ante Bet"
    },
    {
      "slug": "cluster_pays",
      "name": "Cluster Pays"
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
      "page_url": "https://i-gaming.tools/slot-games/rat-king-b28/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/rat-king-b28/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/rat-king-b28/demand/
```

**12-month volume (illustrative):** 1,720 · **trend:** growing · YoY +18.6%

> Illustrative snapshot — query the live endpoint for current values.

| Country | 12-month volume | Trend |
|---|---|---|
| Canada | 400 | flat |
| Finland | 200 | growing |
| Greece | 130 | flat |
| Denmark | 110 | flat |
| Hungary | 110 | declining |
| Netherlands | 110 | flat |
| Brazil | 70 | flat |
| United Kingdom | 70 | growing |
| Switzerland | 60 | flat |
| United States | 60 | growing |

> Full per-country breakdown (29 markets) via the /demand/ endpoint.

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/rat-king-b28/
- **Public page:** https://i-gaming.tools/slot-games/rat-king-b28/
- **Full schema:** https://i-gaming.tools/api/docs/
