# 15th December 2026

#### Agenda

1. [Action items from the last call](https://cardanoupgrades.docs.intersectmbo.org/general/hard-fork-working-group-meeting-minutes/8th-december-2026#action-items-and-next-steps) - Bosko
2. [Dijkstra era hard fork](https://cardanoupgrades.docs.intersectmbo.org/dijkstra-era/dijkstra-overview) - Bosko, all
   1. Releases
      1. [11.2.4](https://github.com/IntersectMBO/cardano-node/releases/tag/11.2.4) is pre-released
      2. 11.3 - Sebastian
         * [Direct deposits break v1-v3 withdraw-zero](https://github.com/IntersectMBO/cardano-ledger/issues/6329)
   2. Constitutional amendments - [Dijkstra era parameters in CAP - v10](https://cap.intersectmbo.org/#/detail/12)
      1. Go/no-go discussion/decision on mainnet submission
   3. Plutus V4 (Parameter Update)
      1. Parameter Committee got the cost model parameters from the Plutus team, which are to be used for V1-V4
      2. Review needed before preparing the governance action
   4. Forking
      1. Testnets
         * Hard fork release candidate (11.3), later promoted to 12.0, required for Preview and Preprod hard forks.
      2. Mainnet
         * Linear Leios activation (Parameter Update) Once on Protocol Version 12, SPOs will need to register BLS keys and reach a stake threshold for the activation of the Linear Leios protocol. Parameters will then be fine tuned over a series of Parameter Update actions.
      3. Cardano’s contributors - In Memoriam in the Hard Fork metadata
   5. [Dijkstra risk log](https://docs.google.com/spreadsheets/d/1NXMFkCpqNlq8SPSgzPNi_ZYLUg25tVWU-i4yz7fQhcI/edit?gid=66373110#gid=66373110) review
   6. [Dijkstra readiness tracker](https://docs.google.com/spreadsheets/d/1C1Ai_YTqwKLHtICunzbh_o0FD9XB54Kh/edit?gid=960883614#gid=960883614) review
      1. Critical path
      2. [Readiness DevX initiative by AlwaysTrue](https://input-output-hk.github.io/devx-updates/map/dijkstra/) (interactive diagram)
      3. [Dijkstra Community Readiness GitHub View by AlwaysTrue](https://github.com/orgs/alwaystrueio/projects/1/views/1) (critical path)
      4. [Mesh 2.0 released](https://x.com/meshsdk/status/2128448857642062326)
   7. Node diversity
      1. [Cardano Node Diversity by Pragma](https://musik-c.github.io/cardano-node-diversity/#get-started)
      2. [Blocks produced on mainnet](https://kleioscan.com/#/mainnet/nodes)
         * cardano-node, Amaru, Dingo, cardano-bean, tsunagi
      3. Amaru
         * [SPO Pioneer Incentive](https://amaru.global/spo-pioneer-incentive/registration/)
      4. Scala 3 Cardano node
         * [Synced mainnet from genesis to tip: 26h 21m](https://x.com/scasplte2/status/2128247805861143009?s=19)
3. Euler Scoping Working Group
   * Next meeting today
   * **Time:** 5pm UTC
   * **Meeting link:** [Google meet](https://meet.google.com/fzz-dsnz-mdv)
   * **Luma calendar:** [https://luma.com/calendar/cal-TMjYNpSY4huYYif](https://luma.com/calendar/cal-TMjYNpSY4huYYif)
4. Cardano Online Hackathon
   1. 800 entries; [https://alwaystrue.io/hackathon](https://alwaystrue.io/hackathon)
5. PQ Readiness
6. Meetings by the end of 2026
7. Hard Fork Working Group experts roster and funding
8. AOB

#### Key materials

* Summary
  * **Dijkstra Era hard fork**
    * Releases
      * 11.2.4
        *
      * [11.3](https://github.com/orgs/input-output-hk/projects/167/views/15)
        *
    * Scope
      * **CIP-159 / withdraw-zero impact (Dijkstra)**
        *
        * **Refs:** <a href="https://github.com/IntersectMBO/cardano-ledger/issues/6329" target="_blank">cardano-ledger#6329</a>, <a href="https://github.com/cardano-foundation/cip113-programmable-tokens/issues/148" target="_blank">cip113-programmable-tokens#148</a>
    * Constitutional amendments
      *
    * Plutus cost models
      *
    * Cardano Testnets
      * DijkstraNet
        * Currently running with the pre-released 11.2.x version of the node
          * It includes all of the Dijkstra scope but Linear Leios (CIP-164) and Fair Min Fees (CIP-23)
          * It also allows registration of BLS keys
        * Downstream tooling teams are encouraged to start the integration against the available Dijkstra era feature set
        * Advanced configuration of DijkstraNet Testnet available [here](https://book.play.dev.cardano.org/adv-dijkstra.html)
        * Discord channel: [dijkstra-net](https://discord.com/channels/826816523368005654/1565517149047361586)
      * Musashi Testnet
        * Downstream tooling teams are encouraged to do the early integration against 11.3 prototype on Musashi Testnet
        * Week 49a of the Haskell node release is available <a href="https://github.com/input-output-hk/ouroboros-leios/releases/tag/rc-2026w49a" target="_blank">here</a>
        * Amaru node is also running on Musashi
        * Discord channel: [musashi-testnet](https://discord.com/channels/826816523368005654/1517210858365911242)
      * SanchoNet
        * Expected to soon fork into the Dijkstra era
        * Discord channel: [sanchonet](https://discord.com/channels/826816523368005654/1141734250438197370)
      * Preview
        * The target is to fork the Preview testnet in December with the right node version
        * The necessary step is to have the 12.0 version of the node capable of surviving the hard fork event
        * First stepping stone towards the Dijkstra era will be the submission of the New Constitution and guardrails governance action today
    * Readiness and community engagement
      * <a href="https://x.com/blockfrost_io/status/2127803580904313125?a=pXtgsT1Dl3F0ovqL9ME&amp;s=20" target="_blank">Blockfrost services shutting down</a> remains in the focus of the Hard Fork working group
        * Preview closes December 15, 2026
        * Preprod and IPFS closes December 30, 2026
        * Mainnet closes January 31, 2027
      *
    * Node diversity
      * [Block produced on mainnet](https://kleioscan.com/#/mainnet/nodes)
        * cardano-node, Amaru, Dingo, cardano-bean, tsunagi
      * Amaru
        * For the next 2 weeks the Amaru team will be hosting a permissionless discussion on various media about <a href="https://x.com/Amaru_Cardano/status/2130094040267862418" target="_blank">their 2027 proposal draft,</a> read through it and let them know what we should revise
      * [Cardano Node Diversity by Pragma](https://musik-c.github.io/cardano-node-diversity/#get-started)
      * Scala 3 Cardano node
        * [Synced mainnet from genesis to tip: 26h 21m](https://x.com/scasplte2/status/2128247805861143009?s=19)
    * Euler Scoping Working Group
      * Next meeting today
      * **Time:** 5pm UTC
      * **Meeting link:** [Google meet](https://meet.google.com/fzz-dsnz-mdv)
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
* Recording
* Transcript
* Chat

#### **Action items and next steps**

*
