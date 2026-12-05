# Published frozen prediction

This is a copy of the sealed public system output. Unavailable reversal scores are not measured zero probabilities. Raw captures, human forecasts and outer shadow records are kept local.

# live-forward-v2 — sealed forward evidence

Run: 1ae5ef42-0cdd-56c5-bb5a-70bc5dfc08aa
Cutoff / prediction: 2026-12-05T22:00:13.452927+00:00
Contract: real-world-contract-v2.0.0; mapping: semantic-mapping-v1.0.0
P0: {'definition': 'last eligible completed close, not execution quote', 'effective_at': '2026-12-04T06:30:00+00:00', 'source_refs': ['raw:78525a8b9c21c79f0735af6c01871df8e1e1cc82546537f222f5e63510386dbe'], 'timeframe': '30m', 'unit': 'krw_per_share', 'value': 156000.0}

| Horizon | Up | Down | Flat | Confidence | Bottom Reversal | Top Reversal | Alignment bull/bear | Liquidity buy/sell | Decision |
|---|---:|---:|---:|---:|---:|---:|---|---|---|
| 1w | — | — | — | — | 10.0000% | 45.0000% | 0.13333333333333333/0.2666666666666667 | None/None | WAIT |
| 1m | — | — | — | — | 0.0000% | 0.0000% | 0.26666666666666666/0.13333333333333336 | None/None | WAIT |
| 1y | — | — | — | — | 20.0000% | 0.0000% | 0.4/0.0 | None/None | WAIT |

## Feedback probability (Up / Down / Flat)
| Horizon | Before | After | Delta pp |
|---|---|---|---|
| 1w | insufficient_evidence | insufficient_evidence | None |
| 1m | insufficient_evidence | insufficient_evidence | None |
| 1y | insufficient_evidence | insufficient_evidence | None |

## Sources / freshness
```json
[
  {
    "age_hours": 39.50373692416667,
    "authority": "public_vendor_fallback",
    "collected_at": "2026-12-05T22:00:12.608654Z",
    "excluded": {
      "incomplete": 0,
      "invalid": 2,
      "off_grid": 0
    },
    "instrument": "005935.KS",
    "latest_effective_at": "2026-12-04T06:30:00Z",
    "provider": "Yahoo Finance",
    "raw_sha256": "78525a8b9c21c79f0735af6c01871df8e1e1cc82546537f222f5e63510386dbe",
    "reason": null,
    "released_at": null,
    "rows": 263,
    "source_id": "preferred_30m",
    "status": "fresh",
    "used_by_model": true
  },
  {
    "age_hours": 39.50373692416667,
    "authority": "public_vendor_fallback",
    "collected_at": "2026-12-05T22:00:12.921309Z",
    "excluded": {
      "incomplete": 0,
      "invalid": 4,
      "off_grid": 0
    },
    "instrument": "005935.KS",
    "latest_effective_at": "2026-12-04T06:30:00Z",
    "provider": "Yahoo Finance",
    "raw_sha256": "ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0",
    "reason": null,
    "released_at": null,
    "rows": 4933,
    "source_id": "preferred_daily",
    "status": "fresh",
    "used_by_model": true
  },
  {
    "age_hours": 39.50373692416667,
    "authority": "public_vendor_fallback",
    "collected_at": "2026-12-05T22:00:12.971408Z",
    "excluded": {
      "incomplete": 0,
      "invalid": 2,
      "off_grid": 0
    },
    "instrument": "005930.KS",
    "latest_effective_at": "2026-12-04T06:30:00Z",
    "provider": "Yahoo Finance",
    "raw_sha256": "702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051",
    "reason": null,
    "released_at": null,
    "rows": 4935,
    "source_id": "common_daily",
    "status": "fresh",
    "used_by_model": true
  },
  {
    "age_hours": null,
    "authority": "official_original",
    "collected_at": "2026-12-05T22:00:13.192437Z",
    "excluded": {},
    "instrument": "daily_par_yield_10y",
    "latest_effective_at": null,
    "provider": "US Treasury",
    "raw_sha256": "cda4ef1c03a198c8d4f157aa191b7d36a981ddbf363bb12651c87c79341c125e",
    "reason": "target_session_not_available_or_source_market_holiday",
    "released_at": null,
    "rows": 0,
    "source_id": "treasury_10y",
    "status": "unavailable",
    "used_by_model": false
  },
  {
    "age_hours": null,
    "authority": "public_vendor_fallback",
    "collected_at": "2026-12-05T22:00:13.096921Z",
    "excluded": {},
    "instrument": "KRW=X",
    "latest_effective_at": null,
    "provider": "Yahoo Finance",
    "raw_sha256": "6f1d9174209c05a9cfbb83c53ef987fab32490170d7086a2268ed9a9b87ea335",
    "reason": "unverified_FX_daily_window_not_US_cash_session",
    "released_at": null,
    "rows": 0,
    "source_id": "usdkrw",
    "status": "unavailable",
    "used_by_model": false
  },
  {
    "age_hours": 39.50373692416667,
    "authority": "public_vendor_fallback",
    "collected_at": "2026-12-05T22:00:13.397390Z",
    "excluded": {
      "incomplete": 0,
      "invalid": 0,
      "off_grid": 0
    },
    "instrument": "%5EKS11",
    "latest_effective_at": "2026-12-04T06:30:00Z",
    "provider": "Yahoo Finance",
    "raw_sha256": "a5960d73f56f2eb7e44ba1cf2fe645a123293f408dcbad90bc8808788daa745b",
    "reason": null,
    "released_at": null,
    "rows": 245,
    "source_id": "kospi",
    "status": "fresh",
    "used_by_model": false
  },
  {
    "age_hours": null,
    "authority": "public_vendor_fallback",
    "collected_at": "2026-12-05T22:00:13.451926Z",
    "excluded": {},
    "instrument": "DX-Y.NYB",
    "latest_effective_at": null,
    "provider": "Yahoo Finance",
    "raw_sha256": "e9435feb569dd84bc2d6f209a166b830c2f451fc6850ea53e8185ef7fa8731dd",
    "reason": "unverified_DXY_cash_close_not_ICE_futures_settlement",
    "released_at": null,
    "rows": 0,
    "source_id": "dxy",
    "status": "unavailable",
    "used_by_model": false
  },
  {
    "age_hours": null,
    "authority": "unavailable",
    "collected_at": "2026-12-05T22:00:13.096921Z",
    "excluded": {},
    "instrument": "foreign_net_buy",
    "latest_effective_at": null,
    "provider": "not_connected",
    "raw_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "reason": "ValueError: No verified source credentials/series; unavailable",
    "released_at": null,
    "rows": 0,
    "source_id": "foreign_net_buy",
    "status": "unavailable",
    "used_by_model": false
  },
  {
    "age_hours": null,
    "authority": "unavailable",
    "collected_at": "2026-12-05T22:00:13.096921Z",
    "excluded": {},
    "instrument": "institution_net_buy",
    "latest_effective_at": null,
    "provider": "not_connected",
    "raw_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "reason": "ValueError: No verified source credentials/series; unavailable",
    "released_at": null,
    "rows": 0,
    "source_id": "institution_net_buy",
    "status": "unavailable",
    "used_by_model": false
  },
  {
    "age_hours": null,
    "authority": "unavailable",
    "collected_at": "2026-12-05T22:00:13.096921Z",
    "excluded": {},
    "instrument": "program_net_buy",
    "latest_effective_at": null,
    "provider": "not_connected",
    "raw_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "reason": "ValueError: No verified source credentials/series; unavailable",
    "released_at": null,
    "rows": 0,
    "source_id": "program_net_buy",
    "status": "unavailable",
    "used_by_model": false
  },
  {
    "age_hours": null,
    "authority": "unavailable",
    "collected_at": "2026-12-05T22:00:13.096921Z",
    "excluded": {},
    "instrument": "dram_contract_asp",
    "latest_effective_at": null,
    "provider": "not_connected",
    "raw_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "reason": "ValueError: No verified source credentials/series; unavailable",
    "released_at": null,
    "rows": 0,
    "source_id": "dram_contract_asp",
    "status": "unavailable",
    "used_by_model": false
  }
]
```
Document statuses: {'dram_spot': 'unavailable: URLError: source unavailable', 'exports_10': 'stale', 'exports_20': 'stale', 'exports_month': 'stale', 'krx_access': 'documentation_only; foreign/institution/program unavailable; no approved data API response', 'samsung_bs': 'stale', 'samsung_cf': 'stale', 'samsung_soi': 'stale'}
Bar boundaries: {'1d': {'count': 4933, 'last': '2026-12-04T06:30:00+00:00'}, '1mo': {'count': 239, 'last': '2026-11-30T14:59:59+00:00'}, '1w': {'count': 1043, 'last': '2026-12-04T06:30:00+00:00'}, '30m': {'count': 263, 'last': '2026-12-04T06:30:00+00:00'}}
Raw Observation timestamps, released_at (null when unknown), effective_at, collected_at and prior references are retained in the immutable journal.

## 1w
Eligibility: False; reasons: ['coverage:macro']
Coverage: {'ai_demand': 0.0, 'earnings': 0.0, 'flow': 0.0, 'macro': 0.0, 'memory': 0.0, 'price_regime': 1.0, 'supply': 0.0, 'valuation': 0.0}; confidence multiplier: 0.0
Confidence-lowering Strong Evidence: ['foreign_net_buy', 'institution_net_buy', 'us_10y_yield', 'usdkrw']
Unmapped/conflicting evidence: [{'reason': 'no_mapping_rule', 'source_field': 'kospi', 'source_ref': 'raw:a5960d73f56f2eb7e44ba1cf2fe645a123293f408dcbad90bc8808788daa745b'}, {'reason': 'stale', 'source_field': 'preferred_rsi_14', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#preferred_rsi_14@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_trend_alignment', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#preferred_trend_alignment@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_volume_z', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#preferred_volume_z@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_cash_begin', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_change', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_end', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_financing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_fx_cash_effect', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_investing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_profit', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_ppe_acquisition', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_revenue', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_total_assets', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_equity', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_liabilities', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': '2a766cbca78a04908254a94ee6db4cf399c87075227841ace5b04a4c4bcf2096'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'c0c0939e7fa7cef27e9ebaee19f0d1873779f63927237d87957de1d2418a2931'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'ecac01fbf10a876e4595fa8f50f574f6a2b810e3e022854ac1815d75c6ad3767'}]
E11: company=non_applicable, memory=non_applicable, industry=non_applicable
Primary/context: 30m/1d
```json
{
  "batch_id": "1ae5ef42-0cdd-56c5-bb5a-70bc5dfc08aa/1w/technical",
  "bearish_alignment": 0.2666666666666667,
  "bullish_alignment": 0.13333333333333333,
  "buy_liquidity": null,
  "evidence_refs": [
    "bars:30m",
    "bars:1d"
  ],
  "flow_effect": 0.0,
  "higher": "1d",
  "higher_wave": {
    "atr": 10948.155810342238,
    "available": true,
    "bottom_confirmed": false,
    "bottom_features": {
      "atr": false,
      "divergence": false,
      "double": false,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "bottom_neckline": 175500.0,
    "bottom_pivots": [
      4912,
      4925
    ],
    "bottom_score": 0.0,
    "rsi": 48.311814301168994,
    "sma": [
      154405.0,
      174926.66666666666,
      183659.16666666666
    ],
    "top_confirmed": false,
    "top_features": {
      "atr": false,
      "divergence": false,
      "double": false,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "top_neckline": 135100.0,
    "top_pivots": [
      4917,
      4924
    ],
    "top_score": 0.0,
    "volume_ratio": 1.500739445663788
  },
  "primary": "30m",
  "reflexivity_effect": -0.03500000000000001,
  "regime_effect": -0.05250000000000001,
  "sell_liquidity": null,
  "wave": {
    "atr": 2530.9935490990874,
    "available": true,
    "bottom_confirmed": false,
    "bottom_features": {
      "atr": true,
      "divergence": false,
      "double": false,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "bottom_neckline": 166500.0,
    "bottom_pivots": [
      237,
      249
    ],
    "bottom_score": 0.1,
    "rsi": 34.81182586062221,
    "sma": [
      164422.5,
      160160.83333333334,
      150804.16666666666
    ],
    "top_confirmed": false,
    "top_features": {
      "atr": false,
      "divergence": false,
      "double": false,
      "extreme": true,
      "ma": true,
      "neckline": true,
      "volume": false
    },
    "top_neckline": 163200.0,
    "top_pivots": [
      242,
      251
    ],
    "top_score": 0.45000000000000007,
    "volume_ratio": 0.0
  }
}
```
Passed gates: []; failed gates: ['future_up', 'without_history_up', 'confidence', 'bottom_timing', 'alignment', 'liquidity', 'meta_check']
Feedback applied once: {'batch_id': '1ae5ef42-0cdd-56c5-bb5a-70bc5dfc08aa/1w/technical', 'flow_applied': False, 'flow_effect': 0.0, 'reflexivity_effect': -0.03500000000000001, 'regime_effect': -0.05250000000000001}
Memory module state (coverage/semantic diagnostic, no invented graph route): {'conflict': 0.0, 'family_scores': {'dram_contract_asp': None, 'dram_spot_price': None, 'hbm_demand': None, 'hbm_price': None, 'memory_bit_shipment': None, 'memory_inventory': None, 'semiconductor_export_momentum': None}, 'negative_families': [], 'positive_families': [], 'root_contributions': {}, 'score': None, 'unknown_families': ['dram_contract_asp', 'dram_spot_price', 'hbm_demand', 'hbm_price', 'memory_inventory', 'memory_bit_shipment', 'semiconductor_export_momentum']}

positive_paths (up to five; never padded)
```json
[
  {
    "confidence": 0.9025,
    "edge_ids": [
      "samsung_common_price_to_preferred",
      "preferred_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "aa4b39c8-3763-586a-892d-a7aec05ca06b",
    "node_ids": [
      "samsung_common_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_common_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_common_price",
    "sign": 1,
    "strength": 0.6075
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "samsung_preferred_price_to_preferred",
      "preferred_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "aa4b39c8-3763-586a-892d-a7aec05ca06b",
    "node_ids": [
      "samsung_preferred_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_preferred_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_preferred_price",
    "sign": 1,
    "strength": 0.6075
  }
]
```

negative_paths (up to five; never padded)
```json
[
  {
    "confidence": 0.9025,
    "edge_ids": [
      "preferred_rsi_14_to_market_regime",
      "market_regime_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "18159091-0b36-50ff-9921-2868f65b6b1c",
    "node_ids": [
      "preferred_rsi_14",
      "module:market_regime",
      "preferred_price"
    ],
    "path_id": "preferred_rsi_14_to_market_regime/market_regime_to_price",
    "root_evidence_group": "preferred_rsi_14",
    "sign": -1,
    "strength": 0.16176076040132792
  }
]
```

### Probability contribution reconstruction
Probability withheld. No prior is relabeled as a forecast; no numeric feedback delta exists.

### What Would Change My Mind
```json
{
  "failed_gates": [
    "future_up",
    "without_history_up",
    "confidence",
    "bottom_timing",
    "alignment",
    "liquidity",
    "meta_check"
  ],
  "falsifiers": [
    {
      "evidence_refs": [
        "samsung_common_price"
      ],
      "factor_id": "samsung_common_price",
      "horizon": "1w",
      "operator": "lt",
      "threshold": 65000.0,
      "unit": "krw_per_share"
    },
    {
      "evidence_refs": [
        "samsung_preferred_price"
      ],
      "factor_id": "samsung_preferred_price",
      "horizon": "1w",
      "operator": "lt",
      "threshold": 52000.0,
      "unit": "krw_per_share"
    },
    {
      "evidence_refs": [
        "preferred_rsi_14"
      ],
      "factor_id": "preferred_rsi_14",
      "horizon": "1w",
      "operator": "gt",
      "threshold": 50.0,
      "unit": "rsi"
    }
  ],
  "missing_coverage": [
    "coverage:macro"
  ],
  "missing_strong": [
    "foreign_net_buy",
    "institution_net_buy",
    "us_10y_yield",
    "usdkrw"
  ]
}
```
Resolve these evidence/gate conditions in a NEW run. This prediction will not be rewritten.

## 1m
Eligibility: False; reasons: ['coverage:macro', 'coverage:memory', 'coverage:earnings']
Coverage: {'ai_demand': 0.0, 'earnings': 0.0, 'flow': 0.0, 'macro': 0.0, 'memory': 0.0, 'price_regime': 1.0, 'supply': 0.0, 'valuation': 0.0}; confidence multiplier: 0.0
Confidence-lowering Strong Evidence: ['dram_contract_asp', 'foreign_net_buy', 'hbm_demand', 'hbm_price', 'institution_net_buy', 'samsung_eps', 'samsung_eps_revision', 'samsung_operating_margin', 'us_10y_yield', 'usdkrw']
Unmapped/conflicting evidence: [{'reason': 'no_mapping_rule', 'source_field': 'kospi', 'source_ref': 'raw:a5960d73f56f2eb7e44ba1cf2fe645a123293f408dcbad90bc8808788daa745b'}, {'reason': 'stale', 'source_field': 'preferred_rsi_14', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#preferred_rsi_14@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_trend_alignment', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#preferred_trend_alignment@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_volume_z', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#preferred_volume_z@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_cash_begin', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_change', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_end', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_financing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_fx_cash_effect', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_investing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_profit', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_ppe_acquisition', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_revenue', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_total_assets', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_equity', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_liabilities', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': '2a766cbca78a04908254a94ee6db4cf399c87075227841ace5b04a4c4bcf2096'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'c0c0939e7fa7cef27e9ebaee19f0d1873779f63927237d87957de1d2418a2931'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'ecac01fbf10a876e4595fa8f50f574f6a2b810e3e022854ac1815d75c6ad3767'}]
E11: company=non_applicable, memory=non_applicable, industry=non_applicable
Primary/context: 1d/1w
```json
{
  "batch_id": "1ae5ef42-0cdd-56c5-bb5a-70bc5dfc08aa/1m/technical",
  "bearish_alignment": 0.13333333333333336,
  "bullish_alignment": 0.26666666666666666,
  "buy_liquidity": null,
  "evidence_refs": [
    "bars:1d",
    "bars:1w"
  ],
  "flow_effect": 0.0,
  "higher": "1w",
  "higher_wave": {
    "atr": 25830.316489136432,
    "available": true,
    "bottom_confirmed": false,
    "bottom_features": {
      "atr": false,
      "divergence": false,
      "double": true,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "bottom_neckline": 220000.0,
    "bottom_pivots": [
      1024,
      1038
    ],
    "bottom_score": 0.2,
    "rsi": 45.344593590606145,
    "sma": [
      179945.0,
      149366.66666666666,
      100084.58333333333
    ],
    "top_confirmed": false,
    "top_features": {
      "atr": false,
      "divergence": false,
      "double": false,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "top_neckline": 154400.0,
    "top_pivots": [
      1032,
      1037
    ],
    "top_score": 0.0,
    "volume_ratio": 1.1960215886921655
  },
  "primary": "1d",
  "reflexivity_effect": 0.0,
  "regime_effect": 0.0,
  "sell_liquidity": null,
  "wave": {
    "atr": 10948.155810342238,
    "available": true,
    "bottom_confirmed": false,
    "bottom_features": {
      "atr": false,
      "divergence": false,
      "double": false,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "bottom_neckline": 175500.0,
    "bottom_pivots": [
      4912,
      4925
    ],
    "bottom_score": 0.0,
    "rsi": 48.311814301168994,
    "sma": [
      154405.0,
      174926.66666666666,
      183659.16666666666
    ],
    "top_confirmed": false,
    "top_features": {
      "atr": false,
      "divergence": false,
      "double": false,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "top_neckline": 135100.0,
    "top_pivots": [
      4917,
      4924
    ],
    "top_score": 0.0,
    "volume_ratio": 1.500739445663788
  }
}
```
Passed gates: []; failed gates: ['future_up', 'without_history_up', 'confidence', 'bottom_timing', 'alignment', 'liquidity', 'meta_check']
Feedback applied once: {'batch_id': '1ae5ef42-0cdd-56c5-bb5a-70bc5dfc08aa/1m/technical', 'flow_applied': False, 'flow_effect': 0.0, 'reflexivity_effect': 0.0, 'regime_effect': 0.0}
Memory module state (coverage/semantic diagnostic, no invented graph route): {'conflict': 0.0, 'family_scores': {'dram_contract_asp': None, 'dram_spot_price': None, 'hbm_demand': None, 'hbm_price': None, 'memory_bit_shipment': None, 'memory_inventory': None, 'semiconductor_export_momentum': None}, 'negative_families': [], 'positive_families': [], 'root_contributions': {}, 'score': None, 'unknown_families': ['dram_contract_asp', 'dram_spot_price', 'hbm_demand', 'hbm_price', 'memory_inventory', 'memory_bit_shipment', 'semiconductor_export_momentum']}

positive_paths (up to five; never padded)
```json
[
  {
    "confidence": 0.9025,
    "edge_ids": [
      "samsung_common_price_to_preferred",
      "preferred_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "4399588b-8238-5532-9ba3-fb88348c4ada",
    "node_ids": [
      "samsung_common_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_common_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_common_price",
    "sign": 1,
    "strength": 0.6075
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "samsung_preferred_price_to_preferred",
      "preferred_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "4399588b-8238-5532-9ba3-fb88348c4ada",
    "node_ids": [
      "samsung_preferred_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_preferred_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_preferred_price",
    "sign": 1,
    "strength": 0.6075
  }
]
```

negative_paths (up to five; never padded)
```json
[
  {
    "confidence": 0.9025,
    "edge_ids": [
      "preferred_rsi_14_to_market_regime",
      "market_regime_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "c7fa382c-d954-53e8-8b89-d504304a8067",
    "node_ids": [
      "preferred_rsi_14",
      "module:market_regime",
      "preferred_price"
    ],
    "path_id": "preferred_rsi_14_to_market_regime/market_regime_to_price",
    "root_evidence_group": "preferred_rsi_14",
    "sign": -1,
    "strength": 0.034185760401327876
  }
]
```

### Probability contribution reconstruction
Probability withheld. No prior is relabeled as a forecast; no numeric feedback delta exists.

### What Would Change My Mind
```json
{
  "failed_gates": [
    "future_up",
    "without_history_up",
    "confidence",
    "bottom_timing",
    "alignment",
    "liquidity",
    "meta_check"
  ],
  "falsifiers": [
    {
      "evidence_refs": [
        "samsung_common_price"
      ],
      "factor_id": "samsung_common_price",
      "horizon": "1m",
      "operator": "lt",
      "threshold": 65000.0,
      "unit": "krw_per_share"
    },
    {
      "evidence_refs": [
        "samsung_preferred_price"
      ],
      "factor_id": "samsung_preferred_price",
      "horizon": "1m",
      "operator": "lt",
      "threshold": 52000.0,
      "unit": "krw_per_share"
    },
    {
      "evidence_refs": [
        "preferred_rsi_14"
      ],
      "factor_id": "preferred_rsi_14",
      "horizon": "1m",
      "operator": "gt",
      "threshold": 50.0,
      "unit": "rsi"
    }
  ],
  "missing_coverage": [
    "coverage:macro",
    "coverage:memory",
    "coverage:earnings"
  ],
  "missing_strong": [
    "dram_contract_asp",
    "foreign_net_buy",
    "hbm_demand",
    "hbm_price",
    "institution_net_buy",
    "samsung_eps",
    "samsung_eps_revision",
    "samsung_operating_margin",
    "us_10y_yield",
    "usdkrw"
  ]
}
```
Resolve these evidence/gate conditions in a NEW run. This prediction will not be rewritten.

## 1y
Eligibility: False; reasons: ['hard_missing:samsung_total_assets', 'hard_missing:samsung_total_equity', 'hard_missing:samsung_total_liabilities', 'coverage:macro', 'coverage:memory', 'coverage:earnings', 'memory_family_quorum']
Coverage: {'ai_demand': 0.0, 'earnings': 0.0, 'flow': 0.0, 'macro': 0.0, 'memory': 0.0, 'price_regime': 1.0, 'supply': 0.0, 'valuation': 0.0}; confidence multiplier: 0.0
Confidence-lowering Strong Evidence: ['bit_supply', 'cxmt_memory_capacity', 'dram_contract_asp', 'equity_discount_rate', 'fab_capacity', 'gpu_demand_growth', 'hbm_demand', 'hbm_price', 'hyperscaler_capex', 'memory_bit_shipment', 'memory_inventory', 'new_capacity', 'samsung_eps', 'samsung_eps_revision', 'samsung_forward_per', 'samsung_free_cash_flow', 'samsung_operating_cash', 'samsung_operating_margin', 'us_10y_yield', 'usdkrw', 'yield_rate']
Unmapped/conflicting evidence: [{'reason': 'no_mapping_rule', 'source_field': 'kospi', 'source_ref': 'raw:a5960d73f56f2eb7e44ba1cf2fe645a123293f408dcbad90bc8808788daa745b'}, {'reason': 'stale', 'source_field': 'preferred_rsi_14', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#preferred_rsi_14@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_trend_alignment', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#preferred_trend_alignment@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_volume_z', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#preferred_volume_z@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_cash_begin', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_change', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_end', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-09-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:702226a0495d571a22a2700088d3206bb05baadd16ebe3e659af4e1befdbc051#samsung_common_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_financing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_fx_cash_effect', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_investing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_profit', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_ppe_acquisition', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-09-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ff9d42f01de6f2f804b36894ddc9e9feda03dfe12fad1795558018ebb2fd7bc0#samsung_preferred_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_revenue', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_total_assets', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_equity', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_liabilities', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': '2a766cbca78a04908254a94ee6db4cf399c87075227841ace5b04a4c4bcf2096'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'c0c0939e7fa7cef27e9ebaee19f0d1873779f63927237d87957de1d2418a2931'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'ecac01fbf10a876e4595fa8f50f574f6a2b810e3e022854ac1815d75c6ad3767'}]
E11: company=non_applicable, memory=non_applicable, industry=non_applicable
Primary/context: 1w/1mo
```json
{
  "batch_id": "1ae5ef42-0cdd-56c5-bb5a-70bc5dfc08aa/1y/technical",
  "bearish_alignment": 0.0,
  "bullish_alignment": 0.4,
  "buy_liquidity": null,
  "evidence_refs": [
    "bars:1w",
    "bars:1mo"
  ],
  "flow_effect": 0.0,
  "higher": "1mo",
  "higher_wave": {
    "atr": 31310.34644877471,
    "available": true,
    "bottom_confirmed": false,
    "bottom_features": {
      "atr": false,
      "divergence": false,
      "double": false,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "bottom_neckline": 243500.0,
    "bottom_pivots": [
      217,
      234
    ],
    "bottom_score": 0.0,
    "rsi": 58.87698758977638,
    "sma": [
      121117.5,
      78055.0,
      62135.833333333336
    ],
    "top_confirmed": false,
    "top_features": {
      "atr": false,
      "divergence": false,
      "double": false,
      "extreme": true,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "top_neckline": 44000.0,
    "top_pivots": [
      218,
      233
    ],
    "top_score": 0.1,
    "volume_ratio": 1.34784814277387
  },
  "primary": "1w",
  "reflexivity_effect": 0.020000000000000004,
  "regime_effect": 0.03,
  "sell_liquidity": null,
  "wave": {
    "atr": 25830.316489136432,
    "available": true,
    "bottom_confirmed": false,
    "bottom_features": {
      "atr": false,
      "divergence": false,
      "double": true,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "bottom_neckline": 220000.0,
    "bottom_pivots": [
      1024,
      1038
    ],
    "bottom_score": 0.2,
    "rsi": 45.344593590606145,
    "sma": [
      179945.0,
      149366.66666666666,
      100084.58333333333
    ],
    "top_confirmed": false,
    "top_features": {
      "atr": false,
      "divergence": false,
      "double": false,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "top_neckline": 154400.0,
    "top_pivots": [
      1032,
      1037
    ],
    "top_score": 0.0,
    "volume_ratio": 1.1960215886921655
  }
}
```
Passed gates: []; failed gates: ['future_up', 'without_history_up', 'confidence', 'bottom_timing', 'alignment', 'liquidity', 'meta_check']
Feedback applied once: {'batch_id': '1ae5ef42-0cdd-56c5-bb5a-70bc5dfc08aa/1y/technical', 'flow_applied': False, 'flow_effect': 0.0, 'reflexivity_effect': 0.020000000000000004, 'regime_effect': 0.03}
Memory module state (coverage/semantic diagnostic, no invented graph route): {'conflict': 0.0, 'family_scores': {'dram_contract_asp': None, 'dram_spot_price': None, 'hbm_demand': None, 'hbm_price': None, 'memory_bit_shipment': None, 'memory_inventory': None, 'semiconductor_export_momentum': None}, 'negative_families': [], 'positive_families': [], 'root_contributions': {}, 'score': None, 'unknown_families': ['dram_contract_asp', 'dram_spot_price', 'hbm_demand', 'hbm_price', 'memory_inventory', 'memory_bit_shipment', 'semiconductor_export_momentum']}

positive_paths (up to five; never padded)
```json
[
  {
    "confidence": 0.9025,
    "edge_ids": [
      "samsung_common_price_to_preferred",
      "preferred_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "b88e74f2-59a9-5726-9191-9a1998dac533",
    "node_ids": [
      "samsung_common_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_common_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_common_price",
    "sign": 1,
    "strength": 0.6075
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "samsung_preferred_price_to_preferred",
      "preferred_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "b88e74f2-59a9-5726-9191-9a1998dac533",
    "node_ids": [
      "samsung_preferred_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_preferred_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_preferred_price",
    "sign": 1,
    "strength": 0.6075
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "preferred_rsi_14_to_market_regime",
      "market_regime_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "b88e74f2-59a9-5726-9191-9a1998dac533",
    "node_ids": [
      "preferred_rsi_14",
      "module:market_regime",
      "preferred_price"
    ],
    "path_id": "preferred_rsi_14_to_market_regime/market_regime_to_price",
    "root_evidence_group": "preferred_rsi_14",
    "sign": 1,
    "strength": 0.03871423959867212
  }
]
```

negative_paths (up to five; never padded)
```json
[]
```

### Probability contribution reconstruction
Probability withheld. No prior is relabeled as a forecast; no numeric feedback delta exists.

### What Would Change My Mind
```json
{
  "failed_gates": [
    "future_up",
    "without_history_up",
    "confidence",
    "bottom_timing",
    "alignment",
    "liquidity",
    "meta_check"
  ],
  "falsifiers": [
    {
      "evidence_refs": [
        "samsung_common_price"
      ],
      "factor_id": "samsung_common_price",
      "horizon": "1y",
      "operator": "lt",
      "threshold": 65000.0,
      "unit": "krw_per_share"
    },
    {
      "evidence_refs": [
        "samsung_preferred_price"
      ],
      "factor_id": "samsung_preferred_price",
      "horizon": "1y",
      "operator": "lt",
      "threshold": 52000.0,
      "unit": "krw_per_share"
    },
    {
      "evidence_refs": [
        "preferred_rsi_14"
      ],
      "factor_id": "preferred_rsi_14",
      "horizon": "1y",
      "operator": "gt",
      "threshold": 50.0,
      "unit": "rsi"
    }
  ],
  "missing_coverage": [
    "hard_missing:samsung_total_assets",
    "hard_missing:samsung_total_equity",
    "hard_missing:samsung_total_liabilities",
    "coverage:macro",
    "coverage:memory",
    "coverage:earnings",
    "memory_family_quorum"
  ],
  "missing_strong": [
    "bit_supply",
    "cxmt_memory_capacity",
    "dram_contract_asp",
    "equity_discount_rate",
    "fab_capacity",
    "gpu_demand_growth",
    "hbm_demand",
    "hbm_price",
    "hyperscaler_capex",
    "memory_bit_shipment",
    "memory_inventory",
    "new_capacity",
    "samsung_eps",
    "samsung_eps_revision",
    "samsung_forward_per",
    "samsung_free_cash_flow",
    "samsung_operating_cash",
    "samsung_operating_margin",
    "us_10y_yield",
    "usdkrw",
    "yield_rate"
  ]
}
```
Resolve these evidence/gate conditions in a NEW run. This prediction will not be rewritten.

## Findings for the next PDCA
- Data timing bug fix; model/graph/weights/thresholds unchanged.
- Treasury effective time is approximate 15:30 ET with date precision; release time unknown.
- Unverified FX/DXY daily close unavailable; new US equity and oil diagnostics do not enter reasoning.
- Calibration remains unvalidated; reversal scores are not calibrated probabilities.
- OP-F02: prior-close intraday bars remain subject to frozen freshness, including midday exceptions.
