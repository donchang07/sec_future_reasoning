# Published frozen prediction

This is a copy of the sealed public system output. Unavailable reversal scores are not measured zero probabilities. Raw captures, human forecasts and outer shadow records are kept local.

# live-forward-v2 — sealed forward evidence

Run: 8dc295c2-014e-5905-bc4b-a3f860e0d943
Cutoff / prediction: 2027-01-01T22:00:14.584921+00:00
Contract: real-world-contract-v2.0.0; mapping: semantic-mapping-v1.0.0
P0: {'definition': 'last eligible completed close, not execution quote', 'effective_at': '2026-12-30T06:30:00+00:00', 'source_refs': ['raw:5589ea3c239f77edcbac64ed1543445c6000a2bf6926cdee2e02b5573d71d8ee'], 'timeframe': '30m', 'unit': 'krw_per_share', 'value': 146200.0}

| Horizon | Up | Down | Flat | Confidence | Bottom Reversal | Top Reversal | Alignment bull/bear | Liquidity buy/sell | Decision |
|---|---:|---:|---:|---:|---:|---:|---|---|---|
| 1w | — | — | — | — | 40.0000% | 0.0000% | 0.0/0.4 | None/None | WAIT |
| 1m | — | — | — | — | 10.0000% | 20.0000% | 0.13333333333333333/0.2666666666666667 | None/None | WAIT |
| 1y | — | — | — | — | 35.0000% | 0.0000% | 0.4/0.0 | None/None | WAIT |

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
    "age_hours": 63.504051366944445,
    "authority": "public_vendor_fallback",
    "collected_at": "2027-01-01T22:00:13.713224Z",
    "excluded": {
      "incomplete": 0,
      "invalid": 0,
      "off_grid": 0
    },
    "instrument": "005935.KS",
    "latest_effective_at": "2026-12-30T06:30:00Z",
    "provider": "Yahoo Finance",
    "raw_sha256": "5589ea3c239f77edcbac64ed1543445c6000a2bf6926cdee2e02b5573d71d8ee",
    "reason": null,
    "released_at": null,
    "rows": 253,
    "source_id": "preferred_30m",
    "status": "fresh",
    "used_by_model": true
  },
  {
    "age_hours": 63.504051366944445,
    "authority": "public_vendor_fallback",
    "collected_at": "2027-01-01T22:00:14.099106Z",
    "excluded": {
      "incomplete": 0,
      "invalid": 4,
      "off_grid": 0
    },
    "instrument": "005935.KS",
    "latest_effective_at": "2026-12-30T06:30:00Z",
    "provider": "Yahoo Finance",
    "raw_sha256": "ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150",
    "reason": null,
    "released_at": null,
    "rows": 4932,
    "source_id": "preferred_daily",
    "status": "fresh",
    "used_by_model": true
  },
  {
    "age_hours": 63.504051366944445,
    "authority": "public_vendor_fallback",
    "collected_at": "2027-01-01T22:00:14.155623Z",
    "excluded": {
      "incomplete": 0,
      "invalid": 2,
      "off_grid": 0
    },
    "instrument": "005930.KS",
    "latest_effective_at": "2026-12-30T06:30:00Z",
    "provider": "Yahoo Finance",
    "raw_sha256": "a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13",
    "reason": null,
    "released_at": null,
    "rows": 4934,
    "source_id": "common_daily",
    "status": "fresh",
    "used_by_model": true
  },
  {
    "age_hours": null,
    "authority": "official_original",
    "collected_at": "2027-01-01T22:00:13.819565Z",
    "excluded": {},
    "instrument": "daily_par_yield_10y",
    "latest_effective_at": null,
    "provider": "US Treasury",
    "raw_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "reason": "source_unavailable: HTTPError: HTTP Error 404: Not Found",
    "released_at": null,
    "rows": 0,
    "source_id": "treasury_10y",
    "status": "unavailable",
    "used_by_model": false
  },
  {
    "age_hours": null,
    "authority": "public_vendor_fallback",
    "collected_at": "2027-01-01T22:00:14.290289Z",
    "excluded": {},
    "instrument": "KRW=X",
    "latest_effective_at": null,
    "provider": "Yahoo Finance",
    "raw_sha256": "d491abfb04c855aa9b0e3ec43db7a2147b77deed97004d5e57304c733dcf038d",
    "reason": "unverified_FX_daily_window_not_US_cash_session",
    "released_at": null,
    "rows": 0,
    "source_id": "usdkrw",
    "status": "unavailable",
    "used_by_model": false
  },
  {
    "age_hours": 63.504051366944445,
    "authority": "public_vendor_fallback",
    "collected_at": "2027-01-01T22:00:14.299106Z",
    "excluded": {
      "incomplete": 0,
      "invalid": 0,
      "off_grid": 0
    },
    "instrument": "%5EKS11",
    "latest_effective_at": "2026-12-30T06:30:00Z",
    "provider": "Yahoo Finance",
    "raw_sha256": "afd6e7c1308d1979384a3300c5c992c87389ef589ab591d9eea993e15d1825a1",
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
    "collected_at": "2027-01-01T22:00:14.583898Z",
    "excluded": {},
    "instrument": "DX-Y.NYB",
    "latest_effective_at": null,
    "provider": "Yahoo Finance",
    "raw_sha256": "4e18d38b5ac798d1555593b243f5ccc8a8e1a3fb0d5cccdfdb2955759b72d87f",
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
    "collected_at": "2027-01-01T22:00:14.155623Z",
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
    "collected_at": "2027-01-01T22:00:14.155623Z",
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
    "collected_at": "2027-01-01T22:00:14.155623Z",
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
    "collected_at": "2027-01-01T22:00:14.155623Z",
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
Bar boundaries: {'1d': {'count': 4932, 'last': '2026-12-30T06:30:00+00:00'}, '1mo': {'count': 239, 'last': '2026-12-31T14:59:59+00:00'}, '1w': {'count': 1042, 'last': '2027-01-01T06:30:00+00:00'}, '30m': {'count': 253, 'last': '2026-12-30T06:30:00+00:00'}}
Raw Observation timestamps, released_at (null when unknown), effective_at, collected_at and prior references are retained in the immutable journal.

## 1w
Eligibility: False; reasons: ['coverage:macro']
Coverage: {'ai_demand': 0.0, 'earnings': 0.0, 'flow': 0.0, 'macro': 0.0, 'memory': 0.0, 'price_regime': 1.0, 'supply': 0.0, 'valuation': 0.0}; confidence multiplier: 0.0
Confidence-lowering Strong Evidence: ['foreign_net_buy', 'institution_net_buy', 'us_10y_yield', 'usdkrw']
Unmapped/conflicting evidence: [{'reason': 'no_mapping_rule', 'source_field': 'kospi', 'source_ref': 'raw:afd6e7c1308d1979384a3300c5c992c87389ef589ab591d9eea993e15d1825a1'}, {'reason': 'stale', 'source_field': 'preferred_rsi_14', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_rsi_14@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_rsi_14', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_rsi_14@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_trend_alignment', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_trend_alignment@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_trend_alignment', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_trend_alignment@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_volume_z', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_volume_z@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_volume_z', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_volume_z@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_cash_begin', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_change', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_end', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_financing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_fx_cash_effect', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_investing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_profit', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_ppe_acquisition', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_revenue', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_total_assets', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_equity', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_liabilities', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': '2a766cbca78a04908254a94ee6db4cf399c87075227841ace5b04a4c4bcf2096'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'c0c0939e7fa7cef27e9ebaee19f0d1873779f63927237d87957de1d2418a2931'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'ecac01fbf10a876e4595fa8f50f574f6a2b810e3e022854ac1815d75c6ad3767'}]
E11: company=non_applicable, memory=non_applicable, industry=non_applicable
Primary/context: 30m/1d
```json
{
  "batch_id": "8dc295c2-014e-5905-bc4b-a3f860e0d943/1w/technical",
  "bearish_alignment": 0.4,
  "bullish_alignment": 0.0,
  "buy_liquidity": null,
  "evidence_refs": [
    "bars:30m",
    "bars:1d"
  ],
  "flow_effect": 0.0,
  "higher": "1d",
  "higher_wave": {
    "atr": 7803.522712623266,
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
    "bottom_neckline": 160200.0,
    "bottom_pivots": [
      4916,
      4922
    ],
    "bottom_score": 0.1,
    "rsi": 43.1552026081868,
    "sma": [
      153590.0,
      161496.66666666666,
      174795.83333333334
    ],
    "top_confirmed": false,
    "top_features": {
      "atr": false,
      "divergence": false,
      "double": true,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "top_neckline": 139200.0,
    "top_pivots": [
      4918,
      4925
    ],
    "top_score": 0.2,
    "volume_ratio": 0.8179501473664389
  },
  "primary": "30m",
  "reflexivity_effect": 0.04000000000000001,
  "regime_effect": 0.06,
  "sell_liquidity": null,
  "wave": {
    "atr": 1149.4898764548518,
    "available": true,
    "bottom_confirmed": false,
    "bottom_features": {
      "atr": true,
      "divergence": false,
      "double": false,
      "extreme": true,
      "ma": false,
      "neckline": true,
      "volume": false
    },
    "bottom_neckline": 144600.0,
    "bottom_pivots": [
      240,
      248
    ],
    "bottom_score": 0.4,
    "rsi": 42.8513417124597,
    "sma": [
      146445.0,
      151805.0,
      151837.08333333334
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
    "top_neckline": 142800.0,
    "top_pivots": [
      238,
      247
    ],
    "top_score": 0.0,
    "volume_ratio": 0.0
  }
}
```
Passed gates: []; failed gates: ['future_up', 'without_history_up', 'confidence', 'bottom_timing', 'alignment', 'liquidity', 'meta_check']
Feedback applied once: {'batch_id': '8dc295c2-014e-5905-bc4b-a3f860e0d943/1w/technical', 'flow_applied': False, 'flow_effect': 0.0, 'reflexivity_effect': 0.04000000000000001, 'regime_effect': 0.06}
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
    "hypothesis_id": "4d594ae1-ad5f-5da5-baf2-50945eb66cdd",
    "node_ids": [
      "samsung_common_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_common_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_common_price",
    "sign": 1,
    "strength": 0.405
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "samsung_preferred_price_to_preferred",
      "preferred_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "4d594ae1-ad5f-5da5-baf2-50945eb66cdd",
    "node_ids": [
      "samsung_preferred_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_preferred_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_preferred_price",
    "sign": 1,
    "strength": 0.405
  }
]
```

negative_paths (up to five; never padded)
```json
[
  {
    "confidence": 0.9025,
    "edge_ids": [
      "preferred_volume_z_to_market_regime",
      "market_regime_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "48907607-6908-5dcf-a837-8cdb3b1d6854",
    "node_ids": [
      "preferred_volume_z",
      "module:market_regime",
      "preferred_price"
    ],
    "path_id": "preferred_volume_z_to_market_regime/market_regime_to_price",
    "root_evidence_group": "preferred_volume_z",
    "sign": -1,
    "strength": 0.058956997137787535
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "preferred_rsi_14_to_market_regime",
      "market_regime_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "48907607-6908-5dcf-a837-8cdb3b1d6854",
    "node_ids": [
      "preferred_rsi_14",
      "module:market_regime",
      "preferred_price"
    ],
    "path_id": "preferred_rsi_14_to_market_regime/market_regime_to_price",
    "root_evidence_group": "preferred_rsi_14",
    "sign": -1,
    "strength": 0.019504764789478234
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
        "preferred_volume_z"
      ],
      "factor_id": "preferred_volume_z",
      "horizon": "1w",
      "operator": "gt",
      "threshold": 0.0,
      "unit": "z_score"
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
Unmapped/conflicting evidence: [{'reason': 'no_mapping_rule', 'source_field': 'kospi', 'source_ref': 'raw:afd6e7c1308d1979384a3300c5c992c87389ef589ab591d9eea993e15d1825a1'}, {'reason': 'stale', 'source_field': 'preferred_rsi_14', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_rsi_14@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_rsi_14', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_rsi_14@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_trend_alignment', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_trend_alignment@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_trend_alignment', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_trend_alignment@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_volume_z', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_volume_z@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_volume_z', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_volume_z@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_cash_begin', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_change', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_end', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_financing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_fx_cash_effect', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_investing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_profit', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_ppe_acquisition', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_revenue', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_total_assets', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_equity', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_liabilities', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': '2a766cbca78a04908254a94ee6db4cf399c87075227841ace5b04a4c4bcf2096'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'c0c0939e7fa7cef27e9ebaee19f0d1873779f63927237d87957de1d2418a2931'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'ecac01fbf10a876e4595fa8f50f574f6a2b810e3e022854ac1815d75c6ad3767'}]
E11: company=non_applicable, memory=non_applicable, industry=non_applicable
Primary/context: 1d/1w
```json
{
  "batch_id": "8dc295c2-014e-5905-bc4b-a3f860e0d943/1m/technical",
  "bearish_alignment": 0.2666666666666667,
  "bullish_alignment": 0.13333333333333333,
  "buy_liquidity": null,
  "evidence_refs": [
    "bars:1d",
    "bars:1w"
  ],
  "flow_effect": 0.0,
  "higher": "1w",
  "higher_wave": {
    "atr": 22631.525126151228,
    "available": true,
    "bottom_confirmed": false,
    "bottom_features": {
      "atr": false,
      "divergence": true,
      "double": true,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "bottom_neckline": 175500.0,
    "bottom_pivots": [
      1033,
      1039
    ],
    "bottom_score": 0.35,
    "rsi": 43.20213107750806,
    "sma": [
      173430.0,
      154215.0,
      103187.91666666667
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
    "top_neckline": 132600.0,
    "top_pivots": [
      1032,
      1037
    ],
    "top_score": 0.0,
    "volume_ratio": 0.7284175499181693
  },
  "primary": "1d",
  "reflexivity_effect": -0.010000000000000002,
  "regime_effect": -0.015,
  "sell_liquidity": null,
  "wave": {
    "atr": 7803.522712623266,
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
    "bottom_neckline": 160200.0,
    "bottom_pivots": [
      4916,
      4922
    ],
    "bottom_score": 0.1,
    "rsi": 43.1552026081868,
    "sma": [
      153590.0,
      161496.66666666666,
      174795.83333333334
    ],
    "top_confirmed": false,
    "top_features": {
      "atr": false,
      "divergence": false,
      "double": true,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "top_neckline": 139200.0,
    "top_pivots": [
      4918,
      4925
    ],
    "top_score": 0.2,
    "volume_ratio": 0.8179501473664389
  }
}
```
Passed gates: []; failed gates: ['future_up', 'without_history_up', 'confidence', 'bottom_timing', 'alignment', 'liquidity', 'meta_check']
Feedback applied once: {'batch_id': '8dc295c2-014e-5905-bc4b-a3f860e0d943/1m/technical', 'flow_applied': False, 'flow_effect': 0.0, 'reflexivity_effect': -0.010000000000000002, 'regime_effect': -0.015}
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
    "hypothesis_id": "ea3a7090-f643-51c6-a61d-64909fc90b61",
    "node_ids": [
      "samsung_common_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_common_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_common_price",
    "sign": 1,
    "strength": 0.405
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "samsung_preferred_price_to_preferred",
      "preferred_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "ea3a7090-f643-51c6-a61d-64909fc90b61",
    "node_ids": [
      "samsung_preferred_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_preferred_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_preferred_price",
    "sign": 1,
    "strength": 0.405
  }
]
```

negative_paths (up to five; never padded)
```json
[
  {
    "confidence": 0.9025,
    "edge_ids": [
      "preferred_volume_z_to_market_regime",
      "market_regime_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "68589142-bc44-533f-96d2-251813f300a6",
    "node_ids": [
      "preferred_volume_z",
      "module:market_regime",
      "preferred_price"
    ],
    "path_id": "preferred_volume_z_to_market_regime/market_regime_to_price",
    "root_evidence_group": "preferred_volume_z",
    "sign": -1,
    "strength": 0.15008199713778753
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "preferred_rsi_14_to_market_regime",
      "market_regime_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "68589142-bc44-533f-96d2-251813f300a6",
    "node_ids": [
      "preferred_rsi_14",
      "module:market_regime",
      "preferred_price"
    ],
    "path_id": "preferred_rsi_14_to_market_regime/market_regime_to_price",
    "root_evidence_group": "preferred_rsi_14",
    "sign": -1,
    "strength": 0.11062976478947824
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
        "preferred_volume_z"
      ],
      "factor_id": "preferred_volume_z",
      "horizon": "1m",
      "operator": "gt",
      "threshold": 0.0,
      "unit": "z_score"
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
Unmapped/conflicting evidence: [{'reason': 'no_mapping_rule', 'source_field': 'kospi', 'source_ref': 'raw:afd6e7c1308d1979384a3300c5c992c87389ef589ab591d9eea993e15d1825a1'}, {'reason': 'stale', 'source_field': 'preferred_rsi_14', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_rsi_14@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_rsi_14', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_rsi_14@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_trend_alignment', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_trend_alignment@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_trend_alignment', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_trend_alignment@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_volume_z', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_volume_z@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'preferred_volume_z', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#preferred_volume_z@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_cash_begin', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_change', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_cash_end', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_common_price', 'source_ref': 'raw:a7ddefa618dd27f042db8a0f155f7512db09e01f86f22eeaac9016d4199bfb13#samsung_common_price@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_financing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_fx_cash_effect', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_investing_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_cash', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_operating_profit', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_ppe_acquisition', 'source_ref': 'e553ab7d808a45001c1626adb16f7048afccb938aa486d8759f10f549b259a32'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-29T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-10-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-05T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-06T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-12T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-13T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-19T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-20T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-25T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-26T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-27T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-11-30T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-01T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-02T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-03T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-04T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-07T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-08T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-09T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-10T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-11T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-14T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-15T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-16T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-17T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-18T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-21T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-22T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-23T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-24T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_preferred_price', 'source_ref': 'raw:ccbb22d85a2b93fd43aff1846c59df7ffea17c56e3f3e1747c73e305fd74d150#samsung_preferred_price@2026-12-28T06:30:00+00:00'}, {'reason': 'stale', 'source_field': 'samsung_revenue', 'source_ref': '1b5fd170d31da759a7a8963972e35ace529d4c5f16527c99074f62a07b3b968e'}, {'reason': 'stale', 'source_field': 'samsung_total_assets', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_equity', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'samsung_total_liabilities', 'source_ref': '64221e07331629971eaaddecbc4eba0cc6524cff7487abfd91e5859c1368ee37'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': '2a766cbca78a04908254a94ee6db4cf399c87075227841ace5b04a4c4bcf2096'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'c0c0939e7fa7cef27e9ebaee19f0d1873779f63927237d87957de1d2418a2931'}, {'reason': 'stale', 'source_field': 'semiconductor_export_demand', 'source_ref': 'ecac01fbf10a876e4595fa8f50f574f6a2b810e3e022854ac1815d75c6ad3767'}]
E11: company=non_applicable, memory=non_applicable, industry=non_applicable
Primary/context: 1w/1mo
```json
{
  "batch_id": "8dc295c2-014e-5905-bc4b-a3f860e0d943/1y/technical",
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
    "atr": 31545.321702108933,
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
      216,
      233
    ],
    "bottom_score": 0.0,
    "rsi": 56.003761420898094,
    "sma": [
      126085.0,
      79305.0,
      63115.333333333336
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
      217,
      232
    ],
    "top_score": 0.1,
    "volume_ratio": 1.2571774810688496
  },
  "primary": "1w",
  "reflexivity_effect": 0.034999999999999996,
  "regime_effect": 0.0525,
  "sell_liquidity": null,
  "wave": {
    "atr": 22631.525126151228,
    "available": true,
    "bottom_confirmed": false,
    "bottom_features": {
      "atr": false,
      "divergence": true,
      "double": true,
      "extreme": false,
      "ma": false,
      "neckline": false,
      "volume": false
    },
    "bottom_neckline": 175500.0,
    "bottom_pivots": [
      1033,
      1039
    ],
    "bottom_score": 0.35,
    "rsi": 43.20213107750806,
    "sma": [
      173430.0,
      154215.0,
      103187.91666666667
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
    "top_neckline": 132600.0,
    "top_pivots": [
      1032,
      1037
    ],
    "top_score": 0.0,
    "volume_ratio": 0.7284175499181693
  }
}
```
Passed gates: []; failed gates: ['future_up', 'without_history_up', 'confidence', 'bottom_timing', 'alignment', 'liquidity', 'meta_check']
Feedback applied once: {'batch_id': '8dc295c2-014e-5905-bc4b-a3f860e0d943/1y/technical', 'flow_applied': False, 'flow_effect': 0.0, 'reflexivity_effect': 0.034999999999999996, 'regime_effect': 0.0525}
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
    "hypothesis_id": "55c6521d-e90f-563a-a84d-956f88b8302e",
    "node_ids": [
      "samsung_common_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_common_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_common_price",
    "sign": 1,
    "strength": 0.405
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "samsung_preferred_price_to_preferred",
      "preferred_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "55c6521d-e90f-563a-a84d-956f88b8302e",
    "node_ids": [
      "samsung_preferred_price",
      "module:preferred",
      "preferred_price"
    ],
    "path_id": "samsung_preferred_price_to_preferred/preferred_to_price",
    "root_evidence_group": "samsung_preferred_price",
    "sign": 1,
    "strength": 0.405
  }
]
```

negative_paths (up to five; never padded)
```json
[
  {
    "confidence": 0.9025,
    "edge_ids": [
      "preferred_volume_z_to_market_regime",
      "market_regime_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "a2fa6a54-0644-5ab3-a15c-dc5b62f82cff",
    "node_ids": [
      "preferred_volume_z",
      "module:market_regime",
      "preferred_price"
    ],
    "path_id": "preferred_volume_z_to_market_regime/market_regime_to_price",
    "root_evidence_group": "preferred_volume_z",
    "sign": -1,
    "strength": 0.06806949713778754
  },
  {
    "confidence": 0.9025,
    "edge_ids": [
      "preferred_rsi_14_to_market_regime",
      "market_regime_to_price"
    ],
    "graph_version": "fixture-dag-v1:3ca2d9a63eb0247663b7f4e2adfcf82a1fe417700ac723222b7b2ae126f096e6",
    "hypothesis_id": "a2fa6a54-0644-5ab3-a15c-dc5b62f82cff",
    "node_ids": [
      "preferred_rsi_14",
      "module:market_regime",
      "preferred_price"
    ],
    "path_id": "preferred_rsi_14_to_market_regime/market_regime_to_price",
    "root_evidence_group": "preferred_rsi_14",
    "sign": -1,
    "strength": 0.028617264789478236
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
        "preferred_volume_z"
      ],
      "factor_id": "preferred_volume_z",
      "horizon": "1y",
      "operator": "gt",
      "threshold": 0.0,
      "unit": "z_score"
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
