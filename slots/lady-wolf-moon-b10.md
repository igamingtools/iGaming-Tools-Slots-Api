# Lady Wolf Moon

**Provider:** BGaming

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/lady-wolf-moon-b10/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/lady-wolf-moon-b10/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/lady-wolf-moon-b10/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/lady-wolf-moon-b10/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/lady-wolf-moon-b10/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "lady-wolf-moon-b10",
  "name": "Lady Wolf Moon",
  "status": "active",
  "provider": {
    "slug": "bgaming",
    "name": "BGaming"
  },
  "game_category": "video_slot",
  "rtp_default": "97.09",
  "rtp_variants": [
    {
      "rtp": "97.09",
      "variant": "default",
      "is_default": true
    }
  ],
  "volatility": "",
  "mechanic": "lines",
  "reels": 5,
  "rows": 3,
  "jackpot_type": "none",
  "has_bonus_buy": "no",
  "bonus_buys": [],
  "release_date": "2020-12-21",
  "themes": [
    {
      "slug": "animals",
      "name": "Animals"
    },
    {
      "slug": "forest",
      "name": "Forest"
    },
    {
      "slug": "werewolves",
      "name": "Werewolves"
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
      "slug": "retrigger",
      "name": "Retrigger"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/lady-wolf-moon-b10/"
    }
  },
  "series": {
    "slug": "lady-wolf-moon",
    "name": "Lady Wolf Moon"
  }
}
```

## Search Demand

`GET /api/v1/slots/lady-wolf-moon-b10/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/lady-wolf-moon-b10/demand/
```

**12-month volume (illustrative):** 3,750 · **trend:** growing · YoY +16.5%

> Illustrative snapshot — query the live endpoint for current values.

| Country | 12-month volume | Trend |
|---|---|---|
| Austria | 390 | declining |
| United Kingdom | 290 | growing |
| Switzerland | 240 | declining |
| Canada | 220 | flat |
| Australia | 190 | declining |
| Germany | 190 | growing |
| Romania | 160 | flat |
| Finland | 140 | flat |
| France | 130 | growing |
| India | 120 | growing |

> Full per-country breakdown (49 markets) via the /demand/ endpoint.

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/lady-wolf-moon-b10/
- **Public page:** https://i-gaming.tools/slot-games/lady-wolf-moon-b10/
- **Full schema:** https://i-gaming.tools/api/docs/
