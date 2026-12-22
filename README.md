# Geo Enrichment

**Location intelligence for customer growth, marketing, site selection and service coverage.**

[Visit Geo Enrichment](https://geo-enrich.1step.ai/) · [English website](https://geo-enrich.1step.ai/en/) · [Explore solutions](https://geo-enrich.1step.ai/en/solutions/) · [Create an account](https://geo-enrich.1step.ai/register)

Geo Enrichment by [1step.ai](https://1step.ai) helps businesses understand the places associated with their customers, orders and physical locations. It connects addresses with available area-level population, household, housing and other statistical indicators, giving teams a common geographic foundation for commercial decisions.

![Geo Enrichment product preview with an interactive local campaign area comparison](docs/images/product-preview.png)

*Product preview — compare local household counts and explore the context within an area.*

## How Geo Enrichment creates business value

| Business question | What you can do |
| --- | --- |
| Where are our customers concentrated? | Map customer and order distribution against local population and household characteristics. |
| Which markets have room to grow? | Identify areas with relatively low customer penetration and prioritize commercial pilots. |
| Where should the next branch or store open? | Compare candidate sites by incremental coverage, overlap with existing locations and business constraints. |
| How can we improve our network? | Evaluate openings, relocations and closures against lost and gained service coverage. |
| Where should we spend marketing budget? | Plan campaigns across geographic areas and compare results using your actual order and campaign data. |
| How should territories and service resources be allocated? | Identify gaps, overlaps and workload differences across operational areas. |
| How reliable is our address data? | Enrich CRM records, identify coarse or unmatched addresses and improve the quality of business analysis. |

These capabilities support retail and automotive networks, e-commerce, logistics, insurance operations, service providers and organizations managing customers or physical locations across multiple markets.

The public market directory currently lists 42 markets. Coverage, match precision, available statistics and analysis features vary by market, data version and account permissions. Explore the latest [global coverage](https://geo-enrich.1step.ai/en/markets/).

## Three ways to use Geo Enrichment

| Integration | How it works | Use it when |
| --- | --- | --- |
| Hosted API | Query authorized markets through a signed HTTPS API. | You want a managed service for online address enrichment. |
| Python SDK | Download and activate an approved address package and process queries in your Python application. | You want batch or in-process enrichment and local data handling. |
| Self-hosted service | Run the address enrichment service and its supporting components in your environment. | Multiple systems need a shared internal API and centrally managed data. |

The Python SDK and self-hosted option support protected local processing. With the required runtime and authorized address package installed, local SDK lookups can run offline. No separate Knowledge Space service or customer-provided external map API key is required for a supported offline SDK lookup.

Geo Enrichment returns area-level statistical context. Use profiles for aggregate analysis and business planning while respecting match precision and data limitations. Area statistics do not identify personal characteristics of an individual.

## Explore the platform

- [Business solutions](https://geo-enrich.1step.ai/en/solutions/) — customer insights, market opportunity, site selection, network optimization, campaign planning, territories, service coverage and address quality.
- [Global coverage](https://geo-enrich.1step.ai/en/markets/) — search for supported markets and match methods.
- [Pricing and trial](https://geo-enrich.1step.ai/en/pricing/) — evaluate the hosted API and request the deployment option that fits your needs.
- [API and integration documentation](https://geo-enrich.1step.ai/en/docs/) — request signing, hosted queries, SDK setup and self-hosting.
- [Privacy and address data flows](https://geo-enrich.1step.ai/en/legal/privacy/) — review the handling of address fields, query records and local processing.

Create an account to evaluate the hosted service using the available free online area-profile allowance.

## Python SDK included in this project

The [`sdk/`](sdk/) directory contains the complete open-source Geo Enrichment Python SDK, version **0.1.2**, along with its English developer guide and tests.

### Install from source

Python 3.12 or later is required. Clone this project and install the included SDK.

```sh
git clone https://github.com/onestepai/geo-enrichment.git
cd geo-enrichment
python -m pip install ./sdk
```

You can also download the prebuilt SDK wheel from the [v0.1.2 release](https://github.com/onestepai/geo-enrichment/releases/tag/v0.1.2).

### Try a hosted address query

Obtain your access credentials from the [Geo Enrichment console](https://geo-enrich.1step.ai/console) and authorize the UK market. Store the AK/SK securely in the `GEO_KYC_ACCESS_KEY_ID` and `GEO_KYC_SECRET_ACCESS_KEY` environment variables or your application's secret manager.

```python
from geo_kyc_sdk import Client, Credentials

with Client(
    "https://geo-enrich.1step.ai/geo-kyc-bff",
    Credentials.from_env(),
) as client:
    profile = client.online_profile(
        road="Downing Street",
        postcode="SW1A 2AA",
        city="London",
        country="GB",
    )
    print(profile)
```

The SDK keeps its existing distribution name `geo-kyc-sdk`, Python import path `geo_kyc_sdk`, CLI and signing format for compatibility with previously integrated applications.

### Get started with local queries

Apply for the [SDK and authorized address packages](https://geo-enrich.1step.ai/console/billing?product=packages&access=sdk), then follow the [SDK guide](sdk/README.md) to install the companion runtime, download and activate your package, and query the local index offline.

The [standalone SDK repository](https://github.com/onestepai/geo-enrichment-sdk) remains the upstream source and release history. This project includes its publicly released v0.1.2 source under `sdk/`.

## Contact and license

For product evaluations, market coverage and enterprise integration, contact [info@1step.ai](mailto:info@1step.ai).

This project's published documentation and SDK are provided under the [Apache License 2.0](LICENSE). The hosted service, separately delivered runtime and licensed reference data are subject to their applicable access and contract terms.

Copyright © 2026 1step.ai.
