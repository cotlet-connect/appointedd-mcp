# Appointedd API integration and MCP server: connect Appointedd to ChatGPT, Claude and any AI agent

**Appointedd API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Appointedd account.** Appointedd has no official MCP server and no ChatGPT or Claude app; it has an open API that an administrator sets up in the account settings (checked 28 Nov 2026). Cotlet.dev connects your own signed-in Appointedd account to any AI agent, so you ask in plain words and the AI helps you export a month of bookings with revenue per service, tag customer groups, clean the customer list, find clashing multi-part bookings, check staff hours against calendars and summarise the Data tab.

## What you can ask

> Put this month's bookings in a sheet with service, staff, customer, price and status, and total the revenue per service.

> Tag every customer who booked a colour treatment in the last 8 weeks as 'colour' so I can target them later. Apply the tags after my OK.

> List customers with a missing email or phone, and possible duplicates, and export the clean list to a sheet.

> Show next week's multi-part bookings (e.g. colour then cut) where a step overlaps another booking of the same staff member.

> Compare each staff member's working hours with their Google Calendar blocks and list days where bookings fall inside a blocked time.

## What owners and managers of salons, barbershops, clinics, studios and attractions who run their organisation in Appointedd ask their AI to do in Appointedd

From owners and managers of salons, barbershops, clinics, studios and attractions who run their organisation in Appointedd' posts on Reddit, forums, review sites and the Appointedd help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Export bookings for my own reports | "Put this month's bookings in a sheet with service, staff, customer, price and status, and total the revenue per service." | Monthly |
| Tag customers into groups | "Tag every customer who booked a colour treatment in the last 8 weeks as 'colour' so I can target them later. Apply the tags after my OK." | When you ask |
| Customer list clean-up and export | "List customers with a missing email or phone, and possible duplicates, and export the clean list to a sheet." | When you ask |
| Multi-part and long bookings that clash | "Show next week's multi-part bookings (e.g. colour then cut) where a step overlaps another booking of the same staff member." | When you ask |
| Staff availability and part-time shifts | "Compare each staff member's working hours with their Google Calendar blocks and list days where bookings fall inside a blocked time." | Weekly |
| Bookings made by hand for phone and walk-in clients | "I give you names, services and times from my phone-call notes. Check the slots are free and create the bookings after my approval." | When you ask |
| Weekly data tab summary | "Summarise last week from the Data tab: bookings, cancellations, top services and busiest days, compared with the week before." | Weekly |
| Booking widget link for one service | "Give me the direct booking links for each of my services and the embed code for the widget on my website." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Appointedd API

Appointedd has an open API: administrators create an API key (version 1) or an OAuth client (version 2) in the account settings, on a higher plan (checked 28 Nov 2026). Docs: https://developers.appointedd.com/reference/getting-started . Cotlet.dev needs no API key: your AI agent works in your own signed-in Appointedd account.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Appointedd tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"appointedd":{"command":"uvx","args":["appointedd-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t appointedd-mcp .
docker run -i --rm -e COTLET_API_KEY appointedd-mcp
```

Tools: `appointedd_guide`, `appointedd_status`, `appointedd_open`, `appointedd_read`, `appointedd_click`, `appointedd_type`, `appointedd_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install appointedd-mcp        # or run it once: uvx appointedd-mcp connect
appointedd-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 appointedd_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 appointedd_agent.py status    # is Appointedd ready in your Cotlet.dev account
python3 appointedd_agent.py guide     # Appointedd screens and sign-in link
python3 appointedd_agent.py read      # open Appointedd, read the page, close the browser
python3 appointedd_agent.py tools     # list Cotlet.dev tools
python3 appointedd_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Appointedd

These are real jobs Appointedd users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Appointedd account.

### Reports and exports

#### Can ChatGPT or Claude export my Appointedd bookings into a sheet and total the revenue per service?

Yes. Appointedd downloads bookings as a CSV from the agenda, one date range at a time. With Cotlet, ChatGPT or Claude does that in your signed-in account, then puts service, staff, customer, price and status in a sheet and totals the revenue per service.

Ask your agent: "Put this month's Appointedd bookings in a sheet with service, staff, customer, price and status, and total the revenue per service."

As an API endpoint: Yes. Do the export once with your agent in Cotlet and save it as an endpoint, then call it on the first of each month from n8n, Make or Zapier.

#### Can ChatGPT or Claude summarise last week from the Data tab in Appointedd?

Yes. With Cotlet, ChatGPT or Claude opens the Data tab in your signed-in Appointedd account and reads last week's bookings, cancellations, top services and busiest days. It then compares them with the week before in a short summary.

Ask your agent: "Summarise last week from the Appointedd Data tab: bookings, cancellations, top services and busiest days, compared with the week before."

As an API endpoint: Yes. Save the weekly summary as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get it by email.

#### Can ChatGPT or Claude give me the direct booking link for each service in Appointedd and the widget code for my website?

Yes. Appointedd has a direct booking link for each service in its Booking tools. With Cotlet, ChatGPT or Claude opens your signed-in account, collects every service's link and the widget embed code, and lists them in one place. It changes nothing.

Ask your agent: "Give me the direct booking links for each of my Appointedd services and the embed code for the widget on my website."

As an API endpoint: Yes. Save the link list as an endpoint in Cotlet and call it from n8n, Make or a script when you add a service.

### Customers and tags

#### Can ChatGPT or Claude tag every Appointedd customer who booked a colour treatment so I can target them later?

Yes. Appointedd adds tags from the customer record. With Cotlet, ChatGPT or Claude finds everyone who booked the treatment in the last 8 weeks and shows you the list. It adds the tag to each record only after your OK. Nothing changes until you say yes.

Ask your agent: "Tag every Appointedd customer who booked a colour treatment in the last 8 weeks as colour. Show me the list before you apply the tags."

As an API endpoint: Yes. Save the matching customer list as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to see who is new.

#### Can ChatGPT or Claude find Appointedd customers with a missing email or phone and possible duplicates, and export the clean list?

Yes. Appointedd exports all customers as a CSV from the Customers tab. With Cotlet, ChatGPT or Claude reads that list in your signed-in account, lists customers with no email or phone and likely duplicates, and puts the cleaned list in a sheet.

Ask your agent: "List my Appointedd customers with a missing email or phone, and possible duplicates, and export the clean list to a sheet."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet that returns the problem customers as JSON, and call it monthly from n8n, Make or Zapier.

### Calendar and bookings

#### Can ChatGPT or Claude make bookings in Appointedd from my phone-call notes?

Yes. With Cotlet, ChatGPT or Claude takes the names, services and times from your notes, checks in your signed-in Appointedd calendar that each slot is free and prepares the bookings. Nothing is created until you say yes.

Ask your agent: "Here are names, services and times from my phone notes. Check the slots are free in Appointedd and list the bookings you would create."

#### Can ChatGPT or Claude show next week's multi-part bookings in Appointedd where a step overlaps another booking?

Yes. Appointedd supports multi-part bookings, such as colour then cut. With Cotlet, ChatGPT or Claude reads next week's calendar in your signed-in account and lists each step that overlaps another booking of the same staff member. It only reads.

Ask your agent: "Show next week's multi-part Appointedd bookings, such as colour then cut, where a step overlaps another booking of the same staff member."

As an API endpoint: Yes. Save the clash check as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to get the list by email.

#### Can ChatGPT or Claude compare my Appointedd staff hours with their Google Calendar blocks and list bookings inside blocked time?

Yes. Appointedd has its own timing rules for working hours. With Cotlet, ChatGPT or Claude reads each person's hours and bookings in Appointedd and their blocks in Google Calendar, signed in in the same Cloud Browser, and gives you a list of the days where a booking falls in a blocked time. It only reads.

Ask your agent: "Compare each Appointedd staff member's working hours with their Google Calendar blocks and list days where bookings fall inside a blocked time."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every Sunday from n8n, Make or Zapier to get the week's conflicts.

## Questions from Appointedd users

**Does Appointedd have an API?**

Yes. Appointedd has an open API: administrators create an API key (version 1) or an OAuth client (version 2) in the account settings, on a higher plan; the developer docs are at https://developers.appointedd.com/reference/getting-started (checked 28 Nov 2026). Cotlet.dev needs no key: it works in your own signed-in Appointedd account.

**How do I connect Appointedd to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Appointedd once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Appointedd API key.

**Is there a way to use Claude with Appointedd?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Appointedd account.

**Is there a Appointedd MCP server?**

Appointedd has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Appointedd account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Appointedd have an API or MCP server I can use for my business?**

Appointedd has no official MCP server. It has an open API that administrators set up themselves, with documentation at developers.appointedd.com (checked 28 Nov 2026). Cotlet.dev works in your Appointedd account in a browser, in ChatGPT and Claude, without writing code.

**Can ChatGPT or Claude make bookings in Appointedd?**

They can check availability and prepare bookings. Creating or changing a booking waits for your approval.

## Find it on

- [Appointedd on Cotlet.dev](https://cotlet.dev/integrations/mcp/appointedd?utm_source=github&utm_medium=readme&utm_campaign=appointedd&utm_content=find)
- [PyPI package appointedd-mcp](https://pypi.org/project/appointedd-mcp/)
- [Odel](https://odel.app/modules/cotlet/appointedd)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/appointedd/)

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
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [TimeTap MCP](https://github.com/cotlet-connect/timetap-mcp)
- [Tattoodo Books MCP](https://github.com/cotlet-connect/tattoodo-mcp)
- [Ovatu MCP](https://github.com/cotlet-connect/ovatu-mcp)
- [SalonUltimate MCP](https://github.com/cotlet-connect/salonultimate-mcp)
- [SalonIQ MCP](https://github.com/cotlet-connect/saloniq-mcp)
- [Noterro MCP](https://github.com/cotlet-connect/noterro-mcp)
- [SimpleSpa MCP](https://github.com/cotlet-connect/simplespa-mcp)
- [Reservio MCP](https://github.com/cotlet-connect/reservio-mcp)
- [Shortcuts Software MCP](https://github.com/cotlet-connect/shortcuts-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/appointedd?utm_source=github&utm_medium=readme&utm_campaign=appointedd

Start free: https://cotlet.dev/signup?app=appointedd&utm_source=github&utm_medium=readme&utm_campaign=appointedd
