# OolitheXchg
> Because someone has to trade seabed sand rights and it might as well be us

OolitheXchg is the only purpose-built marketplace for marine aggregate extraction quotas — connecting licensed deposit holders with dredging operators and coastal infrastructure developers who actually need material. It auto-generates the environmental impact statements your regulator expects, handles EU Habitats Directive compliance and UK Crown Estate licensing from a single dashboard, and closes deals that used to take six months of email chains. This changes how offshore extraction rights change hands.

## Features
- Live deposit listings with geospatial boundary overlays and licensed volume caps
- Auto-generated EIS documentation covering 47 distinct regulatory templates across UK and EU jurisdictions
- Direct integration with the UK Crown Estate licensing portal and EU MSFD reporting pipelines
- Intelligent quota matching engine that ranks buyers by extraction timeline, vessel class, and environmental standing
- Bid escrow, transfer of title, and post-extraction reporting. All in one screen.

## Supported Integrations
UK Crown Estate Portal, JNCC Marine Protected Areas API, OSPAR Commission Data Exchange, Stripe, DocuSign, Marine Traffic AIS Feed, SeabedIQ, DepositLedger, Salesforce, HarbourVault, EcoTrace, GeoConsent

## Architecture
OolitheXchg runs on a microservices architecture deployed across containerised nodes, with each domain — listings, matching, compliance, escrow — operating as an independently scalable service behind an internal gRPC mesh. Deposit geometry and spatial queries run on MongoDB because the flexibility at ingestion time outweighs everything the relational crowd will say about it. Bid state and session data live in Redis, which handles the persistence load without breaking a sweat. The EIS generation pipeline is a separate async worker fleet that pulls regulatory templates at runtime so I can ship template updates without touching the core.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.