# Awesome Self-Hosted

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-selfhosted?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-1,424-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-selfhosted?color=blue)](https://github.com/abordage/awesome-selfhosted/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-13,820,585-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-selfhosted)](LICENSE)

**Automated. Curated. Ranked.**

Free software you run on your own server instead of a hosted service. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

The list selects live projects by topic and activity. Repository code, dependencies, and behavior are not checked for security or vulnerabilities. Evaluate a project yourself before installing or connecting it.

**Daily process:** Merge community PRs -> Scan repos -> Filter stale projects -> Recalculate scores -> Rebuild list

<details>
<summary>Contents</summary>

- [Agriculture](#agriculture)
- [AI](#ai)
  - [Inference](#ai--inference)
  - [Image](#ai--image)
  - [Chat](#ai--chat)
- [Analytics](#analytics)
  - [Web Analytics](#analytics--web-analytics)
  - [Product Analytics](#analytics--product-analytics)
  - [Reports](#analytics--reports)
- [App Platforms](#app-platforms)
  - [Panels](#app-platforms--panels)
  - [Provisioning](#app-platforms--provisioning)
  - [Backends](#app-platforms--backends)
  - [Images](#app-platforms--images)
- [Web Archiving](#web-archiving)
- [Automation](#automation)
  - [Workflows](#automation--workflows)
  - [Schedulers](#automation--schedulers)
  - [Watches](#automation--watches)
- [Backup](#backup)
- [Booking](#booking)
- [Events](#events)
- [Bookmarks](#bookmarks)
  - [Bookmarks](#bookmarks--bookmarks)
  - [Read Later](#bookmarks--read-later)
- [Calendar](#calendar)
- [CMS](#cms)
  - [Sites](#cms--sites)
  - [Blogs](#cms--blogs)
  - [Wikis](#cms--wikis)
  - [Headless](#cms--headless)
  - [Git-based](#cms--git-based)
  - [Flat-file](#cms--flat-file)
- [Commerce](#commerce)
- [Communication](#communication)
  - [Email Suites](#communication--email-suites)
  - [Mail Archives](#communication--mail-archives)
  - [IRC Servers](#communication--irc-servers)
  - [IRC Clients](#communication--irc-clients)
  - [Mail Transfer](#communication--mail-transfer)
  - [Mailing Lists](#communication--mailing-lists)
  - [Chat](#communication--chat)
  - [Notifications](#communication--notifications)
  - [Live Chat](#communication--live-chat)
  - [SIP](#communication--sip)
  - [Forums](#communication--forums)
  - [Networks](#communication--networks)
  - [Comments](#communication--comments)
  - [Questions](#communication--questions)
  - [Video Calls](#communication--video-calls)
  - [Webmail](#communication--webmail)
  - [XMPP Servers](#communication--xmpp-servers)
- [Business](#business)
  - [ERP](#business--erp)
  - [CRM](#business--crm)
- [Dashboards](#dashboards)
  - [Homelab](#dashboards--homelab)
  - [Link Pages](#dashboards--link-pages)
- [Databases](#databases)
  - [Spreadsheets](#databases--spreadsheets)
  - [Clients](#databases--clients)
  - [Diagrams](#databases--diagrams)
  - [Databases](#databases--databases)
- [Design](#design)
- [Development](#development)
  - [API](#development--api)
  - [CI](#development--ci)
  - [Editors](#development--editors)
  - [Feature Flags](#development--feature-flags)
  - [Localization](#development--localization)
  - [Low Code](#development--low-code)
  - [Git](#development--git)
  - [Trackers](#development--trackers)
  - [Testing](#development--testing)
- [DNS](#dns)
- [Documents](#documents)
  - [Digital Libraries](#documents--digital-libraries)
  - [E-books](#documents--e-books)
  - [Comics](#documents--comics)
  - [Library Systems](#documents--library-systems)
  - [Archive](#documents--archive)
  - [PDF](#documents--pdf)
- [Feed Readers](#feed-readers)
  - [Readers](#feed-readers--readers)
  - [Generators](#feed-readers--generators)
- [Files](#files)
  - [File Managers](#files--file-managers)
  - [Hosting](#files--hosting)
  - [Object Storage](#files--object-storage)
  - [Peer-to-Peer](#files--peer-to-peer)
  - [Sync](#files--sync)
  - [Upload](#files--upload)
- [Games](#games)
  - [Server Panels](#games--server-panels)
  - [Libraries](#games--libraries)
  - [Games](#games--games)
- [Genealogy](#genealogy)
- [Groupware](#groupware)
- [Health](#health)
  - [Clinical](#health--clinical)
  - [Wellness](#health--wellness)
- [Home Automation](#home-automation)
- [Human Resources](#human-resources)
  - [Staff](#human-resources--staff)
  - [Membership](#human-resources--membership)
- [Identity](#identity)
- [Inventory](#inventory)
  - [Home](#inventory--home)
  - [Parts](#inventory--parts)
  - [Collections](#inventory--collections)
- [Knowledge](#knowledge)
- [Language](#language)
- [Learning](#learning)
- [Manufacturing](#manufacturing)
  - [3D Printing](#manufacturing--3d-printing)
  - [CNC & Shop](#manufacturing--cnc--shop)
- [Maps](#maps)
  - [Routing](#maps--routing)
  - [Maps](#maps--maps)
- [Travel](#travel)
- [Media](#media)
  - [Streaming](#media--streaming)
  - [Radio](#media--radio)
  - [Podcasts](#media--podcasts)
  - [Managers](#media--managers)
  - [Downloaders](#media--downloaders)
  - [Watchlists](#media--watchlists)
  - [Multimedia](#media--multimedia)
  - [Photos](#media--photos)
  - [Video](#media--video)
- [Metrics](#metrics)
  - [Telemetry](#metrics--telemetry)
  - [Monitoring](#metrics--monitoring)
- [Money](#money)
  - [Budget](#money--budget)
  - [Billing](#money--billing)
  - [Crypto](#money--crypto)
- [Network](#network)
  - [Speed](#network--speed)
  - [Discovery](#network--discovery)
  - [Tools](#network--tools)
- [Notes](#notes)
- [Office](#office)
- [Credentials](#credentials)
  - [Password Managers](#credentials--password-managers)
  - [Secrets](#credentials--secrets)
- [Pastebins](#pastebins)
- [Polls](#polls)
- [Amateur Radio](#amateur-radio)
- [Recipes](#recipes)
- [Remote Access](#remote-access)
  - [VPN](#remote-access--vpn)
  - [Desktop](#remote-access--desktop)
  - [SSH](#remote-access--ssh)
- [Search](#search)
  - [Engines](#search--engines)
  - [Metasearch](#search--metasearch)
- [Security](#security)
  - [WAF](#security--waf)
  - [Honeypots](#security--honeypots)
  - [Detection](#security--detection)
- [Tasks](#tasks)
  - [Personal](#tasks--personal)
  - [Boards](#tasks--boards)
- [Ticketing](#ticketing)
- [Time Tracking](#time-tracking)
- [URL Shorteners](#url-shorteners)
- [Utilities](#utilities)
  - [Images](#utilities--images)
  - [Converters](#utilities--converters)
  - [Tools](#utilities--tools)
- [Vehicles](#vehicles)
- [Video Surveillance](#video-surveillance)
- [Weather](#weather)
- [Web Servers](#web-servers)
  - [Servers](#web-servers--servers)
  - [Reverse Proxies](#web-servers--reverse-proxies)
  - [Forward Proxies](#web-servers--forward-proxies)
- [Wishlists](#wishlists)

</details>


## Agriculture

- Shared inventory and care log for plants [danielbrendel/hortusfox-web](https://github.com/danielbrendel/hortusfox-web) ☆`1,716`
- Manages a farm, plans the work, and keeps records [farmOS/farmOS](https://github.com/farmOS/farmOS) ☆`1,411`
- Marketplace for local food producers [openfoodfoundation/openfoodnetwork](https://github.com/openfoodfoundation/openfoodnetwork) ☆`1,313`
- Orders and stock for a member-run food coop [foodcoops/foodsoft](https://github.com/foodcoops/foodsoft) ☆`362`
- Web shop for food coops and local shops [foodcoopshop/foodcoopshop](https://github.com/foodcoopshop/foodcoopshop) ☆`124`
- Members and deliveries for a food community [csa-admin-org/csa-admin](https://github.com/csa-admin-org/csa-admin) ☆`83`
- Map of community-supported farms [teikei/teikei](https://github.com/teikei/teikei) ☆`66`
- Members, shares, and deliveries for a vegetable cooperative [juntagrico/juntagrico](https://github.com/juntagrico/juntagrico) ☆`56`
- Tracks hives, apiaries, and inspections [martinhrvn/hive-pal](https://github.com/martinhrvn/hive-pal) ☆`41`
- Server backend for the OpenOlitor admin platform [OpenOlitor/openolitor-server](https://github.com/OpenOlitor/openolitor-server) ☆`19`
## AI


<a id="ai--inference"></a>
**Inference**

- Runs open models on your machine or in the cloud [ollama/ollama](https://github.com/ollama/ollama) ☆`191,873`
- High-throughput and memory-efficient inference and serving engine [vllm-project/vllm](https://github.com/vllm-project/vllm) ☆`99,838`
- OpenAI-compatible API for models on your hardware [mudler/LocalAI](https://github.com/mudler/LocalAI) ☆`51,224`
- Desktop app for local language models, with an API [oobabooga/textgen](https://github.com/oobabooga/textgen) ☆`47,775`
- Traces and evaluates LLM applications [langfuse/langfuse](https://github.com/langfuse/langfuse) ☆`39,191`
- Viewer for neural network model files [lutzroeder/netron](https://github.com/lutzroeder/netron) ☆`33,827`
- Traces and evaluates LLM applications [comet-ml/opik](https://github.com/comet-ml/opik) ☆`23,744`
- Sends each request to the right model through one API [mnfst/llm-gateway](https://github.com/mnfst/llm-gateway) ☆`7,735`
- CLI that starts a local stack of LLM tools [av/harbor](https://github.com/av/harbor) ☆`3,369`
- Kubernetes operator for models on NVIDIA, AMD, and Apple Silicon [defilantech/LLMKube](https://github.com/defilantech/LLMKube) ☆`287`
- Routes LLM requests across upstream keys with failover and billing [ai-dashboad/ai-panel](https://github.com/ai-dashboad/ai-panel) ☆`66`

<a id="ai--image"></a>
**Image**

- Generates and edits Stable Diffusion images [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) ☆`165,535`
- Node editor for image and video generation [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) ☆`153,819`
- Generates images and video, with a canvas and nodes [invoke-ai/InvokeAI](https://github.com/invoke-ai/InvokeAI) ☆`29,523`

<a id="ai--chat"></a>
**Chat**

- Visual builder for AI agents and workflows [langflow-ai/langflow](https://github.com/langflow-ai/langflow) ☆`157,583`
- Retrieval-augmented generation over your documents [infiniflow/ragflow](https://github.com/infiniflow/ragflow) ☆`96,598`
- Chat with your documents, for several users [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) ☆`69,776`
- Chat UI for many models, with agents and tools [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) ☆`48,748`
- Knowledge base and chat UI for local models [chatchat-space/Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) ☆`38,712`
- Answers from the web on your hardware and cites sources [ItzCrazyKns/Vane](https://github.com/ItzCrazyKns/Vane) ☆`38,719`
- Answers from your documents and the web, and runs agents [khoj-ai/khoj](https://github.com/khoj-ai/khoj) ☆`38,565`
- Local chat UI for language models, images, and speech [SillyTavern/SillyTavern](https://github.com/SillyTavern/SillyTavern) ☆`37,237`
- Indexes team apps so chat and agents can use them [onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx) ☆`33,970`
- Personal assistant that remembers what matters to you [leon-ai/leon](https://github.com/leon-ai/leon) ☆`17,803`
- Researches across search engines and cites sources [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research) ☆`9,917`
- Workspace where a team builds agents by chatting [Agenta-AI/agenta](https://github.com/Agenta-AI/agenta) ☆`5,022`
- Scores text with 23 detectors and one combined verdict [pablocaeg/sloptotal](https://github.com/pablocaeg/sloptotal) ☆`362`
## Analytics


<a id="analytics--web-analytics"></a>
**Web Analytics**

- Web analytics without cookies [umami-software/umami](https://github.com/umami-software/umami) ☆`41,119`
- Web analytics without cookies [plausible/analytics](https://github.com/plausible/analytics) ☆`30,258`
- Web analytics you host yourself [matomo-org/matomo](https://github.com/matomo-org/matomo) ☆`22,140`
- Web log analyzer with a live report [allinurl/goaccess](https://github.com/allinurl/goaccess) ☆`21,248`
- Cookie-free web analytics with session replay and funnels [rybbit-io/rybbit](https://github.com/rybbit-io/rybbit) ☆`13,535`
- Web analytics that does not identify individual visitors [arp242/goatcounter](https://github.com/arp242/goatcounter) ☆`6,293`
- Web analytics, uptime monitoring, and server status [msgbyte/tianji](https://github.com/msgbyte/tianji) ☆`3,138`
- Cookie-free web analytics that works without JavaScript [milesmcc/shynet](https://github.com/milesmcc/shynet) ☆`3,156`
- Tracks events, heatmaps, and session recordings [Open-Web-Analytics/Open-Web-Analytics](https://github.com/Open-Web-Analytics/Open-Web-Analytics) ☆`2,711`
- Web analytics without cookies [Litlyx/litlyx](https://github.com/Litlyx/litlyx) ☆`1,745`
- Opt-in analytics where visitors can read their own data [offen/offen](https://github.com/offen/offen) ☆`987`
- Web analytics in one binary, with no database to run [explodingcamera/liwan](https://github.com/explodingcamera/liwan) ☆`243`
- Cookieless analytics of traffic, conversions, AI referrals, and exports [HitKeep/hitkeep](https://github.com/HitKeep/hitkeep) ☆`119`
- Web analytics that does not use cookies [prismelabs/analytics](https://github.com/prismelabs/analytics) ☆`136`
- Docker Compose setup for Swetrix analytics [Swetrix/selfhosting](https://github.com/Swetrix/selfhosting) ☆`77`
- Receives GA4 and Matomo tracking and writes tables [d8a-tech/d8a](https://github.com/d8a-tech/d8a) ☆`65`
- Minimal analytics tool [orangecoloured/analog](https://github.com/orangecoloured/analog) ☆`57`

<a id="analytics--product-analytics"></a>
**Product Analytics**

- Collects analytics, errors, and session replays [PostHog/posthog](https://github.com/PostHog/posthog) ☆`41,820`
- Product analytics for events and funnels [Openpanel-dev/openpanel](https://github.com/Openpanel-dev/openpanel) ☆`7,438`
- Product analytics and customer engagement [Countly/countly-server](https://github.com/Countly/countly-server) ☆`5,925`
- Analytics for mobile, desktop, and web apps [aptabase/aptabase](https://github.com/aptabase/aptabase) ☆`1,907`
- Tracks signups, webhooks, and cron jobs, then notifies you [operational-co/operational.co](https://github.com/operational-co/operational.co) ☆`482`

<a id="analytics--reports"></a>
**Reports**

- Explores data and builds charts [apache/superset](https://github.com/apache/superset) ☆`76,155`
- Ask questions about company data and chart the answers [metabase/metabase](https://github.com/metabase/metabase) ☆`51,180`
- Queries, charts, and shares data from many sources [getredash/redash](https://github.com/getredash/redash) ☆`28,943`
- Analytics database for queries on fresh data [apache/druid](https://github.com/apache/druid) ☆`14,111`
- Report designer with charts and print layouts [jeecgboot/jimureport](https://github.com/jeecgboot/jimureport) ☆`8,675`
- Reports and charts from SQL queries [evidence-dev/evidence](https://github.com/evidence-dev/evidence) ☆`7,237`
- Charts and dashboards from SQL queries [ankane/blazer](https://github.com/ankane/blazer) ☆`4,811`
- Charts connected directly to your databases [chartbrew/chartbrew](https://github.com/chartbrew/chartbrew) ☆`4,101`
- SQL dashboards and reports on DuckDB [taleshape-com/shaper](https://github.com/taleshape-com/shaper) ☆`1,294`
- Analytics and dashboards for non-technical users [jortilles/EDA](https://github.com/jortilles/EDA) ☆`218`
## App Platforms


<a id="app-platforms--panels"></a>
**Panels**

- Platform for deploying apps on your own servers [coollabsio/coolify](https://github.com/coollabsio/coolify) ☆`68,821`
- Deploys applications, databases, and servers [Dokploy/dokploy](https://github.com/Dokploy/dokploy) ☆`39,285`
- Container UI for Docker, Swarm, Podman, and Kubernetes [portainer/portainer](https://github.com/portainer/portainer) ☆`39,077`
- Dashboard for apps on a home server [IceWhaleTech/CasaOS](https://github.com/IceWhaleTech/CasaOS) ☆`37,947`
- PaaS that builds and manages apps with Docker [dokku/dokku](https://github.com/dokku/dokku) ☆`32,290`
- Manager for Docker Compose stacks [louislam/dockge](https://github.com/louislam/dockge) ☆`25,069`
- Deploys apps and databases with Docker and nginx [caprover/caprover](https://github.com/caprover/caprover) ☆`15,225`
- Installs apps on a home server [runtipi/runtipi](https://github.com/runtipi/runtipi) ☆`9,791`
- Runs a suite of web apps from hardened packages [sandstorm-org/sandstorm](https://github.com/sandstorm-org/sandstorm) ☆`7,109`
- Panel for apps on Kubernetes [kubero-dev/kubero](https://github.com/kubero-dev/kubero) ☆`4,510`
- Web panel that installs open source apps [Websoft9/websoft9](https://github.com/Websoft9/websoft9) ☆`2,136`
- Deploys apps from Git to your server [hackclub/orchard](https://github.com/hackclub/orchard) ☆`200`
- Web panel for the host, containers, and backups [goktugcy/everyos](https://github.com/goktugcy/everyos) ☆`201`
- Platform for small personal web apps [teleclimber/Dropserver](https://github.com/teleclimber/Dropserver) ☆`95`
- Installer for a home server, mail, and public sites [homeserverhq/hshq](https://github.com/homeserverhq/hshq) ☆`72`

<a id="app-platforms--provisioning"></a>
**Provisioning**

- One-command installs for Proxmox containers and VMs [community-scripts/ProxmoxVE](https://github.com/community-scripts/ProxmoxVE) ☆`30,462`
- Menu that sets up apps in Docker [GhostWriters/DockSTARTer](https://github.com/GhostWriters/DockSTARTer) ☆`2,576`
- Ansible roles for Debian and Ubuntu hosts [debops/debops](https://github.com/debops/debops) ☆`1,435`
- Ansible playbook that installs services [mother-of-all-self-hosting/mash-playbook](https://github.com/mother-of-all-self-hosting/mash-playbook) ☆`1,197`
- Modular server management based on NixOS modules [ibizaman/selfhostblocks](https://github.com/ibizaman/selfhostblocks) ☆`533`
- Ansible setup for services on your own server [nodiscc/xsrv](https://github.com/nodiscc/xsrv) ☆`415`

<a id="app-platforms--backends"></a>
**Backends**

- Postgres database with auth, storage, and APIs [supabase/supabase](https://github.com/supabase/supabase) ☆`116,600`
- Backend for auth, databases, and storage [appwrite/appwrite](https://github.com/appwrite/appwrite) ☆`59,561`
- Backend you add to a Node.js app, or run alone [parse-community/parse-server](https://github.com/parse-community/parse-server) ☆`21,396`
- Postgres backend with a GraphQL API [nhost/nhost](https://github.com/nhost/nhost) ☆`9,422`
- Backend for auth and data, as one executable [trailbaseio/trailbase](https://github.com/trailbaseio/trailbase) ☆`5,843`
- Generic JSON document store with sharing and synchronisation [Kinto/kinto](https://github.com/Kinto/kinto) ☆`4,425`
- Postgres backend with auth, files, and an LLM gateway [butterbase-ai/butterbase](https://github.com/butterbase-ai/butterbase) ☆`2,707`
- Multitenant backend for storing and querying objects [Erudika/para](https://github.com/Erudika/para) ☆`576`

<a id="app-platforms--images"></a>
**Images**

- Network-attached storage based on Debian [openmediavault/openmediavault](https://github.com/openmediavault/openmediavault) ☆`7,180`
- Debian for single-board computers, with an app menu [MichaIng/DietPi](https://github.com/MichaIng/DietPi) ☆`6,538`
- Operating system that simplifies server administration [YunoHost/yunohost](https://github.com/YunoHost/yunohost) ☆`3,016`
- Nextcloud image for a Raspberry Pi and other boards [nextcloud/nextcloudpi](https://github.com/nextcloud/nextcloudpi) ☆`2,967`
- Operating system for a personal server [Start9Labs/start-technologies](https://github.com/Start9Labs/start-technologies) ☆`2,012`
- Image that installs popular apps on a device [syncloud/platform](https://github.com/syncloud/platform) ☆`436`
- Server system for mail, chat, wikis, and social apps [bashrc2/libreserver](https://github.com/bashrc2/libreserver) ☆`55`
## Web Archiving

- Saves web pages and their assets [ArchiveBox/ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) ☆`29,283`
- Saves pages to web archives and plays them back [wabarc/wayback](https://github.com/wabarc/wayback) ☆`2,268`
- Crawls sites into browser archives [webrecorder/browsertrix-crawler](https://github.com/webrecorder/browsertrix-crawler) ☆`1,226`
- Saves pages as HTML files on Cloudflare Workers [Ray-D-Song/web-archive](https://github.com/Ray-D-Song/web-archive) ☆`933`
- Saves and reads web pages, with encrypted sync [hamsterbase/hamsterbase](https://github.com/hamsterbase/hamsterbase) ☆`678`
- Captures pages in the background as you browse [Own-Data-Privateer/hoardy-web](https://github.com/Own-Data-Privateer/hoardy-web) ☆`150`
## Automation


<a id="automation--workflows"></a>
**Workflows**

- Schedules and monitors data pipelines [apache/airflow](https://github.com/apache/airflow) ☆`48,113`
- Create agents that monitor and act on your behalf [huginn/huginn](https://github.com/huginn/huginn) ☆`50,950`
- Orchestrates workflows from events and schedules [kestra-io/kestra](https://github.com/kestra-io/kestra) ☆`30,628`
- Workflow automation that connects your services [activepieces/activepieces](https://github.com/activepieces/activepieces) ☆`26,378`
- Code-first platform for workflows, apps and AI agents [windmill-labs/windmill](https://github.com/windmill-labs/windmill) ☆`19,296`
- Web UI for Ansible, Terraform, and PowerShell [semaphoreui/semaphore](https://github.com/semaphoreui/semaphore) ☆`14,667`
- Connects services such as Slack into workflows [automatisch/automatisch](https://github.com/automatisch/automatisch) ☆`14,066`
- Operations panel for hosts and deploys [openspug/spug](https://github.com/openspug/spug) ☆`11,146`
- Takes actions across your tools when events arrive [StackStorm/st2](https://github.com/StackStorm/st2) ☆`6,589`
- Workflow runner for scripts, SSH, and containers [dagucloud/dagu](https://github.com/dagucloud/dagu) ☆`4,993`
- Web buttons that run shell commands you defined [OliveTin/OliveTin](https://github.com/OliveTin/OliveTin) ☆`3,939`
- Runs operational tasks from YAML definitions [ovh/utask](https://github.com/ovh/utask) ☆`1,416`
- Lets people run approved workflows from one binary [cvhariharan/flowctl](https://github.com/cvhariharan/flowctl) ☆`357`

<a id="automation--schedulers"></a>
**Schedulers**

- Distributed task scheduler, version 1 ends in 2026 [jhuckaby/Cronicle](https://github.com/jhuckaby/Cronicle) ☆`5,884`
- Web UI for cron jobs, with live logs [fccview/cronmaster](https://github.com/fccview/cronmaster) ☆`1,436`
- Runs YAML jobs on a cron schedule, with a web UI [flohoss/gocron](https://github.com/flohoss/gocron) ☆`632`
- Runs and schedules Python scripts [hassancs91/PyRun](https://github.com/hassancs91/PyRun) ☆`179`
- Job scheduler with history and retries [ptweezy/cronstable](https://github.com/ptweezy/cronstable) ☆`146`

<a id="automation--watches"></a>
**Watches**

- Alerts when a web page changes [dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io) ☆`36,744`
- Watches European housing sites and sends alerts [orangecoding/fredy](https://github.com/orangecoding/fredy) ☆`1,761`
- Personal Web Assistant [kibitzr/kibitzr](https://github.com/kibitzr/kibitzr) ☆`720`
## Backup

- Fast, secure, efficient backup program [restic/restic](https://github.com/restic/restic) ☆`38,371`
- Stores encrypted incremental backups on remote storage [duplicati/duplicati](https://github.com/duplicati/duplicati) ☆`15,383`
- Backup tool with encryption and incremental copies [kopia/kopia](https://github.com/kopia/kopia) ☆`15,228`
- Deduplicating backup program, and Borg 2 is still in beta [borgbackup/borg](https://github.com/borgbackup/borg) ☆`14,182`
- Web UI that schedules restic backups and restores files [garethgeorge/backrest](https://github.com/garethgeorge/backrest) ☆`8,322`
- Backs up Git repositories from GitHub, GitLab, and others [jonhadfield/soba](https://github.com/jonhadfield/soba) ☆`184`
- Backs up an iCloud Photos library to a folder [rhoopr/kei](https://github.com/rhoopr/kei) ☆`168`
- Backs up Docker volumes and host paths [Darkdragon14/VolumeVault](https://github.com/Darkdragon14/VolumeVault) ☆`110`
## Booking

- Community Cal.com for personal scheduling, not production [calcom/cal.diy](https://github.com/calcom/cal.diy) ☆`51,175`
- Hotel booking site and reservation manager [Qloapps/QloApps](https://github.com/Qloapps/QloApps) ☆`14,736`
- Appointment scheduling on your own server [alextselegidis/easyappointments](https://github.com/alextselegidis/easyappointments) ☆`4,583`
- Schedules rooms and shared resources [LibreBooking/librebooking](https://github.com/LibreBooking/librebooking) ☆`874`
- Guests book a slot from a link to your calendar [olivierlambert/calrs](https://github.com/olivierlambert/calrs) ☆`407`
- Desk and room booking for an office [seatsurfing/seatsurfing](https://github.com/seatsurfing/seatsurfing) ☆`324`
- Manages and reserves resources [JeromeDevome/GRR](https://github.com/JeromeDevome/GRR) ☆`117`
- Table booking for restaurants [karanshukla/openresto](https://github.com/karanshukla/openresto) ☆`113`
## Events

- Event pages and ticket sales [HiEventsDev/Hi.Events](https://github.com/HiEventsDev/Hi.Events) ☆`4,249`
- Ticket shop for conferences and concerts [pretix/pretix](https://github.com/pretix/pretix) ☆`2,604`
- Event management for conferences and meetings [indico/indico](https://github.com/indico/indico) ☆`2,146`
- Single elimination, round-robin, and Swiss tournaments [evroon/bracket](https://github.com/evroon/bracket) ☆`1,770`
- Reserves tickets and tracks who attends an event [alfio-event/alf.io](https://github.com/alfio-event/alf.io) ☆`1,641`
- Conference planning tool: CfP, scheduling, speaker management [pretalx/pretalx](https://github.com/pretalx/pretalx) ☆`967`
- Manages an assembly agenda, motions, and elections [OpenSlides/OpenSlides](https://github.com/OpenSlides/OpenSlides) ☆`675`
- Federated event pages with Fediverse RSVPs [lowercasename/gathio](https://github.com/lowercasename/gathio) ☆`471`
- Federated RSVP pages with no account and an iCal feed [polaroi8d/cactoide](https://github.com/polaroi8d/cactoide) ☆`397`
- Events and tickets on your own site [classiebit/eventmie](https://github.com/classiebit/eventmie) ☆`188`
- Lists upcoming events and offers an iCal feed [aaronpk/Meetable](https://github.com/aaronpk/Meetable) ☆`171`
- Motions and amendments for meetings [CatoTH/antragsgruen](https://github.com/CatoTH/antragsgruen) ☆`152`
- Event tickets and memberships for venues [letsrevel/revel-backend](https://github.com/letsrevel/revel-backend) ☆`125`
- LAN party site with tickets and seating [byceps/byceps](https://github.com/byceps/byceps) ☆`115`
- Publishes a calendar, takes RSVPs, and sells tickets [eventschedule/eventschedule](https://github.com/eventschedule/eventschedule) ☆`113`
- Sells tickets without a per-ticket fee [chobbledotcom/tickets](https://github.com/chobbledotcom/tickets) ☆`39`
## Bookmarks


<a id="bookmarks--bookmarks"></a>
**Bookmarks**

- Saves links, notes, images, and PDFs [karakeep-app/karakeep](https://github.com/karakeep-app/karakeep) ☆`31,593`
- Shared bookmarks, with notes and saved copies [linkwarden/linkwarden](https://github.com/linkwarden/linkwarden) ☆`20,892`
- Saves bookmarks from the command line or the web [go-shiori/shiori](https://github.com/go-shiori/shiori) ☆`11,904`
- Bookmark manager with a small interface [sissbruecker/linkding](https://github.com/sissbruecker/linkding) ☆`11,570`
- Command-line manager for a private bookmark file [jarun/buku](https://github.com/jarun/buku) ☆`7,280`
- Personal bookmarking service [shaarli/Shaarli](https://github.com/shaarli/Shaarli) ☆`3,924`
- Bookmark archive you can organize and share [Kovah/LinkAce](https://github.com/Kovah/LinkAce) ☆`3,359`
- Saves links locally and searches them later [goniszewski/grimoire](https://github.com/goniszewski/grimoire) ☆`2,916`
- Bookmark manager for large private collections [denho/faved](https://github.com/denho/faved) ☆`1,402`
- Bookmark server for several user accounts [jonschoning/espial](https://github.com/jonschoning/espial) ☆`939`
- Bookmark manager with tags, groups, and several users [beromir/Servas](https://github.com/beromir/Servas) ☆`844`
- Bookmark service with tags and search [AlexSciFier/neonlink](https://github.com/AlexSciFier/neonlink) ☆`426`
- Federated bookmark manager [bouncepaw/betula](https://github.com/bouncepaw/betula) ☆`142`
- Start page that renders bookmarks from a text file [arran4/gobookmarks](https://github.com/arran4/gobookmarks) ☆`22`

<a id="bookmarks--read-later"></a>
**Read Later**

- Read-later app for articles [omnivore-app/omnivore](https://github.com/omnivore-app/omnivore) ☆`16,468`
- Saves web pages for later and extracts the content [wallabag/wallabag](https://github.com/wallabag/wallabag) ☆`13,124`
- Saves articles to read later, including offline [ncarlier/readflow](https://github.com/ncarlier/readflow) ☆`475`
## Calendar

- Shares calendars and contacts over CalDAV and CardDAV [Kozea/Radicale](https://github.com/Kozea/Radicale) ☆`5,350`
- CalDAV and CardDAV server for calendars and contacts [sabre-io/Baikal](https://github.com/sabre-io/Baikal) ☆`3,418`
- PHP framework for WebDAV, CalDAV, and CardDAV servers [sabre-io/dav](https://github.com/sabre-io/dav) ☆`1,734`
- Copies events between calendars [ridafkih/keeper.sh](https://github.com/ridafkih/keeper.sh) ☆`1,523`
- CalDAV and CardDAV server with an admin UI [tchapi/davis](https://github.com/tchapi/davis) ☆`785`
- Web UI for CalDAV tasks and calendars [intri-in/manage-my-damn-life-nextjs](https://github.com/intri-in/manage-my-damn-life-nextjs) ☆`662`
- CalDAV and CardDAV server that stores data in Git [jelmer/xandikos](https://github.com/jelmer/xandikos) ☆`614`
- Calendar and tasks with CalDAV [sysoppl/Calendar-CE](https://github.com/sysoppl/Calendar-CE) ☆`109`
## CMS


<a id="cms--sites"></a>
**Sites**

- Site builder for blogs, docs, and shops [halo-dev/halo](https://github.com/halo-dev/halo) ☆`40,901`
- Content management system for websites and blogs [WordPress/WordPress](https://github.com/WordPress/WordPress) ☆`21,613`
- Content management system on Django [wagtail/wagtail](https://github.com/wagtail/wagtail) ☆`21,002`
- TypeScript CMS based on Astro [emdash-cms/emdash](https://github.com/emdash-cms/emdash) ☆`15,036`
- Enterprise CMS on Django [django-cms/django-cms](https://github.com/django-cms/django-cms) ☆`10,680`
- Visual builder for websites you publish [webstudio-is/webstudio](https://github.com/webstudio-is/webstudio) ☆`9,270`
- Visual CMS that publishes static website pages [CoreBunch/Instatic](https://github.com/CoreBunch/Instatic) ☆`9,236`
- Modular CMS on ASP.NET Core [OrchardCMS/OrchardCore](https://github.com/OrchardCMS/OrchardCore) ☆`8,254`
- CMS that builds websites and online applications [joomla/joomla-cms](https://github.com/joomla/joomla-cms) ☆`5,183`
- .NET content management system for websites [umbraco/Umbraco-CMS](https://github.com/umbraco/Umbraco-CMS) ☆`5,319`
- CMS framework for Django [stephenmcd/mezzanine](https://github.com/stephenmcd/mezzanine) ☆`4,809`
- Content management framework for Node.js [apostrophecms/apostrophe](https://github.com/apostrophecms/apostrophe) ☆`4,689`
- Content management system for websites [drupal/drupal](https://github.com/drupal/drupal) ☆`4,307`
- Product data, assets, and web content [pimcore/pimcore](https://github.com/pimcore/pimcore) ☆`3,906`
- Website CMS on Ruby on Rails [refinery/refinerycms](https://github.com/refinery/refinerycms) ☆`3,901`
- Website builder with drag-and-drop pages [microweber/microweber](https://github.com/microweber/microweber) ☆`3,448`
- Website CMS on Laravel [pyrocms/pyrocms](https://github.com/pyrocms/pyrocms) ☆`3,173`
- Visual builder for static websites [silexlabs/Silex](https://github.com/silexlabs/Silex) ☆`3,072`
- Java portal and content platform [liferay/liferay-portal](https://github.com/liferay/liferay-portal) ☆`2,274`
- Visual website CMS on .NET [SeriaWei/ZKEACMS](https://github.com/SeriaWei/ZKEACMS) ☆`2,839`
- Website CMS written in Go [Zen-Labs-Corp/hatamoto](https://github.com/Zen-Labs-Corp/hatamoto) ☆`2,577`
- Visual website builder [frappe/builder](https://github.com/frappe/builder) ☆`2,550`
- Website CMS with a visual editor for page edits [primocms/primo](https://github.com/primocms/primo) ☆`2,389`
- Website CMS on Ruby on Rails [SpinaCMS/Spina](https://github.com/SpinaCMS/Spina) ☆`2,254`
- Website CMS on .NET, with a content API [PiranhaCMS/piranha.core](https://github.com/PiranhaCMS/piranha.core) ☆`2,196`
- Website CMS for a small team [radiant/radiant](https://github.com/radiant/radiant) ☆`1,680`
- Website CMS on Java [ming-soft/MCMS](https://github.com/ming-soft/MCMS) ☆`1,594`
- Multilingual website CMS on Laravel [typicms/typicms](https://github.com/typicms/typicms) ☆`1,624`
- CMS on the Laravel framework [wintercms/winter](https://github.com/wintercms/winter) ☆`1,532`
- CMS for multilingual sites, blogs, and APIs [modxcms/revolution](https://github.com/modxcms/revolution) ☆`1,417`
- Content management system on Symfony [sulu/sulu](https://github.com/sulu/sulu) ☆`1,361`
- CMS for websites, blogs, and shops [givanz/Vvveb](https://github.com/givanz/Vvveb) ☆`1,336`
- Content management system in PHP [TYPO3/typo3](https://github.com/TYPO3/typo3) ☆`1,228`
- Website CMS on .NET [dnnsoftware/Dnn.Platform](https://github.com/dnnsoftware/Dnn.Platform) ☆`1,139`
- Website CMS on Ruby on Rails [owen2345/camaleon-cms](https://github.com/owen2345/camaleon-cms) ☆`1,236`
- Website CMS on Phoenix LiveView [BeaconCMS/beacon](https://github.com/BeaconCMS/beacon) ☆`1,267`
- Website CMS on Django [feincms/feincms](https://github.com/feincms/feincms) ☆`1,166`
- CMS with an API for custom sites [processwire/processwire](https://github.com/processwire/processwire) ☆`1,169`
- CMS for blogs, galleries, and intranets [backdrop/backdrop](https://github.com/backdrop/backdrop) ☆`1,054`
- Web content management system [concretecms/concretecms](https://github.com/concretecms/concretecms) ☆`854`
- Content management system [textpattern/textpattern](https://github.com/textpattern/textpattern) ☆`886`
- Newsroom system for writing and publishing stories [superdesk/superdesk](https://github.com/superdesk/superdesk) ☆`764`
- Website CMS that can also run headless [bolt/core](https://github.com/bolt/core) ☆`591`
- CMS for websites and web applications [contao/contao](https://github.com/contao/contao) ☆`454`
- Website CMS with custom content modules [redaxo/core](https://github.com/redaxo/core) ☆`358`
- Content repository for Alfresco Community [Alfresco/alfresco-community-repo](https://github.com/Alfresco/alfresco-community-repo) ☆`249`
- Website builder you host yourself [buildingopen/openpage](https://github.com/buildingopen/openpage) ☆`164`

<a id="cms--blogs"></a>
**Blogs**

- Publishing platform for memberships and subscriptions [TryGhost/Ghost](https://github.com/TryGhost/Ghost) ☆`56,111`
- PHP blog with Markdown, plugins, and themes [typecho/typecho](https://github.com/typecho/typecho) ☆`12,467`
- Blog system written in Django [liangliangyy/DjangoBlog](https://github.com/liangliangyy/DjangoBlog) ☆`7,418`
- Publishing site for writers, in Markdown [writefreely/writefreely](https://github.com/writefreely/writefreely) ☆`5,323`
- Blog with Markdown, an admin, and comments [Mereithhh/vanblog](https://github.com/Mereithhh/vanblog) ☆`3,582`
- Publishing site on Rails, built around a blog [publify/publify](https://github.com/publify/publify) ☆`1,850`
- Personal microblog you can share and discuss [lin-snow/Ech0](https://github.com/lin-snow/Ech0) ☆`2,168`
- Personal blog and website you host yourself [btw-so/btw](https://github.com/btw-so/btw) ☆`1,259`
- Social publishing platform [idno/idno](https://github.com/idno/idno) ☆`1,145`
- Private blog shared with chosen people, with RSS [havenweb/haven](https://github.com/havenweb/haven) ☆`826`
- Hosts a blog or a tumbleblog on your web server [xenocrat/chyrp-lite](https://github.com/xenocrat/chyrp-lite) ☆`503`
- Naked blogging platform [mataroablog/mataroa](https://github.com/mataroablog/mataroa) ☆`378`
- Microblog like Twitter or Bluesky, written in Markdown [rikhuijzer/bloglite](https://github.com/rikhuijzer/bloglite) ☆`344`
- PHP blog with an expandable framework [s9y/Serendipity](https://github.com/s9y/Serendipity) ☆`228`
- Blog engine with posts and comments [talen8/FlecBlog](https://github.com/talen8/FlecBlog) ☆`125`
- Blog host for many sites [antville/antville](https://github.com/antville/antville) ☆`91`

<a id="cms--wikis"></a>
**Wikis**

- Wiki for a small project or many editors [requarks/wiki](https://github.com/requarks/wiki) ☆`29,559`
- Wiki and documentation for a team [docmost/docmost](https://github.com/docmost/docmost) ☆`22,775`
- Wiki that stores pages in Git [gollum/gollum](https://github.com/gollum/gollum) ☆`14,363`
- Wiki and documentation site with search [chaitin/PandaWiki](https://github.com/chaitin/PandaWiki) ☆`10,717`
- Wiki that runs as a single HTML file [TiddlyWiki/TiddlyWiki5](https://github.com/TiddlyWiki/TiddlyWiki5) ☆`8,725`
- Wiki engine for collaborative sites [wikimedia/mediawiki](https://github.com/wikimedia/mediawiki) ☆`5,276`
- Wiki engine [dokuwiki/dokuwiki](https://github.com/dokuwiki/dokuwiki) ☆`4,778`
- Markdown knowledge base stored as files [ryanlelek/Raneto](https://github.com/ryanlelek/Raneto) ☆`2,903`
- Knowledge base for internal and customer docs [documize/community](https://github.com/documize/community) ☆`2,420`
- Wiki that stores pages in Git, Darcs, or Mercurial [jgm/gitit](https://github.com/jgm/gitit) ☆`2,285`
- Desktop wiki stored as plain text files [zim-desktop-wiki/zim-desktop-wiki](https://github.com/zim-desktop-wiki/zim-desktop-wiki) ☆`2,209`
- Wiki application for Django sites [django-wiki/django-wiki](https://github.com/django-wiki/django-wiki) ☆`1,943`
- Wiki in Markdown, with history kept in Git [redimp/otterwiki](https://github.com/redimp/otterwiki) ☆`1,608`
- Team wiki written in Markdown [growilabs/growi](https://github.com/growilabs/growi) ☆`1,486`
- Wiki platform you build applications on [xwiki/xwiki-platform](https://github.com/xwiki/xwiki-platform) ☆`1,362`
- Wiki in one Go binary, with Markdown on disk [perber/leafwiki](https://github.com/perber/leafwiki) ☆`1,300`
- Markdown wiki for a team [crowi/crowi](https://github.com/crowi/crowi) ☆`1,105`
- Flat-file wiki in a single Go binary [leomoon-studios/wiki-go](https://github.com/leomoon-studios/wiki-go) ☆`640`
- Markdown wiki with no database [Zavy86/WikiDocs](https://github.com/Zavy86/WikiDocs) ☆`536`
- Publishes sites from Amuse markup stored in Git [melmothx/amusewiki](https://github.com/melmothx/amusewiki) ☆`224`
- Team wiki in Markdown that agents can read and write [zcag/tela](https://github.com/zcag/tela) ☆`138`
- Mix of a wiki, notes, and a small website [vincent-peugnet/wcms](https://github.com/vincent-peugnet/wcms) ☆`59`
- Light multilingual wiki with page rights [WackoWiki/wackowiki](https://github.com/WackoWiki/wackowiki) ☆`55`

<a id="cms--headless"></a>
**Headless**

- Headless CMS with an API for your content [strapi/strapi](https://github.com/strapi/strapi) ☆`73,662`
- Next.js CMS that installs inside your app [payloadcms/payload](https://github.com/payloadcms/payload) ☆`46,418`
- Headless CMS for Node.js, with a GraphQL API [keystonejs/keystone](https://github.com/keystonejs/keystone) ☆`10,013`
- Serverless CMS and application framework [webiny/webiny-js](https://github.com/webiny/webiny-js) ☆`8,055`
- Headless CMS with an API for your own UI [Squidex/squidex](https://github.com/Squidex/squidex) ☆`2,513`
- Headless CMS and API on Laravel [uasoft-indonesia/badaso](https://github.com/uasoft-indonesia/badaso) ☆`1,252`
- Headless CMS with GraphQL and REST APIs [Cockpit-HQ/Cockpit](https://github.com/Cockpit-HQ/Cockpit) ☆`765`
- API creation middleware with an admin interface [thomas4019/expressa](https://github.com/thomas4019/expressa) ☆`451`
- Maintained fork of Directus 9 [LaWebcapsule/d9](https://github.com/LaWebcapsule/d9) ☆`193`

<a id="cms--git-based"></a>
**Git-based**

- Git-based CMS for static sites [decaporg/decap-cms](https://github.com/decaporg/decap-cms) ☆`19,518`
- Git-based CMS with visual editing [tinacms/tinacms](https://github.com/tinacms/tinacms) ☆`13,916`
- Editor for content stored in Git [hunvreus/pagescms](https://github.com/hunvreus/pagescms) ☆`4,422`
- Git-based CMS for static sites [sveltia/sveltia-cms](https://github.com/sveltia/sveltia-cms) ☆`3,238`
- Git-based CMS with a TypeScript API [Thinkmill/keystatic](https://github.com/Thinkmill/keystatic) ☆`2,582`

<a id="cms--flat-file"></a>
**Flat-file**

- Flat-file CMS [getgrav/grav](https://github.com/getgrav/grav) ☆`15,754`
- Static file CMS with an editing interface [lektor/lektor](https://github.com/lektor/lektor) ☆`3,960`
- Flat-file CMS in PHP, stored as JSON [bludit/bludit](https://github.com/bludit/bludit) ☆`1,485`
- Databaseless PHP blog and flat-file CMS [danpros/htmly](https://github.com/danpros/htmly) ☆`1,371`
- Publishes Markdown files as a website [flowershow/flowershow](https://github.com/flowershow/flowershow) ☆`1,125`
- Flat-file CMS and template engine [marcantondahmen/automad](https://github.com/marcantondahmen/automad) ☆`974`
- Flat-file CMS in a handful of PHP files [WonderCMS/wondercms](https://github.com/WonderCMS/wondercms) ☆`749`
- Flat-file CMS for websites and ebooks [typemill/typemill](https://github.com/typemill/typemill) ☆`632`
- Flat-file CMS for sites, with no database [pluxml/PluXml](https://github.com/pluxml/PluXml) ☆`234`
- Blog engine in PHP, with no database [flatpressblog/flatpress](https://github.com/flatpressblog/flatpress) ☆`219`
- CMS for sites written in Markdown and Twig [Pushword/Pushword](https://github.com/Pushword/Pushword) ☆`30`
## Commerce

- Commerce platform you can extend [medusajs/medusa](https://github.com/medusajs/medusa) ☆`37,960`
- E-commerce and marketplace platform on Laravel [bagisto/bagisto](https://github.com/bagisto/bagisto) ☆`28,710`
- Headless commerce API that speaks GraphQL [saleor/saleor](https://github.com/saleor/saleor) ☆`23,699`
- Headless commerce platform with a REST API [spree/spree](https://github.com/spree/spree) ☆`15,913`
- E-commerce platform for an online store [magento/magento2](https://github.com/magento/magento2) ☆`12,256`
- Online store on WordPress [woocommerce/woocommerce](https://github.com/woocommerce/woocommerce) ☆`10,658`
- TypeScript store with GraphQL and React [evershopcommerce/evershop](https://github.com/evershopcommerce/evershop) ☆`10,609`
- Online store for merchants and customers [PrestaShop/PrestaShop](https://github.com/PrestaShop/PrestaShop) ☆`9,314`
- Online store [opencart/opencart](https://github.com/opencart/opencart) ☆`8,256`
- E-commerce framework on Symfony [Sylius/Sylius](https://github.com/Sylius/Sylius) ☆`8,589`
- Headless commerce platform built with TypeScript, NestJS, React [vendurehq/vendure](https://github.com/vendurehq/vendure) ☆`8,671`
- E-commerce framework on Rails [solidusio/solidus](https://github.com/solidusio/solidus) ☆`5,355`
- Online shop and marketplace on Laravel [aimeos/aimeos](https://github.com/aimeos/aimeos) ☆`5,476`
- Web point of sale for a shop counter [opensourcepos/opensourcepos](https://github.com/opensourcepos/opensourcepos) ☆`4,578`
- Online store for merchants [shopware/shopware](https://github.com/shopware/shopware) ☆`3,494`
- Ad server for publishers [revive-adserver/revive-adserver](https://github.com/revive-adserver/revive-adserver) ☆`1,529`
- Point of sale for a shop [Blair2004/NexoPOS](https://github.com/Blair2004/NexoPOS) ☆`1,325`
- E-commerce framework [thelia/thelia](https://github.com/thelia/thelia) ☆`885`
- Price tracker for shops, with alerts [Cybrarist/Discount-Bandit](https://github.com/Cybrarist/Discount-Bandit) ☆`777`
- Online store on Laravel [gp247-official/s-cart](https://github.com/gp247-official/s-cart) ☆`737`
- Shopping cart in one file, with a built-in database [shurco/mycart](https://github.com/shurco/mycart) ☆`364`
- Online store built on Pimcore [coreshop/CoreShop](https://github.com/coreshop/CoreShop) ☆`291`
- Classifieds and marketplace [mindstellar/shopclass](https://github.com/mindstellar/shopclass) ☆`119`
## Communication


<a id="communication--email-suites"></a>
**Email Suites**

- Mail server in Docker, configured by files [docker-mailserver/docker-mailserver](https://github.com/docker-mailserver/docker-mailserver) ☆`19,841`
- Mail and collaboration server [stalwartlabs/stalwart](https://github.com/stalwartlabs/stalwart) ☆`17,353`
- Mail delivery for websites, on your servers [postalserver/postal](https://github.com/postalserver/postal) ☆`17,050`
- Mail server with newsletters [Billionmail/BillionMail](https://github.com/Billionmail/BillionMail) ☆`16,583`
- Mail server and webmail for one domain [mail-in-a-box/mailinabox](https://github.com/mail-in-a-box/mailinabox) ☆`15,497`
- Mail server packaged for Docker [mailcow/mailcow-dockerized](https://github.com/mailcow/mailcow-dockerized) ☆`14,004`
- Mail server as a set of Docker images [Mailu/Mailu](https://github.com/Mailu/Mailu) ☆`7,713`
- Email aliases that hide your real address [simple-login/app](https://github.com/simple-login/app) ☆`7,231`
- All-in-one mail server with SMTP and IMAP [foxcpp/maddy](https://github.com/foxcpp/maddy) ☆`6,152`
- Low-maintenance mail server for your own domains [mjl-/mox](https://github.com/mjl-/mox) ☆`6,023`
- Anonymous email forwarding [anonaddy/anonaddy](https://github.com/anonaddy/anonaddy) ☆`4,993`
- Mail hosting platform with an admin panel [modoboa/modoboa](https://github.com/modoboa/modoboa) ☆`3,551`
- Personal mail server in a single file [Jinnrry/PMail](https://github.com/Jinnrry/PMail) ☆`2,512`
- Scalable IMAP and POP3 mail server [zone-eu/wildduck](https://github.com/zone-eu/wildduck) ☆`2,114`
- Mail server for Linux and BSD [iredmail/iRedMail](https://github.com/iredmail/iRedMail) ☆`1,867`
- Dovecot mail server [dovecot/core](https://github.com/dovecot/core) ☆`1,316`
- Lets any mail client talk to Exchange and Office 365 [mguessan/davmail](https://github.com/mguessan/davmail) ☆`792`
- Mail server and secure gateway [deeztek/Hermes-Secure-Email-Gateway](https://github.com/deeztek/Hermes-Secure-Email-Gateway) ☆`147`
- Mail server with SMTP, IMAP, and webmail [chenyuwebwawa/OpenMail](https://github.com/chenyuwebwawa/OpenMail) ☆`118`

<a id="communication--mail-archives"></a>
**Mail Archives**

- Archives and searches mail from several providers [LogicLabs-OU/OpenArchiver](https://github.com/LogicLabs-OU/OpenArchiver) ☆`2,540`
- Archives, searches, and exports email [s1t5/mail-archiver](https://github.com/s1t5/mail-archiver) ☆`2,375`
- Archives mail and makes it searchable [rustmailer/bichon](https://github.com/rustmailer/bichon) ☆`2,180`
- Email archiving application [jsuto/piler](https://github.com/jsuto/piler) ☆`377`

<a id="communication--irc-servers"></a>
**IRC Servers**

- IRC server in Go, with accounts and history [ergochat/ergo](https://github.com/ergochat/ergo) ☆`3,396`
- Internet Relay Chat (IRCv3) server for UNIX-like and Windows [inspircd/inspircd](https://github.com/inspircd/inspircd) ☆`1,369`
- IRC server for small or private networks [ngircd/ngircd](https://github.com/ngircd/ngircd) ☆`592`
- IRC server for chat networks [unrealircd/unrealircd](https://github.com/unrealircd/unrealircd) ☆`538`
- Scalable IRCv3 server, used with services [solanum-ircd/solanum](https://github.com/solanum-ircd/solanum) ☆`270`
- IRC server for POSIX systems [ircd-hybrid/ircd-hybrid](https://github.com/ircd-hybrid/ircd-hybrid) ☆`202`
- IRC network that stays up without netsplits [robustirc/robustirc](https://github.com/robustirc/robustirc) ☆`193`

<a id="communication--irc-clients"></a>
**IRC Clients**

- Web IRC client designed for your own server [thelounge/thelounge](https://github.com/thelounge/thelounge) ☆`6,392`
- Modular chat client, with IRC as one plugin [weechat/weechat](https://github.com/weechat/weechat) ☆`3,434`
- IRC bouncer that keeps your connection [znc/znc](https://github.com/znc/znc) ☆`2,139`
- IRC bouncer and client [amiantos/lurker](https://github.com/amiantos/lurker) ☆`145`

<a id="communication--mail-transfer"></a>
**Mail Transfer**

- SMTP server in Node.js, built from plugins [haraka/Haraka](https://github.com/haraka/Haraka) ☆`5,663`
- Server for the SMTP mail protocol [OpenSMTPD/OpenSMTPD](https://github.com/OpenSMTPD/OpenSMTPD) ☆`593`
- Small mail transfer agent for home and office [corecode/dma](https://github.com/corecode/dma) ☆`268`

<a id="communication--mailing-lists"></a>
**Mailing Lists**

- Newsletter and mailing list manager in one binary [knadh/listmonk](https://github.com/knadh/listmonk) ☆`24,904`
- Automates marketing campaigns for a business [mautic/mautic](https://github.com/mautic/mautic) ☆`11,308`
- Sends email, SMS, and other customer messages [dittofeed/dittofeed](https://github.com/dittofeed/dittofeed) ☆`3,129`
- Sends newsletters and collects sign-ups [pentacent/keila](https://github.com/pentacent/keila) ☆`2,283`
- Manager for email campaigns and newsletters [phpList/phplist3](https://github.com/phpList/phplist3) ☆`887`
- Mailing list manager with moderation and archives [sympa-community/sympa](https://github.com/sympa-community/sympa) ☆`322`
- Newsletters for your own list [dcodesdev/LetterSpace](https://github.com/dcodesdev/LetterSpace) ☆`103`

<a id="communication--chat"></a>
**Chat**

- Team chat with voice calls and federation [RocketChat/Rocket.Chat](https://github.com/RocketChat/Rocket.Chat) ☆`46,921`
- Team chat for an organization [mattermost/mattermost](https://github.com/mattermost/mattermost) ☆`39,986`
- Team chat organized by topics [zulip/zulip](https://github.com/zulip/zulip) ☆`26,577`
- Messaging network with no user identifiers [simplex-chat/simplex-chat](https://github.com/simplex-chat/simplex-chat) ☆`19,975`
- WhatsApp API gateway you host yourself [rmyndharis/OpenWA](https://github.com/rmyndharis/OpenWA) ☆`18,157`
- Matrix client for web and desktop [element-hq/element-web](https://github.com/element-hq/element-web) ☆`13,741`
- Instant messaging server with a JSON API [tinode/chat](https://github.com/tinode/chat) ☆`13,623`
- Free and instant messaging and VoIP chat app built for friends [fluxerapp/fluxer](https://github.com/fluxerapp/fluxer) ☆`11,928`
- Matrix homeserver you run on your own server [element-hq/synapse](https://github.com/element-hq/synapse) ☆`4,910`
- XMPP chat client for the browser [conversejs/converse.js](https://github.com/conversejs/converse.js) ☆`3,312`
- Matrix homeserver in Rust, successor to conduwuit [matrix-construct/tuwunel](https://github.com/matrix-construct/tuwunel) ☆`2,938`
- Library for the serverless Tox messenger [TokTok/c-toxcore](https://github.com/TokTok/c-toxcore) ☆`2,726`
- Docker files that deploy a full Stoat instance [stoatchat/self-hosted](https://github.com/stoatchat/self-hosted) ☆`2,717`
- Secure peer-to-peer chat that is serverless, decentralized [jeremyckahn/chitchatter](https://github.com/jeremyckahn/chitchatter) ☆`2,379`
- Federated messenger with encrypted topics [balzack/databag](https://github.com/balzack/databag) ☆`1,515`
- Chat server with voice and video [TheZwiss/backspace](https://github.com/TheZwiss/backspace) ☆`175`
- Chat server as an alternative to XMPP [SAMA-Communications/sama-server](https://github.com/SAMA-Communications/sama-server) ☆`162`

<a id="communication--notifications"></a>
**Notifications**

- Sends product and agent messages to many channels [novuhq/novu](https://github.com/novuhq/novu) ☆`40,558`
- Sends push notifications over HTTP PUT or POST [binwiederhier/ntfy](https://github.com/binwiederhier/ntfy) ☆`36,431`
- Sends notifications to many services [caronc/apprise](https://github.com/caronc/apprise) ☆`18,317`
- Server for sending and receiving messages in real-time per WebSocket [gotify/server](https://github.com/gotify/server) ☆`16,652`
- Push notification server written in Go [appleboy/gorush](https://github.com/appleboy/gorush) ☆`8,811`
- Relays push notifications to you over Matrix [pushbits/server](https://github.com/pushbits/server) ☆`370`
- Notification gateway for email, SMS, and push [devkitshq/notifkit](https://github.com/devkitshq/notifkit) ☆`221`

<a id="communication--live-chat"></a>
**Live Chat**

- Chatbot builder you design in the browser [baptisteArno/typebot.io](https://github.com/baptisteArno/typebot.io) ☆`10,803`
- Live chat server with a web client [taoshihan1991/goflylivechat](https://github.com/taoshihan1991/goflylivechat) ☆`2,607`
- Live chat widget for a website [LiveHelperChat/livehelperchat](https://github.com/LiveHelperChat/livehelperchat) ☆`2,264`
- Live chat and chatbots for a website [Tiledesk/tiledesk](https://github.com/Tiledesk/tiledesk) ☆`332`

<a id="communication--sip"></a>
**SIP**

- Telecom stack for voice calls over IP [signalwire/freeswitch](https://github.com/signalwire/freeswitch) ☆`5,403`
- Phone system and telephony toolkit [asterisk/asterisk](https://github.com/asterisk/asterisk) ☆`3,792`
- SIP server for voice over IP [kamailio/kamailio](https://github.com/kamailio/kamailio) ☆`3,038`
- Captures SIP and VoIP traffic for review [sipcapture/homer](https://github.com/sipcapture/homer) ☆`2,041`
- SIP proxy, location server, and registrar [fonoster/routr](https://github.com/fonoster/routr) ☆`1,751`
- SIP server for voice over IP [OpenSIPS/opensips](https://github.com/OpenSIPS/opensips) ☆`1,565`
- Web UI for a multi-tenant phone system [fusionpbx/fusionpbx](https://github.com/fusionpbx/fusionpbx) ☆`1,116`
- Phone system in Rust, controlled over HTTP [restsend/rustpbx](https://github.com/restsend/rustpbx) ☆`882`
- SIP proxy and push gateway for VoIP [BelledonneCommunications/flexisip](https://github.com/BelledonneCommunications/flexisip) ☆`196`

<a id="communication--forums"></a>
**Forums**

- Community forum with real-time discussion [discourse/discourse](https://github.com/discourse/discourse) ☆`48,238`
- Forum software for a website community [flarum/flarum](https://github.com/flarum/flarum) ☆`16,455`
- Forum on Node.js with real-time discussions [NodeBB/NodeBB](https://github.com/NodeBB/NodeBB) ☆`15,269`
- Forum application [rafalp/Misago](https://github.com/rafalp/Misago) ☆`2,778`
- Forum in Python, built with Flask [flaskbb/flaskbb](https://github.com/flaskbb/flaskbb) ☆`2,663`
- Groups discuss a proposal and vote on it [loomio/loomio](https://github.com/loomio/loomio) ☆`2,639`
- Bulletin board for a web community [phpbb/phpbb](https://github.com/phpbb/phpbb) ☆`2,118`
- Forum with chat and comments [debiki/talkyard](https://github.com/debiki/talkyard) ☆`1,818`
- Forum software written in PHP [mybb/mybb](https://github.com/mybb/mybb) ☆`1,251`
- Forum software for a web community [SimpleMachines/SMF](https://github.com/SimpleMachines/SMF) ☆`764`
- BBS software you run on Node.js [NuSkooler/enigma-bbs](https://github.com/NuSkooler/enigma-bbs) ☆`688`

<a id="communication--networks"></a>
**Networks**

- Federated microblog for text, photos, and video [mastodon/mastodon](https://github.com/mastodon/mastodon) ☆`50,963`
- Schedules social posts and shows analytics [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) ☆`44,790`
- Federated forum for links and discussions [LemmyNet/lemmy](https://github.com/LemmyNet/lemmy) ☆`14,737`
- Distributed social network built for privacy [diaspora/diaspora](https://github.com/diaspora/diaspora) ☆`13,652`
- Federated social network [misskey-dev/misskey](https://github.com/misskey-dev/misskey) ☆`11,448`
- Federated network for sharing photos [pixelfed/pixelfed](https://github.com/pixelfed/pixelfed) ☆`7,183`
- Social network for a company or community [humhub/humhub](https://github.com/humhub/humhub) ☆`6,810`
- Private front-end for Reddit [redlib-org/redlib](https://github.com/redlib-org/redlib) ☆`4,110`
- Blogging and chat on top of XMPP [movim/movim](https://github.com/movim/movim) ☆`2,087`
- Framework for building social websites [Elgg/Elgg](https://github.com/Elgg/Elgg) ☆`1,683`
- Social network that reaches the fediverse [friendica/friendica](https://github.com/friendica/friendica) ☆`1,703`
- Social network you host yourself [opensource-socialnetwork/opensource-socialnetwork](https://github.com/opensource-socialnetwork/opensource-socialnetwork) ☆`1,263`
- Peer-to-peer network for private publishing [hyphanet/fred](https://github.com/hyphanet/fred) ☆`1,245`
- Social features for a WordPress site [buddypress/buddypress](https://github.com/buddypress/buddypress) ☆`258`
- ActivityPub bridge for a static site [importantimport/hatsu](https://github.com/importantimport/hatsu) ☆`258`
- Social platform for a local community [carlnewton/habitat](https://github.com/carlnewton/habitat) ☆`162`

<a id="communication--comments"></a>
**Comments**

- Embeds comments in a blog or article [umputun/remark42](https://github.com/umputun/remark42) ☆`5,672`
- Comment server meant to replace Disqus [isso-comments/isso](https://github.com/isso-comments/isso) ☆`5,315`
- Comment system with its own backend [walinejs/waline](https://github.com/walinejs/waline) ☆`3,178`
- Comment system for a blog or website [ArtalkJS/Artalk](https://github.com/ArtalkJS/Artalk) ☆`2,396`
- Comment system you embed in a site [twikoojs/twikoo](https://github.com/twikoojs/twikoo) ☆`2,321`
- Comment platform with moderation tools [coralproject/talk](https://github.com/coralproject/talk) ☆`2,013`
- Comment system built to skip tracking [devrsi0n/chirpy](https://github.com/devrsi0n/chirpy) ☆`601`

<a id="communication--questions"></a>
**Questions**

- Question-and-answer site for a team or community [apache/answer](https://github.com/apache/answer) ☆`15,740`
- Team question site inspired by Stack Overflow [Erudika/scoold](https://github.com/Erudika/scoold) ☆`919`
- Question site that hosts many communities [codidact/qpixel](https://github.com/codidact/qpixel) ☆`445`

<a id="communication--video-calls"></a>
**Video Calls**

- Video meetings in the browser [jitsi/jitsi-meet](https://github.com/jitsi/jitsi-meet) ☆`30,523`
- WebRTC server for voice, video, and AI [livekit/livekit](https://github.com/livekit/livekit) ☆`22,927`
- Virtual classroom for live teaching [bigbluebutton/bigbluebutton](https://github.com/bigbluebutton/bigbluebutton) ☆`9,311`
- General-purpose WebRTC server [meetecho/janus-gateway](https://github.com/meetecho/janus-gateway) ☆`9,219`
- Low-latency voice chat [mumble-voip/mumble](https://github.com/mumble-voip/mumble) ☆`8,502`
- Peer-to-peer video calls in the browser [miroslavpejic85/mirotalk](https://github.com/miroslavpejic85/mirotalk) ☆`5,024`
- WebRTC video router for meetings [jitsi/jitsi-videobridge](https://github.com/jitsi/jitsi-videobridge) ☆`3,118`
- Video meetings routed by a media server [miroslavpejic85/mirotalksfu](https://github.com/miroslavpejic85/mirotalksfu) ☆`3,196`
- Videoconference server that is easy to run [jech/galene](https://github.com/jech/galene) ☆`1,479`
- Video meetings with a shared whiteboard [apache/openmeetings](https://github.com/apache/openmeetings) ☆`694`
- Video conferencing on LiveKit [mynaparrot/plugNmeet](https://github.com/mynaparrot/plugNmeet) ☆`594`
- One-to-one video calls in the browser [miroslavpejic85/mirotalkc2c](https://github.com/miroslavpejic85/mirotalkc2c) ☆`525`

<a id="communication--webmail"></a>
**Webmail**

- Browser mail client for IMAP accounts [roundcube/roundcubemail](https://github.com/roundcube/roundcubemail) ☆`7,354`
- All your email, from all your accounts, in one place [cypht-org/cypht](https://github.com/cypht-org/cypht) ☆`1,854`
- Webmail client for Stalwart over JMAP [bulwarkmail/webmail](https://github.com/bulwarkmail/webmail) ☆`1,811`
- Webmail client forked from RainLoop [the-djmaze/snappymail](https://github.com/the-djmaze/snappymail) ☆`1,801`
- Webmail with calendar and contacts [kurrier-org/kurrier](https://github.com/kurrier-org/kurrier) ☆`1,085`

<a id="communication--xmpp-servers"></a>
**XMPP Servers**

- XMPP server for instant messaging [processone/ejabberd](https://github.com/processone/ejabberd) ☆`6,770`
- Real-time collaboration server over XMPP [igniterealtime/Openfire](https://github.com/igniterealtime/Openfire) ☆`3,078`
- XMPP server for instant messaging [esl/MongooseIM](https://github.com/esl/MongooseIM) ☆`1,762`
- Docker images for the Snikket messaging service [snikket-im/snikket-server](https://github.com/snikket-im/snikket-server) ☆`485`
- Modular XMPP server written in Java [tigase/tigase-server](https://github.com/tigase/tigase-server) ☆`357`
## Business


<a id="business--erp"></a>
**ERP**

- Suite of business apps for CRM, warehouse, and HR [odoo/odoo](https://github.com/odoo/odoo) ☆`56,751`
- Invoices, stock, and people in one system [frappe/erpnext](https://github.com/frappe/erpnext) ☆`42,621`
- ERP on Laravel for accounting, stock, and HR [aureuserp/aureuserp](https://github.com/aureuserp/aureuserp) ☆`12,583`
- Business platform for ERP, CRM, and HR [ever-co/gauzy](https://github.com/ever-co/gauzy) ☆`8,994`
- ERP and CRM for invoices, orders, and stock [Dolibarr/dolibarr](https://github.com/Dolibarr/dolibarr) ☆`8,023`
- ERP in Java for orders, products, and accounting [apache/ofbiz-framework](https://github.com/apache/ofbiz-framework) ☆`1,192`
- Double-entry accounting and ERP for a small business [ledgersmb/LedgerSMB](https://github.com/ledgersmb/LedgerSMB) ☆`586`

<a id="business--crm"></a>
**CRM**

- CRM you build and version with your stack [twentyhq/twenty](https://github.com/twentyhq/twenty) ☆`62,931`
- Personal CRM for people and the things you own [monicahq/monica](https://github.com/monicahq/monica) ☆`26,170`
- CRM on Laravel for a full customer lifecycle [krayin/laravel-crm](https://github.com/krayin/laravel-crm) ☆`24,458`
- ERP and CRM for invoices, quotes, and accounting [idurar/idurar-erp-crm](https://github.com/idurar/idurar-erp-crm) ☆`9,026`
- Enterprise CRM that you host yourself [SuiteCRM/SuiteCRM](https://github.com/SuiteCRM/SuiteCRM) ☆`5,941`
- CRM for leads, contacts, and sales [espocrm/espocrm](https://github.com/espocrm/espocrm) ☆`3,764`
- Low-code platform for CRM and workflows [cortezaproject/corteza](https://github.com/cortezaproject/corteza) ☆`2,209`
- CRM that AI agents can read and update [relaticle/relaticle](https://github.com/relaticle/relaticle) ☆`1,989`
- OroCRM edition without the shop modules [oroinc/crm-application](https://github.com/oroinc/crm-application) ☆`1,015`
- CRM with tasks, email, and analytics [DjangoCRM/django-crm](https://github.com/DjangoCRM/django-crm) ☆`676`
- Groupware and CRM for an organization [Intermesh/groupoffice](https://github.com/Intermesh/groupoffice) ☆`292`
- CRM with custom modules and fields [iceburgcrm/iceburgcrm](https://github.com/iceburgcrm/iceburgcrm) ☆`228`
## Dashboards


<a id="dashboards--homelab"></a>
**Homelab**

- Dashboard that gathers your feeds in one place [glanceapp/glance](https://github.com/glanceapp/glance) ☆`38,856`
- Dashboard of apps, configured in YAML [gethomepage/homepage](https://github.com/gethomepage/homepage) ☆`34,317`
- Homepage dashboard for a homelab [lissy93/dashy](https://github.com/lissy93/dashy) ☆`27,320`
- Static homepage for your server [homer-dashboard/homer](https://github.com/homer-dashboard/homer) ☆`11,815`
- Dashboard and launcher for your web apps [linuxserver/Heimdall](https://github.com/linuxserver/Heimdall) ☆`9,452`
- Start page for your services [pawelmalak/flame](https://github.com/pawelmalak/flame) ☆`6,705`
- Dashboard of your apps, arranged by drag and drop [homarr-labs/homarr](https://github.com/homarr-labs/homarr) ☆`5,638`
- Homepage you arrange for your services [hywax/mafl](https://github.com/hywax/mafl) ☆`762`
- Homepage for services, not tied to Docker [notclickable-jordan/starbase-80](https://github.com/notclickable-jordan/starbase-80) ☆`569`
- Start page and bookmark dashboard [soulteary/flare](https://github.com/soulteary/flare) ☆`180`
- Homelab dashboard with live health checks [Turbootzz/Nimbus](https://github.com/Turbootzz/Nimbus) ☆`144`
- Dashboard for your services, from one config file [Coyenn/iso](https://github.com/Coyenn/iso) ☆`160`
- Dashboard of links, one page per user [knrdl/hubleys-dashboard](https://github.com/knrdl/hubleys-dashboard) ☆`126`
- Landing page that discovers services on its own [adinhodovic/compass](https://github.com/adinhodovic/compass) ☆`109`

<a id="dashboards--link-pages"></a>
**Link Pages**

- Page of links, like a self-run Linktree [LinkStackOrg/LinkStack](https://github.com/LinkStackOrg/LinkStack) ☆`4,004`
- Link page with ready-made branded buttons [sethcottle/littlelink](https://github.com/sethcottle/littlelink) ☆`3,179`
- Start page that lists links and small custom pages [kodehat/portkey](https://github.com/kodehat/portkey) ☆`191`
## Databases


<a id="databases--spreadsheets"></a>
**Spreadsheets**

- Team database of tables, views, and an API [teableio/teable](https://github.com/teableio/teable) ☆`22,145`
- Spreadsheet database for a team [apitable/apitable](https://github.com/apitable/apitable) ☆`15,697`
- Database you build in the browser, without code [baserow/baserow](https://github.com/baserow/baserow) ☆`6,626`
- Spreadsheet interface for PostgreSQL data [mathesar-foundation/mathesar](https://github.com/mathesar-foundation/mathesar) ☆`5,221`

<a id="databases--clients"></a>
**Clients**

- Database management in a single PHP file [vrana/adminer](https://github.com/vrana/adminer) ☆`8,011`
- Database studio in the browser [outerbase/studio](https://github.com/outerbase/studio) ☆`6,022`
- Web interface for managing SQL databases [dbeaver/cloudbeaver](https://github.com/dbeaver/cloudbeaver) ☆`5,284`
- Database client for several engines, in the browser [libredb/libredb-studio](https://github.com/libredb/libredb-studio) ☆`1,438`
- Database editor for SQL engines and Redis [cin12211/orca-q](https://github.com/cin12211/orca-q) ☆`241`
- Panel for running your own databases [databasifylabs/databasify](https://github.com/databasifylabs/databasify) ☆`156`

<a id="databases--diagrams"></a>
**Diagrams**

- Database diagram editor and SQL generator [drawdb-io/drawdb](https://github.com/drawdb-io/drawdb) ☆`40,544`
- Visualizes a database schema from one query [chartdb/chartdb](https://github.com/chartdb/chartdb) ☆`23,267`
- Explores a database schema and its data [azimuttapp/azimutt](https://github.com/azimuttapp/azimutt) ☆`2,204`
- Draws a database schema and generates SQL [stackrender/stackrender](https://github.com/stackrender/stackrender) ☆`566`

<a id="databases--databases"></a>
**Databases**

- Database for financial transactions [tigerbeetle/tigerbeetle](https://github.com/tigerbeetle/tigerbeetle) ☆`17,685`
- Reviews and controls changes to your databases [bytebase/bytebase](https://github.com/bytebase/bytebase) ☆`14,823`
- Publishes a dataset as a site and an API [simonw/datasette](https://github.com/simonw/datasette) ☆`11,871`
- Stores and tokenizes personal records [securitybunker/databunker](https://github.com/securitybunker/databunker) ☆`1,504`
## Design

- Virtual whiteboard for sketching hand-drawn like diagrams [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) ☆`138,301`
- Design and prototype tool for product teams [penpot/penpot](https://github.com/penpot/penpot) ☆`63,916`
- Diagram and whiteboard editor in the browser [jgraph/drawio](https://github.com/jgraph/drawio) ☆`10,111`
- Shared whiteboard in the browser [lovasoa/whitebophir](https://github.com/lovasoa/whitebophir) ☆`2,708`
## Development


<a id="development--api"></a>
**API**

- API client that runs in the browser [hoppscotch/hoppscotch](https://github.com/hoppscotch/hoppscotch) ☆`81,251`
- API gateway for LLM providers [QuantumNous/new-api](https://github.com/QuantumNous/new-api) ☆`54,406`
- API gateway for HTTP, LLM, and MCP traffic [Kong/kong](https://github.com/Kong/kong) ☆`44,578`
- LLM API gateway and quota manager [songquanpeng/one-api](https://github.com/songquanpeng/one-api) ☆`37,639`
- GraphQL API in front of your databases [hasura/graphql-engine](https://github.com/hasura/graphql-engine) ☆`32,131`
- API gateway with dynamic routing and plugins [apache/apisix](https://github.com/apache/apisix) ☆`17,489`
- Realtime messaging server for application clients [centrifugal/centrifugo](https://github.com/centrifugal/centrifugo) ☆`11,156`
- API gateway for REST, GraphQL, gRPC, and MCP [TykTechnologies/tyk](https://github.com/TykTechnologies/tyk) ☆`10,922`
- Framework for assembling an API gateway [luraproject/lura](https://github.com/luraproject/lura) ☆`6,807`
- Sends webhooks and retries failed deliveries [svix/svix-webhooks](https://github.com/svix/svix-webhooks) ☆`3,544`
- Realtime server for WebSockets and SSE [anycable/anycable](https://github.com/anycable/anycable) ☆`2,396`
- API gateway with a developer portal [apioo/fusio](https://github.com/apioo/fusio) ☆`2,135`
- API layer in front of your databases [dreamfactorysoftware/dreamfactory](https://github.com/dreamfactorysoftware/dreamfactory) ☆`1,794`
- Gateway in front of several LLM providers [ENTERPILOT/GoModel](https://github.com/ENTERPILOT/GoModel) ☆`1,506`
- Turns many data sources into one GraphQL API [exogee-technology/graphweaver](https://github.com/exogee-technology/graphweaver) ☆`556`
- AI gateway for OpenAI, Anthropic, Gemini, and ElevenLabs SDKs [logicplanes/kaeso](https://github.com/logicplanes/kaeso) ☆`117`
- Hosts webhooks, APIs, and scheduled scripts [rapidforge-io/rapidforge](https://github.com/rapidforge-io/rapidforge) ☆`45`
- API gateway with plugins, configured in YAML [capricont/aastro](https://github.com/capricont/aastro) ☆`31`

<a id="development--ci"></a>
**CI**

- Automation server for build and delivery pipelines [jenkinsci/jenkins](https://github.com/jenkinsci/jenkins) ☆`26,879`
- CI engine for pipelines from your repositories [woodpecker-ci/woodpecker](https://github.com/woodpecker-ci/woodpecker) ☆`8,474`
- Automation system that runs CI pipelines [concourse/concourse](https://github.com/concourse/concourse) ☆`7,953`
- CI and deploy in one binary [huangchengsir/pipewright](https://github.com/huangchengsir/pipewright) ☆`185`

<a id="development--editors"></a>
**Editors**

- VS Code in the browser [coder/code-server](https://github.com/coder/code-server) ☆`80,142`
- Cloud development environments and coding agents [coder/coder](https://github.com/coder/coder) ☆`17,733`
- Environment for notebooks, terminals, and files [jupyterlab/jupyterlab](https://github.com/jupyterlab/jupyterlab) ☆`15,479`
- Multi-user server for Jupyter notebooks [jupyterhub/jupyterhub](https://github.com/jupyterhub/jupyterhub) ☆`8,373`
- Cloud development environments on Kubernetes [eclipse-che/che](https://github.com/eclipse-che/che) ☆`7,171`
- Interactive Elixir notebooks in the browser [livebook-dev/livebook](https://github.com/livebook-dev/livebook) ☆`6,139`
- IDE for the R language, with editor and console [rstudio/rstudio](https://github.com/rstudio/rstudio) ☆`5,115`
- Code playground in the browser, with no server [live-codes/livecodes](https://github.com/live-codes/livecodes) ☆`1,545`
- Browser IDE, a maintained fork of Codiad [Atheos/Atheos](https://github.com/Atheos/Atheos) ☆`680`

<a id="development--feature-flags"></a>
**Feature Flags**

- Feature flags that control a rollout [Unleash/unleash](https://github.com/Unleash/unleash) ☆`14,419`
- Feature flags and remote configuration [Flagsmith/flagsmith](https://github.com/Flagsmith/flagsmith) ☆`10,558`
- Feature flags stored in your Git repository [flipt-io/flipt](https://github.com/flipt-io/flipt) ☆`4,973`
- Feature flags in your code, through a relay proxy [thomaspoignant/go-feature-flag](https://github.com/thomaspoignant/go-feature-flag) ☆`2,176`
- Rolls a feature out and rolls it back [featbit/featbit](https://github.com/featbit/featbit) ☆`2,014`
- Feature flags and remote configuration [Ryware/nona-config](https://github.com/Ryware/nona-config) ☆`54`

<a id="development--localization"></a>
**Localization**

- Localization platform you host and control [WeblateOrg/weblate](https://github.com/WeblateOrg/weblate) ☆`6,230`
- Translation manager with in-context editing [tolgee/tolgee-platform](https://github.com/tolgee/tolgee-platform) ☆`4,181`
- Translation manager for app strings [ever-co/traduora](https://github.com/ever-co/traduora) ☆`2,143`
- Git-based translation management system [generaltranslation/inlang](https://github.com/generaltranslation/inlang) ☆`2,016`
- Translation manager that stores strings in version control [mozilla/pontoon](https://github.com/mozilla/pontoon) ☆`1,688`
- Translation history and a UI for translators [mirego/accent](https://github.com/mirego/accent) ☆`1,498`
- Translation management tool and content management system [Lessify/localess](https://github.com/Lessify/localess) ☆`75`

<a id="development--low-code"></a>
**Low Code**

- Low-code platform for enterprise apps [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot) ☆`48,927`
- Builds internal tools and admin panels [ToolJet/ToolJet](https://github.com/ToolJet/ToolJet) ☆`41,441`
- Builds admin panels and internal tools [appsmithorg/appsmith](https://github.com/appsmithorg/appsmith) ☆`41,434`
- Builds apps, agents, and automations [Budibase/budibase](https://github.com/Budibase/budibase) ☆`28,507`
- Builds apps from a YAML config file [lowdefy/lowdefy](https://github.com/lowdefy/lowdefy) ☆`3,034`
- Web pages, forms, and charts written in SQL [sqlpage/SQLPage](https://github.com/sqlpage/SQLPage) ☆`2,598`
- No-code builder for database applications [saltcorn/saltcorn](https://github.com/saltcorn/saltcorn) ☆`2,104`
- Low-code applications you host yourself [r3-team/r3](https://github.com/r3-team/r3) ☆`591`
- Low-code framework for database applications [limbas/limbas](https://github.com/limbas/limbas) ☆`59`

<a id="development--git"></a>
**Git**

- Git hosting on your own server [go-gitea/gitea](https://github.com/go-gitea/gitea) ☆`59,926`
- Git service you run from one binary [gogs/gogs](https://github.com/gogs/gogs) ☆`48,083`
- Git hosting, CI, and development environments [harness/harness](https://github.com/harness/harness) ☆`39,187`
- Git hosting with issues and CI [gitlabhq/gitlabhq](https://github.com/gitlabhq/gitlabhq) ☆`24,539`
- Code review, CI, and an issue board [theonedev/onedev](https://github.com/theonedev/onedev) ☆`15,446`
- Git platform on Scala, compatible with the GitHub API [gitbucket/gitbucket](https://github.com/gitbucket/gitbucket) ☆`9,433`
- Inbox for GitHub notifications, with archives [octobox/octobox](https://github.com/octobox/octobox) ☆`4,501`
- Code and document review [reviewboard/reviewboard](https://github.com/reviewboard/reviewboard) ☆`1,740`
- Code review for Git, with inline comments [GerritCodeReview/gerrit](https://github.com/GerritCodeReview/gerrit) ☆`1,250`
- Applies rules to Git pushes over HTTP and SSH [finos/git-proxy](https://github.com/finos/git-proxy) ☆`280`
- Manages Git, Mercurial, and Subversion repositories [scm-manager/scm-manager](https://github.com/scm-manager/scm-manager) ☆`192`
- Minimal Git server run from one configuration file [mcarbonne/minimal-git-server](https://github.com/mcarbonne/minimal-git-server) ☆`51`

<a id="development--trackers"></a>
**Trackers**

- Issue tracker for a software team [makeplane/plane](https://github.com/makeplane/plane) ☆`64,816`
- Framework for chat, projects, CRM, and HR [hcengineering/platform](https://github.com/hcengineering/platform) ☆`28,409`
- Project management for teams and organizations [opf/openproject](https://github.com/opf/openproject) ☆`18,659`
- Goals focused project management system for non-project managers [Leantime/leantime](https://github.com/Leantime/leantime) ☆`12,277`
- Distributed, offline-first bug tracker integrated in git [git-bug/git-bug](https://github.com/git-bug/git-bug) ☆`10,936`
- Project board with list, calendar, and Gantt views [usekaneo/kaneo](https://github.com/usekaneo/kaneo) ☆`10,205`
- Web application for project management [redmine/redmine](https://github.com/redmine/redmine) ☆`6,128`
- Project board where people and agents share tasks [Paca-AI/paca](https://github.com/Paca-AI/paca) ☆`2,248`
- Tracks software bugs and their details [mantisbt/mantisbt](https://github.com/mantisbt/mantisbt) ☆`1,814`
- Project management from planning through quality [easysoft/zentaopms](https://github.com/easysoft/zentaopms) ☆`1,744`
- Web bug tracker used by many projects [bugzilla/bugzilla](https://github.com/bugzilla/bugzilla) ☆`875`
- Shared canvas for notes, files, and tasks [3xpyth0n/ideon](https://github.com/3xpyth0n/ideon) ☆`714`
- Tracks issues for projects, written in PHP [nirix/traq](https://github.com/nirix/traq) ☆`207`
- Team brainstorming board with anonymous voting [b310-digital/mindwendel](https://github.com/b310-digital/mindwendel) ☆`145`
- Visual feedback on a site for the team [siteping/siteping](https://github.com/siteping/siteping) ☆`111`
- Captures screenshots and annotated bug reports [aranticlabs/bugpin](https://github.com/aranticlabs/bugpin) ☆`57`

<a id="development--testing"></a>
**Testing**

- Sandboxed execution of submitted code [judge0/judge0](https://github.com/judge0/judge0) ☆`4,549`
- Catches performance regressions before they merge [bencherdev/bencher](https://github.com/bencherdev/bencher) ☆`950`
- Records webhooks at a generated URL and sets the reply [tarampampam/webhook-tester](https://github.com/tarampampam/webhook-tester) ☆`561`
## DNS

- DNS sinkhole that blocks ads for the whole network [pi-hole/pi-hole](https://github.com/pi-hole/pi-hole) ☆`63,165`
- DNS server that blocks ads and trackers network-wide [AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome) ☆`39,650`
- DNS server you extend by chaining plugins [coredns/coredns](https://github.com/coredns/coredns) ☆`14,543`
- DNS server that picks the fastest result [smartdns/smartdns](https://github.com/smartdns/smartdns) ☆`11,583`
- Authoritative and recursive DNS server [TechnitiumSoftware/DnsServer](https://github.com/TechnitiumSoftware/DnsServer) ☆`10,714`
- DNS proxy and ad blocker for the local network [0xERR0R/blocky](https://github.com/0xERR0R/blocky) ☆`7,373`
- DNS resolver with ad blocking and local names [razvandimescu/numa](https://github.com/razvandimescu/numa) ☆`2,077`
- Blocks ads on this machine with a hosts list [tanrax/maza-ad-blocking](https://github.com/tanrax/maza-ad-blocking) ☆`1,875`
- Tracker for the domain names you own [lissy93/domain-locker](https://github.com/lissy93/domain-locker) ☆`1,586`
- Watches WHOIS records for your domains [nwesterhausen/domain-monitor](https://github.com/nwesterhausen/domain-monitor) ☆`164`
- Whois lookup for domains, IP addresses, and ASNs [KincaidYang/whois](https://github.com/KincaidYang/whois) ☆`68`
## Documents


<a id="documents--digital-libraries"></a>
**Digital Libraries**

- Catalog and portal for open data [ckan/ckan](https://github.com/ckan/ckan) ☆`5,183`
- Turnkey repository for institutional digital works [DSpace/DSpace](https://github.com/DSpace/DSpace) ☆`1,124`
- Publishes digital collections for museums and archives [omeka/Omeka](https://github.com/omeka/Omeka) ☆`567`
- Publishes exhibits that share one pool of items [omeka/omeka-s](https://github.com/omeka/omeka-s) ☆`545`
- Manages archives, manuscripts, and digital objects [archivesspace/archivesspace](https://github.com/archivesspace/archivesspace) ☆`453`
- Catalogs museum and archive collections and their media [collectiveaccess/providence](https://github.com/collectiveaccess/providence) ☆`392`
- Stores and serves digital content [fcrepo/fcrepo](https://github.com/fcrepo/fcrepo) ☆`255`
- Turn-key research data management platform [inveniosoftware/invenio-app-rdm](https://github.com/inveniosoftware/invenio-app-rdm) ☆`199`
- Foundation for digital repository applications [samvera/hyrax](https://github.com/samvera/hyrax) ☆`203`
- Drupal modules for browsing and managing digital repositories [Islandora/islandora](https://github.com/Islandora/islandora) ☆`159`
- Open-access repository for research and teaching [eprints/eprints3.4](https://github.com/eprints/eprints3.4) ☆`47`

<a id="documents--e-books"></a>
**E-books**

- Manages, converts, and catalogs ebooks [kovidgoyal/calibre](https://github.com/kovidgoyal/calibre) ☆`26,907`
- Browser for ebooks in a Calibre library [janeczku/calibre-web](https://github.com/janeczku/calibre-web) ☆`18,768`
- Automates imports and conversion on Calibre-Web [crocodilestick/Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated) ☆`6,958`
- Reads, annotates, and shares an ebook library [booklore-app/booklore](https://github.com/booklore-app/booklore) ☆`1,440`
- Serves, searches, and manages ZIM files [kiwix/kiwix-tools](https://github.com/kiwix/kiwix-tools) ☆`1,053`
- Tracks books you have read and want to read [bayang/jelu](https://github.com/bayang/jelu) ☆`764`
- Tracks the books in a personal library [Mozzo1000/booklogr](https://github.com/Mozzo1000/booklogr) ☆`643`
- Finds missing Readarr books on Library Genesis [TheWicklowWolf/BookBounty](https://github.com/TheWicklowWolf/BookBounty) ☆`297`
- Ebook library server with built-in reader, KOReader sync, OPDS feed [bndct-devops/tome](https://github.com/bndct-devops/tome) ☆`157`
- OPDS catalog from a folder of books [dubyte/dir2opds](https://github.com/dubyte/dir2opds) ☆`138`
- Ebook library with KOReader sync [Sudashiii/Sake](https://github.com/Sudashiii/Sake) ☆`119`
- Reading progress server for KOReader [vanadium23/kompanion](https://github.com/vanadium23/kompanion) ☆`133`
- Converts ebooks and comics dropped into a folder [jarynclouatre/bindery](https://github.com/jarynclouatre/bindery) ☆`69`

<a id="documents--comics"></a>
**Comics**

- Server for comics, manga, and books [Kareadita/Kavita](https://github.com/Kareadita/Kavita) ☆`12,417`
- Server for comics, manga, and magazines [gotson/komga](https://github.com/gotson/komga) ☆`6,972`
- Library for ebooks, comics, and audiobooks [grimmory-tools/grimmory](https://github.com/grimmory-tools/grimmory) ☆`5,137`
- Server for comics, manga, and books [stumpapp/stump](https://github.com/stumpapp/stump) ☆`2,841`
- Comic library in the style of the arr apps [Casvt/Kapowarr](https://github.com/Casvt/Kapowarr) ☆`1,141`
- Serves manga, comics, and light novels [Atsumeru-xyz/Atsumeru](https://github.com/Atsumeru-xyz/Atsumeru) ☆`203`
- Serves manga and downloads new chapters [AngeloSha/uchiyomi](https://github.com/AngeloSha/uchiyomi) ☆`152`
- Downloads comics you watch, from NZB and torrents [MylarComics/mylar3](https://github.com/MylarComics/mylar3) ☆`140`
- Comic library that follows your folders [metalogico/issued](https://github.com/metalogico/issued) ☆`107`
- Manga collection manager with automatic metadata [FabianRolfMatthiasNoll/MyMangaDB](https://github.com/FabianRolfMatthiasNoll/MyMangaDB) ☆`32`

<a id="documents--library-systems"></a>
**Library Systems**

- Integrated library system [Koha-Community/Koha](https://github.com/Koha-Community/Koha) ☆`604`
- Integrated library system [evergreen-library-system/Evergreen](https://github.com/evergreen-library-system/Evergreen) ☆`158`
- Library system for acquisition, circulation, and cataloguing [rero/rero-ils](https://github.com/rero/rero-ils) ☆`86`

<a id="documents--archive"></a>
**Archive**

- Turns scans into a searchable document archive [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) ☆`50,075`
- Archives documents with tags and full-text search [papra-hq/papra](https://github.com/papra-hq/papra) ☆`5,881`
- Document manager with full-text search [sismics/docs](https://github.com/sismics/docs) ☆`2,576`
- Organizes documents and extracts their text [eikek/docspell](https://github.com/eikek/docspell) ☆`2,364`
- Manages document drafts, approval, and publication [hashicorp-forge/hermes](https://github.com/hashicorp-forge/hermes) ☆`1,911`
- Guided interviews that produce documents [jhpyle/docassemble](https://github.com/jhpyle/docassemble) ☆`1,028`
- Organizes scanned documents with OCR and full-text search [papermerge/papermerge-core](https://github.com/papermerge/papermerge-core) ☆`561`
- Organizes private PDFs in folders, with full-text search [jonashellmann/everydocs-core](https://github.com/jonashellmann/everydocs-core) ☆`458`
- Manages a PDF library, with OCR [mkucej/i-librarian-free](https://github.com/mkucej/i-librarian-free) ☆`360`
- Sorts small-business documents with tags and workspaces [simpledms/simpledms](https://github.com/simpledms/simpledms) ☆`172`
- Stores document scans from the mobile app [gman-au/bottle-rocket-server](https://github.com/gman-au/bottle-rocket-server) ☆`16`

<a id="documents--pdf"></a>
**PDF**

- Edits, signs, redacts, and converts PDFs [Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) ☆`100,230`
- Collects signatures on PDF documents [docusealco/docuseal](https://github.com/docusealco/docuseal) ☆`19,432`
- Edits and merges PDFs in the browser, with no server [alam00000/bentopdf](https://github.com/alam00000/bentopdf) ☆`16,908`
- Signs PDF documents [documenso/documenso](https://github.com/documenso/documenso) ☆`16,224`
- Converts web pages and office files to PDF, then merges and signs [gotenberg/gotenberg](https://github.com/gotenberg/gotenberg) ☆`13,874`
- Signs PDFs, with templates and a completion certificate [OpenSignLabs/OpenSign](https://github.com/OpenSignLabs/OpenSign) ☆`7,480`
- Signs PDFs with other people, and merges or compresses them [24eme/signaturepdf](https://github.com/24eme/signaturepdf) ☆`841`
## Feed Readers


<a id="feed-readers--readers"></a>
**Readers**

- RSS aggregator that scrapes sites with no feed [FreshRSS/FreshRSS](https://github.com/FreshRSS/FreshRSS) ☆`16,910`
- Minimalist and opinionated feed reader [miniflux/v2](https://github.com/miniflux/v2) ☆`10,099`
- News reader that learns what you like and shares stories [samuelclay/NewsBlur](https://github.com/samuelclay/NewsBlur) ☆`7,735`
- Web feed aggregator in one binary, with no dependencies [nkanaev/yarr](https://github.com/nkanaev/yarr) ☆`4,142`
- RSS reader with no sharing and no recommendations [stringer-rss/stringer](https://github.com/stringer-rss/stringer) ☆`4,125`
- Personal RSS reader in the style of Google Reader [Athou/commafeed](https://github.com/Athou/commafeed) ☆`3,662`
- RSS reader with search, a Fever API, and no AI [0x2E/fusion](https://github.com/0x2E/fusion) ☆`2,486`
- Web reader for RSS and Atom feeds [tt-rss/tt-rss](https://github.com/tt-rss/tt-rss) ☆`917`
- Groups reports of one event and explains the ranking [pietheinstrengholt/rssmonster](https://github.com/pietheinstrengholt/rssmonster) ☆`584`
- Python library that retrieves, stores, and manages feeds [lemon24/reader](https://github.com/lemon24/reader) ☆`564`
- Emails you each new story from your feeds [rss2email/rss2email](https://github.com/rss2email/rss2email) ☆`466`
- News reader with tags, scoring, and LLM [Tiendil/feeds.fun](https://github.com/Tiendil/feeds.fun) ☆`403`
- Builds a static HTML page from RSS feeds [TheBigRoomXXL/tinyfeed](https://github.com/TheBigRoomXXL/tinyfeed) ☆`386`
- PHP feed reader in one file, with no database [tontof/kriss_feed](https://github.com/tontof/kriss_feed) ☆`295`
- Minimal RSS and Atom reader [LeedRSS/Leed](https://github.com/LeedRSS/Leed) ☆`240`
- Turns RSS and Atom feeds into an email digest [slurdge/goeland](https://github.com/slurdge/goeland) ☆`211`
- RSS reader in one binary [kue02/Krss](https://github.com/kue02/Krss) ☆`179`

<a id="feed-readers--generators"></a>
**Generators**

- Aggregates many sources and serves them as RSS [DIYgod/RSSHub](https://github.com/DIYgod/RSSHub) ☆`47,867`
- The RSS feed for websites missing it [RSS-Bridge/rss-bridge](https://github.com/RSS-Bridge/rss-bridge) ☆`9,428`
- Generates RSS of popular posts from Reddit, Lemmy, and Hacker News [johnwarne/upvote-rss](https://github.com/johnwarne/upvote-rss) ☆`532`
- Filters, merges, and rewrites feeds, or builds one from HTML [shouya/rss-funnel](https://github.com/shouya/rss-funnel) ☆`161`
## Files


<a id="files--file-managers"></a>
**File Managers**

- File server with resumable uploads and WebDAV [9001/copyparty](https://github.com/9001/copyparty) ☆`47,799`
- Web file manager for many storage backends [mickael-kerjean/filestash](https://github.com/mickael-kerjean/filestash) ☆`15,002`
- Web file manager with multiple sources, sharing, and preview [gtsteffaniak/filebrowser](https://github.com/gtsteffaniak/filebrowser) ☆`9,801`
- Serves files and directories over HTTP [svenstaro/miniserve](https://github.com/svenstaro/miniserve) ☆`8,281`
- Single-file PHP file manager [prasathmani/tinyfilemanager](https://github.com/prasathmani/tinyfilemanager) ☆`6,044`
- File manager that organizes by tags [tagspaces/tagspaces](https://github.com/tagspaces/tagspaces) ☆`5,447`
- Web file manager for many users, with roles and home folders [filegator/filegator](https://github.com/filegator/filegator) ☆`3,116`
- Browses and shares the files in a web folder [DirectoryLister/DirectoryLister](https://github.com/DirectoryLister/DirectoryLister) ☆`2,555`
- File storage, sync, and sharing [Sync-in/server](https://github.com/Sync-in/server) ☆`2,069`
- Web file manager with WebDAV and sharing [error311/FileRise](https://github.com/error311/FileRise) ☆`1,039`
- Browses remote files and streams them to a player [zer0tonin/Mikochi](https://github.com/zer0tonin/Mikochi) ☆`384`
- Web file manager in a single file [misterunknown/ifm](https://github.com/misterunknown/ifm) ☆`372`
- File browser with image galleries [sixem/ivfi-php](https://github.com/sixem/ivfi-php) ☆`137`

<a id="files--hosting"></a>
**Hosting**

- Keeps files, apps, and games in the browser [HeyPuter/puter](https://github.com/HeyPuter/puter) ☆`44,485`
- Stores and syncs files, contacts, and calendars [nextcloud/server](https://github.com/nextcloud/server) ☆`38,102`
- Manages and shares files on local disks and clouds [cloudreve/cloudreve](https://github.com/cloudreve/cloudreve) ☆`29,127`
- File sync and sharing, with custom file properties [haiwen/seafile](https://github.com/haiwen/seafile) ☆`15,570`
- SFTP, FTP, and WebDAV server [drakkan/sftpgo](https://github.com/drakkan/sftpgo) ☆`13,008`
- File storage and sync, with WebDAV, CalDAV, and CardDAV [owncloud/core](https://github.com/owncloud/core) ☆`8,859`
- Platform for file management, sharing and collaboration [opencloud-eu/opencloud](https://github.com/opencloud-eu/opencloud) ☆`6,663`
- Shares files for an organization [pydio/cells](https://github.com/pydio/cells) ☆`2,262`
- Stores files and contacts, and runs a calendar [bewcloud/bewcloud](https://github.com/bewcloud/bewcloud) ☆`1,269`

<a id="files--object-storage"></a>
**Object Storage**

- Distributed object storage with an S3 API [rustfs/rustfs](https://github.com/rustfs/rustfs) ☆`37,679`
- Distributed storage with an S3 API and a file system [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) ☆`36,847`
- Container registry with scanning and access control [goharbor/harbor](https://github.com/goharbor/harbor) ☆`30,279`
- Distributed storage for objects, blocks, and files [ceph/ceph](https://github.com/ceph/ceph) ☆`17,371`
- Distributed storage for many small files [happyfish100/fastdfs](https://github.com/happyfish100/fastdfs) ☆`9,264`
- Distributed storage with object, block, and file access [gluster/glusterfs](https://github.com/gluster/glusterfs) ☆`5,277`
- S3-compatible object storage [deuxfleurs-org/garage](https://github.com/deuxfleurs-org/garage) ☆`5,102`
- OCI container registry [project-zot/zot](https://github.com/project-zot/zot) ☆`3,277`
- Object storage with an S3 API [scality/cloudserver](https://github.com/scality/cloudserver) ☆`1,960`
- Storage orchestration layer presenting many S3/blob providers [afreidah/s3-orchestrator](https://github.com/afreidah/s3-orchestrator) ☆`98`

<a id="files--peer-to-peer"></a>
**Peer-to-Peer**

- BitTorrent client in Qt [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent) ☆`43,254`
- Shares files with nearby devices in the browser [SnapDrop/snapdrop](https://github.com/SnapDrop/snapdrop) ☆`19,698`
- BitTorrent client with a web UI and a daemon [transmission/transmission](https://github.com/transmission/transmission) ☆`15,641`
- Sends files directly between devices, with no cloud copy [tonyantony300/dashbeam](https://github.com/tonyantony300/dashbeam) ☆`10,665`
- Web UI for qBittorrent [autobrr/qui](https://github.com/autobrr/qui) ☆`4,975`
- Client-server application for the Soulseek file sharing network [slskd/slskd](https://github.com/slskd/slskd) ☆`4,500`
- BitTorrent tracker, both client and server [webtorrent/bittorrent-tracker](https://github.com/webtorrent/bittorrent-tracker) ☆`1,940`
- Streams a torrent in the browser [webtor-io/self-hosted](https://github.com/webtor-io/self-hosted) ☆`758`
- Browser-to-browser file transfer over WebRTC [hariharjeevan/cheezypizza](https://github.com/hariharjeevan/cheezypizza) ☆`201`
- Peer-to-peer file drop over WebRTC [BioHazard786/warpdrop](https://github.com/BioHazard786/warpdrop) ☆`158`
- Sends files and text between browsers, with no relay [david-bai00/PrivyDrop](https://github.com/david-bai00/PrivyDrop) ☆`150`

<a id="files--sync"></a>
**Sync**

- Syncs files continuously between two or more computers [syncthing/syncthing](https://github.com/syncthing/syncthing) ☆`92,301`
- Syncs two copies of a folder after each one changes [bcpierce00/unison](https://github.com/bcpierce00/unison) ☆`5,648`
- Encrypted peer-to-peer filesystem with a private social network [Peergos/Peergos](https://github.com/Peergos/Peergos) ☆`2,579`

<a id="files--upload"></a>
**Upload**

- Shares files from the command line [dutchcoders/transfer.sh](https://github.com/dutchcoders/transfer.sh) ☆`15,915`
- Shares files, hosts a website, and chats over Tor [onionshare/onionshare](https://github.com/onionshare/onionshare) ☆`7,380`
- Uploads images and files, and shortens URLs [diced/zipline](https://github.com/diced/zipline) ☆`3,565`
- File sharing with expiry and encryption [Forceu/Gokapi](https://github.com/Forceu/Gokapi) ☆`3,096`
- Uploads files and shares them by link, with folders and tags [chibisafe/chibisafe](https://github.com/chibisafe/chibisafe) ☆`2,833`
- Gives each client a private page of files you uploaded [projectsend/projectsend](https://github.com/projectsend/projectsend) ☆`2,097`
- Shares files with no account, and the link can expire [psi-4ward/psitransfer](https://github.com/psi-4ward/psitransfer) ☆`1,996`
- Accepts a temporary upload and returns a link [root-gg/plik](https://github.com/root-gg/plik) ☆`1,873`
- Image hosting and sharing platform with private links [andrii-kryvoviaz/slink](https://github.com/andrii-kryvoviaz/slink) ☆`1,644`
- Shares a file by link, or lets others upload to you [eikek/sharry](https://github.com/eikek/sharry) ☆`1,366`
- Temporary file host, with no account required [nokonoko/Uguu](https://github.com/nokonoko/Uguu) ☆`1,278`
- Uploads files for ShareX and shares them by a short link [sergix44/xbackbone](https://github.com/sergix44/xbackbone) ☆`1,175`
- Shares files by link, and the upload skips the server [safebucket/safebucket](https://github.com/safebucket/safebucket) ☆`1,033`
- Image host with resizing [HaschekSolutions/pictshare](https://github.com/HaschekSolutions/pictshare) ☆`953`
- File sharing with expiring links [smp46/pingvin-share-x](https://github.com/smp46/pingvin-share-x) ☆`653`
- Shares files between different devices [ihexxa/quickshare](https://github.com/ihexxa/quickshare) ☆`646`
- Shares files on the local network [Tanq16/local-content-share](https://github.com/Tanq16/local-content-share) ☆`499`
- Accepts a one-time upload of a file or a text [keven1024/015](https://github.com/keven1024/015) ☆`443`
- Sends a file bundle with a preview link and a download link [axeloz/filesharing](https://github.com/axeloz/filesharing) ☆`295`
- Hosts screenshots, pastes, and short links [FlintSH/Flare](https://github.com/FlintSH/Flare) ☆`142`
- Shares files, links, and pastes, and the link can expire [TuroYT/snowshare](https://github.com/TuroYT/snowshare) ☆`117`
- File sharing on disk or S3 [damian-krychowski/plikshare](https://github.com/damian-krychowski/plikshare) ☆`108`
- Uploads files and returns a link that expires [TobySuch/Shifter](https://github.com/TobySuch/Shifter) ☆`42`
## Games


<a id="games--server-panels"></a>
**Server Panels**

- Panel for running game servers [pterodactyl/panel](https://github.com/pterodactyl/panel) ☆`9,717`
- Panel for Minecraft and other game servers [MCSManager/MCSManager](https://github.com/MCSManager/MCSManager) ☆`5,049`
- Installs and runs game servers from the shell [GameServerManagers/LinuxGSM](https://github.com/GameServerManagers/LinuxGSM) ☆`4,953`
- Game server panel in the Pterodactyl ecosystem, on Docker [pelican/panel](https://github.com/pelican/panel) ☆`2,533`
- Manages many game servers and hands each user their own [pufferpanel/pufferpanel](https://github.com/pufferpanel/pufferpanel) ☆`1,778`
- Game server management panel built in Rust [calagopus/panel](https://github.com/calagopus/panel) ☆`1,000`
- Pterodactyl panel rebuilt for a smaller, faster interface [pyrohost/pyrodactyl](https://github.com/pyrohost/pyrodactyl) ☆`879`
- Cross-platform Minecraft server manager [macarooni-man/auto-mcs](https://github.com/macarooni-man/auto-mcs) ☆`516`
- Control panel for Minecraft servers [anefzaoui/minecraft-server-manager](https://github.com/anefzaoui/minecraft-server-manager) ☆`166`
- Control panel for a Zomboid server [fpsacha/zomboid-control-panel](https://github.com/fpsacha/zomboid-control-panel) ☆`154`
- Deploys and manages game servers from one binary [gameap/gameap](https://github.com/gameap/gameap) ☆`143`

<a id="games--libraries"></a>
**Libraries**

- Scans a ROM library and plays it in the browser [rommapp/romm](https://github.com/rommapp/romm) ☆`14,850`
- Game library for emulation, played from one server [JMBeresford/retrom](https://github.com/JMBeresford/retrom) ☆`2,123`
- Scans game folders and serves the library in the browser [gameyfin/gameyfin](https://github.com/gameyfin/gameyfin) ☆`1,186`
- Nintendo Switch library manager and shop [a1ex4/ownfoil](https://github.com/a1ex4/ownfoil) ☆`995`
- ROM library with a browser emulator [gaseous-project/gaseous-server](https://github.com/gaseous-project/gaseous-server) ☆`987`
- Distributes games without DRM from your server [Drop-OSS/drop](https://github.com/Drop-OSS/drop) ☆`794`
- Catalog of your game library [sam1am/backlogia](https://github.com/sam1am/backlogia) ☆`198`
- Game collection manager [Maikboarder/Playerr](https://github.com/Maikboarder/Playerr) ☆`185`
- Sends games from a home server and runs them on a client [Accessory/minus_games](https://github.com/Accessory/minus_games) ☆`46`
- Game library for PC and older consoles [RiDDiX/RetroArr](https://github.com/RiDDiX/RetroArr) ☆`33`

<a id="games--games"></a>
**Games**

- Automation tower defense RTS [Anuken/Mindustry](https://github.com/Anuken/Mindustry) ☆`30,279`
- Voxel game engine for mods and new games, formerly Minetest [luanti-org/luanti](https://github.com/luanti-org/luanti) ☆`14,029`
- Simulation game based upon Transport Tycoon Deluxe [OpenTTD/OpenTTD](https://github.com/OpenTTD/OpenTTD) ☆`8,643`
- Turn-based high-fantasy strategy, solo or multiplayer [wesnoth/wesnoth](https://github.com/wesnoth/wesnoth) ☆`7,052`
- Multiplayer shooter for duels and clan matches [TeamHypersomnia/Hypersomnia](https://github.com/TeamHypersomnia/Hypersomnia) ☆`1,752`
- Multiplayer quiz you host yourself for a small event [Ralex91/Razzia](https://github.com/Ralex91/Razzia) ☆`1,183`
- Teeworlds mod based on DDRace [ddnet/ddnet](https://github.com/ddnet/ddnet) ☆`886`
- RTS with physical projectiles, on the Spring engine [ZeroK-RTS/Zero-K](https://github.com/ZeroK-RTS/Zero-K) ☆`895`
- Pictionary in the browser, with no account [scribble-rs/scribble.rs](https://github.com/scribble-rs/scribble.rs) ☆`677`
- 2D battle royale game inspired by surviv.io [HasangerGames/suroi](https://github.com/HasangerGames/suroi) ☆`527`
- Admin, ban, and comms management system for the Source engine [sbpp/sourcebans-pp](https://github.com/sbpp/sourcebans-pp) ☆`380`
- Stores Pokemon, edits saves, and keeps a Pokedex [Chnapy/PKVault](https://github.com/Chnapy/PKVault) ☆`391`
- Ace of Spades 0.75 server, based on PySnip [piqueserver/piqueserver](https://github.com/piqueserver/piqueserver) ☆`238`
## Genealogy

- Genealogy program for hobby and professional use [gramps-project/gramps](https://github.com/gramps-project/gramps) ☆`3,282`
- Records a family tree in the browser, and imports GEDCOM [fisharebest/webtrees](https://github.com/fisharebest/webtrees) ☆`851`
- Draws a family tree and stores a record for each person [qiaoshouqing/familytree](https://github.com/qiaoshouqing/familytree) ☆`565`
- Genealogy you run locally or on the web, with GEDCOM [geneweb/geneweb](https://github.com/geneweb/geneweb) ☆`417`
- Records family members and their relationships [MGeurts/genealogy](https://github.com/MGeurts/genealogy) ☆`381`
- REST API that reads and edits a Gramps family tree [gramps-project/gramps-web-api](https://github.com/gramps-project/gramps-web-api) ☆`244`
- Edits a GEDCOM family tree in the browser, with no server [genea-app/genea-app](https://github.com/genea-app/genea-app) ☆`292`
## Groupware

- Local-first workspace for team collaboration [colanode/colanode](https://github.com/colanode/colanode) ☆`5,272`
- Mail, calendar, and contacts, over IMAP, CalDAV, and CardDAV [Alinto/sogo](https://github.com/Alinto/sogo) ☆`2,206`
- Groupware for citizens to organize on the Web [agorakit/agorakit](https://github.com/agorakit/agorakit) ☆`457`
- Groupware for calendars, mail, and files [EGroupware/egroupware](https://github.com/EGroupware/egroupware) ☆`304`
- Files, pages, and threads for a team [tracim/tracim](https://github.com/tracim/tracim) ☆`275`
- Team suite for mail, docs, chat, and files [smgdkngt/dobase](https://github.com/smgdkngt/dobase) ☆`185`
- Mail, files, docs, and calendar you host [eigen-is/eigen](https://github.com/eigen-is/eigen) ☆`118`
- Groupware for a company, plus add-ons for the team [tine-groupware/tine](https://github.com/tine-groupware/tine) ☆`24`
## Health


<a id="health--clinical"></a>
**Clinical**

- Electronic health records, scheduling, and billing [openemr/openemr](https://github.com/openemr/openemr) ☆`5,737`
- Self-hosted health record from labs and wearables [thetahealth/mirobody](https://github.com/thetahealth/mirobody) ☆`2,031`
- Laboratory information system for clinics [DIGI-UW/OpenELIS-Global-2](https://github.com/DIGI-UW/OpenELIS-Global-2) ☆`330`
- Collects medical records from patient portals [cfu288/mere-medical](https://github.com/cfu288/mere-medical) ☆`335`

<a id="health--wellness"></a>
**Wellness**

- Self-hosted gym and body-weight tracker [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) ☆`28,149`
- Tracks workouts, diet, and body weight [wger-project/wger](https://github.com/wger-project/wger) ☆`7,484`
- Buddy to help caregivers track sleep, feedings, diaper changes [babybuddy/babybuddy](https://github.com/babybuddy/babybuddy) ☆`3,017`
- Unifies wearable health data behind one API [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) ☆`2,960`
- Dashboard for sports and fitness files [dreeveapp/dreeve](https://github.com/dreeveapp/dreeve) ☆`2,275`
- Workout log with maps and statistics [jovandeginste/workout-tracker](https://github.com/jovandeginste/workout-tracker) ☆`1,265`
- Log of runs, rides, and other outdoor activities [SamR1/FitTrackee](https://github.com/SamR1/FitTrackee) ☆`1,184`
- Nutrition log that stays on your server [TraceApps/nutritrace](https://github.com/TraceApps/nutritrace) ☆`457`
- Log for workouts and progress [Cawlumm/lyftr](https://github.com/Cawlumm/lyftr) ☆`391`
- Menstrual cycle tracker [ovumcy/ovumcy-web](https://github.com/ovumcy/ovumcy-web) ☆`163`
- Workout log for weightlifting [TraceApps/lifttrace](https://github.com/TraceApps/lifttrace) ☆`146`
- Stores Health Auto Export uploads in files or InfluxDB [irvinlim/apple-health-ingester](https://github.com/irvinlim/apple-health-ingester) ☆`117`
- Self-hosted aggregator for health platforms [soma-intelligence/open-health-sync](https://github.com/soma-intelligence/open-health-sync) ☆`101`
## Home Automation

- Home automation that runs in your house [home-assistant/core](https://github.com/home-assistant/core) ☆`93,438`
- Local firmware for ESP8266 and ESP32 devices [arendst/Tasmota](https://github.com/arendst/Tasmota) ☆`25,137`
- Bridges devices into HomeKit and Matter, with plugins [homebridge/homebridge](https://github.com/homebridge/homebridge) ☆`25,595`
- Low-code programming for event-driven applications [node-red/node-red](https://github.com/node-red/node-red) ☆`24,046`
- Device management and data collection for IoT [thingsboard/thingsboard](https://github.com/thingsboard/thingsboard) ☆`22,841`
- MQTT broker for IoT devices [emqx/emqx](https://github.com/emqx/emqx) ☆`17,035`
- Uses Zigbee devices without the vendor bridge, over MQTT [Koenkk/zigbee2mqtt](https://github.com/Koenkk/zigbee2mqtt) ☆`15,977`
- Firmware builder for ESP devices [esphome/esphome](https://github.com/esphome/esphome) ☆`12,390`
- Home automation for sensors and switches [domoticz/domoticz](https://github.com/domoticz/domoticz) ☆`3,867`
- Smart home assistant that runs on your own machine [GladysAssistant/Gladys](https://github.com/GladysAssistant/Gladys) ☆`3,302`
- Gateway for home devices and rules [WebThingsIO/gateway](https://github.com/WebThingsIO/gateway) ☆`2,643`
- IoT platform for devices and rules [openremote/core](https://github.com/openremote/core) ☆`2,258`
- Connects building devices through adapters and logs data [ioBroker/ioBroker](https://github.com/ioBroker/ioBroker) ☆`1,398`
- Z-Wave control panel and MQTT gateway [zwave-js/zwave-js-ui](https://github.com/zwave-js/zwave-js-ui) ☆`1,280`
- Framework of bundles that the openHAB distribution runs [openhab/openhab-core](https://github.com/openhab/openhab-core) ☆`1,174`
- Hosts Node-RED for a team, with remote deployment [FlowFuse/flowfuse](https://github.com/FlowFuse/flowfuse) ☆`403`
- NUT server for a UPS on ESP32 [maverick1982/esp32-nut](https://github.com/maverick1982/esp32-nut) ☆`212`
- Photovoltaic dashboard for monitoring solar production [solectrus/solectrus](https://github.com/solectrus/solectrus) ☆`166`
## Human Resources


<a id="human-resources--staff"></a>
**Staff**

- Manages employees, leave, onboarding, and payroll [frappe/hrms](https://github.com/frappe/hrms) ☆`9,362`
- Onboards a new hire in Slack or in the dashboard [chiefonboarding/ChiefOnboarding](https://github.com/chiefonboarding/ChiefOnboarding) ☆`946`
- HR system you host and connect to your own agents [minthcm/minthcm](https://github.com/minthcm/minthcm) ☆`445`
- Employee onboarding and policy checks [lantingzhang1119/cohort-harbor](https://github.com/lantingzhang1119/cohort-harbor) ☆`176`

<a id="human-resources--membership"></a>
**Membership**

- Manages club members, groups, roles, and events [Admidio/admidio](https://github.com/Admidio/admidio) ☆`494`
- Membership management for clubs and associations [hitobito/hitobito](https://github.com/hitobito/hitobito) ☆`485`
- Membership management for an association [galette/galette](https://github.com/galette/galette) ☆`98`
## Identity

- Identity and access management for applications [keycloak/keycloak](https://github.com/keycloak/keycloak) ☆`38,806`
- Single sign-on and multi-factor portal for web apps [authelia/authelia](https://github.com/authelia/authelia) ☆`30,057`
- Signs users in with SAML, OAuth, LDAP, and RADIUS [goauthentik/authentik](https://github.com/goauthentik/authentik) ☆`26,838`
- Signs users in with passkeys, OIDC, SAML, and SCIM [zitadel/zitadel](https://github.com/zitadel/zitadel) ☆`15,934`
- Proxy that adds OAuth login [oauth2-proxy/oauth2-proxy](https://github.com/oauth2-proxy/oauth2-proxy) ☆`15,548`
- Identity service for SSO and users [casdoor/casdoor](https://github.com/casdoor/casdoor) ☆`15,191`
- Login and user management service [logto-io/logto](https://github.com/logto-io/logto) ☆`15,100`
- Single sign-on over CAS, SAML, OAuth, and OpenID [apereo/cas](https://github.com/apereo/cas) ☆`11,428`
- LDAP login server with a web page for users [lldap/lldap](https://github.com/lldap/lldap) ☆`6,749`
- Stores users and signs them in for your other apps [kanidm/kanidm](https://github.com/kanidm/kanidm) ☆`5,729`
- Monorepo for Mozilla Accounts (formerly Firefox Accounts) [mozilla/fxa](https://github.com/mozilla/fxa) ☆`698`
## Inventory


<a id="inventory--home"></a>
**Home**

- Groceries and household stock for a home [grocy/grocy](https://github.com/grocy/grocy) ☆`9,828`
- Home inventory and organization [sysadminsmedia/homebox](https://github.com/sysadminsmedia/homebox) ☆`8,257`
- Tracks warranties and their expiry dates [sassanix/Warracker](https://github.com/sassanix/Warracker) ☆`1,598`
- Tracks assets, their parts, warranties, and upkeep [DumbWareio/DumbAssets](https://github.com/DumbWareio/DumbAssets) ☆`1,250`
- Catalogs what a household owns, and where it sits [lmmendes/attic](https://github.com/lmmendes/attic) ☆`190`
- Pantry tracker with expiry dates [dadaloop82/EverShelf](https://github.com/dadaloop82/EverShelf) ☆`169`

<a id="inventory--parts"></a>
**Parts**

- Tracks parts and stock, with a web UI and an API [inventree/InvenTree](https://github.com/inventree/InvenTree) ☆`8,288`
- Warehouse management for stock and orders [GreaterWMS/GreaterWMS](https://github.com/GreaterWMS/GreaterWMS) ☆`4,508`
- Tracks 3D-printer filament spools and how much is left [Donkie/Spoolman](https://github.com/Donkie/Spoolman) ☆`3,253`
- Inventory for electronic parts [Part-DB/Part-DB-server](https://github.com/Part-DB/Part-DB-server) ☆`1,899`
- Warehouse inventory [Inventoros/Inventoros](https://github.com/Inventoros/Inventoros) ☆`131`
- Inventory manager for parts and stock [Epic-Breakfast-Productions/OpenQuarterMaster](https://github.com/Epic-Breakfast-Productions/OpenQuarterMaster) ☆`87`

<a id="inventory--collections"></a>
**Collections**

- Catalog for collections of any kind [benjaminjonard/koillection](https://github.com/benjaminjonard/koillection) ☆`1,371`
- Catalogs records, books, films, games, and other things [Kyonew/DVinyl](https://github.com/Kyonew/DVinyl) ☆`343`
## Knowledge

- Workspace for notes, wikis, and projects [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) ☆`81,071`
- Knowledge workspace for notes and documents [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) ☆`47,900`
- Hierarchical notes for a large personal knowledge base [TriliumNext/Trilium](https://github.com/TriliumNext/Trilium) ☆`39,761`
- Stores and organizes documentation [BookStackApp/BookStack](https://github.com/BookStackApp/BookStack) ☆`19,195`
- Collaborative editor for a team's documents [suitenumerique/docs](https://github.com/suitenumerique/docs) ☆`17,067`
- Malleable knowledge base for you and your team [silverbulletmd/silverbullet](https://github.com/silverbulletmd/silverbullet) ☆`6,932`
- Writes and organizes markdown notes on your server [gamosoft/NoteDiscovery](https://github.com/gamosoft/NoteDiscovery) ☆`2,924`
- Searches documents and structured data, and the people in them [alephdata/aleph](https://github.com/alephdata/aleph) ☆`2,543`
- Local-first workspace for documents, tables, and files [ontola/atomic-server](https://github.com/ontola/atomic-server) ☆`1,660`
- Lab notebook for experiments, plus a database of lab objects [elabftw/elabftw](https://github.com/elabftw/elabftw) ☆`1,526`
- Hosts documentation projects, each in several versions [docat-org/docat](https://github.com/docat-org/docat) ☆`920`
- Catalogs tables, dashboards, and pipelines, and their owners [marmotdata/marmot](https://github.com/marmotdata/marmot) ☆`657`
- Shared mind maps for a team [b310-digital/teammapper](https://github.com/b310-digital/teammapper) ☆`545`
- Knowledge base in PHP and MySQL [michaelstaake/LibreKB](https://github.com/michaelstaake/LibreKB) ☆`64`
## Language

- Translates text with Argos, not Google or Azure [LibreTranslate/LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) ☆`18,227`
- Checks style and grammar in more than 25 languages [languagetool-org/languagetool](https://github.com/languagetool-org/languagetool) ☆`15,424`
- Tools for learning Japanese through immersion [svdC1/mirumoji](https://github.com/svdC1/mirumoji) ☆`48`
## Learning

- Learning site for teachers, administrators, and students [moodle/moodle](https://github.com/moodle/moodle) ☆`7,749`
- Learning management system from Instructure [instructure/canvas-lms](https://github.com/instructure/canvas-lms) ☆`6,954`
- Learning platform for courses and classes [chamilo/chamilo-lms](https://github.com/chamilo/chamilo-lms) ☆`1,063`
- Runs a programming contest with ICPC and IOI scoring [DOMjudge/domjudge](https://github.com/DOMjudge/domjudge) ☆`932`
- School management for teachers, students, and parents [GibbonEdu/core](https://github.com/GibbonEdu/core) ☆`654`
- Learning management system for courses on the web [ILIAS-eLearning/ILIAS](https://github.com/ILIAS-eLearning/ILIAS) ☆`519`
- Web system for teaching, tests, and communication [OpenOLAT/OpenOLAT](https://github.com/OpenOLAT/OpenOLAT) ☆`456`
- Courseware that grades code, with a calendar and grade book [inducer/relate](https://github.com/inducer/relate) ☆`440`
- Grades student code in Docker, for Moodle or edX too [INGInious/INGInious](https://github.com/INGInious/INGInious) ☆`244`
- Course site that stores and presents teaching materials [gunet/openeclass](https://github.com/gunet/openeclass) ☆`173`
- Learning platform you host yourself [Selleo/mentingo](https://github.com/Selleo/mentingo) ☆`124`
- Runs longitudinal studies on participants' phones [KL-Psychological-Methodology/ESMira](https://github.com/KL-Psychological-Methodology/ESMira) ☆`31`
## Manufacturing


<a id="manufacturing--3d-printing"></a>
**3D Printing**

- 3D-printer firmware that plans motion on a host computer [Klipper3d/klipper](https://github.com/Klipper3d/klipper) ☆`12,231`
- Web interface for controlling a consumer 3D printer [OctoPrint/OctoPrint](https://github.com/OctoPrint/OctoPrint) ☆`9,284`
- Lightweight web interface for a Klipper printer [mainsail-crew/mainsail](https://github.com/mainsail-crew/mainsail) ☆`2,272`
- Manages a collection of 3D models for printing [manyfold3d/manyfold](https://github.com/manyfold3d/manyfold) ☆`2,309`
- Klipper web interface that can manage several printers [fluidd-core/fluidd](https://github.com/fluidd-core/fluidd) ☆`1,875`
- Status board for Bambu 3D printers [t0nyz0/BambuBoard](https://github.com/t0nyz0/BambuBoard) ☆`105`

<a id="manufacturing--cnc--shop"></a>
**CNC & Shop**

- Controls mills, lathes, and other machine tools [LinuxCNC/linuxcnc](https://github.com/LinuxCNC/linuxcnc) ☆`2,600`
- Web-based interface for CNC milling controller running Grbl, Marlin [cncjs/cncjs](https://github.com/cncjs/cncjs) ☆`2,680`
## Maps


<a id="maps--routing"></a>
**Routing**

- Finds the fastest route on OpenStreetMap data [Project-OSRM/osrm-backend](https://github.com/Project-OSRM/osrm-backend) ☆`8,332`
- Routing engine for distance and directions [graphhopper/graphhopper](https://github.com/graphhopper/graphhopper) ☆`6,873`
- Plans transit trips plus walking and cycling [opentripplanner/OpenTripPlanner](https://github.com/opentripplanner/OpenTripPlanner) ☆`2,812`
- Routes, reachability areas, and travel-time matrices [GIScience/openrouteservice](https://github.com/GIScience/openrouteservice) ☆`2,020`

<a id="maps--maps"></a>
**Maps**

- Searches OpenStreetMap by name and by address [osm-search/Nominatim](https://github.com/osm-search/Nominatim) ☆`4,606`
- Website and API for editing OpenStreetMap [openstreetmap/openstreetmap-website](https://github.com/openstreetmap/openstreetmap-website) ☆`2,936`
- Vector and raster maps with GL styles [maptiler/tileserver-gl](https://github.com/maptiler/tileserver-gl) ☆`2,935`
- Web GIS for maps and geospatial data [nextgis/nextgisweb](https://github.com/nextgis/nextgisweb) ☆`295`
- Geocoder you run yourself [open-geocode-rs/open-geocode](https://github.com/open-geocode-rs/open-geocode) ☆`146`
- Returns the time zone for a latitude and longitude [noandrea/geo2tz](https://github.com/noandrea/geo2tz) ☆`99`
## Travel

- Travel planner with shared bookings [liketrek/TREK](https://github.com/liketrek/TREK) ☆`16,673`
- Location history in place of Google Timeline [Freika/dawarich](https://github.com/Freika/dawarich) ☆`11,298`
- Trail database for recorded tracks, search, and sharing [open-wanderer/wanderer](https://github.com/open-wanderer/wanderer) ☆`4,120`
- Logs visits and plans trips on one map [seanmorley15/AdventureLog](https://github.com/seanmorley15/AdventureLog) ☆`4,008`
- Maps points of interest and plans multi-day trips [itskovacs/trip](https://github.com/itskovacs/trip) ☆`1,988`
- Tracks your flights and shows them on a map [johanohly/AirTrail](https://github.com/johanohly/AirTrail) ☆`1,808`
- Stores location data published by the OwnTracks apps [owntracks/recorder](https://github.com/owntracks/recorder) ☆`1,237`
- Personal flight tracker and viewer [pbogre/jetlog](https://github.com/pbogre/jetlog) ☆`358`
- Organizes a family trip and the files that go with it [rohitkumbhar/surmai](https://github.com/rohitkumbhar/surmai) ☆`333`
- Tracks flight, hotel, and rental prices [affromero/flight-finder](https://github.com/affromero/flight-finder) ☆`202`
## Media


<a id="media--streaming"></a>
**Streaming**

- Streams a music collection to a browser or a phone [navidrome/navidrome](https://github.com/navidrome/navidrome) ☆`25,650`
- Streams a music library, with playlists, radio, and podcasts [koel/koel](https://github.com/koel/koel) ☆`17,400`
- Music library manager and MusicBrainz tagger [beetbox/beets](https://github.com/beetbox/beets) ☆`16,145`
- Self-hosted audiobook and podcast server [audiobookshelf/audiobookshelf](https://github.com/audiobookshelf/audiobookshelf) ☆`15,515`
- Desktop and web player for Navidrome, Jellyfin, and Subsonic [jeffvli/feishin](https://github.com/jeffvli/feishin) ☆`10,770`
- Extensible music server written in Python [mopidy/mopidy](https://github.com/mopidy/mopidy) ☆`8,620`
- Synchronous multiroom audio player [snapcast/snapcast](https://github.com/snapcast/snapcast) ☆`8,163`
- Terminal music player and streaming server [clangen/musikcube](https://github.com/clangen/musikcube) ☆`4,878`
- Tracks what you play on Spotify and charts it [Yooooomi/your_spotify](https://github.com/Yooooomi/your_spotify) ☆`4,666`
- Music streaming server for a personal collection [blackcandy-org/blackcandy](https://github.com/blackcandy-org/blackcandy) ☆`4,464`
- Web based audio/video streaming application and file manager [ampache/ampache](https://github.com/ampache/ampache) ☆`3,854`
- Music library that plays to your speakers [music-assistant/server](https://github.com/music-assistant/server) ☆`3,532`
- Plays music on the server and accepts remote control [MusicPlayerDaemon/MPD](https://github.com/MusicPlayerDaemon/MPD) ☆`2,854`
- Reference-based audio mastering in Python [sergree/matchering](https://github.com/sergree/matchering) ☆`2,797`
- Streams a large music collection to a browser or phone [agersant/polaris](https://github.com/agersant/polaris) ☆`2,759`
- Subsonic music server with folder and tag browsing [sentriz/gonic](https://github.com/sentriz/gonic) ☆`2,696`
- Streams a music library in the browser, with transcoding [IrosTheBeggar/mStream](https://github.com/IrosTheBeggar/mStream) ☆`2,455`
- Music player for audio files on disk [swingmx/swingmusic](https://github.com/swingmx/swingmusic) ☆`2,119`
- Server for Squeezebox and compatible players [LMS-Community/slimserver](https://github.com/LMS-Community/slimserver) ☆`1,851`
- Streams a music collection, with Subsonic and MusicBrainz [epoupon/lms](https://github.com/epoupon/lms) ☆`1,713`
- Raspberry Pi audio player with a web interface for MPD [moode-player/moode](https://github.com/moode-player/moode) ☆`1,480`
- Sends what you play from many sources to many services [FoxxMD/multi-scrobbler](https://github.com/FoxxMD/multi-scrobbler) ☆`1,468`
- Music server built for collectors [Arthi-chaud/Meelo](https://github.com/Arthi-chaud/Meelo) ☆`1,455`
- Serves audiobooks from folders on disk [izderadicka/audioserve](https://github.com/izderadicka/audioserve) ☆`872`
- Music recommendations from your library [TheWicklowWolf/Lidify](https://github.com/TheWicklowWolf/Lidify) ☆`617`
- Subsonic music server written in Python [spl0k/supysonic](https://github.com/spl0k/supysonic) ☆`290`
- Music server for a folder of files [ParsonLabs/parson](https://github.com/ParsonLabs/parson) ☆`159`

<a id="media--radio"></a>
**Radio**

- Web radio station, with a web UI [AzuraCast/AzuraCast](https://github.com/AzuraCast/AzuraCast) ☆`4,160`
- Runs an online or over-the-air radio station [libretime/libretime](https://github.com/libretime/libretime) ☆`947`
- Broadcasts audio over FM from a Raspberry Pi [dpipstudio/botwave](https://github.com/dpipstudio/botwave) ☆`149`

<a id="media--podcasts"></a>
**Podcasts**

- Podcast downloader and library [akhilrex/podgrab](https://github.com/akhilrex/podgrab) ☆`1,990`
- Podcast server for a household [madeofpendletonwool/PinePods](https://github.com/madeofpendletonwool/PinePods) ☆`1,161`
- Downloads podcasts and plays them in the browser [SamTV12345/PodFetch](https://github.com/SamTV12345/PodFetch) ☆`538`
- Turns a YouTube or Twitch channel into a podcast [madiele/vod2pod-rss](https://github.com/madiele/vod2pod-rss) ☆`400`

<a id="media--managers"></a>
**Managers**

- Grabs new TV episodes from Usenet and BitTorrent [Sonarr/Sonarr](https://github.com/Sonarr/Sonarr) ☆`18,198`
- Proxies tracker searches for Sonarr, Radarr, and others [Jackett/Jackett](https://github.com/Jackett/Jackett) ☆`16,561`
- Scrapes video metadata and manages the local library [peach-mitao/peach](https://github.com/peach-mitao/peach) ☆`16,228`
- Grabs movies from Usenet and BitTorrent [Radarr/Radarr](https://github.com/Radarr/Radarr) ☆`15,097`
- Media requests for Jellyfin, Plex, and Emby [seerr-team/seerr](https://github.com/seerr-team/seerr) ☆`13,674`
- Indexer manager for the arr apps [Prowlarr/Prowlarr](https://github.com/Prowlarr/Prowlarr) ☆`7,845`
- Monitors a Plex server and what people watch [Tautulli/Tautulli](https://github.com/Tautulli/Tautulli) ☆`6,673`
- Grabs music from Usenet and BitTorrent [Lidarr/Lidarr](https://github.com/Lidarr/Lidarr) ☆`5,928`
- Downloads subtitles for Sonarr and Radarr [morpheus65535/bazarr](https://github.com/morpheus65535/bazarr) ☆`4,538`
- BitTorrent indexer and DHT crawler [bitmagnet-io/bitmagnet](https://github.com/bitmagnet-io/bitmagnet) ☆`4,535`
- Lets people request movies, shows, and music [Ombi-app/Ombi](https://github.com/Ombi-app/Ombi) ☆`4,112`
- Downloads, checks, and unpacks Usenet files [sabnzbd/sabnzbd](https://github.com/sabnzbd/sabnzbd) ☆`3,254`
- Finds TV episodes and files them with metadata [pymedusa/Medusa](https://github.com/pymedusa/Medusa) ☆`2,009`
- Downloads movies and TV, with an optional VPN [lardbit/nefarious](https://github.com/lardbit/nefarious) ☆`1,329`
- Translates subtitle files to a chosen language [lingarr-translate/lingarr](https://github.com/lingarr-translate/lingarr) ☆`941`
- Requests audiobooks for a media server [markbeep/AudioBookRequest](https://github.com/markbeep/AudioBookRequest) ☆`742`
- Downloads Plex media from another server to yours [Reaparr/Reaparr](https://github.com/Reaparr/Reaparr) ☆`707`
- Removes media that nobody has watched [rfsbraz/deleterr](https://github.com/rfsbraz/deleterr) ☆`341`
- Searches the arr apps for missing media [av1155/houndarr](https://github.com/av1155/houndarr) ☆`327`

<a id="media--downloaders"></a>
**Downloaders**

- Command-line downloader for audio and video from many sites [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) ☆`219,420`
- Downloads a public file from a pasted link [imputnet/cobalt](https://github.com/imputnet/cobalt) ☆`48,387`
- API for Douyin and TikTok downloads [Evil0ctal/Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) ☆`22,205`
- Video downloader for YouTube and other sites (web UI for yt-dlp) [alexta69/metube](https://github.com/alexta69/metube) ☆`15,566`
- Downloads YouTube channels and playlists on a schedule [kieraneglin/pinchflat](https://github.com/kieraneglin/pinchflat) ☆`5,522`
- Manages downloads from file hosts, with a web UI [pyload/pyload](https://github.com/pyload/pyload) ☆`3,929`
- Syncs YouTube channels and playlists to a locally hosted media server [meeb/tubesync](https://github.com/meeb/tubesync) ☆`2,826`
- Downloads and organizes YouTube videos [DialmasterOrg/Youtarr](https://github.com/DialmasterOrg/Youtarr) ☆`1,909`
- Downloads videos into a Plex or Jellyfin library [EgalitarianMonkey/hometube](https://github.com/EgalitarianMonkey/hometube) ☆`1,582`
- Music downloader with a built-in player [henriquesebastiao/downtify](https://github.com/henriquesebastiao/downtify) ☆`1,467`
- Downloads and plays video from several sites [franklioxygen/MyTube](https://github.com/franklioxygen/MyTube) ☆`1,333`
- Finds missing Lidarr albums and downloads them with yt-dlp [TheWicklowWolf/LidaTube](https://github.com/TheWicklowWolf/LidaTube) ☆`368`
- Syncs YouTube channels to disk with yt-dlp [TheWicklowWolf/ChannelTube](https://github.com/TheWicklowWolf/ChannelTube) ☆`341`
- Web UI that downloads YouTube videos to the server [nbr23/youtube-dl-server](https://github.com/nbr23/youtube-dl-server) ☆`321`
- API that downloads video with yt-dlp [Totonyus/ydl_api_ng](https://github.com/Totonyus/ydl_api_ng) ☆`239`
- Download queue for video, audio, and subtitles [hyeonsangjeon/youtube-dl-nas](https://github.com/hyeonsangjeon/youtube-dl-nas) ☆`206`
- Web downloader built on yt-dlp [loveisbl1nd/linksift](https://github.com/loveisbl1nd/linksift) ☆`115`
- Downloads and plays video from many sites [neosy/elengrab](https://github.com/neosy/elengrab) ☆`60`

<a id="media--watchlists"></a>
**Watchlists**

- Tracks movies, shows, anime, manga, and games [FuzzyGrim/Yamtrack](https://github.com/FuzzyGrim/Yamtrack) ☆`3,995`
- Tracks books, shows, games, and workouts [ignisda/ryot](https://github.com/ignisda/ryot) ☆`3,725`
- Watched list for all your content (movies, tv series, anime, games) [sbondCo/Watcharr](https://github.com/sbondCo/Watcharr) ☆`1,641`
- Watchlist for movies and series [bonukai/MediaTracker](https://github.com/bonukai/MediaTracker) ☆`938`
- Log of movies you watched, with ratings [leepeuker/movary](https://github.com/leepeuker/movary) ☆`805`
- Tracks movies and series you watch [ellite/scrob](https://github.com/ellite/scrob) ☆`653`
- Alerts when artists you follow release music [emlopezr/trackwatch](https://github.com/emlopezr/trackwatch) ☆`27`
- Rates movies and shows, and ranks your top lists [golmenero/ratelog](https://github.com/golmenero/ratelog) ☆`22`

<a id="media--multimedia"></a>
**Multimedia**

- Streams your media library to players and apps [jellyfin/jellyfin](https://github.com/jellyfin/jellyfin) ☆`61,092`
- Media player and library for local files [xbmc/xbmc](https://github.com/xbmc/xbmc) ☆`21,703`
- Live media server for RTSP, RTMP, and WebRTC [bluenviron/mediamtx](https://github.com/bluenviron/mediamtx) ☆`21,039`
- Organizer for your porn, written in Go [stashapp/stash](https://github.com/stashapp/stash) ☆`13,672`
- Media server for your own videos [streamaserver/streama](https://github.com/streamaserver/streama) ☆`9,821`
- Media server for movies, series, and anime [zoriya/Kyoo](https://github.com/zoriya/Kyoo) ☆`2,576`
- Streams audio and video across rooms [MayaPosch/NymphCast](https://github.com/MayaPosch/NymphCast) ☆`2,575`
- Streams MJPEG from a V4L2 capture device [pikvm/ustreamer](https://github.com/pikvm/ustreamer) ☆`2,052`
- UPnP media server for a home network [gerbera/gerbera](https://github.com/gerbera/gerbera) ☆`1,420`
- Hosts a karaoke party and queues songs from phones [bhj/KaraokeEternal](https://github.com/bhj/KaraokeEternal) ☆`951`
- Streaming media server for live and on-demand video [DDVTECH/mistserver](https://github.com/DDVTECH/mistserver) ☆`523`
- Media server for your own library [robinp7720/Oblecto](https://github.com/robinp7720/Oblecto) ☆`184`
- Lightweight media server for your own video files [farfalleflickan/cmyflix](https://github.com/farfalleflickan/cmyflix) ☆`195`
- Media hub for a TV attached to a Linux box [mcgeezy/relaytv](https://github.com/mcgeezy/relaytv) ☆`108`

<a id="media--photos"></a>
**Photos**

- Photo and video library [immich-app/immich](https://github.com/immich-app/immich) ☆`124,751`
- Organizes photos and videos, and tags them for search [photoprism/photoprism](https://github.com/photoprism/photoprism) ☆`40,594`
- Encrypted store for photos, documents, and two-factor codes [ente/ente](https://github.com/ente/ente) ☆`31,455`
- Photo library with faces, a map, and search [LibrePhotos/librephotos](https://github.com/LibrePhotos/librephotos) ☆`8,266`
- Photo gallery for self-hosted personal servers [photoview/photoview](https://github.com/photoview/photoview) ☆`6,583`
- Photo gallery you manage in the browser [LycheeOrg/Lychee](https://github.com/LycheeOrg/Lychee) ☆`4,351`
- Photo gallery for a large collection [Piwigo/Piwigo](https://github.com/Piwigo/Piwigo) ☆`3,902`
- Photo timeline for a Nextcloud library [pulsejet/memories](https://github.com/pulsejet/memories) ☆`3,902`
- Fast directory-first photo gallery website, with rich UI [bpatrik/pigallery2](https://github.com/bpatrik/pigallery2) ☆`2,377`
- Photo gallery with a map, albums, and EXIF [HoshinoSuzumi/chronoframe](https://github.com/HoshinoSuzumi/chronoframe) ☆`2,006`
- Slideshow of photos from an Immich library [damongolding/immich-kiosk](https://github.com/damongolding/immich-kiosk) ☆`1,804`
- Manages a large photo folder, with search and face tags [Webreaper/Damselfly](https://github.com/Webreaper/Damselfly) ☆`1,804`
- Web gallery to view your photos and videos [xemle/home-gallery](https://github.com/xemle/home-gallery) ☆`1,219`
- Image and video sharing site [chevereto/chevereto](https://github.com/chevereto/chevereto) ☆`1,043`
- Searchable index of a meme image collection [meme-search/meme-search](https://github.com/meme-search/meme-search) ☆`789`
- Non-invasive single-binary photo gallery with a focus on speed [SmilyOrg/photofield](https://github.com/SmilyOrg/photofield) ☆`631`
- Gallery and site for photos, video, and audio [zenphoto/zenphoto](https://github.com/zenphoto/zenphoto) ☆`319`
- Guests share photos and videos of an event [Memtly/Memtly.Community](https://github.com/Memtly/Memtly.Community) ☆`315`
- Simple private image server [gbbirkisson/spis](https://github.com/gbbirkisson/spis) ☆`216`
- Tag-based gallery for your images, video, and manga [monbooru/monbooru](https://github.com/monbooru/monbooru) ☆`205`
- Static photo galleries [dougdonohoe/ddphotos](https://github.com/dougdonohoe/ddphotos) ☆`186`
- Slideshow of photos from this week in past years [RouHim/this-week-in-past](https://github.com/RouHim/this-week-in-past) ☆`105`

<a id="media--video"></a>
**Video**

- Live media server for RTMP, WebRTC, and HLS [ossrs/srs](https://github.com/ossrs/srs) ☆`29,546`
- YouTube front end with its own subscriptions [iv-org/invidious](https://github.com/iv-org/invidious) ☆`26,479`
- Federated video hosting, streamed peer to peer [Chocobozzz/PeerTube](https://github.com/Chocobozzz/PeerTube) ☆`15,487`
- Live video stream and chat for one broadcaster [owncast/owncast](https://github.com/owncast/owncast) ☆`11,792`
- Live video streaming server in golang [gwuhaolin/livego](https://github.com/gwuhaolin/livego) ☆`10,175`
- Indexes a saved YouTube collection for search [tubearchivist/tubearchivist](https://github.com/tubearchivist/tubearchivist) ☆`8,701`
- Skips sponsors and ads on YouTube TV apps [dmunozv04/iSponsorBlockTV](https://github.com/dmunozv04/iSponsorBlockTV) ☆`7,489`
- Video and media library for a website [mediacms-io/mediacms](https://github.com/mediacms-io/mediacms) ☆`5,223`
- Streams a camera or a live video out to other sites [datarhei/restreamer](https://github.com/datarhei/restreamer) ☆`5,265`
- Video platform for a private library [biolend83/tubehaus](https://github.com/biolend83/tubehaus) ☆`3,758`
- Live streaming server with low latency [OvenMediaLabs/OvenMediaEngine](https://github.com/OvenMediaLabs/OvenMediaEngine) ☆`3,321`
- Archives Twitch streams, with chat [Zibbp/ganymede](https://github.com/Zibbp/ganymede) ☆`1,039`
- Plays videos from torrents in the browser [hauxir/rapidbay](https://github.com/hauxir/rapidbay) ☆`914`
- Coordinates HandBrake workers from a web page [TheNickOfTime/handbrake-web](https://github.com/TheNickOfTime/handbrake-web) ☆`813`
- Plays a video for a group, with chat [RblSb/SyncTube](https://github.com/RblSb/SyncTube) ☆`402`
- Video sharing site you run, in the style of YouTube [MacWarrior/clipbucket-v5](https://github.com/MacWarrior/clipbucket-v5) ☆`184`
- Streams torrents into Plex and Jellyfin [MrRobotoGit/tiramisu](https://github.com/MrRobotoGit/tiramisu) ☆`177`
- Sends one live stream out to several platforms [MorrowShore/Prism](https://github.com/MorrowShore/Prism) ☆`123`
## Metrics


<a id="metrics--telemetry"></a>
**Telemetry**

- Live metrics, logs, and traces from your machines [netdata/netdata](https://github.com/netdata/netdata) ☆`82,081`
- Dashboards and alerts for metrics you already store [grafana/grafana](https://github.com/grafana/grafana) ☆`78,632`
- Collects metrics on a schedule and alerts on rules [prometheus/prometheus](https://github.com/prometheus/prometheus) ☆`68,532`
- Metrics, traces, and logs on OpenTelemetry [SigNoz/signoz](https://github.com/SigNoz/signoz) ☆`32,917`
- Aggregates logs and indexes labels for each stream [grafana/loki](https://github.com/grafana/loki) ☆`29,689`
- Server monitoring with history and alerts [henrygd/beszel](https://github.com/henrygd/beszel) ☆`28,510`
- Traces requests across services and shows the topology [apache/skywalking](https://github.com/apache/skywalking) ☆`25,056`
- Records distributed traces across services [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger) ☆`23,584`
- Logs, metrics, and traces [openobserve/openobserve](https://github.com/openobserve/openobserve) ☆`23,551`
- Collects resource usage of running containers [google/cadvisor](https://github.com/google/cadvisor) ☆`19,627`
- Collects metrics and writes them to a database [influxdata/telegraf](https://github.com/influxdata/telegraf) ☆`17,979`
- Time-series database and monitoring [VictoriaMetrics/VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) ☆`18,448`
- Shows live Docker logs without storing them [amir20/dozzle](https://github.com/amir20/dozzle) ☆`15,264`
- Error tracker that speaks the Sentry protocol [rustrak/rustrak](https://github.com/rustrak/rustrak) ☆`2,259`
- Measures the four DORA metrics for a software team [middlewarehq/middleware](https://github.com/middlewarehq/middleware) ☆`1,635`

<a id="metrics--monitoring"></a>
**Monitoring**

- Checks uptime of sites and services, with a status page [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) ☆`96,064`
- Health checks with a status page [TwiN/gatus](https://github.com/TwiN/gatus) ☆`13,257`
- Alerts when a cron job misses its ping [healthchecks/healthchecks](https://github.com/healthchecks/healthchecks) ☆`10,675`
- Status page and uptime monitoring [openstatusHQ/openstatus](https://github.com/openstatusHQ/openstatus) ☆`9,335`
- Monitoring for hosts, services, and alerts [apache/hertzbeat](https://github.com/apache/hertzbeat) ☆`7,706`
- Monitors servers, networks, and applications [zabbix/zabbix](https://github.com/zabbix/zabbix) ☆`6,731`
- Discovers network devices over SNMP and graphs them [librenms/librenms](https://github.com/librenms/librenms) ☆`5,101`
- Dashboard for host and service metrics [tianshiyeben/wgcloud](https://github.com/tianshiyeben/wgcloud) ☆`5,211`
- Monitors servers, containers, and cloud apps [Checkmk/checkmk](https://github.com/Checkmk/checkmk) ☆`2,704`
- Monitors hosts and services and alerts on outages [Icinga/icinga2](https://github.com/Icinga/icinga2) ☆`2,259`
- Monitors hosts and network services [NagiosEnterprises/nagioscore](https://github.com/NagiosEnterprises/nagioscore) ☆`2,078`
- Graphs network data stored in RRDtool [Cacti/cacti](https://github.com/Cacti/cacti) ☆`1,911`
- Summarizes what changed on your server [Higangssh/homebutler](https://github.com/Higangssh/homebutler) ☆`450`
- Host, container, and uptime monitoring [karlo-ks/Infradeck](https://github.com/karlo-ks/Infradeck) ☆`206`
- Uptime checks and a status page [XingLingQAQ/UptimePolaris](https://github.com/XingLingQAQ/UptimePolaris) ☆`172`
- One status page for many services [caglaryalcin/OmniSight](https://github.com/caglaryalcin/OmniSight) ☆`132`
## Money


<a id="money--budget"></a>
**Budget**

- Tracks personal finances locally, and can sync devices [actualbudget/actual](https://github.com/actualbudget/actual) ☆`31,113`
- Tracks income, spending, and budgets [firefly-iii/firefly-iii](https://github.com/firefly-iii/firefly-iii) ☆`25,611`
- Tracks cash flow, net worth, and spending [we-promise/sure](https://github.com/we-promise/sure) ☆`19,816`
- Portfolio tracker for investments [wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio) ☆`10,117`
- Tracks stocks, ETFs, and other holdings [ghostfolio/ghostfolio](https://github.com/ghostfolio/ghostfolio) ☆`9,925`
- Tracks the subscriptions you pay [ellite/Wallos](https://github.com/ellite/Wallos) ☆`9,073`
- Personal finance log [mayswind/ezbookkeeping](https://github.com/mayswind/ezbookkeeping) ☆`6,341`
- Personal finance tracker [securo-finance/securo](https://github.com/securo-finance/securo) ☆`5,001`
- Personal finance tracker with reports [ananthakumaran/paisa](https://github.com/ananthakumaran/paisa) ☆`3,256`
- Web interface for Beancount double-entry books [beancount/fava](https://github.com/beancount/fava) ☆`2,658`
- Tracks shared spending and who owes whom [spiral-project/ihatemoney](https://github.com/spiral-project/ihatemoney) ☆`1,401`
- Budgeting by the bucket method [TheAxelander/OpenBudgeteer](https://github.com/TheAxelander/OpenBudgeteer) ☆`980`
- Tracks monthly spending, accounts, and savings goals [teelur/budget-board](https://github.com/teelur/budget-board) ☆`920`
- Tracks spending for the current month and sets savings aside [eitchtee/WYGIWYH](https://github.com/eitchtee/WYGIWYH) ☆`918`
- Budget tracker [simonwep/ocular](https://github.com/simonwep/ocular) ☆`596`
- Tracks family transactions and internal debts [nymanjens/facto](https://github.com/nymanjens/facto) ☆`383`
- Tracks bank history, balances, and spending tags [kresusapp/kresus](https://github.com/kresusapp/kresus) ☆`346`
- Budget and a forecast of income and spending [afaneca/myfin](https://github.com/afaneca/myfin) ☆`325`
- Scans receipts and splits them in a group [Receipt-Wrangler/receipt-wrangler](https://github.com/Receipt-Wrangler/receipt-wrangler) ☆`318`
- Subscription tracker with reminders [Smile-QWQ/SubTracker](https://github.com/Smile-QWQ/SubTracker) ☆`140`
- Budgets for a person or a family, in several currencies [econumo/econumo](https://github.com/econumo/econumo) ☆`131`
- Personal finance, aimed at long-term planning [kantorge/yaffa](https://github.com/kantorge/yaffa) ☆`114`
- Manages the budget of a household [k3nd0x/piglet](https://github.com/k3nd0x/piglet) ☆`110`
- Tracks expenses and budgets for a person or a family [algirdasc/expensave](https://github.com/algirdasc/expensave) ☆`60`

<a id="money--billing"></a>
**Billing**

- Routes each payment to one of many processors [juspay/hyperswitch](https://github.com/juspay/hyperswitch) ☆`47,107`
- Invoices, time tracking, and files [midday-ai/midday](https://github.com/midday-ai/midday) ☆`15,172`
- Usage-based billing and metering [getlago/lago](https://github.com/getlago/lago) ☆`11,040`
- Tracks invoices and taxes [vas3k/TaxHacker](https://github.com/vas3k/TaxHacker) ☆`6,963`
- Bills subscriptions and collects the payments [killbill/killbill](https://github.com/killbill/killbill) ☆`5,919`
- Accounting and inventory for a small business [bigcapitalhq/bigcapital](https://github.com/bigcapitalhq/bigcapital) ☆`4,358`
- Invoices, quotes, clients, and payments [InvoicePlane/InvoicePlane](https://github.com/InvoicePlane/InvoicePlane) ☆`3,343`
- Invoices and expenses for a small business [InvoiceShelf/InvoiceShelf](https://github.com/InvoiceShelf/InvoiceShelf) ☆`2,160`
- Billing for a hosting business [FOSSBilling/FOSSBilling](https://github.com/FOSSBilling/FOSSBilling) ☆`1,788`
- Quotes, invoices, and recurring billing [SolidInvoice/SolidInvoice](https://github.com/SolidInvoice/SolidInvoice) ☆`1,007`
- Stores vouchers and coupons [l4rm4nd/VoucherVault](https://github.com/l4rm4nd/VoucherVault) ☆`522`
- Hosting billing and a client portal [Panelica/pnlcs](https://github.com/Panelica/pnlcs) ☆`166`
- Invoices and expenses for freelancers [pigontech/inkvoice](https://github.com/pigontech/inkvoice) ☆`165`

<a id="money--crypto"></a>
**Crypto**

- Accepts Bitcoin payments [btcpayserver/btcpayserver](https://github.com/btcpayserver/btcpayserver) ☆`7,993`
- Trades crypto on grid, DCA, and other strategies [Drakkar-Software/OctoBot](https://github.com/Drakkar-Software/OctoBot) ☆`7,092`
- Bitcoin payment processor for merchants [bitcart/bitcart](https://github.com/bitcart/bitcart) ☆`1,030`
- Cryptocurrency payment processor [vsys-host/shkeeper.io](https://github.com/vsys-host/shkeeper.io) ☆`665`
- Bitcoin payment processor [SatSale/SatSale](https://github.com/SatSale/SatSale) ☆`258`
- Crypto payment widgets for a website [DePayFi/widgets](https://github.com/DePayFi/widgets) ☆`137`
- Browser crypto wallet from a passphrase and PIN [mybucks-online/app](https://github.com/mybucks-online/app) ☆`20`
## Network


<a id="network--speed"></a>
**Speed**

- Measures download, upload, ping, and jitter in the browser [librespeed/speedtest](https://github.com/librespeed/speedtest) ☆`15,418`
- Schedules speed tests and alerts when the line slows [alexjustesen/speedtest-tracker](https://github.com/alexjustesen/speedtest-tracker) ☆`6,167`
- HTML5 speed test you host yourself [openspeedtest/Speed-Test](https://github.com/openspeedtest/Speed-Test) ☆`3,916`
- Records speed tests on a schedule and charts them [gnmyt/MySpeed](https://github.com/gnmyt/MySpeed) ☆`3,074`

<a id="network--discovery"></a>
**Discovery**

- Scans the LAN and lists devices [aceberg/WatchYourLAN](https://github.com/aceberg/WatchYourLAN) ☆`7,684`
- Discovers network devices and alerts on changes [netalertx/NetAlertX](https://github.com/netalertx/NetAlertX) ☆`7,568`
- Shows which servers your LAN talks to [291-Group/LAN-Sheriff](https://github.com/291-Group/LAN-Sheriff) ☆`178`
- Map of devices on your network [xoriin/NetMap](https://github.com/xoriin/NetMap) ☆`165`

<a id="network--tools"></a>
**Tools**

- Shows your IP address and network details [jason5ng32/MyIP](https://github.com/jason5ng32/MyIP) ☆`12,660`
- Wakes and shuts down LAN machines from a web page [seriousm4x/UpSnap](https://github.com/seriousm4x/UpSnap) ☆`6,585`
- Caches game downloads on the LAN [lancachenet/monolithic](https://github.com/lancachenet/monolithic) ☆`917`
- Automatically starts machines based on incoming traffic [Gibus21250/Wakupator](https://github.com/Gibus21250/Wakupator) ☆`187`
- Adds Docker containers to Pi-hole and a reverse proxy [DeepSpace2/PlugNPiN](https://github.com/DeepSpace2/PlugNPiN) ☆`70`
## Notes

- Notes, captured quickly and kept on your server [usememos/memos](https://github.com/usememos/memos) ☆`65,363`
- Notes app that syncs across your devices [laurent22/joplin](https://github.com/laurent22/joplin) ☆`57,880`
- Notes encrypted on the client [streetwriters/notesnook](https://github.com/streetwriters/notesnook) ☆`15,132`
- Card notes with an AI assistant [blinkospace/blinko](https://github.com/blinkospace/blinko) ☆`11,324`
- Collaborative markdown notes in real time [hedgedoc/hedgedoc](https://github.com/hedgedoc/hedgedoc) ☆`7,638`
- Notes client with end-to-end encryption [standardnotes/app](https://github.com/standardnotes/app) ☆`6,792`
- Markdown notes stored as files, with search and tags [dullage/flatnotes](https://github.com/dullage/flatnotes) ☆`3,310`
- Checklists and notes, with optional encryption [fccview/jotty](https://github.com/fccview/jotty) ☆`2,077`
- Markdown notes in vaults, also saved as files [brufdev/many-notes](https://github.com/brufdev/many-notes) ☆`1,106`
- Markdown notes in folders, with sharing [enchant97/note-mark](https://github.com/enchant97/note-mark) ☆`782`
- Notes in the style of Google Keep [ericerkz/kept](https://github.com/ericerkz/kept) ☆`705`
- Encrypted diary for daily entries [PhiTux/DailyTxT](https://github.com/PhiTux/DailyTxT) ☆`525`
- Server for the Standard Notes clients [standardnotes/server](https://github.com/standardnotes/server) ☆`490`
- Takes notes and keeps them on your server [alextselegidis/plainpad](https://github.com/alextselegidis/plainpad) ☆`457`
- Notes stored as Markdown files [lyfie-org/papyra](https://github.com/lyfie-org/papyra) ☆`173`
- Markdown notes with live preview and document encryption [albertasaftei/plumio](https://github.com/albertasaftei/plumio) ☆`142`
- Short notes on your own server [bretzel-app/crumbs](https://github.com/bretzel-app/crumbs) ☆`137`
- Collaborative writing for a fictional world [Tenebrie/neverkin](https://github.com/Tenebrie/neverkin) ☆`31`
## Office

- HTML slides you write and present in the browser [hakimel/reveal.js](https://github.com/hakimel/reveal.js) ☆`72,836`
- Resumes, cover letters, and job applications [reactive-resume/reactive-resume](https://github.com/reactive-resume/reactive-resume) ☆`47,060`
- Collaborative document editor in real time [ether/etherpad](https://github.com/ether/etherpad) ☆`18,677`
- Spreadsheet backed by a relational database [gristlabs/grist-core](https://github.com/gristlabs/grist-core) ☆`12,267`
- Collaborative office suite, encrypted end to end [cryptpad/cryptpad](https://github.com/cryptpad/cryptpad) ☆`8,161`
- Editors for documents, spreadsheets, and slides [ONLYOFFICE/DocumentServer](https://github.com/ONLYOFFICE/DocumentServer) ☆`7,241`
- Slide deck that is a single HTML file [nyblnet/bento](https://github.com/nyblnet/bento) ☆`5,916`
## Credentials


<a id="credentials--password-managers"></a>
**Password Managers**

- Server compatible with Bitwarden clients [dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) ☆`73,517`
- API and database for Bitwarden clients [bitwarden/server](https://github.com/bitwarden/server) ☆`20,932`
- Password manager for a team [passbolt/passbolt_api](https://github.com/passbolt/passbolt_api) ☆`6,297`
- Derives passwords from a master password and stores none [lesspass/lesspass](https://github.com/lesspass/lesspass) ☆`6,102`
- Stores TOTP accounts and shows their codes [Bubka/2FAuth](https://github.com/Bubka/2FAuth) ☆`4,499`
- Password manager with email aliases [aliasvault/aliasvault](https://github.com/aliasvault/aliasvault) ☆`3,740`
- Team password manager with folder access control [nilsteampassnet/TeamPass](https://github.com/nilsteampassnet/TeamPass) ☆`1,928`
- Team password manager [passwordcockpit/passwordcockpit](https://github.com/passwordcockpit/passwordcockpit) ☆`138`
- Shared credential manager [pinkpixel-dev/keyper](https://github.com/pinkpixel-dev/keyper) ☆`118`
- Password manager you host yourself [Liso-Vault/liso](https://github.com/Liso-Vault/liso) ☆`114`
- Two-factor codes with zero-knowledge storage [SeaweedbrainCY/zero-totp](https://github.com/SeaweedbrainCY/zero-totp) ☆`26`

<a id="credentials--secrets"></a>
**Secrets**

- Stores secrets, certificates, and access policies [Infisical/infisical](https://github.com/Infisical/infisical) ☆`34,566`
- Stores and distributes secrets [openbao/openbao](https://github.com/openbao/openbao) ☆`9,901`
- One-time links for passwords and files [pglombardo/PasswordPusher](https://github.com/pglombardo/PasswordPusher) ☆`3,294`
- Shares a secret by link, once or until expiry [jhaals/yopass](https://github.com/jhaals/yopass) ☆`3,287`
- Link that shows a secret once, then deletes it [onetimesecret/onetimesecret](https://github.com/onetimesecret/onetimesecret) ☆`3,019`
- Loads secrets from files or secret stores into the environment [jdx/fnox](https://github.com/jdx/fnox) ☆`2,547`
- Encrypts a secret in the browser and deletes it after one read [Luzifer/ots](https://github.com/Luzifer/ots) ☆`823`
- One-time secret messages stored in Vault [algolia/sup3rS3cretMes5age](https://github.com/algolia/sup3rS3cretMes5age) ☆`568`
- Shares an encrypted secret once [AndrewPaglusch/FlashPaper](https://github.com/AndrewPaglusch/FlashPaper) ☆`532`
- Shares a secret without leaving it in the chat log [smallwat3r/shhh](https://github.com/smallwat3r/shhh) ☆`419`
- One-time links for secrets and files [shingrus/1time.io](https://github.com/shingrus/1time.io) ☆`179`
## Pastebins

- Pastebin where the server cannot read the text [PrivateBin/PrivateBin](https://github.com/PrivateBin/PrivateBin) ☆`8,820`
- Pastebin and file drop [szabodanika/microbin](https://github.com/szabodanika/microbin) ☆`4,687`
- Pastebin powered by Git, alternative to Github Gist [thomiceli/opengist](https://github.com/thomiceli/opengist) ☆`3,453`
- Stores code snippets and filters by language or text [jordan-dalby/ByteStash](https://github.com/jordan-dalby/ByteStash) ☆`2,590`
- File upload and pastebin with expiry and short URLs [orhun/rustypaste](https://github.com/orhun/rustypaste) ☆`1,240`
- Pastebin with highlighting and password-encrypted pastes [matze/wastebin](https://github.com/matze/wastebin) ☆`896`
- Pastebin that rejects snippets with blocked links [DarrenOfficial/dpaste](https://github.com/DarrenOfficial/dpaste) ☆`641`
- Pastebin that encrypts text in the browser [WardPearce/paaster](https://github.com/WardPearce/paaster) ☆`575`
- Pastebin with accounts, folders, and file previews [interaapps/pastefy](https://github.com/interaapps/pastefy) ☆`473`
- Pastebin, file sharing, and a URL shortener [Zhoros/SuperBin](https://github.com/Zhoros/SuperBin) ☆`193`
- Pastebin with browser-encrypted pastes and collections [lukewhrit/spacebin](https://github.com/lukewhrit/spacebin) ☆`168`
- Pastebin with accounts, expiry, and client-side encryption [rhee876527/chiyogami](https://github.com/rhee876527/chiyogami) ☆`81`
- Single-user snippet manager with a master password [MohamedElashri/snipo](https://github.com/MohamedElashri/snipo) ☆`79`
- Pastebin with search, expiry, and client-side encryption [querwurzel/BinPastes](https://github.com/querwurzel/BinPastes) ☆`19`
- Encrypts pastes and files in the browser [not-three/main](https://github.com/not-three/main) ☆`17`
## Polls

- Runs in-app, website, link, and email surveys [formbricks/formbricks](https://github.com/formbricks/formbricks) ☆`13,468`
- Builds conversational forms, surveys, quizzes, and polls [heyform/heyform](https://github.com/heyform/heyform) ☆`9,143`
- Polls to find a time that works for a group [lukevella/rallly](https://github.com/lukevella/rallly) ☆`5,417`
- Collects feature requests and suggestions [getfider/fider](https://github.com/getfider/fider) ☆`4,698`
- Form builder with logic, analytics, and embeds [OpnForm/OpnForm](https://github.com/OpnForm/OpnForm) ☆`4,092`
- Surveys with skip logic, templates, and many languages [LimeSurvey/LimeSurvey](https://github.com/LimeSurvey/LimeSurvey) ☆`3,832`
- Questionnaires, exams, polls, and quizzes with analysis [didi/xiaoju-survey](https://github.com/didi/xiaoju-survey) ☆`3,807`
- Polls, quizzes, Q&A, and captions on a slide deck [ClaperCo/Claper](https://github.com/ClaperCo/Claper) ☆`842`
- Collects product feedback from users [clearflask/clearflask](https://github.com/clearflask/clearflask) ☆`454`
- Polls on dates, times, and general questions [fsinfuhh/Bitpoll](https://github.com/fsinfuhh/Bitpoll) ☆`322`
## Amateur Radio

- Cloudlog fork that logs amateur radio contacts [wavelog/wavelog](https://github.com/wavelog/wavelog) ☆`625`
- Logs amateur radio contacts from a browser [magicbug/Cloudlog](https://github.com/magicbug/Cloudlog) ☆`579`
## Recipes

- Recipe manager, meal planner, and shopping list [mealie-recipes/mealie](https://github.com/mealie-recipes/mealie) ☆`14,331`
- Command-line Cooklang tools with a built-in recipe site [cooklang/cookcli](https://github.com/cooklang/cookcli) ☆`1,483`
- Cocktail recipes, bottles, and ingredients at home [karlomikus/bar-assistant](https://github.com/karlomikus/bar-assistant) ☆`1,136`
- Shared recipes, meal plans, and shopping lists [julianpoy/RecipeSage](https://github.com/julianpoy/RecipeSage) ☆`1,051`
- Household recipe manager [reaper47/recipya](https://github.com/reaper47/recipya) ☆`417`
- Early app that imports recipes and builds a shopping list [MadeInPierre/cuicuit](https://github.com/MadeInPierre/cuicuit) ☆`178`
- Parses recipe text, scales it, and converts units [jt196/vanilla-cookbook](https://github.com/jt196/vanilla-cookbook) ☆`161`
- Recipes, meal plans, lists, and a built-in catalog [alexbates/Tamari](https://github.com/alexbates/Tamari) ☆`152`
- Recipe site for ForkApi, with plans and shopping lists [mikebgrep/fork.recipes](https://github.com/mikebgrep/fork.recipes) ☆`68`
- Suggests a recipe from ingredients you have [kassner/whattocook](https://github.com/kassner/whattocook) ☆`78`
- Web frontend for the ManageMeals recipe API [managemeals/manage-meals-web](https://github.com/managemeals/manage-meals-web) ☆`64`
## Remote Access


<a id="remote-access--vpn"></a>
**VPN**

- Exposes a local service through a relay [fatedier/frp](https://github.com/fatedier/frp) ☆`111,345`
- Implementation of the Tailscale control server [juanfont/headscale](https://github.com/juanfont/headscale) ☆`47,526`
- WireGuard network with identity-based access [netbirdio/netbird](https://github.com/netbirdio/netbird) ☆`32,331`
- Ansible scripts for a personal WireGuard and IPsec VPN [trailofbits/algo](https://github.com/trailofbits/algo) ☆`30,591`
- Installer for an IPsec VPN server [hwdsl2/setup-ipsec-vpn](https://github.com/hwdsl2/setup-ipsec-vpn) ☆`29,451`
- WireGuard VPN with a web UI to manage clients [wg-easy/wg-easy](https://github.com/wg-easy/wg-easy) ☆`27,868`
- Role-based access to private apps over WireGuard [fosrl/pangolin](https://github.com/fosrl/pangolin) ☆`24,446`
- Identity-based WireGuard access to private resources [firezone/firezone](https://github.com/firezone/firezone) ☆`9,233`
- Zero-trust network for your services [openziti/ziti](https://github.com/openziti/ziti) ☆`4,609`
- Panel for WireGuard and AmneziaWG [Azumi67/WG_Panel](https://github.com/Azumi67/WG_Panel) ☆`109`

<a id="remote-access--desktop"></a>
**Desktop**

- Remote desktop you can host yourself [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) ☆`138,440`
- Hosts a game stream for Moonlight clients [SunshineStream/Sunshine](https://github.com/SunshineStream/Sunshine) ☆`45,663`
- Streams a shared browser or desktop over WebRTC [m1k1o/neko](https://github.com/m1k1o/neko) ☆`22,868`
- Low-latency screen sharing over WebRTC [screego/server](https://github.com/screego/server) ☆`10,772`
- Remote desktop, terminal, and files through an installed agent [MeshCentral-org/MeshCentral](https://github.com/MeshCentral-org/MeshCentral) ☆`8,005`
- Server side of the Guacamole remote desktop gateway [apache/guacamole-server](https://github.com/apache/guacamole-server) ☆`4,095`
- Screen sharing for remote pair programming [gethopp/hopp](https://github.com/gethopp/hopp) ☆`760`

<a id="remote-access--ssh"></a>
**SSH**

- Access gateway for SSH, Kubernetes, and apps [gravitational/teleport](https://github.com/gravitational/teleport) ☆`21,241`
- Manages hosts, with SSH, files, and plugins [Termix-SSH/Termix](https://github.com/Termix-SSH/Termix) ☆`16,357`
- Bastion for SSH, HTTPS, databases, and remote desktops [warp-tech/warpgate](https://github.com/warp-tech/warpgate) ☆`8,624`
- Browser terminal over HTTP, with an SSH option [butlerx/wetty](https://github.com/butlerx/wetty) ☆`5,504`
- SSH and Telnet client in the browser [nirui/sshwifty](https://github.com/nirui/sshwifty) ☆`3,139`
- SSH access to machines behind NAT [shellhub-io/shellhub](https://github.com/shellhub-io/shellhub) ☆`2,276`
- SSH manager that keeps commands, output, and file diffs [Priyanshu-1622/skiff](https://github.com/Priyanshu-1622/skiff) ☆`173`
- SSH gateway for standard clients, with OIDC and recording [engity-com/bifroest](https://github.com/engity-com/bifroest) ☆`131`
- SSH bastion that records sessions [hectorm/cardea](https://github.com/hectorm/cardea) ☆`40`
## Search


<a id="search--engines"></a>
**Engines**

- Search engine for full-text, semantic, and hybrid queries [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) ☆`60,368`
- Vector database for search [qdrant/qdrant](https://github.com/qdrant/qdrant) ☆`36,232`
- Search engine for text and vectors [typesense/typesense](https://github.com/typesense/typesense) ☆`27,308`
- Search and observability suite for unstructured data [opensearch-project/OpenSearch](https://github.com/opensearch-project/OpenSearch) ☆`14,204`
- Search database for text and vectors [manticoresoftware/manticoresearch](https://github.com/manticoresoftware/manticoresearch) ☆`12,141`
- Search engine for pages you visit and files you keep [asciimoo/nogon](https://github.com/asciimoo/nogon) ☆`6,483`
- Peer-to-peer web search engine [yacy/yacy_search_server](https://github.com/yacy/yacy_search_server) ☆`4,131`
- Full-text, vector, and geospatial search on Lucene [apache/solr](https://github.com/apache/solr) ☆`1,720`
- Crawls sites, files, and databases, then searches them [codelibs/fess](https://github.com/codelibs/fess) ☆`1,172`

<a id="search--metasearch"></a>
**Metasearch**

- Metasearch that aggregates other search engines [searxng/searxng](https://github.com/searxng/searxng) ☆`40,960`
- Metasearch for Usenet indexers and torrent trackers [theotherp/nzbhydra2](https://github.com/theotherp/nzbhydra2) ☆`1,777`
- Metasearch engine that respects privacy [neon-mmd/websurfx](https://github.com/neon-mmd/websurfx) ☆`1,241`
## Security


<a id="security--waf"></a>
**WAF**

- Web application firewall for sites you host [chaitin/SafeLine](https://github.com/chaitin/SafeLine) ☆`23,758`
- Web application firewall and reverse proxy on NGINX [bunkerity/bunkerweb](https://github.com/bunkerity/bunkerweb) ☆`11,556`
- Web application firewall engine [owasp-modsecurity/ModSecurity](https://github.com/owasp-modsecurity/ModSecurity) ☆`9,935`
- Web application firewall with semantic and runtime checks [Safe3/uusec-waf](https://github.com/Safe3/uusec-waf) ☆`1,730`

<a id="security--honeypots"></a>
**Honeypots**

- Multi-protocol honeypot that alerts when someone connects [thinkst/opencanary](https://github.com/thinkst/opencanary) ☆`3,276`
- Deploys decoy services and records attacker actions [beelzebub-labs/beelzebub](https://github.com/beelzebub-labs/beelzebub) ☆`2,341`
- Tripwires and decoys that alert on contact [andreicscs/HoneyWire](https://github.com/andreicscs/HoneyWire) ☆`124`

<a id="security--detection"></a>
**Detection**

- Challenges HTTP clients to stop scraper bots [TecharoHQ/anubis](https://github.com/TecharoHQ/anubis) ☆`25,291`
- Daemon to ban hosts that cause multiple authentication errors [fail2ban/fail2ban](https://github.com/fail2ban/fail2ban) ☆`19,412`
- Detects threats and responds on your hosts [wazuh/wazuh](https://github.com/wazuh/wazuh) ☆`18,514`
- Detects attacks and shares blocklists [crowdsecurity/crowdsec](https://github.com/crowdsecurity/crowdsec) ☆`16,412`
- Issues TLS and SSH certificates, and serves ACME [smallstep/certificates](https://github.com/smallstep/certificates) ☆`9,199`
- Antivirus engine for trojans, viruses, and other malware [Cisco-Talos/clamav](https://github.com/Cisco-Talos/clamav) ☆`7,940`
- Detects intrusions, blocks them, and monitors traffic [OISF/suricata](https://github.com/OISF/suricata) ☆`7,098`
- Anonymous whistleblowing platform [globaleaks/globaleaks-whistleblowing-software](https://github.com/globaleaks/globaleaks-whistleblowing-software) ☆`1,544`
- Checks form fields against rules and blocks spam [mosparo/mosparo](https://github.com/mosparo/mosparo) ☆`321`
- Threat feeds, AWS posture checks, and vulnerability tracking [fabriziosalmi/wildbox](https://github.com/fabriziosalmi/wildbox) ☆`135`
## Tasks


<a id="tasks--personal"></a>
**Personal**

- To-do list, time tracker and daily planner [super-productivity/super-productivity](https://github.com/super-productivity/super-productivity) ☆`25,031`
- Habit tracker styled as a role-playing game [HabitRPG/habitica](https://github.com/HabitRPG/habitica) ☆`14,403`
- Task manager you install yourself [go-vikunja/vikunja](https://github.com/go-vikunja/vikunja) ☆`6,505`
- Backend for notes, contacts, passwords, and records [Volmarg/personal-management-system](https://github.com/Volmarg/personal-management-system) ☆`4,226`
- Organizes tasks, notes, and projects [chrisvel/tududi](https://github.com/chrisvel/tududi) ☆`3,641`
- Chores and recurring tasks for a household [donetick/donetick](https://github.com/donetick/donetick) ☆`2,853`
- Habit tracker without a goals feature [daya0576/beaverhabits](https://github.com/daya0576/beaverhabits) ☆`1,909`
- Task manager in the getting-things-done style [TracksApp/tracks](https://github.com/TracksApp/tracks) ☆`1,239`
- Task planner that keeps data on your device [hamsterbase/tasks](https://github.com/hamsterbase/tasks) ☆`351`
- Notes, tasks, and habits, with no account [Jinjinov/OpenHabitTracker](https://github.com/Jinjinov/OpenHabitTracker) ☆`326`
- Places tasks on a weekly timeline and works offline [will-be-done/will-be-done](https://github.com/will-be-done/will-be-done) ☆`234`
- Day planner with visual time blocks [krelltunez/dayGLANCE](https://github.com/krelltunez/dayGLANCE) ☆`215`
- Small to-do list [maxpozdeev/mytinytodo](https://github.com/maxpozdeev/mytinytodo) ☆`205`
- Habitica fork with no third-party services [headcounter/shabitica](https://github.com/headcounter/shabitica) ☆`192`
- Shared tasks, notes, polls, and reminders [super-productivity/plainspace](https://github.com/super-productivity/plainspace) ☆`149`
- Edits lists of tasks, with tags and keyboard shortcuts [nymanjens/piga](https://github.com/nymanjens/piga) ☆`122`

<a id="tasks--boards"></a>
**Boards**

- Boards for tasks, in the style of Trello [mattermost-community/focalboard](https://github.com/mattermost-community/focalboard) ☆`26,591`
- Kanban board for a person or a team [wekan/wekan](https://github.com/wekan/wekan) ☆`21,205`
- Kanban project management software [kanboard/kanboard](https://github.com/kanboard/kanboard) ☆`10,028`
- Kanban board for issues and ideas [basecamp/fizzy](https://github.com/basecamp/fizzy) ☆`8,351`
- Kanban boards with Trello import, labels, and comments [kanbn/kan](https://github.com/kanbn/kan) ☆`6,171`
- Board of cards and lanes, stored as Markdown files [BaldissaraMatheus/Tasks.md](https://github.com/BaldissaraMatheus/Tasks.md) ☆`2,235`
- Kanban boards for tasks [RARgames/4gaBoards](https://github.com/RARgames/4gaBoards) ☆`750`
- Single-user kanban that imports Trello boards [Voldrix/Tellor](https://github.com/Voldrix/Tellor) ☆`16`
## Ticketing

- Customer support inbox and live chat [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) ☆`42,094`
- Helpdesk for support tickets [uvdesk/community-skeleton](https://github.com/uvdesk/community-skeleton) ☆`19,816`
- IT asset management and helpdesk [glpi-project/glpi](https://github.com/glpi-project/glpi) ☆`6,787`
- Helpdesk for email, chat, phone, and social media [zammad/zammad](https://github.com/zammad/zammad) ☆`6,240`
- Email, live chat, and WhatsApp desk in one binary [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) ☆`5,881`
- Shared inbox and help desk [freescout-help-desk/freescout](https://github.com/freescout-help-desk/freescout) ☆`4,751`
- Tickets from email, phone, and web forms [osTicket/osTicket](https://github.com/osTicket/osTicket) ☆`4,039`
- Ticket desk with automation for customer questions [frappe/helpdesk](https://github.com/frappe/helpdesk) ☆`3,569`
- Issue and ticket tracking for a support team [bestpractical/rt](https://github.com/bestpractical/rt) ☆`1,189`
- Tickets, assets, contracts, and billing for an IT shop [itflow-org/itflow](https://github.com/itflow-org/itflow) ☆`1,105`
- Live chat and a shared inbox [useopendesk/opendesk](https://github.com/useopendesk/opendesk) ☆`553`
- Ticketing fork of OTRS, with a knowledge base [RotherOSS/otobo](https://github.com/RotherOSS/otobo) ☆`352`
## Time Tracking

- Records what you do and keeps the time log [ActivityWatch/activitywatch](https://github.com/ActivityWatch/activitywatch) ☆`20,277`
- Time tracking by project for freelancers and agencies [solidtime-io/solidtime](https://github.com/solidtime-io/solidtime) ☆`9,205`
- Turns Mac screen activity into a timeline of the day [JerryZLiu/Dayflow](https://github.com/JerryZLiu/Dayflow) ☆`7,662`
- Time tracking for teams and freelancers [kimai/kimai](https://github.com/kimai/kimai) ☆`5,238`
- WakaTime-compatible backend for coding statistics [muety/wakapi](https://github.com/muety/wakapi) ☆`4,498`
- Time tracker that uses tags instead of projects [almarklein/timetagger](https://github.com/almarklein/timetagger) ☆`1,822`
- Command-line time tracker [GothenburgBitFactory/timewarrior](https://github.com/GothenburgBitFactory/timewarrior) ☆`1,682`
- Time tracking and Peppol invoicing for freelancers and teams [DRYTRIX/TimeTracker](https://github.com/DRYTRIX/TimeTracker) ☆`662`
- Time tracking for freelancers and small teams [titraio/titra](https://github.com/titraio/titra) ☆`500`
- Coding-time dashboard, an alternative to WakaTime [0PandaDEV/ziit](https://github.com/0PandaDEV/ziit) ☆`264`
- WakaTime alternative with a dashboard inside the editor [Rtarun3606k/TakaTime](https://github.com/Rtarun3606k/TakaTime) ☆`106`
## URL Shorteners

- URL shortener with stats, analytics, and plugins [YOURLS/YOURLS](https://github.com/YOURLS/YOURLS) ☆`12,333`
- URL shortener with custom domains and statistics [thedevs-network/kutt](https://github.com/thedevs-network/kutt) ☆`11,264`
- Shortens URLs on a domain you choose [getshlink/shlink](https://github.com/getshlink/shlink) ☆`5,506`
- Shortens and organizes links [yourselfhosted/slash](https://github.com/yourselfhosted/slash) ☆`3,200`
- Small URL shortener with no extra features [SinTan1729/chhoto-url](https://github.com/SinTan1729/chhoto-url) ☆`1,046`
- Short links and QR codes whose target you can change [flyfish-dev/shortlink](https://github.com/flyfish-dev/shortlink) ☆`171`
- URL shortener with little tracking [sjdonado/bit](https://github.com/sjdonado/bit) ☆`117`
- GIT MIRROR: url shortener written in php (with MySQL or SQLite) with history by users [azlux/Simple-URL-Shortener](https://github.com/azlux/Simple-URL-Shortener) ☆`60`
- Redirects domains and shortens URLs [re-Director/re-director](https://github.com/re-Director/re-director) ☆`50`
## Utilities


<a id="utilities--images"></a>
**Images**

- Resizes and converts images on request [imgproxy/imgproxy](https://github.com/imgproxy/imgproxy) ☆`11,275`
- Crops and resizes photos on request [thumbor/thumbor](https://github.com/thumbor/thumbor) ☆`10,538`
- Image processing server that speaks the Thumbor URL [cshum/imagor](https://github.com/cshum/imagor) ☆`4,094`
- Resizes, crops, and compresses images on request [flyimg/flyimg](https://github.com/flyimg/flyimg) ☆`1,234`
- Compresses images, converts formats, and removes backgrounds [karimz1/imgcompress](https://github.com/karimz1/imgcompress) ☆`394`

<a id="utilities--converters"></a>
**Converters**

- Converts files across more than a thousand formats [C4illin/ConvertX](https://github.com/C4illin/ConvertX) ☆`19,948`
- Compresses, converts, and transcribes PDFs and media files [snapotter-hq/SnapOtter](https://github.com/snapotter-hq/SnapOtter) ☆`3,129`
- Converts and compresses images, video, audio, and documents [transmute-app/transmute](https://github.com/transmute-app/transmute) ☆`1,559`
- Converts text between formats in the browser [recurser/string-is](https://github.com/recurser/string-is) ☆`309`

<a id="utilities--tools"></a>
**Tools**

- Tools for developers and IT work, in the browser [CorentinTh/it-tools](https://github.com/CorentinTh/it-tools) ☆`41,627`
- Encodes, decodes, and analyzes data in the browser [gchq/CyberChef](https://github.com/gchq/CyberChef) ☆`36,912`
- Packs a Google font and its CSS for your server [majodev/google-webfonts-helper](https://github.com/majodev/google-webfonts-helper) ☆`13,096`
- Everyday tools that process files in the browser [iib0011/omni-tools](https://github.com/iib0011/omni-tools) ☆`11,018`
- Hosts terminal recordings and live streams [asciinema/asciinema-server](https://github.com/asciinema/asciinema-server) ☆`2,513`
- In-app tours, checklists, and surveys [usertour/usertour](https://github.com/usertour/usertour) ☆`2,353`
- Syncs the clipboard across your devices [Sathvik-Rao/ClipCascade](https://github.com/Sathvik-Rao/ClipCascade) ☆`2,020`
- Printing system for Linux and other Unix-like systems [OpenPrinting/cups](https://github.com/OpenPrinting/cups) ☆`1,838`
- Reads documents aloud, with highlighting [richardr1126/openreader](https://github.com/richardr1126/openreader) ☆`656`
- Charts stars, commits, and issues for a repository [emanuelef/daily-stars-explorer](https://github.com/emanuelef/daily-stars-explorer) ☆`419`
- Bookmarks, short links, and image uploads [muety/anchr](https://github.com/muety/anchr) ☆`411`
- Renders a web page to a PNG over HTTP [jasonraimondi/url-to-png](https://github.com/jasonraimondi/url-to-png) ☆`260`
- Issues and renews local HTTPS certificates [luizbizzio/local-https](https://github.com/luizbizzio/local-https) ☆`193`
- Manages signage screens, content, and playlists [garlic-signage/garlic-hub](https://github.com/garlic-signage/garlic-hub) ☆`153`
- Sets default audio and subtitle tracks in MKV files [kennethsible/mkvpriority](https://github.com/kennethsible/mkvpriority) ☆`77`
## Vehicles

- Data logger for a Tesla [teslamate-org/teslamate](https://github.com/teslamate-org/teslamate) ☆`9,465`
- EV charge controller and home energy manager [evcc-io/evcc](https://github.com/evcc-io/evcc) ☆`7,792`
- Vehicle maintenance and fuel log [hargata/lubelog](https://github.com/hargata/lubelog) ☆`3,048`
## Video Surveillance

- Network video recorder (NVR) with realtime local object detection for IP cameras [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ☆`39,081`
- Camera streaming server for many protocols [AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc) ☆`15,049`
- Video platform for GB28181 and JT/T 808 cameras [648540858/wvp-GB28181-pro](https://github.com/648540858/wvp-GB28181-pro) ☆`7,494`
- Video surveillance for cameras [ZoneMinder/zoneminder](https://github.com/ZoneMinder/zoneminder) ☆`6,011`
- Web interface for the motion surveillance daemon [motioneye-project/motioneye](https://github.com/motioneye-project/motioneye) ☆`4,752`
- Local NVR with object detection and face recognition [roflcoopter/viseron](https://github.com/roflcoopter/viseron) ☆`3,792`
- Local camera analysis: detection, faces, and re-identification [SharpAI/DeepCamera](https://github.com/SharpAI/DeepCamera) ☆`3,179`
- Detection, tracking, and search for a security camera [roryclear/clearcam](https://github.com/roryclear/clearcam) ☆`3,033`
- Private Raspberry Pi camera with encrypted remote access [secluso/core](https://github.com/secluso/core) ☆`1,708`
- Finds camera streams and writes a Frigate config [eduard256/Strix](https://github.com/eduard256/Strix) ☆`973`
- Server for the Bluecherry surveillance system [bluecherrydvr/bluecherry-apps](https://github.com/bluecherrydvr/bluecherry-apps) ☆`279`
- Sky camera recorder and search [Deibler/openskycam](https://github.com/Deibler/openskycam) ☆`103`
## Weather

- Weather API from national models, for non-commercial use [open-meteo/open-meteo](https://github.com/open-meteo/open-meteo) ☆`6,901`
- Collects weather-station data and builds reports [weewx/weewx](https://github.com/weewx/weewx) ☆`1,225`
## Web Servers


<a id="web-servers--servers"></a>
**Servers**

- Web server that turns on TLS by default [caddyserver/caddy](https://github.com/caddyserver/caddy) ☆`80,609`
- Web server, load balancer, reverse proxy, and cache [nginx/nginx](https://github.com/nginx/nginx) ☆`34,746`
- Nginx-compatible web server and reverse proxy [alibaba/tengine](https://github.com/alibaba/tengine) ☆`13,479`
- PHP application server built on Caddy [php/frankenphp](https://github.com/php/frankenphp) ☆`11,616`
- Web server with Lua, Markdown, and HTTP/2 [xyproto/algernon](https://github.com/xyproto/algernon) ☆`3,035`
- Web server for static files [static-web-server/static-web-server](https://github.com/static-web-server/static-web-server) ☆`2,476`
- Web server with request traces and automatic TLS [ferronweb/ferron](https://github.com/ferronweb/ferron) ☆`2,279`

<a id="web-servers--reverse-proxies"></a>
**Reverse Proxies**

- HTTP reverse proxy and load balancer that configures itself [traefik/traefik](https://github.com/traefik/traefik) ☆`66,250`
- Web UI for Nginx proxy hosts and certificates [NginxProxyManager/nginx-proxy-manager](https://github.com/NginxProxyManager/nginx-proxy-manager) ☆`35,132`
- Nginx reverse proxy that follows Docker containers [nginx-proxy/nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) ☆`19,965`
- Reverse proxy and forwarding tool [tobychui/zoraxy](https://github.com/tobychui/zoraxy) ☆`5,636`
- Identity-aware reverse proxy without a VPN client [pomerium/pomerium](https://github.com/pomerium/pomerium) ☆`5,155`
- Reverse proxy that discovers containers and wakes them [yusing/godoxy](https://github.com/yusing/godoxy) ☆`4,231`
- Nginx reverse proxy with certificates, PHP, and fail2ban [linuxserver/docker-swag](https://github.com/linuxserver/docker-swag) ☆`3,776`
- Reverse proxy that wakes a host [darksworm/doormouse](https://github.com/darksworm/doormouse) ☆`165`
- Reverse proxy with Telegram and SSH login [Jipok/Jauth](https://github.com/Jipok/Jauth) ☆`187`
- DNS and proxy routes from Docker labels [mostafa-wahied/autoxpose](https://github.com/mostafa-wahied/autoxpose) ☆`157`

<a id="web-servers--forward-proxies"></a>
**Forward Proxies**

- Panel for Xray proxy inbounds [MHSanaei/3x-ui](https://github.com/MHSanaei/3x-ui) ☆`52,386`
- Interactive proxy that intercepts HTTP and WebSockets [mitmproxy/mitmproxy](https://github.com/mitmproxy/mitmproxy) ☆`48,195`
- Security tunnel for HTTP and SOCKS, now in maintenance [ginuerzh/gost](https://github.com/ginuerzh/gost) ☆`18,290`
- HTTP, HTTPS, and SOCKS proxy, forward or reverse [snail007/goproxy](https://github.com/snail007/goproxy) ☆`17,168`
- Proxy that solves Cloudflare and DDoS-GUARD checks [FlareSolverr/FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) ☆`16,635`
- Shadowsocks proxy with an API for access keys [OutlineFoundation/outline-server](https://github.com/OutlineFoundation/outline-server) ☆`6,270`
- Small HTTP and HTTPS proxy [tinyproxy/tinyproxy](https://github.com/tinyproxy/tinyproxy) ☆`6,114`
- SSH tunnels for HTTP, WebSocket, and TCP [antoniomika/sish](https://github.com/antoniomika/sish) ☆`4,835`
- Generic proxy, now in maintenance [bytedance/g3](https://github.com/bytedance/g3) ☆`896`
- Web proxy, a Node.js alternative to php-proxy [halitsever/girici-web-proxy](https://github.com/halitsever/girici-web-proxy) ☆`259`
- SOCKS5 proxy server [nskondratev/socks5-proxy-server](https://github.com/nskondratev/socks5-proxy-server) ☆`142`
## Wishlists

- Shared wishlists where friends claim a gift [cmintey/wishlist](https://github.com/cmintey/wishlist) ☆`736`
- Christmas lists for families [Wingysam/Christmas-Community](https://github.com/Wingysam/Christmas-Community) ☆`426`
- Creates and shares wishlists for any occasion [wishthis/wishthis](https://github.com/wishthis/wishthis) ☆`312`
- Shared wishlists that hide claimed gifts [aunefyren/poenskelisten](https://github.com/aunefyren/poenskelisten) ☆`223`


---

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. Command-line downloader for audio and video from many sites [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) ☆`219,420`
1. Runs open models on your machine or in the cloud [ollama/ollama](https://github.com/ollama/ollama) ☆`191,873`
1. Generates and edits Stable Diffusion images [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) ☆`165,535`
1. Visual builder for AI agents and workflows [langflow-ai/langflow](https://github.com/langflow-ai/langflow) ☆`157,583`
1. Node editor for image and video generation [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) ☆`153,819`
1. Remote desktop you can host yourself [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) ☆`138,440`
1. Virtual whiteboard for sketching hand-drawn like diagrams [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) ☆`138,301`
1. Photo and video library [immich-app/immich](https://github.com/immich-app/immich) ☆`124,751`
1. Postgres database with auth, storage, and APIs [supabase/supabase](https://github.com/supabase/supabase) ☆`116,600`
1. Exposes a local service through a relay [fatedier/frp](https://github.com/fatedier/frp) ☆`111,345`
1. Edits, signs, redacts, and converts PDFs [Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) ☆`100,230`
1. High-throughput and memory-efficient inference and serving engine [vllm-project/vllm](https://github.com/vllm-project/vllm) ☆`99,838`
1. Retrieval-augmented generation over your documents [infiniflow/ragflow](https://github.com/infiniflow/ragflow) ☆`96,598`
1. Checks uptime of sites and services, with a status page [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) ☆`96,064`
1. Home automation that runs in your house [home-assistant/core](https://github.com/home-assistant/core) ☆`93,438`
1. Syncs files continuously between two or more computers [syncthing/syncthing](https://github.com/syncthing/syncthing) ☆`92,301`
1. Live metrics, logs, and traces from your machines [netdata/netdata](https://github.com/netdata/netdata) ☆`82,081`
1. API client that runs in the browser [hoppscotch/hoppscotch](https://github.com/hoppscotch/hoppscotch) ☆`81,251`
1. Workspace for notes, wikis, and projects [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) ☆`81,071`
1. Web server that turns on TLS by default [caddyserver/caddy](https://github.com/caddyserver/caddy) ☆`80,609`
1. VS Code in the browser [coder/code-server](https://github.com/coder/code-server) ☆`80,142`
1. Dashboards and alerts for metrics you already store [grafana/grafana](https://github.com/grafana/grafana) ☆`78,632`
1. Explores data and builds charts [apache/superset](https://github.com/apache/superset) ☆`76,155`
1. Headless CMS with an API for your content [strapi/strapi](https://github.com/strapi/strapi) ☆`73,662`
1. Server compatible with Bitwarden clients [dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) ☆`73,517`
1. HTML slides you write and present in the browser [hakimel/reveal.js](https://github.com/hakimel/reveal.js) ☆`72,836`
1. Chat with your documents, for several users [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) ☆`69,776`
1. Platform for deploying apps on your own servers [coollabsio/coolify](https://github.com/coollabsio/coolify) ☆`68,821`
1. Collects metrics on a schedule and alerts on rules [prometheus/prometheus](https://github.com/prometheus/prometheus) ☆`68,532`
1. HTTP reverse proxy and load balancer that configures itself [traefik/traefik](https://github.com/traefik/traefik) ☆`66,250`
1. Notes, captured quickly and kept on your server [usememos/memos](https://github.com/usememos/memos) ☆`65,363`
1. Issue tracker for a software team [makeplane/plane](https://github.com/makeplane/plane) ☆`64,816`
1. Design and prototype tool for product teams [penpot/penpot](https://github.com/penpot/penpot) ☆`63,916`
1. DNS sinkhole that blocks ads for the whole network [pi-hole/pi-hole](https://github.com/pi-hole/pi-hole) ☆`63,165`
1. CRM you build and version with your stack [twentyhq/twenty](https://github.com/twentyhq/twenty) ☆`62,931`
1. Streams your media library to players and apps [jellyfin/jellyfin](https://github.com/jellyfin/jellyfin) ☆`61,092`
1. Search engine for full-text, semantic, and hybrid queries [meilisearch/meilisearch](https://github.com/meilisearch/meilisearch) ☆`60,368`
1. Git hosting on your own server [go-gitea/gitea](https://github.com/go-gitea/gitea) ☆`59,926`
1. Backend for auth, databases, and storage [appwrite/appwrite](https://github.com/appwrite/appwrite) ☆`59,561`
1. Notes app that syncs across your devices [laurent22/joplin](https://github.com/laurent22/joplin) ☆`57,880`
1. Suite of business apps for CRM, warehouse, and HR [odoo/odoo](https://github.com/odoo/odoo) ☆`56,751`
1. Publishing platform for memberships and subscriptions [TryGhost/Ghost](https://github.com/TryGhost/Ghost) ☆`56,111`
1. API gateway for LLM providers [QuantumNous/new-api](https://github.com/QuantumNous/new-api) ☆`54,406`
1. Panel for Xray proxy inbounds [MHSanaei/3x-ui](https://github.com/MHSanaei/3x-ui) ☆`52,386`
1. OpenAI-compatible API for models on your hardware [mudler/LocalAI](https://github.com/mudler/LocalAI) ☆`51,224`
1. Ask questions about company data and chart the answers [metabase/metabase](https://github.com/metabase/metabase) ☆`51,180`
1. Community Cal.com for personal scheduling, not production [calcom/cal.diy](https://github.com/calcom/cal.diy) ☆`51,175`
1. Federated microblog for text, photos, and video [mastodon/mastodon](https://github.com/mastodon/mastodon) ☆`50,963`
1. Create agents that monitor and act on your behalf [huginn/huginn](https://github.com/huginn/huginn) ☆`50,950`
1. Turns scans into a searchable document archive [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) ☆`50,075`
1. Low-code platform for enterprise apps [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot) ☆`48,927`
1. Chat UI for many models, with agents and tools [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) ☆`48,748`
1. Downloads a public file from a pasted link [imputnet/cobalt](https://github.com/imputnet/cobalt) ☆`48,387`
1. Community forum with real-time discussion [discourse/discourse](https://github.com/discourse/discourse) ☆`48,238`
1. Interactive proxy that intercepts HTTP and WebSockets [mitmproxy/mitmproxy](https://github.com/mitmproxy/mitmproxy) ☆`48,195`
1. Schedules and monitors data pipelines [apache/airflow](https://github.com/apache/airflow) ☆`48,113`
1. Git service you run from one binary [gogs/gogs](https://github.com/gogs/gogs) ☆`48,083`
1. Knowledge workspace for notes and documents [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) ☆`47,900`
1. Aggregates many sources and serves them as RSS [DIYgod/RSSHub](https://github.com/DIYgod/RSSHub) ☆`47,867`
1. File server with resumable uploads and WebDAV [9001/copyparty](https://github.com/9001/copyparty) ☆`47,799`
1. Desktop app for local language models, with an API [oobabooga/textgen](https://github.com/oobabooga/textgen) ☆`47,775`
1. Implementation of the Tailscale control server [juanfont/headscale](https://github.com/juanfont/headscale) ☆`47,526`
1. Routes each payment to one of many processors [juspay/hyperswitch](https://github.com/juspay/hyperswitch) ☆`47,107`
1. Resumes, cover letters, and job applications [reactive-resume/reactive-resume](https://github.com/reactive-resume/reactive-resume) ☆`47,060`
1. Team chat with voice calls and federation [RocketChat/Rocket.Chat](https://github.com/RocketChat/Rocket.Chat) ☆`46,921`
1. Next.js CMS that installs inside your app [payloadcms/payload](https://github.com/payloadcms/payload) ☆`46,418`
1. Hosts a game stream for Moonlight clients [SunshineStream/Sunshine](https://github.com/SunshineStream/Sunshine) ☆`45,663`
1. Schedules social posts and shows analytics [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) ☆`44,790`
1. API gateway for HTTP, LLM, and MCP traffic [Kong/kong](https://github.com/Kong/kong) ☆`44,578`
1. Keeps files, apps, and games in the browser [HeyPuter/puter](https://github.com/HeyPuter/puter) ☆`44,485`
1. BitTorrent client in Qt [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent) ☆`43,254`
1. Invoices, stock, and people in one system [frappe/erpnext](https://github.com/frappe/erpnext) ☆`42,621`
1. Customer support inbox and live chat [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) ☆`42,094`
1. Collects analytics, errors, and session replays [PostHog/posthog](https://github.com/PostHog/posthog) ☆`41,820`
1. Tools for developers and IT work, in the browser [CorentinTh/it-tools](https://github.com/CorentinTh/it-tools) ☆`41,627`
1. Builds internal tools and admin panels [ToolJet/ToolJet](https://github.com/ToolJet/ToolJet) ☆`41,441`
1. Builds admin panels and internal tools [appsmithorg/appsmith](https://github.com/appsmithorg/appsmith) ☆`41,434`
1. Web analytics without cookies [umami-software/umami](https://github.com/umami-software/umami) ☆`41,119`
1. Metasearch that aggregates other search engines [searxng/searxng](https://github.com/searxng/searxng) ☆`40,960`
1. Site builder for blogs, docs, and shops [halo-dev/halo](https://github.com/halo-dev/halo) ☆`40,901`
1. Organizes photos and videos, and tags them for search [photoprism/photoprism](https://github.com/photoprism/photoprism) ☆`40,594`
1. Sends product and agent messages to many channels [novuhq/novu](https://github.com/novuhq/novu) ☆`40,558`
1. Database diagram editor and SQL generator [drawdb-io/drawdb](https://github.com/drawdb-io/drawdb) ☆`40,544`
1. Team chat for an organization [mattermost/mattermost](https://github.com/mattermost/mattermost) ☆`39,986`
1. Hierarchical notes for a large personal knowledge base [TriliumNext/Trilium](https://github.com/TriliumNext/Trilium) ☆`39,761`
1. DNS server that blocks ads and trackers network-wide [AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome) ☆`39,650`
1. Deploys applications, databases, and servers [Dokploy/dokploy](https://github.com/Dokploy/dokploy) ☆`39,285`
1. Traces and evaluates LLM applications [langfuse/langfuse](https://github.com/langfuse/langfuse) ☆`39,191`
1. Git hosting, CI, and development environments [harness/harness](https://github.com/harness/harness) ☆`39,187`
1. Network video recorder (NVR) with realtime local object detection for IP cameras [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate) ☆`39,081`
1. Container UI for Docker, Swarm, Podman, and Kubernetes [portainer/portainer](https://github.com/portainer/portainer) ☆`39,077`
1. Dashboard that gathers your feeds in one place [glanceapp/glance](https://github.com/glanceapp/glance) ☆`38,856`
1. Identity and access management for applications [keycloak/keycloak](https://github.com/keycloak/keycloak) ☆`38,806`
1. Answers from the web on your hardware and cites sources [ItzCrazyKns/Vane](https://github.com/ItzCrazyKns/Vane) ☆`38,719`
1. Knowledge base and chat UI for local models [chatchat-space/Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) ☆`38,712`
1. Answers from your documents and the web, and runs agents [khoj-ai/khoj](https://github.com/khoj-ai/khoj) ☆`38,565`
1. Fast, secure, efficient backup program [restic/restic](https://github.com/restic/restic) ☆`38,371`
1. Stores and syncs files, contacts, and calendars [nextcloud/server](https://github.com/nextcloud/server) ☆`38,102`
1. Commerce platform you can extend [medusajs/medusa](https://github.com/medusajs/medusa) ☆`37,960`
1. Dashboard for apps on a home server [IceWhaleTech/CasaOS](https://github.com/IceWhaleTech/CasaOS) ☆`37,947`


---

## 🌱 10 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1. Production schedule for a manufacturing team [Kymr10n/orkyo-community](https://github.com/Kymr10n/orkyo-community) ☆`5`
1. API and workers for the Helium student planner [inertlabs/platform](https://github.com/inertlabs/platform) ☆`12`
1. Tracks wines, bottles, and where they are stored [CellarBoss/cellarboss](https://github.com/CellarBoss/cellarboss) ☆`10`
1. Light home automation application [javalikescript/lha](https://github.com/javalikescript/lha) ☆`13`
1. Shares files the server cannot read [sE2EEnd/sE2EEnd](https://github.com/sE2EEnd/sE2EEnd) ☆`12`
1. Stores and returns the locations of your devices [onloc-app/onloc-api](https://github.com/onloc-app/onloc-api) ☆`11`
1. Makes sure that everything is fine with your site. [NikKurkov/sitewatcher](https://github.com/NikKurkov/sitewatcher) ☆`7`
1. Publishes lists of items for a person or a team [jeffrpowell/listaway](https://github.com/jeffrpowell/listaway) ☆`11`
1. Collects HTTP requests so you can inspect them [jesusnoseq/request-inbox](https://github.com/jesusnoseq/request-inbox) ☆`7`
1. Data catalog that runs from static files [datannur/datannur](https://github.com/datannur/datannur) ☆`6`



## Related

- [awesome-home-assistant](https://github.com/abordage/awesome-home-assistant) - Integrations, dashboards, and add-ons for Home Assistant
- [awesome-mcp](https://github.com/abordage/awesome-mcp) - MCP servers, clients, and frameworks worth wiring up
- [awesome-nas](https://github.com/abordage/awesome-nas) - NAS operating systems, vendor tools, and storage stacks

## Contributing

Please see [CONTRIBUTING](.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request - contributions are welcome!

## Credits

- [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [All Contributors](https://github.com/abordage/awesome-selfhosted/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
