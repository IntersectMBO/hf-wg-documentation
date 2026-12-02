# Dijkstra upgrade readiness

## Readiness and Updating this Page

Readiness is a self-attestation or via spokesperson from the community and ecosystem, facilitated at Intersect, of being technically ready for the next intra-era upgrade.

Signalling readiness is important, this allows the on-chain governance, SPOs and the Constitutional Committee, to make an informed decision voting for the governance action to enact the hard fork.

The community is encouraged to participate in updating and maintaining the status’ and details contained within this ecosystem readiness page.

You can do so by suggesting updates via this Intersect [GitHub documentation repository](https://github.com/IntersectMBO/hf-wg-documentation) see [how-to guide](https://github.com/IntersectMBO/hf-wg-documentation/blob/main/README.md#updating-hard-fork-readiness-tracker).\
\
Alternatively, if you find any information on this page incorrect or misleading please email: hard-fork@intersectmbo.org and request an update or correction.

Third, additional option, is to leave a comment in the respective tab of the [live readiness tracker](https://docs.google.com/spreadsheets/d/1C1Ai_YTqwKLHtICunzbh_o0FD9XB54Kh/edit?usp=sharing\&ouid=106134819668558877362\&rtpof=true\&sd=true).

#### **Compatibility matrix**

| Network                                                                                                                                                                                                                                                                                                     | Cardano Node                                                                                          | Cardano CLI                                                                                                          | DB-Sync                                                                                                              | Features for testing                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a href="https://leios.cardano-scaling.org/docs/testnet/getting-started/" target="_blank">MusashiNet</a>-<a href="https://book.world.dev.cardano.org/adv-musashi.html" target="_blank">Config</a>-<a href="https://discord.com/channels/826816523368005654/1517210858365911242" target="_blank">Support</a> | <a href="https://github.com/input-output-hk/ouroboros-leios/releases" target="_blank">Rc 2026w47</a>  | <a href="https://github.com/IntersectMBO/cardano-cli/releases/tag/cardano-cli-11.3.1.0" target="_blank">11.3.1.0</a> | <a href="https://github.com/input-output-hk/ouroboros-leios/releases" target="_blank">leios-prototype-w42</a>        | <p><a href="https://cips.cardano.org/cip/CIP-0050" target="_blank">CIP-50</a>, <a href="https://cips.cardano.org/cip/CIP-0118" target="_blank">CIP-118</a>, <a href="https://cips.cardano.org/cip/CIP-0167" target="_blank">CIP-167</a>, <a href="https://cips.cardano.org/cip/CIP-0176" target="_blank">CIP-176</a>, <a href="https://cips.cardano.org/cip/CIP-0181" target="_blank">CIP-181</a>, <a href="https://cips.cardano.org/cip/CIP-0164" target="_blank">CIP-164</a><br>Full Linear Leios (committee + certs)</p>                                                                    |
| DijkstraNet -<a href="https://book.world.dev.cardano.org/adv-dijkstra.html" target="_blank">Config</a>-<a href="https://discord.com/channels/826816523368005654/1565517149047361586" target="_blank">Support</a>                                                                                            | <a href="https://github.com/IntersectMBO/cardano-node/releases/tag/11.2.1" target="_blank">11.2.1</a> | <a href="https://github.com/IntersectMBO/cardano-cli/releases/tag/cardano-cli-11.6.0.0" target="_blank">11.6.0.0</a> | <a href="https://github.com/IntersectMBO/cardano-db-sync/releases/tag/dijkstra-0-0" target="_blank">dijkstra-0-0</a> | <a href="https://cips.cardano.org/cip/CIP-0050" target="_blank">CIP-50</a>, <a href="https://cips.cardano.org/cip/CIP-0112" target="_blank">CIP-112</a>, <a href="https://cips.cardano.org/cip/CIP-0118" target="_blank">CIP-118</a>, <a href="https://cips.cardano.org/cip/CIP-0159" target="_blank">CIP-159</a>, <a href="https://cips.cardano.org/cip/CIP-0167" target="_blank">CIP-167</a>, <a href="https://cips.cardano.org/cip/CIP-0176" target="_blank">CIP-176</a>, <a href="https://cips.cardano.org/cip/CIP-0181" target="_blank">CIP-181</a>, Plutus V4, SPO BLS key registrations |
| Preview -<a href="https://book.world.dev.cardano.org/env-preview.html" target="_blank">Config</a>                                                                                                                                                                                                           | <a href="https://github.com/IntersectMBO/cardano-node/releases/tag/11.1.3" target="_blank">11.1.3</a> | <a href="https://github.com/IntersectMBO/cardano-cli/releases/tag/cardano-cli-11.2.3.0" target="_blank">11.2.3.0</a> | <a href="https://github.com/IntersectMBO/cardano-db-sync/releases/tag/13.8.0.0" target="_blank">13.8.0.0</a>         | Awaiting node 11.3 release and clearance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Preprod -<a href="https://book.world.dev.cardano.org/env-preprod.html" target="_blank">Config</a>                                                                                                                                                                                                           | <a href="https://github.com/IntersectMBO/cardano-node/releases/tag/11.1.3" target="_blank">11.1.3</a> | <a href="https://github.com/IntersectMBO/cardano-cli/releases/tag/cardano-cli-11.2.3.0" target="_blank">11.2.3.0</a> | <a href="https://github.com/IntersectMBO/cardano-db-sync/releases/tag/13.8.0.0" target="_blank">13.8.0.0</a>         | Awaiting node 11.3 release and clearance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Mainnet -<a href="https://book.world.dev.cardano.org/env-mainnet.html" target="_blank">Config</a>                                                                                                                                                                                                           | <a href="https://github.com/IntersectMBO/cardano-node/releases/tag/11.1.3" target="_blank">11.1.3</a> | <a href="https://github.com/IntersectMBO/cardano-cli/releases/tag/cardano-cli-11.2.3.0" target="_blank">11.2.3.0</a> | <a href="https://github.com/IntersectMBO/cardano-db-sync/releases/tag/13.8.0.0" target="_blank">13.8.0.0</a>         | Awaiting node 11.3 release and clearance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

Dijkstra era features monitor on [the kleioscan page](https://kleioscan.com/#/dijkstra/dijkstra)

#### **Overall readiness status** 🔴

[Hard Fork Initiation Submission policy](https://cardanoupgrades.docs.intersectmbo.org/overview/hardfork-initation-submission-policy)

[Live readiness tracker](https://docs.google.com/spreadsheets/d/1C1Ai_YTqwKLHtICunzbh_o0FD9XB54Kh/edit?usp=sharing\&ouid=106134819668558877362\&rtpof=true\&sd=true)

| Workstream                                                                                                                                                       | RAG status | Last update |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ----------- |
| [Core Infrastructure Components](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#core-infrastructure-components)   | 🟠         |             |
| [Testnets and Governance Actions](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#testnets-and-governance-actions) | 🔴         |             |
| [SPOs](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#spos)                                                       | 🔴         |             |
| [Exchanges](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#exchanges)                                             | 🔴         |             |
| [Tooling](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#tooling)                                                 | 🔴         |             |
| [Wallets](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#wallets)                                                 | 🔴         |             |
| [Partner-chains + Scalability](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#partner-chains--scalability)        | 🔴         |             |
| [Node Implementations](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#node-implementations)                       | 🔴         |             |
| [DApps & Projects](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#dapps-and-projects)                             | 🔴         |             |
| [Block Explorers](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#block-explorers)                                 | 🔴         |             |
| [Guidelines](https://cardanoupgrades.docs.intersectmbo.org/van-rossem-upgrade/van-rossem-upgrade-readiness#guidelines)                                           | 🔴         |             |

⚪ Not started\
🟠 Attention needed\
🟢 Normal\
🔴 Significantly affected

## Core Infrastructure Components <a href="#core-infrastructure-components" id="core-infrastructure-components"></a>

Core infrastructure encompasses all technologies included within the Cardano Haskell Node, as well as some key tools.

Spokesperson: Geoff Watson / Brandon Wolf / Samuel Leathers

<table><thead><tr><th width="273">Name</th><th width="476">Status</th></tr></thead><tbody><tr><td>Ledger</td><td><mark style="color:$warning;">In Progress</mark></td></tr><tr><td>Consensus</td><td><mark style="color:$warning;">In Progress</mark></td></tr><tr><td>Network</td><td><mark style="color:$warning;">In Progress</mark></td></tr><tr><td>Plutus Core</td><td><mark style="color:$warning;">In Progress</mark></td></tr><tr><td>Performance and Tracing</td><td><mark style="color:$warning;">In Progress</mark></td></tr><tr><td>Pre-Release Node</td><td><mark style="color:$warning;">In Progress</mark></td></tr><tr><td>Cardano CLI, API &#x26; Node Integration</td><td><mark style="color:$warning;">In Progress</mark></td></tr><tr><td>Full Mainnet Ready Release</td><td><mark style="color:$warning;">In Progress</mark></td></tr><tr><td>DB-Sync</td><td><mark style="color:$warning;">In Progress</mark></td></tr></tbody></table>

***

### Testnets and Governance Actions

Spokesperson: Elena

#### Testnets

<table><thead><tr><th width="355">Network</th><th width="583">Status</th></tr></thead><tbody><tr><td>SanchoNet</td><td></td></tr><tr><td>DijkstraNet</td><td>Forked on 2nd November with 11.2 (everything but Linear Leios and Fair Min Fees)</td></tr><tr><td>Preview</td><td></td></tr><tr><td>PreProd</td><td></td></tr></tbody></table>

#### Governance Actions

<table><thead><tr><th width="167">Network</th><th width="161">Action</th><th width="215">Status</th><th>View via</th></tr></thead><tbody><tr><td>SanchoNet</td><td>Cost model update</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>SanchoNet</td><td>Hard fork</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>DijkstraNet</td><td>Cost model update</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>DijkstraNet</td><td>Hard fork</td><td><mark style="color:$info;">Done on 2nd November with 11.2 (everything but Linear Leios and Fair Min Fees)</mark></td><td></td></tr><tr><td>Preview</td><td>Cost model update</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Preview</td><td>Hard fork</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>PreProd</td><td>Cost model update</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>PreProd</td><td>Hard fork</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Mainnet</td><td>Cost model update</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Mainnet</td><td>Hard fork</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr></tbody></table>

***

### SPOs

Spokesperson: Markus Gufler / Matthew Capps

<table><thead><tr><th width="251">Pool Management Suite</th><th width="254.93359375">Status</th><th>Notes</th></tr></thead><tbody><tr><td>JorManager</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>CFD</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>SPOs adoption</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>CIP-155 SRV Registry</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr></tbody></table>

* Nodes reporting version 12 (according to pooltool.io) - X% (<mark style="color:$info;">**Not started**</mark>)

***

### Exchanges

Spokesperson: Michiel Bellen / Kartik Iyer

All exchanges notified and engaged (<mark style="color:$info;">**Not started**</mark>)

Cexplorer hard fork readiness (<mark style="color:$danger;">**to be added once ready**</mark>)

<mark style="color:$info;">**X%**</mark>

(based on liquidity stake)

***

### Tooling

Spokesperson: TBD

**Tools**

Spokesperson: Bosko Majdanac

<table><thead><tr><th width="274">Tools</th><th width="206">Status</th><th>Notes</th></tr></thead><tbody><tr><td>cardano-wallet</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/cardano-foundation/cardano-wallet/releases">release repository</a>)</td></tr><tr><td>Rosetta</td><td><mark style="color:$info;">Deprecated</mark></td><td>(<a href="https://github.com/cardano-foundation/cardano-rosetta/releases">release repository</a>)</td></tr><tr><td>Rosetta-Java</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/cardano-foundation/cardano-rosetta-java/releases/tag/1.1.5">release repository</a>)</td></tr><tr><td>GraphQL</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/cardano-foundation/cardano-graphql/releases">release repository</a>)</td></tr><tr><td>cntools (guild-operators)</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/cardano-community/guild-operators/blob/alpha/docs/Scripts/cntools-changelog.md">change log</a>)</td></tr><tr><td>SPO Scripts (@gitmachtl)</td><td><mark style="color:$warning;">In Progress</mark></td><td>(<a href="https://github.com/gitmachtl/scripts/releases">release repository</a>)</td></tr><tr><td>Ogmios</td><td>Reached out</td><td>(Intersect forked version <a href="https://github.com/IntersectMBO/ogmios/">release repository</a>.<br>Cardano Solutions original<br><a href="https://github.com/CardanoSolutions/ogmios/releases/tag/v7.0.0">Ogmios</a>)</td></tr></tbody></table>

**Libraries**

Spokesperson: TBD

<table><thead><tr><th width="287">Library</th><th width="210">Status</th><th>Notes</th></tr></thead><tbody><tr><td>Aiken</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/aiken-lang/aiken/releases">release repository</a>)</td></tr><tr><td>Blaze Cardano</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/butaneprotocol/blaze-cardano/releases">release repository</a>)</td></tr><tr><td>Cardano Serialization Library</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/Emurgo/cardano-serialization-lib/releases">release repository</a>)</td></tr><tr><td>Cardano Multiplatform Library</td><td><mark style="color:$info;">N/A</mark></td><td>(<a href="https://github.com/dcSpark/cardano-multiplatform-lib/releases">release repository</a>)</td></tr><tr><td>Cardano JavaScript SDK</td><td><mark style="color:$info;">N/A</mark></td><td>(<a href="https://github.com/input-output-hk/cardano-js-sdk/releases">release repository</a>)</td></tr><tr><td>Pallas</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/txpipe/pallas/releases">release repository</a>)</td></tr><tr><td>Cardano Transaction Library</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/Plutonomicon/cardano-transaction-lib/">release repository</a>)</td></tr><tr><td>MeshSDK</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/MeshJS/mesh/releases">release repository</a>)</td></tr><tr><td>Lucid Evolution</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/Anastasia-Labs/lucid-evolution/releases">release repository</a>)</td></tr><tr><td>Scalus</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/scalus3/scalus/releases">release repository</a>)</td></tr><tr><td>UTxO RPC</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr></tbody></table>

**Indexers**

Spokesperson: TBD

<table><thead><tr><th width="233">Indexers</th><th width="314">Status</th><th>Notes</th></tr></thead><tbody><tr><td>Kupo</td><td>Reached out</td><td>(<a href="https://github.com/IntersectMBO/kupo/">release repository</a>)</td></tr><tr><td>Oura</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/txpipe/oura/releases">release repository</a>)</td></tr><tr><td>Scrolls</td><td><mark style="color:$info;">Deprecated</mark></td><td>(<a href="https://github.com/txpipe/scrolls/releases">release repository</a>)</td></tr><tr><td>DB-Sync</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/IntersectMBO/cardano-db-sync/releases/tag/13.6.0.4">release repository</a>)</td></tr><tr><td>Carp</td><td><mark style="color:$info;">N/A</mark></td><td>(<a href="https://github.com/dcSpark/carp/releases">release repository</a>)</td></tr></tbody></table>

**Higher Level Tooling**

Spokesperson: TBD

<table><thead><tr><th width="221">Tools</th><th width="214">Status</th><th>Notes</th></tr></thead><tbody><tr><td>Blockfrost</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/blockfrost">repository</a>)</td></tr><tr><td>Koios</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/cardano-community/koios-artifacts/releases">release repository</a>)</td></tr><tr><td>Maestro</td><td><mark style="color:$info;">Not started</mark></td><td>(<a href="https://github.com/maestro-org">repository</a>)</td></tr></tbody></table>

***

### Wallets

Wallet readiness is tracked against their integration against Cardano Node versions, as well as self-reported readiness.

Spokesperson: TBD

**Light Wallets**

<table><thead><tr><th width="232">Wallet</th><th width="280.94921875">Highlevel Status</th><th>Notes</th></tr></thead><tbody><tr><td>Eternl</td><td><mark style="color:$warning;">In Progress</mark></td><td></td></tr><tr><td>Eternl (mobile)</td><td><mark style="color:$warning;">In Progress</mark></td><td></td></tr><tr><td>Lace</td><td><mark style="color:$warning;">In Progress</mark></td><td></td></tr><tr><td>Nufi</td><td><mark style="color:$warning;">In Progress</mark></td><td></td></tr><tr><td>Vespr</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Tokeo</td><td><mark style="color:$info;">N/A</mark></td><td>No active development, handover expected</td></tr><tr><td>Yoroi</td><td><mark style="color:$info;">Deprecated</mark></td><td></td></tr><tr><td>Typhon</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Nami</td><td><mark style="color:$info;">N/A - no longer maintained</mark></td><td></td></tr><tr><td>Flint</td><td><mark style="color:$info;">N/A - no longer maintained</mark></td><td></td></tr><tr><td>Medusa</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>GameChanger</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr></tbody></table>

**Hardware Wallets**

<table><thead><tr><th width="251">Wallet</th><th width="256.0859375">Status</th><th>Notes</th></tr></thead><tbody><tr><td>Trezor</td><td>Reached out</td><td></td></tr><tr><td>Ledger</td><td><mark style="color:$warning;">In Progress</mark></td><td></td></tr><tr><td>Keystone</td><td>Reached out</td><td></td></tr><tr><td>Tangem</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr></tbody></table>

#### Full Node / CLI Wallets

<table><thead><tr><th width="251">Wallet</th><th width="254.93359375">Status</th><th>Notes</th></tr></thead><tbody><tr><td>Daedalus</td><td>Reached out</td><td></td></tr><tr><td>AdaLite</td><td><mark style="color:$warning;">In Progress</mark></td><td></td></tr></tbody></table>

***

### Partner-chains + Scalability

Spokesperson: Bosko

<table><thead><tr><th width="251">Project</th><th>Status</th><th>Notes</th></tr></thead><tbody><tr><td>Partner-chains Toolkit</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Midnight</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Hydra</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Hydrozoa</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Sundial</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Midgard</td><td><mark style="color:$info;">N/A</mark></td><td></td></tr><tr><td>Gummiworm</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Mithril</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Apex Fusion</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr></tbody></table>

***

### Node Implementations

Spokesperson: Bosko

<table><thead><tr><th width="251">Implementation</th><th width="248">Status</th><th>Notes</th></tr></thead><tbody><tr><td>Amaru</td><td><mark style="color:$warning;">In Progress</mark></td><td></td></tr><tr><td>Dingo</td><td><mark style="color:$warning;">In Progress</mark></td><td>Leios and Dijkstra supported<br><a href="https://docs.blinklabs.io/guides/dingo/001-dingo/">Dingo guides and docs</a><br><a href="https://treasury.blinklabs.io/">Roadmap &#x26; Reports</a></td></tr><tr><td>Gerolamo</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Dolos</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Haskell node</td><td><mark style="color:$warning;">In Progress</mark></td><td><a href="https://tracker.chap.intersectmbo.org/">CHaP Release Tracker</a></td></tr><tr><td>Yano</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Scalus</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Dugite</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Tsunagi</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Cardano Bean</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Razor</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Cardamom</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Turbocardano</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr></tbody></table>

***

### DApps & Projects

DApp and project readiness is tracked against self reported readiness.

Spokesperson: Leonard Hegarty, Bosko Majdanac

{% hint style="warning" %}
DApps listed on this page are self-attested by the community, to add your DApp please email **hard-fork@intersectmbo.org** or raise a pull request to this public repository via [Github/HF-WG-Documentation](https://github.com/IntersectMBO/hf-wg-documentation/issues/new) ([see how-to](https://github.com/IntersectMBO/hf-wg-documentation?tab=readme-ov-file#contributing))
{% endhint %}

| Name             | Status                                        | Notes |
| ---------------- | --------------------------------------------- | ----- |
| Book.io/Stuff.io | <mark style="color:$info;">Not started</mark> |       |
| Danogo           | <mark style="color:$info;">Not started</mark> |       |
| DripDropz        | <mark style="color:$info;">Not started</mark> |       |
| Fluid Tokens     | <mark style="color:$info;">Not started</mark> |       |
| Genius Yield     | <mark style="color:$info;">Not started</mark> |       |
| Levvy Finance    | <mark style="color:$info;">Not started</mark> |       |
| Minswap          | <mark style="color:$info;">Not started</mark> |       |
| Snekdotfun       | <mark style="color:$info;">Not started</mark> |       |
| Splash           | <mark style="color:$info;">Not started</mark> |       |
| SundaeSwap       | <mark style="color:$info;">Not started</mark> |       |
| Tempo            | <mark style="color:$info;">Not started</mark> |       |
| UnFrack.it       | <mark style="color:$info;">Not started</mark> |       |
| USDM             | <mark style="color:$info;">Not started</mark> |       |
| Wanchain         | <mark style="color:$info;">Not started</mark> |       |
| WingRiders       | <mark style="color:$info;">Not started</mark> |       |
| Strike Finance   | <mark style="color:$info;">Not started</mark> |       |
| Liqwid           | <mark style="color:$info;">Not started</mark> |       |
| Butan            | <mark style="color:$info;">Not started</mark> |       |
| USDCx            | <mark style="color:$info;">Not started</mark> |       |
| Dune             | <mark style="color:$info;">Not started</mark> |       |
| Pyth             | <mark style="color:$info;">Not started</mark> |       |
| CSwap            | <mark style="color:$info;">Not started</mark> |       |
| Indigo           | <mark style="color:$info;">Not started</mark> |       |
| Vyfinance        | <mark style="color:$info;">Not started</mark> |       |
| Wayup            | <mark style="color:$info;">Not started</mark> |       |
| DexHunter        | <mark style="color:$info;">Not started</mark> |       |
| MuesliSwap       | <mark style="color:$info;">Not started</mark> |       |
| Ada anvil        | <mark style="color:$info;">Not started</mark> |       |
| Orcfax           | <mark style="color:$info;">Not started</mark> |       |
| Reed Finance     | <mark style="color:$info;">Not started</mark> |       |
| NOWNodes         | <mark style="color:$info;">Not started</mark> |       |
| RealFi           | <mark style="color:$info;">Not started</mark> |       |

***

### Block Explorers

<table><thead><tr><th width="251">Name</th><th width="248">Status</th><th>Notes</th></tr></thead><tbody><tr><td>Cexplorer</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Adastat</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>Cardanoscan</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>PoolTool</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>CGov</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td>GovTool</td><td><mark style="color:$info;">Not started</mark></td><td></td></tr></tbody></table>

***

### Guidelines

<table><thead><tr><th width="251">Name</th><th width="248">Status</th><th>Notes</th></tr></thead><tbody><tr><td><a href="https://docs.spojapanguild.net/cardano/setup/node-setup/">A Japanese Guideline</a></td><td><mark style="color:$info;">Not started</mark></td><td></td></tr><tr><td><a href="https://developers.cardano.org/">developers.cardano.org</a></td><td><mark style="color:$info;">Not started</mark></td><td>SPO and operator docs</td></tr><tr><td><a href="https://docs.cardano.org/developer-resources/release-notes/comp-matrix">Compatibility matrix</a></td><td><mark style="color:$info;">Not started</mark></td><td></td></tr></tbody></table>

***

### **Ratification Readiness**

Taken from here (<mark style="color:$danger;">**to be linked**</mark>)

<table><thead><tr><th width="293.09375">Item</th><th>Status</th><th>Notes</th></tr></thead><tbody><tr><td>No major holidays or events - tech teams ready to respond and support to issues</td><td></td><td></td></tr><tr><td>Preview Testnet hard forked - 42 epochs</td><td></td><td></td></tr><tr><td>PreProd Testnet hard forked - 3 epochs</td><td></td><td></td></tr><tr><td>SPO readiness - 80% stake measure by pool tool</td><td></td><td></td></tr><tr><td>Exchange readiness - 80% by liquidity</td><td></td><td></td></tr><tr><td>DApp/Defi readiness - 80% of top 20 projects</td><td></td><td></td></tr><tr><td>Tooling readiness - 80% of named tools</td><td></td><td></td></tr><tr><td>Wallet readiness - 80% of top 15</td><td></td><td></td></tr></tbody></table>
