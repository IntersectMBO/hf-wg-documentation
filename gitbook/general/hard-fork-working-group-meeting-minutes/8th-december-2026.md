# 8th December 2026

#### Agenda

1. [Action items from the last call](https://cardanoupgrades.docs.intersectmbo.org/general/hard-fork-working-group-meeting-minutes/3rd-december-2026#action-items-and-next-steps) - Bosko
2. [Dijkstra era hard fork](https://cardanoupgrades.docs.intersectmbo.org/dijkstra-era/dijkstra-overview) - Bosko, all
   1. Releases
      1. 11.2.4 - Jeff, Amani, Sam
      2. 11.3 - Sebastian
   2. Constitutional amendments - [Dijkstra era parameters in CAP - v7](https://cap.intersectmbo.org/#/detail/12)
   3. Plutus V4 (Parameter Update)
      1. Parameter Committee got the cost model parameters from the Plutus team, which are to be used for V1-V4
      2. Review needed before preparing the governance action
   4. Forking
      1. Testnets
         * Hard fork release candidate (11.3), later promoted to 12.0, required for Preview and Preprod hard forks.
      2. Mainnet
         * Linear Leios activation (Parameter Update) Once on Protocol Version 12, SPOs will need to register BLS keys and reach a stake threshold for the activation of the Linear Leios protocol. Parameters will then be fine tuned over a series of Parameter Update actions.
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
   * **Date:** 1st December
   * **Time:** 5pm UTC
   * [Meeting minutes](https://cardanoupgrades.docs.intersectmbo.org/euler-era-upgrade/euler-scoping-working-group-meeting-minutes/1st-december-2026)
4. Cardano Online Hackathon
   1. 800 entries; [https://alwaystrue.io/hackathon](https://alwaystrue.io/hackathon)
5. AOB

#### Key materials

* Summary
  * **Dijkstra Era hard fork**
    * Releases
      * 11.2.4
        * Expected to be tagged later today or tomorrow
        * Will require new benchmarks
      * [11.3](https://github.com/orgs/input-output-hk/projects/167/views/15)
        * Still some PRs remain to be reviewed and merged
        * Development teams shared [interactive map](https://claude.ai/artifact/WmzAJVkQJPrWKWghu3p92W?sk=NfW6DQaEPrNNo8q2yFWZHg) that shows road to node version 12.0.0 and the remaining work (it also shows vast amount of work already completed with the right toggles turned on)
        * RC 2026w49a available since few days ago and is the closest version so far to 11.3
        * Earliest time when 11.3 becomes available is early next week
          * Would likely stem directly from RC 2026w50 release
        * The working target remains Preview forking to Dijkstra era before Christmas
          * Kevin, TSC chair, expressed concern over potentially having 11.3 for the fork instead of 12.0
        * There needs to be a clear set of criteria to promote 11.3 to 12.0 and endorse it by the Hard Fork Working Group for the use on Preview
        * Andrzej Kopec from Midnight underlined the need for the respective DBSync version compatible with the latest nodes which he got confirmation for about being ready and developed in parallel with the node
    * Scope
      * **CIP-159 / withdraw-zero impact (Dijkstra)**
        * CIP-159 direct deposits need no witness from the receiving account, so anyone can deposit into any stake account, including a dApp's script stake account.
        * Transactions with Plutus V1–V3 scripts must withdraw the exact account balance. Depositing even 1 lovelace makes their "withdraw zero hack" transactions fail. This can be used to grief or effectively block affected dApps. Chain liveness is not affected.
        * **Interim for V1–V3:** off-chain code queries the actual balance, withdraws that exact amount, and retries on failure. This works around the problem but doesn't stop a determined attacker.
        * This should be considered a dApp-breaking change. Need to assess impact especially on the CIP-113 programmable tokens design
        * **Ledger team:** Expected behaviour currently. dApps should move to Plutus V4 and use CIP-112 observe scripts, which replace the trick properly
        * **Refs:** <a href="https://github.com/IntersectMBO/cardano-ledger/issues/6329" target="_blank">cardano-ledger#6329</a>, <a href="https://github.com/cardano-foundation/cip113-programmable-tokens/issues/148" target="_blank">cip113-programmable-tokens#148</a>
    * Constitutional amendments
      * [Version 8](https://cap.intersectmbo.org/#/detail/12) of the new constitution and guardrails have become available earlier today in CAP portal
        * [Version 9](https://cap.intersectmbo.org/#/detail/12) expected later today where the abstract and motivation updates will be moved to their own fields; no change to the constitutional text.
      * There is an upcoming meeting which would help finalize reference scripts
      * Aiming to submit New constitution and guardrails script governance action on mainnet before Christmas
    * Plutus cost models
      * Quick overview and analysis done by the parameter committee as shared by Kevin
      * There are certain changes that increase costs which people need to be aware of
      * Will be addressed further on the parameter committee meeting next week
      * Based on the current timelines, it is expected to happen after the hard fork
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
      * Robertino and Bosko will start delegating ownership of different ecosystem segments for the community outreach on readiness using existing readiness tracker and interactive dependency map as complementary items
    * Node diversity
      * [Block produced on mainnet](https://kleioscan.com/#/mainnet/nodes)
        * cardano-node, Amaru, Dingo, cardano-bean, tsunagi
      * Amaru
        * For the next 3 weeks the Amaru team will be hosting a permissionless discussion on various media about <a href="https://x.com/Amaru_Cardano/status/2130094040267862418" target="_blank">their 2027 proposal draft,</a> read through it and let them know what we should revise
      * [Cardano Node Diversity by Pragma](https://musik-c.github.io/cardano-node-diversity/#get-started)
      * Scala 3 Cardano node
        * [Synced mainnet from genesis to tip: 26h 21m](https://x.com/scasplte2/status/2128247805861143009?s=19)
    * Euler Scoping Working Group
      * Next meeting is scheduled for **15th December**
      * **Time:** 5pm UTC
      * **Meeting link:** [Google meet](https://meet.google.com/fzz-dsnz-mdv)
      * **Luma calendar:** [https://luma.com/calendar/cal-TMjYNpSY4huYYif](https://luma.com/calendar/cal-TMjYNpSY4huYYif)
  * Cardano Online Hackathon
    * \~850 entries; [https://alwaystrue.io/hackathon](https://alwaystrue.io/hackathon)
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
* [Recording](https://drive.google.com/file/d/1pBhnVwPWQO3TMZwtjacJWq_RjJ8A1XNM/view?usp=drive_link)
* [Transcript](https://docs.google.com/document/d/1dymgCx271iH4IOAyc0TWzy6mGIztUYP_pTcRHR3bJfk/edit?usp=drive_link)
* [Chat](https://drive.google.com/file/d/1kfBonQEyOYq8XVdRITY7XTabg1XDi4A5/view?usp=sharing)

#### **Action items and next steps**

* **Robertino:** Check impact of CIP-159 on dapps with zero withdrawal "trick"
* **Robertino/Bosko:** Meet offline to discuss and delegate ownership of different ecosystem segments for the community outreach on readiness
* **Kevin/TSC:** Provide baseline to the Leios team for the hardware requirements
  * **Jeff/IO:** Provide hardware requirements
* **Bosko:** Add Blockfrost shutting down services to Dijkstra risk log
* **Bosko:** Adjust Dijkstra risk log for better visibility and risk management
