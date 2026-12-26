# Samurai's Katana

**Provider:** Push Gaming

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/samurai-s-katana-b28/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/samurai-s-katana-b28/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/samurai-s-katana-b28/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/samurai-s-katana-b28/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/samurai-s-katana-b28/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "samurai-s-katana-b28",
  "name": "Samurai's Katana",
  "status": "active",
  "provider": {
    "slug": "push-gaming",
    "name": "Push Gaming"
  },
  "game_category": "video_slot",
  "rtp_default": "96.32",
  "rtp_variants": [
    {
      "rtp": "96.32",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "96.12",
      "variant": "bonus_buy",
      "is_default": false
    },
    {
      "rtp": "96.19",
      "variant": "bonus_buy",
      "is_default": false
    }
  ],
  "volatility": "high",
  "mechanic": "lines",
  "reels": 5,
  "rows": 4,
  "jackpot_type": "none",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "2 Wild Stacks",
      "cost": "18.80",
      "is_default": true
    },
    {
      "label": "3 Wild Stacks",
      "cost": "83.00",
      "is_default": false
    }
  ],
  "release_date": "2024-03-20",
  "themes": [
    {
      "slug": "cyberpunk",
      "name": "Cyberpunk"
    },
    {
      "slug": "japanese",
      "name": "Japanese"
    },
    {
      "slug": "neon",
      "name": "Neon"
    }
  ],
  "features": [
    {
      "slug": "free_spins",
      "name": "Free Spins"
    },
    {
      "slug": "gamble",
      "name": "Gamble"
    },
    {
      "slug": "nudge",
      "name": "Nudge"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/samurai-s-katana-b28/"
    }
  }
}
```

## Search Demand

`GET /api/v1/slots/samurai-s-katana-b28/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/samurai-s-katana-b28/demand/
```

**12-month volume (illustrative):** 270 · **trend:** declining · YoY -50.9%

> Illustrative snapshot — query the live endpoint for current values.

| Country | 12-month volume | Trend |
|---|---|---|
| Sweden | 60 | flat |
| Switzerland | 60 | growing |
| Finland | 40 | flat |
| Greece | 20 | flat |
| Netherlands | 20 | growing |
| Norway | 20 | growing |
| Brazil | 10 | flat |
| Bulgaria | 10 | growing |
| Denmark | 10 | flat |
| Romania | 10 | flat |

> Full per-country breakdown (11 markets) via the /demand/ endpoint.

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/samurai-s-katana-b28/
- **Public page:** https://i-gaming.tools/slot-games/samurai-s-katana-b28/
- **Full schema:** https://i-gaming.tools/api/docs/
