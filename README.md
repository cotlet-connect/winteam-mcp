# WinTeam API integration and MCP server: connect WinTeam to ChatGPT, Claude and any AI agent

**WinTeam API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your WinTeam account.** WinTeam has no official MCP server and no ChatGPT or Claude app; its API runs through the Concourse portal built for integration partners, and a third-party report says TEAM enables each customer account (checked 27 Nov 2026). Cotlet.dev connects your own signed-in WinTeam account to any AI agent, so you ask in plain words and the AI helps you check overtime before the week closes, find wrong punches, see open shifts, review unsent invoices and flag jobs losing money.

## What you can ask

> Run the Overtime Warning Report for this week and list jobs and employees with overtime scheduled or worked, with the extra cost. Change nothing.

> List employees whose clock in or out is outside the norm this pay period and what each one needs corrected. Wait for my OK before any change.

> Show me the open shifts on my jobs this week and which employees are free and trained for each. Schedule nobody until I approve.

> Publish next week's schedule for the Dallas branch and send the notification to the people whose shifts changed, after I read the list.

> Walk me through where this pay period stands: unapproved hours, missing punches, employees with no pay rate. Do not process payroll.

## What owners and operations managers of building service contractors ask their AI to do in WinTeam

From owners and operations managers of building service contractors' posts on Reddit, forums, review sites and the WinTeam help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Overtime warning before the week closes | "Run the Overtime Warning Report for this week and list jobs and employees with overtime scheduled or worked, with the extra cost. Change nothing." | Daily |
| Fix wrong punches before they hit payroll | "List employees whose clock in or out is outside the norm this pay period and what each one needs corrected. Wait for my OK before any change." | Daily |
| Cover open shifts on a job | "Show me the open shifts on my jobs this week and which employees are free and trained for each. Schedule nobody until I approve." | When you ask |
| Publish the schedule and tell the crew | "Publish next week's schedule for the Dallas branch and send the notification to the people whose shifts changed, after I read the list." | When you ask |
| Payroll run checklist | "Walk me through where this pay period stands: unapproved hours, missing punches, employees with no pay rate. Do not process payroll." | Weekly |
| Invoices out and the aging list | "Which client invoices are still unsent this month, and which are over 30 days? Draft a reminder for each late one. Send nothing." | Weekly |
| Which contracts make money (job cost against budget) | "For each job, show actual against budget labor and cost this quarter and flag the ones losing money." | Monthly |
| Turn a won bid into a job | "Take the won prospect 'Riverside Medical' from TeamBid and list what is missing to create its job, positions and tasks in WinTeam." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## WinTeam API

WinTeam has an API through the Concourse portal of TEAM Software, built for integration partners, and a third-party report says TEAM must enable your account before calls work; an owner cannot count on a self-serve key (checked 27 Nov 2026). With Cotlet.dev you build your own WinTeam API: show your AI agent a job once in your signed-in WinTeam account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/winteam

Endpoints you can build in a few minutes (none of them exists until you build it):

- `punch-exceptions`: Punches outside the norm in the current pay period
- `job-cost-flags`: Jobs where actual cost runs over budget this quarter

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/punch-exceptions`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its WinTeam tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"winteam":{"command":"uvx","args":["winteam-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t winteam-mcp .
docker run -i --rm -e COTLET_API_KEY winteam-mcp
```

Tools: `winteam_guide`, `winteam_status`, `winteam_open`, `winteam_read`, `winteam_click`, `winteam_type`, `winteam_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install winteam-mcp        # or run it once: uvx winteam-mcp connect
winteam-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 winteam_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 winteam_agent.py status    # is WinTeam ready in your Cotlet.dev account
python3 winteam_agent.py guide     # WinTeam screens and sign-in link
python3 winteam_agent.py read      # open WinTeam, read the page, close the browser
python3 winteam_agent.py tools     # list Cotlet.dev tools
python3 winteam_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in WinTeam

These are real jobs WinTeam users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in WinTeam account.

### Overtime and punches

#### Can ChatGPT or Claude warn me about overtime in WinTeam before the week closes?

Yes. WinTeam has an Overtime Warning Report under Reports. With Cotlet, ChatGPT or Claude runs it in your signed-in WinTeam login and lists jobs and employees with overtime scheduled or worked, with the extra cost. WinTeam runs in a remote desktop, so this goes by screen and position and is slower than a normal web page.

Ask your agent: "Run the Overtime Warning Report for this week and list jobs and employees with overtime scheduled or worked, with the extra cost. Change nothing."

As an API endpoint: Yes. Do the report once with your agent in Cotlet and save it as an endpoint, then call it every morning from n8n, Make or Zapier to get overtime risk in Slack or your inbox.

#### Can ChatGPT or Claude find wrong punches in WinTeam and fix them before they hit payroll?

Yes. With Cotlet, your agent reads the TeamTime punches for the pay period in your signed-in WinTeam login, lists each clock in or out outside the norm and proposes the correction for each employee. Nothing changes until you say yes.

Ask your agent: "List employees whose clock in or out is outside the norm this pay period and what each one needs corrected. Wait for my OK before any change."

As an API endpoint: Yes. Save the punch check as an endpoint in Cotlet and call it every day from n8n, Make or Zapier to get the exceptions before payroll week.

### Schedule and crew

#### Can ChatGPT or Claude cover open shifts on a job in WinTeam and suggest who is free and trained?

Yes. WinTeam lets you schedule an employee into an open shift in Personnel Scheduling. With Cotlet, your agent lists the open shifts on your jobs this week and suggests free, trained employees for each. Nobody is scheduled until you say yes.

Ask your agent: "Show me the open shifts on my jobs this week and which employees are free and trained for each. Schedule nobody until I approve."

As an API endpoint: Yes. Save the open-shift list as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### Can ChatGPT or Claude publish the schedule in WinTeam and tell the crew about changed shifts?

Yes. WinTeam has Publish/Notify in Personnel Scheduling. With Cotlet, your agent lists the shifts that changed and who would be told, then publishes and notifies in your signed-in login. Nothing is sent until you say yes.

Ask your agent: "Publish next week's schedule for the Dallas branch and send the notification to the people whose shifts changed, after I read the list."

As an API endpoint: Yes. Save the publish step as an endpoint in Cotlet and call it from n8n, Make or Zapier on a set day, with your OK before it runs.

### Payroll prep

#### Can ChatGPT or Claude walk me through a payroll run checklist in WinTeam?

Partly. With Cotlet, your agent reads Payroll and TeamTime in your signed-in WinTeam login and lists unapproved hours, missing punches and employees with no pay rate. Processing payroll stays with you, and Cotlet does not pay anyone.

Ask your agent: "Walk me through where this pay period stands: unapproved hours, missing punches, employees with no pay rate. Do not process payroll."

As an API endpoint: Yes. Save the checklist as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get open items by email.

### Invoices and aging

#### Can ChatGPT or Claude check which WinTeam invoices are unsent or over 30 days and draft reminders?

Yes. WinTeam's Accounts Receivable has Invoice Processing and an Invoice Aging report. With Cotlet, your agent lists the invoices still unsent this month and those over 30 days, and drafts a reminder for each late one. Nothing is sent until you say yes.

Ask your agent: "Which client invoices are still unsent this month, and which are over 30 days? Draft a reminder for each late one. Send nothing."

As an API endpoint: Yes. Save the aging list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Job costs and bids

#### Can ChatGPT or Claude show which contracts make money in WinTeam by comparing job cost with budget?

Yes. WinTeam's Job Costing has an On Screen Job Cost Analysis. With Cotlet, your agent reads actual against budget labor and cost for each job this quarter and flags the jobs losing money.

Ask your agent: "For each job, show actual against budget labor and cost this quarter and flag the ones losing money."

As an API endpoint: Yes. Save the job cost check as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script.

#### Can ChatGPT or Claude turn a won TeamBid bid into a job in WinTeam?

Partly. TeamBid has its own integration with WinTeam. With Cotlet, your agent reads the won prospect and lists what is missing to create its job, positions and tasks in WinTeam. Nothing is created until you say yes.

Ask your agent: "Take the won prospect Riverside Medical from TeamBid and list what is missing to create its job, positions and tasks in WinTeam."

## Questions from WinTeam users

**Does WinTeam have an API?**

WinTeam has an API through the Concourse portal of TEAM Software, built for integration partners, and a third-party report says TEAM must enable your account before calls work; an owner cannot count on a self-serve key (checked 27 Nov 2026). With Cotlet.dev you build your own WinTeam API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/winteam

**How do I connect WinTeam to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to WinTeam once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no WinTeam API key.

**Is there a way to use Claude with WinTeam?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own WinTeam account.

**Is there a WinTeam MCP server?**

WinTeam has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own WinTeam account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does WinTeam have an API or MCP server I can use for my cleaning company?**

WinTeam has no official MCP server. Its API sits behind the Concourse partner portal, and a third-party report says TEAM has to enable your account (checked 27 Nov 2026). Cotlet.dev works in your own WinTeam login instead.

**Can ChatGPT or Claude work in WinTeam if it runs as a remote desktop?**

Yes, with limits. Cotlet.dev reads and clicks the remote screen by picture and position, which is slower and less exact than a normal web page. Anything that changes payroll or schedules waits for your OK.

## Find it on

- [WinTeam on Cotlet.dev](https://cotlet.dev/integrations/mcp/winteam?utm_source=github&utm_medium=readme&utm_campaign=winteam&utm_content=find)
- [PyPI package winteam-mcp](https://pypi.org/project/winteam-mcp/)
- [Odel](https://odel.app/modules/cotlet/winteam)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/winteam/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/winteam?utm_source=github&utm_medium=readme&utm_campaign=winteam

Start free: https://cotlet.dev/signup?app=winteam&utm_source=github&utm_medium=readme&utm_campaign=winteam
