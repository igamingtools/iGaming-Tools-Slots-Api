# Neon Cash City

**Provider:** Push Gaming

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/neon-cash-city-b28/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/neon-cash-city-b28/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/neon-cash-city-b28/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/neon-cash-city-b28/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/neon-cash-city-b28/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "neon-cash-city-b28",
  "name": "Neon Cash City",
  "status": "active",
  "provider": {
    "slug": "push-gaming",
    "name": "Push Gaming"
  },
  "game_category": "video_slot",
  "rtp_default": "96.35",
  "rtp_variants": [
    {
      "rtp": "96.35",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "96.24",
      "variant": "ante_bet",
      "is_default": false
    },
    {
      "rtp": "96.33",
      "variant": "bonus_buy",
      "is_default": false
    }
  ],
  "volatility": "med_high",
  "mechanic": "cluster",
  "reels": 8,
  "rows": 8,
  "jackpot_type": "fixed",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "Random Bonus Symbols",
      "cost": "65.00",
      "is_default": true
    }
  ],
  "release_date": "2026-08-19",
  "themes": [
    {
      "slug": "money",
      "name": "Money"
    },
    {
      "slug": "neon",
      "name": "Neon"
    },
    {
      "slug": "urban",
      "name": "Urban"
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
      "page_url": "https://i-gaming.tools/slot-games/neon-cash-city-b28/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/neon-cash-city-b28/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/neon-cash-city-b28/demand/
```

**12-month volume (illustrative):** 600 · **trend:** flat

> Illustrative snapshot — query the live endpoint for current values.

| Country | 12-month volume | Trend |
|---|---|---|
| Canada | 60 | flat |
| Finland | 60 | flat |
| Switzerland | 60 | declining |
| Greece | 50 | flat |
| Belgium | 40 | declining |
| Netherlands | 30 | flat |
| Australia | 20 | growing |
| Austria | 20 | declining |
| Germany | 20 | declining |
| Ireland | 20 | declining |

> Full per-country breakdown (26 markets) via the /demand/ endpoint.

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/neon-cash-city-b28/
- **Public page:** https://i-gaming.tools/slot-games/neon-cash-city-b28/
- **Full schema:** https://i-gaming.tools/api/docs/
