# US SEC Registered Investment Advisers CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Registered Investment Adviser RIA v2 Directory** (24,177 total rows across US SEC registered investment adviser and wealth management lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=us-ria-wealth-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US SEC Registered Investment Advisers"
```

## Sample Schema

Columns: `adviser`, `crd_number`, `city`, `state_name`, `aum_display`, `accounts`, `employees`, `client_types`, `fee_structure`, `service_provider`, `website`, `source_url`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/us-ria-wealth-v2-lists/sec-registered
* Browse the complete family catalog: https://specstream.ai/data/us-ria-wealth-v2-lists
* Pricing comparison (Private Fund Custodian Data Preqin Alternative 2026): https://specstream.ai/private-fund-custodian-data-preqin-alternative-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
