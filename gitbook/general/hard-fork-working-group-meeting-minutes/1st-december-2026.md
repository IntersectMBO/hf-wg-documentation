# 1st December 2026

#### Agenda

1. [Action items from the last call](https://cardanoupgrades.docs.intersectmbo.org/general/hard-fork-working-group-meeting-minutes/24th-november-2026#action-items-and-next-steps) - Bosko
2. [Dijkstra era hard fork](https://cardanoupgrades.docs.intersectmbo.org/dijkstra-era/dijkstra-overview) - Bosko, all
   1. Releases
      1. 11.2.4 - Jeff, Amani, Sam
      2. 11.3 - Sebastian
   2. Constitutional amendments - [Dijkstra era parameters in CAP - v7](https://cap.intersectmbo.org/#/detail/12)
      1. Go/No-go motion for the submission of the **New constitution or guardrails script** type of governance action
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
      1. Lace is planning to deprecate the [cardano-js-sdk](https://github.com/input-output-hk/cardano-js-sdk) repo at the Dijkstra Era Boundary
      2. [Readiness DevX initiative by IO](https://input-output-hk.github.io/devx-updates/map/dijkstra/) (interactive diagram)
   7. Node diversity
      1. [Blocks produced on mainnet](https://kleioscan.com/#/mainnet/nodes)
         * cardano-node, Amaru, Dingo, cardano-bean, tsunagi
3. Euler Scoping Working Group
   * **Date:** 1st December
   * **Time:** 5pm UTC
   * **Google meet link:** <a href="https://meet.google.com/pwi-xcdy-xun" target="_blank">meet.google.com/pwi-xcdy-xun</a> ([Luma calendar](https://luma.com/calendar/cal-TMjYNpSY4huYYif))
   * <a href="https://docs.google.com/document/d/14YtDSJco0hqp-vWbWiNzHYkm4bOe6d9zBEPLW1k1hH0/edit?tab=t.0" target="_blank">Euler Scoping Working Group - Charter and Joint TSC/Product Committee Motion</a> (everybody with the link have commetning access)
4. AOB

#### Key materials

* Summary
  * **Dijkstra Era hard fork**
    * Releases
      * 11.2.4
        * Expecting PRs to be merged today or early tomorrow which would be followed by the appropriate tag
      * [11.3](https://github.com/orgs/input-output-hk/projects/167/views/15)
        * Approximately 15 PRs left to be reviewed
          * [Project view](https://github.com/orgs/input-output-hk/projects/167/views/15) of the remaining work in 11.3
          * Certain PRs in 11.3 that are yet to be done can potentially be considered as should haves
        * Team is targeting to have 11.3 feature complete within a week
        * It would be followed with the integration and within 2 weeks tagged for pre-release
        * Taking few more days for performance, benchmarks and testing, 12.0 remains the working target for 2026
        * If 11.3 would be ready sooner, before 11.2.4, then 11.2.4 would be dropped
    * Constitutional amendments
      * [Dijkstra era parameters in CAP - v7](https://cap.intersectmbo.org/#/detail/12) available since yesterday
        * Among other things, includes values for pending placeholders from v6
      * At the moment, it is expected that v8 will be the final one with major changes already there
      * Out of 26 people on the call, no-one expressed concerns to submit New constitution and guardrails type of governance action on DijkstraNet as soon as Carlos can make it ready
        * After the initilal validation on Dijkstra and if no blocking issues appear, New constitution and guardrails type of governance action is expected to be submitted on Preview on Thursday, 3rd December
          * The decision will be made on the Hard Fork working group status call on the same day
    * Linear Leios
      * Different approaches on off-switch were discussed
        * Protocol level "on" switch so we get to choose when it turns on
        * Controlling the "last" keys to register - e.g. ask CF to hold off on registering until there's enough other keys that we are likely to trigger Leios on by registering
        * It's a sign of confidence if large stake holders register early, but they also need to be ready to react quickly with an "undo"
    * Plutus
      * Version [1.73.0.0](https://github.com/IntersectMBO/plutus/releases/tag/1.73.0.0) released today and it is the version that is to be used with Cardano Haskell node v12.0
      * Can start to be integrated against as soon as 11.3 is out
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
        * Week 48 of the Haskell node release is available <a href="https://github.com/input-output-hk/ouroboros-leios/releases/tag/rc-2026w48" target="_blank">here</a>
          * Caution: Turned out to be incompatible with recent plutusv4 sub-transactions as used on the Musashi Dojo network. Run `2026w47` or await `2026w49` for the respin to production-grade
        * Amaru node is also running on Musashi
        * Discord channel: [musashi-testnet](https://discord.com/channels/826816523368005654/1517210858365911242)
      * SanchoNet
        * Expected to soon fork into the Dijkstra era
        * Discord channel: [sanchonet](https://discord.com/channels/826816523368005654/1141734250438197370)
      * Preview
        * The target is to fork the Preview testnet in December with the right node version
        * The necessary step is to have the 12.0 version of the node capable of surviving the hard fork event
        * First stepping stone towards the Dijkstra era will be the submission of the New Constitution and guardrails governance action this week pending the validation on DijkstraNet
    * Readiness and community engagement
      * During the call, Hard Fork working group has learned of [Blockfrost services shutting down](https://x.com/blockfrost_io/status/2127803580904313125?a=pXtgsT1Dl3F0ovqL9ME\&s=20)
      * Preview closes December 15, 2026
      * Preprod and IPFS closes December 30, 2026
      * Mainnet closes January 31, 2027
      * From today, Blockfrost is in maintenance mode: no new accounts and no new features. Existing API keys keep working until each network's closing date
      * As [shared on the official Blockfrost X account](https://x.com/blockfrost_io/status/2127803595466973600?a=d28xIZlVNUaPYkjAND0\&s=20): "Demeter by [@TxPipe\_tools](https://x.com/txpipe_tools) is ready for migrations now. Log in to your dashboard to find your migration link."
      * Its expected to have serious impact on the integration of downstream tooling and libraries
    * Node diversity
      * [Block produced on mainnet](https://kleioscan.com/#/mainnet/nodes)
        * cardano-node, Amaru, Dingo, cardano-bean, tsunagi
    * Euler Scoping Working Group
      * Euler era which is trailing Dijkstra era has the working group formed with the early discussions on the scope
      * There is a public call scheduled for today, after the Hard Frok Working Group call
      * <a href="https://docs.google.com/document/d/14YtDSJco0hqp-vWbWiNzHYkm4bOe6d9zBEPLW1k1hH0/edit?tab=t.0" target="_blank">Charter</a>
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
* [Recording](https://drive.google.com/file/d/1HEzd_2qqjGwXk8Yg1lPcuXk1GFHRvOVg/view?usp=drive_link)
* [Transcript](https://docs.google.com/document/d/15lmdmV12XliOta_kjdnquuTDo1wgoRzJun401SEx_6Q/edit?usp=drive_link)
* [Chat](https://drive.google.com/file/d/1P75v77kfXsYn-yiiO3SezfE3AKqrIvSM/view?usp=drive_link)

#### **Action items and next steps**

* **Carlos:** Submit New Constitution and guardrails type of governance action on DijkstraNet as soon as its ready
* **Elena/Carlos:** Submit New Constitution and guardrails type of governance action on Preview pending the validation on DijkstraNet
* **Bosko:** Schedule the Hard Fork working group status call for Thursday this week
* **Jeff:** Confirm the chosen path for Ogmios/Kupo from the readiness aspect
* **Kevin/TSC:** Provide baseline to the Leios team for the hardware requirements
  * **Jeff/IO:** Provide hardware requirements
* **Bosko:** Add Blockfrost shutting down services to Dijkstra risk log
* **Bosko:** Adjust Dijkstra risk log for better visibility and risk management
