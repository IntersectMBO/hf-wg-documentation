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
        * Expected to be pre-released by the end of this week
      * [11.3](https://github.com/orgs/input-output-hk/projects/167/views/15)
        * All the necessary PRs are coming together
        * RC 2026w49 is expected later today or tomorrow
          * Musashi Dojo will be respun with it
    * Forking timeline
      * Testnets
        * DijkstraNet
          * Currently in Dijkstra era with everything from DIjkstra scope but Linear Leios (CIP-164) and Fair Min Fees (CIP-23), running on 11.2.1 pre-release
        * Preview
          * Working traget remains to be December 2026, pending the release of 12.0 node candidate
        * PreProd
          * Not expected to fork before January 2027
      * Mainnet
    * Constitutional amendments
      * v7 in CAP
      * v8 is expected to be the final version
    * Plutus
      * Plutus v4 Cost Model Changes have been passed on to the Parameter Committee with an evaluation
      * Relatively isolated change, potentially to progress it after the hard fork depending on timings/readiness
    * Preview
      * The target is to fork the Preview testnet in December with the right node version
      * The necessary step is to have the 12.0 version of the node capable of surviving the hard fork event
      * First stepping stone towards the Dijkstra era will be the submission of the New Constitution and guardrails governance action today
    * Readiness and community engagement
      * [Blockfrost services shutting down](https://x.com/blockfrost_io/status/2127803580904313125?a=pXtgsT1Dl3F0ovqL9ME\&s=20) remains in the focus of the Hard Fork working group
        * Preview closes December 15, 2026
        * Preprod and IPFS closes December 30, 2026
        * Mainnet closes January 31, 2027
      * Since two days ago, Blockfrost is in maintenance mode: no new accounts and no new features. Existing API keys keep working until each network's closing date
      * As [shared on the official Blockfrost X account](https://x.com/blockfrost_io/status/2127803595466973600?a=d28xIZlVNUaPYkjAND0\&s=20): _"Demeter by_ [_@TxPipe\_tools_](https://x.com/txpipe_tools) _is ready for migrations now. Log in to your dashboard to find your migration link."_
      * Its expected to have serious impact on the integration of downstream tooling, libraries exchanges, etc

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
* [Recording](https://drive.google.com/file/d/1FRb_yz4MOuywr4K7KxVb7wFVRzS39d1L/view?usp=sharing)
* [Transcript](https://docs.google.com/document/d/1QzkkI4Ccu2t5r9wfgi-yaG1OTp_cDd1tataU_z3Yohg/edit?usp=sharing)

#### **Action items and next steps**

* **Kevin/TSC:** Provide baseline to the Leios team for the hardware requirements
  * **Jeff/IO:** Provide hardware requirements
* **Bosko:** Add Blockfrost shutting down services to Dijkstra risk log
* **Bosko:** Adjust Dijkstra risk log for better visibility and risk management
