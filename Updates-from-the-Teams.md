# September 14, 2021 (Current)
## Multi-Client GUIs

|Project Name|Collaborators|Updates to Share|Looking Forward|Community Help Needed|
|---|---|---|---|---|
|UI Keygen Tool|Colfax, Rhythnic, The Squanch, others|<ul><li>Releasing a alpha executable in an s3 bucket!</li><li>Supports Mac & Linux.</li><li>POAP available for testers.</li><li>Mainnet is disabled and not recommended.</li><li>Demo today|<ul><li>Working on optimizations & a download site</li><li>Windows release, security audits|<ul><li>Issues listed on github</li><li>Download the executable & fill out the google form to provide feedback!|
|Wagyu Installer|Remy Roy, Colfax, Jay, Butta|<ul><li>Soon work will ramp up on the UI</li><li>focusing on the KeyGen tool. |<ul><li>Continued UI framework/tool re-evaluation</li><li>Redesigning system check/status</li><li>Migrating backend to use EthDocker</li><li>Supporting upgrading client software in UI</li><li>Allowing import of validator keys</li><li>Easy and safe client switching|
|ChainGuardian|Belma|<ul><li>Supporting weak subjectivity states</li><li>Keeping up to date with latest versions of clients|Will be working on further testing, client version updates, etc.|
|dAppnode|Lanski|Working on standardizing across clients to open the way for anyone to develop a UI|<ul><li>Options for adding UI for all 4 clients… </li><li>Waiting for UI implementations on eth2 clients</li><li>Using standard API to connect UI to any client</li><li>Use remote signer with UI attached</li><li>Use Prysm validator client with other beacon nodes|
|Stereum|Stefan, David|<ul><li>Updated to support Cent OS</li><li>Added SSV testnet support, lighthouse is the only beaconchain right now</li><li>New syncing integration brings sync time down.|<ul><li>Security audit by outside company</li><li>Mobile app (grafana updates & notifications)|Download stereum launcher and provide feedback to the team.|

## General Projects

|Project Name|Collaborators|Updates to Share|Looking Forward|
|---|---|---|---|
|Validator Monitoring Guide & Demo|Remy|<ul><li>Working on eth-docker integration</li><li>Guide and demo videoHave been tweaking guides</li><li>Will shortly release another video on alerting||
|SSV|Alon|<ul><li>Stabilizing the code is the focus</li><li>Launched Testnet about 1 month ago, it is working fairly well</li><li>Learning new information on scaling</li><li>Continued testing needed|<ul><li>Ability to propose blocks</li><li>Slacking protection DB|
|eth-docker|Yorick|<ul><li>Supports teku rapid sync</li><li>All 4 execution clients are supported</li><li>Only 5 beaconchain clients currently</li><li>Grandine is not currently supported.||

# August 25, 2021
## Multi-Client GUIs

|Project Name|Collaborators|Updates to Share|Looking Forward|
|---|---|---|---|
|UI Keygen Tool|Colfax, Rhythnic, The Squanch, others|<ul><li>Close to finish line!</li><li>Finished UX Review and made updates based on feedback from testing users</li><li>Had planning session to automatically bundle all dependencies alongside the application</li><li>Revamped contributor section (thanks Mike), and continued tweaking UI|<ul><li>Additional UX review testing</li><li>tweaks add support for non-Linux OS</li><li>make app production-ready</li><li>handle installing missing dependencies, additional language requirements and clarity for education</li><li> more testing on testnets and audits</li></ul>|
|Wagyu Installer|Remy Roy, Colfax, Jay, Butta|<ul><li>Jay continued to lead UI work</li><li>had re-design meeting for System Overview Page (what is the most important info to share with users about their validators?)</li><li>will be meeting to discuss migration to ethdocker|<ul><li>Continued UI framework/tool re-evaluation</li><li>redesigning system check/status</li><li>migrate backend to use EthDocker</li><li>supporting upgrading client software in UI</li><li>allowing import of validator keys</li><li>easy and safe client switching</li></ul>|
|ChainGuardian|Belma|<ul><li>Supporting weak subjectivity states</li><li>keeping up to date with latest versions of clients</li></ul>|Will be working on further testing, client version updates, etc. |
|dAppnode |Lanski|Working on standardizing across clients to open the way for anyone to develop a UI|Options for adding UI for all 4 clients… Waiting for UI implementations on eth2 clients, using standard API to connect UI to any client, use remote signer with UI attached, use Prysm validator client with other beacon nodes|
|Stereum|Stefan, David|<ul><li>Fully featured, able to be used on Mainnet now!</li><li>Recently disabled the Pyrmont Testnet and included support for Cent OS|<ul><li>Mobile App (under heavy development) - looking to release in a few weeks</li><li>Config import/export of keys</li><li>Local Block Explorer, peer status, sync status, etc.</li><li>Would like to also work on client switching (would have to re-install to switch right now)|


## General Projects

|Project Name|Collaborators|Updates to Share|Looking Forward|
|---|---|---|---|
|Validator Monitoring Guide & Demo|Remy|[Guide](https://github.com/remyroy/ethstaker/blob/main/monitoring.md) and [demo video](https://www.youtube.com/watch?v=Jkvyd8k_R9Y&ab_channel=remyroyster)Have been tweaking guides, will shortly release another video on alerting|
|SSV|Alon|<ul><li>Launched Testnet about 1 month ago, it is working fairly well</li><li>Have identified a few fixes to implement</li><li>Have some independent operators and staking services participating</li><li>Have been releasing 1 - 2 versions per week||

# August 11, 2021

## Multi-Client GUIs

|Project Name|Collaborators|Updates to Share|Looking Forward|
|---|---|---|---|
|UI Keygen Tool|Colfax, Rhythnic, The Squanch, others|Close to finish line!<ul><li>Rhythnic created progress bar</li><li>network selector clarification added to UI</li><li>new UX Feedback</li></ul>|<ul><li>Additional UX review</li><li>testing and tweaks</li><li>add support for non-Linux OS</li><li>make app production-ready</li><li>handle installing missing dependencies</li><li>additional language requirements and clarity for education</li><li>more testing on testnets and audits</li></ul>|
|Wagyu Installer|Remy Roy, Colfax, Jay, Butta|Jay joined, helping with the audit of React. Created many actional items to improve architecture and collaboration. Jay working on restructuring and dev tools|<ul><li>Continued UI framework/tool re-evaluation</li><li>redesigning system check/status</li><li>migrate backend to use EthDocker</li><li>supporting upgrading client software in UI</li><li>allowing import of validator keys</li><li>easy and safe client switching</li></ul>|
|ChainGuardian|Belma|<ul><li>Supporting weak subjectivity states</li><li>keeping up to date with latest versions of clients</li></ul>|Will be working on further testing, client version updates, etc. |
|dAppnode |Lanski|Working on standardizing across clients to open the way for anyone to develop a UI|Options for adding UI for all 4 clients… Waiting for UI implementations on eth2 clients, using standard API to connect UI to any client, use remote signer with UI attached, use Prysm validator client with other beacon nodes|
|Stereum||Have GUI, but no client switching yet|Will be joining next call on August 25, will do overview of Stereum then|

## General Projects

|Project Name|Collaborators|Updates to Share|Looking Forward|
|---|---|---|---|
|Validator Monitoring Guide & Demo|Remy|[Guide](https://github.com/remyroy/ethstaker/blob/main/monitoring.md) and [demo video](https://www.youtube.com/watch?v=Jkvyd8k_R9Y&ab_channel=remyroyster)|

# July 28, 2021

|Project Name|Collaborators|Updates to Share|Looking Forward|
|---|---|---|---|
|DAppNode/Avado|Lanski, et al|Fully working for Prysm|Primary hurdle is client UIs, key generation, ongoing discussions with client teams|
|Wagyu Installer|Colfax, Remy, Butta|EthDocker integration in progress|Outlining more granular roadmap of remaining steps, key importing, UX review and iterations|
|Wagyu Key Gen|Colfax, Remy, Butta|Mostly feature complete|Progress bar, UX review, user testing|
|Node Factory/Chain Guardian|Marin, et al|Single client testing underway on testnets|More testing of multi-client support on testnets, metrics, adding fallback of beacon nodes|
|Stereum|stefa2k, daGscheid|Remote install working for multiple clients|Will join for future call|

# July 14, 2021

|Project Name|Collaborators|Updates to Share|Looking Forward|
|---|---|---|---|
|UI Keygen Tool|Colfax, Sam (testing)|Working on loading state, sent out to others for UX feedback, created additional issues on things that need work (on GitHub)|Host wider UX review. Could post request for support on EthStaker
|Wagyu Installer|Remy Roy|Have been working on EthDocker integration, hit a few roadblocks w/ integration. Also working on GitCoin/EthStaker-related items|Looking to complete Eth Docker integration in the next few weeks|
|Start/Stop Button|Grasponcrypto, RamiRond|Colfax worked with RamiRond, merged Start/Stop button into Wagyu installer|Complete|
|Goerli Eth Bot|Colfax|Made existing EthStaker Goerli Eth bot generic, on StakeHouse GitHub|Complete|
|Avado/DAppNode Multi-Client Support|Colfax|Ongoing conversation about what needs there will be, nothing specific to report. Check in with Colfax if interested in supporting|Initial exploration|
|Eth2xk8s|Ching-Yi|Tested the latest build of all clients and bumped the versions|Currently working on supporting persistent volumes, and redesigning some help configuration and data migration|
|Utility Scripts Repo|Colfax|Starting w/ NFT Distribution Script|Looking to get general utility script Repo set up for people to share their scripts with the community |
|EthStaker Support|RemyRoy|Wrote guide on alerting with Prometheus for people that need to monitor their disk space. EthStaker moderator!|N/A|

# June 30, 2021

|Project Name|Collaborators|Updates to Share|Looking Forward|
|---|---|---|---|
|UI Keygen Tool|Colfax, Sam (testing)|Made some progress on UI tweaks|Goal is to have shareable video demo soon, then have detailed UX review, then look to testing/auditing|
|Wagyu Installer|Remy Roy|Have been working on EthDocker integration, hit a few roadblocks w/ integration. Also working on GitCoin/EthStaker-related items|Looking to complete Eth Docker integration in the next few weeks|
|Start/Stop Button|Grasponcrypto, RamiRond|Have been doing family stuff past few weeks. Could check with RamiRond to see what he has done for start/stop buttons|Work in progress pull request|
|Goerli Eth Bot|Colfax|No updates yet|Get it working on relevant Discord|
|Avado/DAppNode Multi-Client Support|Colfax|Something we’re just getting started looking into|Initial exploration|
|Eth2xk8s|Ching-Yi|Tested the latest build of all clients and bumped the versions|Currently working on supporting persistent volumes, and redesigning some help configuration and data migration|
|Utility Scripts Repo|Colfax|Starting w/ NFT Distribution Script|Looking to get general utility script Repo set up for people to share their scripts with the community |

# Previous notes below (outdated)

Previous Statuses:
 - Keygen tool - **Colfax**
 - ETH2 Validator Wizard, Wagyu Installer, Back-End Eth Docker Tool - **RemyRoy**
 - Wagyu Start/Stop Button - **Grasponcrypto**
 - Reddit POAP bot - **Bad_Investment**
 - Stop/Start All Buttons and Wagyu Testing - **RamiRond**
 - K8s integration -- **Ching-Yi**
 - Unified interface for back-end -- **Butta**
 - Wagyu status indicators -- **Sean**
 - Graffiti Drawing Publicizing + Hodlercon - **Superphiz**

Additional priorities not yet in-flight:
 - Validator Quick-Sync Service
 - Host visualization for Eth2 Client distribution

Project idea list:
 - Public GitHub of bug disclosures/past incidents in all clients
 - A simple tool to help anyone configure and start using key-based authentication for SSH

