# 22nd December 2026

#### Agenda

1. [Action items from the last call](https://cardanoupgrades.docs.intersectmbo.org/general/hard-fork-working-group-meeting-minutes/15th-december-2026#action-items-and-next-steps) - Bosko
2. [Dijkstra era hard fork](https://cardanoupgrades.docs.intersectmbo.org/dijkstra-era/dijkstra-overview) - Bosko, all
   1. Releases
      1. [11.2.4](https://github.com/IntersectMBO/cardano-node/releases/tag/11.2.4) is released and mainnet ready ✅
      2. [11.3.0](https://github.com/IntersectMBO/cardano-node/releases/tag/11.3.0) is pre-released - Sebastian ✅
         * [Direct deposits break v1-v3 withdraw-zero](https://github.com/IntersectMBO/cardano-ledger/issues/6329)
      3. 12.0 - Sam, Sebastian
         * [Road to Node 12.0.0](https://claude.ai/artifact/WmzAJVkQJPrWKWghu3p92W?sk=NfW6DQaEPrNNo8q2yFWZHg)
   2. New constitution and guardrails governance action on mainnet ✅
      * via <a href="https://cardanoscan.io/govAction/gov_action1ugpmu8760gh6rzvugdf4kk6ae34ylgtge4esrxac9a0rrxhfze2sq9a46cv" target="_blank">Cardanoscan</a>
      * via <a href="https://adastat.net/governances/e203be1fda7a2fa1899c43535b5b5dcc6a4fa168cd73019bb82f5e319ae9165500" target="_blank">AdaStat</a>
      * via <a href="https://gov.tools/actions/gov_action1ugpmu8760gh6rzvugdf4kk6ae34ylgtge4esrxac9a0rrxhfze2sq9a46cv" target="_blank">GovTools</a>
   3. Plutus V4 (Parameter Update)
   4. Forking
      1. Testnets
         * Hard fork release candidate (11.3), later promoted to 12.0, required for Preview and Preprod hard forks.
         * Is the hard fork initiation governance action ready to be submitted to Preview?
      2. Mainnet
         * Linear Leios activation (Parameter Update) Once on Protocol Version 12, SPOs will need to register BLS keys and reach a stake threshold for the activation of the Linear Leios protocol. Parameters will then be fine tuned over a series of Parameter Update actions.
      3. Cardano’s contributors - In Memoriam in the Hard Fork metadata
   5. [Dijkstra risk log](https://docs.google.com/spreadsheets/d/1NXMFkCpqNlq8SPSgzPNi_ZYLUg25tVWU-i4yz7fQhcI/edit?gid=66373110#gid=66373110) review
   6. [Dijkstra readiness tracker](https://docs.google.com/spreadsheets/d/1C1Ai_YTqwKLHtICunzbh_o0FD9XB54Kh/edit?gid=960883614#gid=960883614) review
      1. Critical path
      2. [Readiness DevX initiative by AlwaysTrue](https://input-output-hk.github.io/devx-updates/map/dijkstra/) (interactive diagram)
      3. [Dijkstra Community Readiness GitHub View by AlwaysTrue](https://github.com/orgs/alwaystrueio/projects/1/views/1) (critical path)
   7. Node diversity
      1. [Cardano Node Diversity by Pragma](https://musik-c.github.io/cardano-node-diversity/#get-started)
      2. [Blocks produced on mainnet](https://kleioscan.com/#/mainnet/nodes)
         * cardano-node, Amaru, Dingo, cardano-bean, tsunagi
      3. Amaru
         * [SPO Pioneer Incentive](https://amaru.global/spo-pioneer-incentive/registration/)
3. Euler Scoping Working Group
   * Next meeting ?
   * **Time:** 5pm UTC
   * **Meeting link:**&#x20;
   * **Luma calendar:** [https://luma.com/calendar/cal-TMjYNpSY4huYYif](https://luma.com/calendar/cal-TMjYNpSY4huYYif)
4. PQ Readiness
5. AOB

#### Key materials

* Summary
  * **Dijkstra Era hard fork**
    * Releases
      * [11.2.4](https://github.com/IntersectMBO/cardano-node/releases/tag/11.2.4)
        * Its released as mainnet ready on 16th December
        * Lays much of the groundwork for the Dijkstra era, Linear Leios, and Peras
        * Includes fixes for memory regression observed in the 11.1.x family of releases
      * [11.3.0](https://github.com/IntersectMBO/cardano-node/releases/tag/11.3.0)
        * Pre-released on 21st December
        * Pre-release version of `cardano-node` that is not intended to be run on mainnet
        * The headline change is a **feature-complete Dijkstra era and protocol version 12** for use on upgraded testnets, including nested transactions and Leios: blocks announce endorser blocks, a committee of stake pools votes on them with BLS keys, and later blocks certify them
        * Both Dijkstra and Leios stay behind experimental flags.
        * Changes the ledger snapshot format
        * Moves the configuration to `cardano-config` format 4
        * Makes tx-submission V2 configurable
        * Prepares blocks one slot ahead
        * Updates the networking stack to `ouroboros-network` 3.0 and consensus to `ouroboros-consensus` 6.0.
      * 12.0
        * Few more fixes remain to be added
        * Earliest possible chance for a tagged version is 23rd December
        * Tag forged block headers with the node version as of CIP-0203 on [GitHub](https://github.com/IntersectMBO/cardano-node/pull/6817)
        * [Road to Node 12.0.0](https://claude.ai/artifact/WmzAJVkQJPrWKWghu3p92W?sk=NfW6DQaEPrNNo8q2yFWZHg)
    * New constitution and guardrails governance action on mainnet&#x20;
      * via <a href="https://cardanoscan.io/govAction/gov_action1ugpmu8760gh6rzvugdf4kk6ae34ylgtge4esrxac9a0rrxhfze2sq9a46cv" target="_blank">Cardanoscan</a>
      * via <a href="https://adastat.net/governances/e203be1fda7a2fa1899c43535b5b5dcc6a4fa168cd73019bb82f5e319ae9165500" target="_blank">AdaStat</a>
      * via <a href="https://gov.tools/actions/gov_action1ugpmu8760gh6rzvugdf4kk6ae34ylgtge4esrxac9a0rrxhfze2sq9a46cv" target="_blank">GovTools</a>
    * Plutus cost models
      * Will be discussed async or in the next sessions
    * Cardano Testnets
      * Preview
        * The target is to fork the Preview testnet in December with the right node version
        * If 12.0 version becomes available before Christmas on 25th December, preview fork is possible in the week of 28th December
          * There were no concerns raised with the idea of forking preview in the week of 28th December if 12.0 version becomes available in the week of 21st December
          * TSC representative Ryan Wiley (Cerkoryn) didnt raise the objection
        * The necessary step is to have the 12.0 version of the node capable of surviving the hard fork event
      * Musashi Testnet
        * Downstream tooling teams are encouraged to do the integration against 11.3.0 pre-release on Musashi Testnet
        * Week 51a of the Haskell node release (recommended for the use on Musashi) is available <a href="https://github.com/input-output-hk/ouroboros-leios/releases/tag/rc-2026w51a" target="_blank">here</a>
        * Discord channel: <a href="https://discord.com/channels/826816523368005654/1517210858365911242" target="_blank">musashi-testnet</a>
      * DijkstraNet
        * Currently running with the 11.2.4 full release
          * It includes all of the Dijkstra scope but Linear Leios (CIP-164) and Fair Min Fees (CIP-23)
          * It also allows registration of BLS keys
        * Expected to be soon fully superseded with Musashi and Preview testnets
          * Will happen as soon as the hard fork governance action is submitted on Preview
        * Advanced configuration of DijkstraNet Testnet available <a href="https://book.play.dev.cardano.org/adv-dijkstra.html" target="_blank">here</a>
        * Discord channel: <a href="https://discord.com/channels/826816523368005654/1565517149047361586" target="_blank">dijkstra-net</a>
      * SanchoNet
        * [Infrastructure Shutdown Announcement](https://discord.com/channels/826816523368005654/1141734250438197370/1585047901024030882)
        * Discord channel: <a href="https://discord.com/channels/826816523368005654/1141734250438197370" target="_blank">sanchonet</a>
    * Readiness and community engagement
      * [Daedalus Dojo 12.2.0 available](https://dojo.daedaluswallet.io/download/)
        * Daedalus Dojo is the Daedalus full-node wallet for Cardano's experimental test networks. Like Daedalus, it runs a Cardano node on your computer and keeps a full copy of the network's chain
      * <a href="https://x.com/blockfrost_io/status/2127803580904313125?a=pXtgsT1Dl3F0ovqL9ME&amp;s=20" target="_blank">Blockfrost services shutting down</a>&#x20;
        * Preview is now closed - [X announcement](https://x.com/blockfrost_io/status/2132828754124918974?a=gjhwNb_OEgULHbYCYQE\&s=20)
        * Preprod and IPFS closes in 8 days, on December 30, 2026
        * Mainnet closes January 31, 2027
        * Iagon Insights, Nexus by GeroWallet, and Demeter.Run all have compatible Blockfrost replacements available
    * Node diversity
      * [Block produced on mainnet](https://kleioscan.com/#/mainnet/nodes)
        * cardano-node, Amaru, Dingo, cardano-bean, tsunagi
      * Amaru team expects to cover [Dijkstra scope by 25th March](https://github.com/pragma-org/amaru/milestone/28)
      * [Cardano Node Diversity by Pragma](https://musik-c.github.io/cardano-node-diversity/#get-started)
    * Euler Scoping Working Group
      * **Next meeting:** 12th January
      * **Time:** 5pm UTC
      * **Meeting link:** [Google meet](https://meet.google.com/hev-ifep-bfk)
      * **Luma calendar:** [https://luma.com/calendar/cal-TMjYNpSY4huYYif](https://luma.com/calendar/cal-TMjYNpSY4huYYif)
  * Hard Fork Working Group will continue to meet once a week until the Dijkstra era hard fork work solidifies enough to mandate more alignments and sync

#### **Reference links and engagement points**

* Hard Fork Working Group communication channels
  * [Discord](https://discord.com/channels/1136727663583698984/1242097284619960411) — `#wg-hard-fork`
  * [Weekly bulletins](https://x.com/IntersectMBO)
  * [Luma calendar](https://luma.com/calendar/cal-TMjYNpSY4huYYif)
  * [Email](mailto:hard-fork@intersectmbo.org)
* [Dijkstra era | Cardano's next protocol upgrade](https://www.youtube.com/watch?v=k4x0eP_h1Qo)
* [Dijkstra Hard Fork Timeline 2026-2027 (work in progress)](https://link.excalidraw.com/l/6phE6QaVseg/3t99hYZnzEr)
* [Blocks produced on mainnet](https://kleioscan.com/#/mainnet/nodes)
* [BLS Key rotation](https://github.com/input-output-hk/ouroboros-leios/issues/1024)
* [Leios Cost Estimator](https://leios.cardano-scaling.org/cost-estimator/)
* [Dijkstra readiness tracker](https://docs.google.com/spreadsheets/d/1C1Ai_YTqwKLHtICunzbh_o0FD9XB54Kh/edit?usp=sharing\&ouid=106134819668558877362\&rtpof=true\&sd=true)
* [Readiness DevX initiative by IO](https://input-output-hk.github.io/devx-updates/map/dijkstra/)
* [Dijkstra Risk log](https://docs.google.com/spreadsheets/d/1NXMFkCpqNlq8SPSgzPNi_ZYLUg25tVWU-i4yz7fQhcI/edit?usp=sharing)
* [Dijkstra era parameters in CAP](https://cap.intersectmbo.org/#/detail/12)
* [Antithesis](https://cardanofoundation.org/blog/improving-cardano-antithesis)
* [Recording](https://drive.google.com/file/d/1suCPyjjPZyrC-9xIgBVHNgUUM9alD0kK/view?usp=drive_link)
* [Transcript](https://docs.google.com/document/d/1_j_hZk3rJBW-u6AOvI4tlrjxaYLuvU1_bNf89tikedI/edit?usp=drive_link)
* [Chat](https://drive.google.com/file/d/1Vfe0_kGvGMLF-je_d1Ji14YmwiQ3Q8dz/view?usp=drive_link)

#### **Action items and next steps**

* **Kevin/TSC:** Provide baseline to the Leios team for the hardware requirements
  * **Jeff/IO:** Provide hardware requirements
* **Bosko:** Adjust Dijkstra risk log for better visibility and risk management
