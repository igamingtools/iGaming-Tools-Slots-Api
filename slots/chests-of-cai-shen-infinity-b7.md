# Chests Of Cai Shen – Infinity

**Provider:** Pragmatic Play

> **Note:** Illustrative excerpt — values may differ. Always query the live endpoint for current data, media URLs and demo links.

## Endpoint

`GET /api/v1/slots/chests-of-cai-shen-infinity-b7/`

## Request Examples

### curl

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/chests-of-cai-shen-infinity-b7/
```

### Python (requests)

```python
import requests

r = requests.get(
    "https://i-gaming.tools/api/v1/slots/chests-of-cai-shen-infinity-b7/",
    headers={"Authorization": "Token <your-token>"},
)
data = r.json()
```

### JavaScript (fetch)

```javascript
const r = await fetch("https://i-gaming.tools/api/v1/slots/chests-of-cai-shen-infinity-b7/", {
  headers: { "Authorization": "Token <your-token>" },
});
const data = await r.json();
```

### PHP

```php
$ch = curl_init("https://i-gaming.tools/api/v1/slots/chests-of-cai-shen-infinity-b7/");
curl_setopt($ch, CURLOPT_HTTPHEADER, ["Authorization: Token <your-token>"]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$data = json_decode(curl_exec($ch), true);
```

## Illustrative Response

> Media URLs (screenshots, icons, logo) are live CDN/presigned URLs. Request the live endpoint for current values.

```json
{
  "slug": "chests-of-cai-shen-infinity-b7",
  "name": "Chests Of Cai Shen – Infinity",
  "status": "active",
  "provider": {
    "slug": "pragmatic-play",
    "name": "Pragmatic Play"
  },
  "game_category": "video_slot",
  "rtp_default": "96.50",
  "rtp_variants": [
    {
      "rtp": "96.50",
      "variant": "default",
      "is_default": true
    },
    {
      "rtp": "96.50",
      "variant": "bonus_buy",
      "is_default": false
    },
    {
      "rtp": "96.50",
      "variant": "bonus_buy",
      "is_default": false
    }
  ],
  "volatility": "high",
  "mechanic": "lines",
  "reels": 5,
  "rows": 3,
  "jackpot_type": "fixed",
  "has_bonus_buy": "yes",
  "bonus_buys": [
    {
      "label": "Fulfillment",
      "cost": "200.00",
      "is_default": true
    },
    {
      "label": "Quad",
      "cost": "750.00",
      "is_default": false
    }
  ],
  "release_date": "2026-10-26",
  "themes": [
    {
      "slug": "animals",
      "name": "Animals"
    },
    {
      "slug": "chinese",
      "name": "Chinese"
    },
    {
      "slug": "money",
      "name": "Money"
    }
  ],
  "features": [
    {
      "slug": "hold-and-spin",
      "name": "Hold and Spin"
    },
    {
      "slug": "multihold",
      "name": "Multihold"
    },
    {
      "slug": "multiplier-spots",
      "name": "Multiplier Spots"
    }
  ],
  "assets": {
    "logo_url": "<live CDN url — request the endpoint>",
    "screenshots": [
      "<live CDN url — request the endpoint>"
    ],
    "demo": {
      "page_url": "https://i-gaming.tools/slot-games/chests-of-cai-shen-infinity-b7/"
    }
  },
  "series": {
    "slug": "chests-of-cai-shen",
    "name": "Chests of Cai Shen"
  }
}
```

## Search Demand

`GET /api/v1/slots/chests-of-cai-shen-infinity-b7/demand/`

Trailing-12-month search demand for this slot, with per-country breakdown.

```bash
curl -H "Authorization: Token $TOKEN" \
  https://i-gaming.tools/api/v1/slots/chests-of-cai-shen-infinity-b7/demand/
```

**12-month volume (illustrative):** 500 · **trend:** flat

> Illustrative snapshot — query the live endpoint for current values.

| Country | 12-month volume | Trend |
|---|---|---|
| Switzerland | 30 | growing |
| Belgium | 20 | growing |
| Brazil | 20 | growing |
| Canada | 20 | growing |
| Finland | 20 | growing |
| Malaysia | 20 | growing |
| United States | 20 | growing |
| Argentina | 10 | growing |
| Australia | 10 | growing |
| Austria | 10 | growing |

> Full per-country breakdown (42 markets) via the /demand/ endpoint.

## Links

- **Live endpoint:** https://i-gaming.tools/api/v1/slots/chests-of-cai-shen-infinity-b7/
- **Public page:** https://i-gaming.tools/slot-games/chests-of-cai-shen-infinity-b7/
- **Full schema:** https://i-gaming.tools/api/docs/
