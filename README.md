# Geo Enrichment

**Privacy-preserving address data enrichment and location intelligence for customer growth, marketing, site selection and service coverage.**

[Visit Geo Enrichment](https://geo-enrich.1step.ai/) · [English website](https://geo-enrich.1step.ai/en/) · [Explore solutions](https://geo-enrich.1step.ai/en/solutions/) · [Create an account](https://geo-enrich.1step.ai/register)

Geo Enrichment is a geospatial data enrichment and location intelligence platform developed by [1step.ai](https://www.1step.ai). It adds area-level demographic, household, housing and other available geographic statistics to customer, order and store addresses. Businesses can use this enriched address data in CRM analytics, market opportunity analysis, targeted marketing, retail site selection and service network planning.

**The entire address enrichment process can run inside your enterprise network.** For supported markets, original customer addresses can be redacted, matched to locally authorized geographic data and enriched with statistical area profiles using the Python SDK or a private self-hosted service. This enables businesses with strict data-residency requirements to use location intelligence without sending their customer addresses to an external service.

![Geo Enrichment product preview with an interactive local campaign area comparison](docs/images/product-preview.png)

*Product preview — compare local household counts and explore the context within an area.*

## Complete address enrichment inside your network

Many enterprises have valuable address information in their CRM, order, insurance or service systems, but their security and privacy policies restrict external processing of customer records. Geo Enrichment supports a fully local query workflow for those environments.

```mermaid
flowchart LR
    subgraph Enterprise["Customer's private network"]
        A["CRM / Orders / Customer addresses"] --> B["Local address redaction and minimization"]
        B --> C["Local address matching"]
        D["Activated address and statistical package"] --> C
        C --> E["Area profiles and match quality"]
        E --> F["Internal CRM / BI / Business applications"]
    end
    G["Authorized package delivery"] -. "Approved maintenance and installation" .-> D
```

- **Local address redaction.** Receive an original customer address within the enterprise environment and extract the minimum fields required by the market's matching policy. Raw addresses can remain inside your systems.
- **Local geographic matching.** Match the minimized address against an activated local address index. Retain the returned match precision and candidate areas.
- **Local area enrichment.** Read the associated population, household, housing and other available statistical dimensions from the authorized local reference data. Return those profiles directly to internal business applications.
- **Fully offline operation.** After the compatible runtime and supported market package are installed and activated, the SDK or self-hosted service can perform the complete query workflow without public network access. No remote geocoding or hosted API request is required for supported offline lookups.

Enterprises can download and activate authorized reference packages in an approved maintenance environment, then transfer verified packages and matching keys through their controlled import process into an isolated network. Reference updates can be administered separately from production address queries.

This deployment model gives enterprises control over where the original addresses are processed, who can access them and how enriched results are shared. Teams can create regional reports and commercial analyses using aggregate data while retaining sensitive source records within their own environment.

[Explore the private SDK](https://geo-enrich.1step.ai/en/docs/sdk/) · [Explore the self-hosted service](https://geo-enrich.1step.ai/en/docs/self-hosted/) · [Review address data flows](https://geo-enrich.1step.ai/en/legal/privacy/)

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

The local SDK defines address-index lookup strategies for 24 markets and coordinate-grid lookup strategies for 23 markets. Existing coordinates or an enterprise geocoder can supply the location for coordinate grids while area enrichment stays in the customer's own environment. Local lookup requires a compatible runtime and an authorized package. Coverage, match precision, available statistics and analysis features vary by market, data version and account permissions. Explore the latest [global coverage](https://geo-enrich.1step.ai/en/markets/).

## Three ways to use Geo Enrichment

| Integration | How it works | Use it when |
| --- | --- | --- |
| Python SDK | Redact, match and enrich addresses in-process against authorized local packages. | Sensitive CRM and batch-processing workloads must stay inside your own network. |
| Self-hosted service | Deploy a private address enrichment HTTP service and its local supporting components. | Multiple business systems need a shared internal service that can operate offline. |
| Hosted API | Query authorized markets through a signed HTTPS API. | You want a managed service for online address enrichment. |

The SDK uses an embedded local reference index. No separate Knowledge Space service, Azure Search, Azure Maps or Google Maps API key is required for a supported offline SDK lookup. The self-hosted HTTP service uses its own deployed runtime and local supporting services, including Knowledge Space and PostgreSQL.

Geo Enrichment returns area-level statistical context. Use profiles for aggregate analysis and business planning while respecting match precision and data limitations. Area statistics do not identify personal characteristics of an individual.

## Explore the platform

- [Business solutions](https://geo-enrich.1step.ai/en/solutions/) — customer insights, market opportunity, site selection, network optimization, campaign planning, territories, service coverage and address quality.
- [Global coverage](https://geo-enrich.1step.ai/en/markets/) — search for supported markets and match methods.
- [Pricing and trial](https://geo-enrich.1step.ai/en/pricing/) — evaluate the hosted API and request the deployment option that fits your needs.
- [API and integration documentation](https://geo-enrich.1step.ai/en/docs/) — request signing, hosted queries, SDK setup and self-hosting.
- [Privacy and address data flows](https://geo-enrich.1step.ai/en/legal/privacy/) — review the handling of address fields, query records and local processing.

Create an account to evaluate the hosted service using the available free online area-profile allowance.

## Frequently asked questions about address enrichment

### What is geo enrichment, and how does it differ from geocoding?

Geocoding resolves an address to a geographic location. Geo enrichment adds the population, household, housing and other available statistical characteristics of the matched area to a business record. The result includes match precision and candidate areas, so teams can assess how accurately the address relates to the geographic data. See [address matching precision](https://geo-enrich.1step.ai/en/precision/).

### Can I enrich customer addresses with demographic data entirely offline?

Yes, for supported offline markets. Install the compatible runtime and authorized address package in the enterprise environment. The Python SDK or self-hosted service can then redact original addresses, match them to a local geographic index, and retrieve area-level demographic profiles without public network access.

### Is Geo Enrichment suitable for CRM data, location analytics and site selection?

Yes. The platform adds local statistical context to customer, order and business location records. Teams can combine that context with their own approved business data to compare customer penetration, campaign areas, store coverage and service territories. The [global coverage directory](https://geo-enrich.1step.ai/en/markets/) and [business solutions](https://geo-enrich.1step.ai/en/solutions/) describe the currently available capabilities.

## Python SDK included in this project

The [`sdk/`](sdk/) directory contains the open-source Geo Enrichment Python SDK, its English developer guide and tests. The latest tagged release is **0.1.5**.

### Install from source

Python 3.12 or later is required. Clone this project and install the included SDK.

```sh
git clone https://github.com/onestepai/geo-enrichment.git
cd geo-enrichment
python -m pip install ./sdk
```

You can also download the prebuilt SDK wheel from the [v0.1.5 release](https://github.com/onestepai/geo-enrichment/releases/tag/v0.1.5).

### Redact and enrich an address entirely inside your network

Apply for the [SDK and authorized address packages](https://geo-enrich.1step.ai/console/billing?product=packages&access=sdk), then follow the [SDK guide](sdk/README.md) to install the companion runtime and activate a supported market package.

After installation, the following code can execute without external network access. The sample uses a public UK address, which is redacted and matched locally to its postcode-level reference area.

```python
from geo_kyc_sdk import Store

gb = Store("./geo-enrichment-data").open("GB")
redacted = gb.redact("10 Downing Street, London SW1A 2AA")
profile = gb.dimensions(redacted)

print(profile.status, profile.precision)
for dimension in profile.dimensions:
    print(dimension.name, dimension.description)
```

For multiple internal systems, use the [self-hosted service](https://geo-enrich.1step.ai/en/docs/self-hosted/) to make local address enrichment available through your own internal HTTP endpoint.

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

The [standalone SDK repository](https://github.com/onestepai/geo-enrichment-sdk) hosts the upstream source and release history. The source included here also supports [signed offline grid analysis](sdk/README.md#signed-offline-grid-analysis) for population, commercial and building statistics where approved packages are available.

## Contact and license

For product evaluations, market coverage and enterprise integration, contact [info@1step.ai](mailto:info@1step.ai).

This project's published documentation and SDK are provided under the [Apache License 2.0](LICENSE). The hosted service, separately delivered runtime and licensed reference data are subject to their applicable access and contract terms.

Copyright © 2026 1step.ai.
