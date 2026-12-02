# 3rd December 2026

#### Agenda

1. [Action items from the last call](https://cardanoupgrades.docs.intersectmbo.org/general/hard-fork-working-group-meeting-minutes/1st-december-2026#action-items-and-next-steps) - Bosko
2. [Dijkstra era hard fork](https://cardanoupgrades.docs.intersectmbo.org/dijkstra-era/dijkstra-overview) - Bosko, all
   1. Releases
      1. 11.2.4 - Jeff, Amani, Sam
      2. 11.3 - Sebastian
   2. Forking timeline
      1. Testnets
         * DijkstraNet
         * Preview
         * PreProd
      2. Mainnet
   3. Critical path
3. AOB

#### Key materials

* Summary
  * **Dijkstra Era hard fork**
    * Releases
      * 11.2.4
        *
      * [11.3](https://github.com/orgs/input-output-hk/projects/167/views/15)
        *
    * Forking timeline
      * Testnets
        * DijkstraNet
        * Preview
        * PreProd
      * Mainnet
    * Constitutional amendments
      *
    * Plutus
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
        * First stepping stone towards the Dijkstra era will be the submission of the New Constitution and guardrails governance action today
    * Readiness and community engagement
      *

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
* **Elena/Carlos:** Submit New Constitution and guardrails type of governance action on Preview as soon as its ready
* **Bosko:** Schedule the Hard Fork working group status call for Thursday this week
* **Jeff:** Confirm the chosen path for Ogmios/Kupo from the readiness aspect
* **Kevin/TSC:** Provide baseline to the Leios team for the hardware requirements
  * **Jeff/IO:** Provide hardware requirements
* **Bosko:** Add Blockfrost shutting down services to Dijkstra risk log
* **Bosko:** Adjust Dijkstra risk log for better visibility and risk management

