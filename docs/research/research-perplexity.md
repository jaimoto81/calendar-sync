This product is technically feasible and there is a clear pain in Asana-centric teams around “invisible holidays,” but for Linear the native Google Calendar status integration already covers a big chunk of the basic OOO use case, so the viable wedge is: **Google Calendar → Asana PTO/holiday overlays + lightweight capacity insight, bottom‑up via per‑user OAuth, with HR systems as a later/top‑down add‑on.** [forum.asana](https://forum.asana.com/t/tracking-pto-in-asana/86062)

Below is a structured breakdown aligned to your requested outputs.

***

## Gap analysis

### Asana today

- Asana’s native Google Calendar integration is primarily *task‑centric*: it syncs project tasks or “My Tasks” to Google Calendar and lets users attach GCal events as widgets on tasks. It is explicitly about keeping deadlines and meeting events visible in one place, not about reflecting people’s leave back into Asana. [asana](https://asana.com/apps/google-calendar)
- The Asana Community has repeated feature requests for PTO visibility and for “Google Calendar → Asana” PTO sync; one example is a thread where a manager asks for a global PTO calendar fed from Google Calendar so they avoid assigning work on days people are off, noting that most content covers only the Asana→GCal direction. That’s almost exactly your “invisible holidays” problem statement. [forum.asana](https://forum.asana.com/t/tracking-pto-in-asana/86062)
- Third‑party tools exist, but they are workflow‑oriented, not “capacity intelligence”: Flowsana can check a task’s due date against public holidays or a user’s PTO/OOO tasks in Asana and then auto‑shift due dates or add comments. That still requires: [forum.asana](https://forum.asana.com/t/managing-holidays-and-time-off-with-flowsana/1057139)
  - Maintaining Asana projects that manually list country holidays and PTO per person.  
  - Complex multi‑region setups (in that thread, the suggested pattern for multi‑territory companies is separate holiday projects per region plus a “Region” field and multi‑homing). [forum.asana](https://forum.asana.com/t/managing-holidays-and-time-off-with-flowsana/1057139)
  There is no automatic ingestion of HR calendars or external PTO systems.

**Gap for Asana:** No straightforward way to pull leave data from Google Calendar or HR systems into Asana’s own timelines or workload views; existing hacks require manual projects and rules, and are not typed (vacation vs sick) nor capacity‑aware. [forum.asana](https://forum.asana.com/t/managing-holidays-and-time-off-with-flowsana/1057139)

### Linear today

- Linear has a *first‑party* Google Calendar integration whose explicit positioning is “Connect your calendar to automate your status.” Once a user connects Google Calendar under “My Account → Connected Accounts,” Linear will detect out‑of‑office events and automatically update their Linear status when those events are upcoming or active. This already solves “are they out at all?” for GCal users. [linear](https://linear.app/integrations/google-calendar)
- Tools like Morgen connect Google Calendar and Linear to show your meeting load next to Linear issues, convert issues into time‑blocks, and keep due dates and blocks in sync. The focus is personal scheduling and deep‑work protection, not manager‑level capacity accounting or PTO typing. [morgen](https://www.morgen.so/google-calendar-linear-integration)

**Gap for Linear:** The generic OOO‑from‑GCal problem is already largely solved; the remaining gap is multi‑source, typed absences and capacity analytics (velocity loss, multi‑team capacity drift) rather than raw availability. [morgen](https://www.morgen.so/google-calendar-linear-integration)

### Cross‑tool / general market

- There is a mature ecosystem of dedicated leave‑management tools (e.g., Vacation Tracker) that integrate with Google Workspace and push PTO into Google Calendar and other channels; they market themselves on “real‑time visibility” and management of distributed teams across locations. But they generally do *not* write back into Asana/Linear timelines or stories. [youtube](https://www.youtube.com/watch?v=XegwOxivJsg)
- Teams complain in other ecosystems about the same “PTO is invisible” problem: a Reddit Slack thread describes people on PTO still being pinged, and discuss solutions that derive Slack status or DND state from Google Calendar PTO events, with the caveat that each user must authorize the integration. That mirrors the bottom‑up OAuth model you’re targeting. [reddit](https://www.reddit.com/r/Slack/comments/6u30i3/google_calendar_and_holidays_integration/)

**Overall gap:**  
- Asana: high, clear, and persistent; native + 3P tools don’t directly solve GCal/HR→Asana PTO overlays with typed reasons.  
- Linear: low‑to‑medium for raw availability (native does OOO from GCal), higher for multi‑source, typed PTO and capacity metrics.  
- Market: no obvious micro‑SaaS specializing in *capacity intelligence* between personal calendars/HR and Asana/Linear; current tools either manage leave in their own silo or only sync tasks/events.

***

## Technical risk assessment

### Bottom‑up OAuth feasibility

**Google Calendar**

- Google Calendar exposes fine‑grained OAuth scopes, including `https://www.googleapis.com/auth/calendar.freebusy` and `https://www.googleapis.com/auth/calendar.events.freebusy`, which allow an app to “see the availability on Google calendars” without full read access to event contents. [developers.google](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query)
- Official guidance emphasizes using the narrowest scopes possible and notes that when an app is installed, *the user* is prompted to consent to those scopes; there is no requirement that a Workspace admin consent on behalf of everyone unless you are using a service account with domain‑wide delegation. [stackoverflow](https://stackoverflow.com/questions/74498702/google-calendar-api-how-to-add-freebusy-permission-to-users-calendar)
- Community discussions around free/busy confirm two distinct patterns:  
  - Service accounts + domain‑wide delegation (admin‑driven, used for org‑wide tools). [stackoverflow](https://stackoverflow.com/questions/74498702/google-calendar-api-how-to-add-freebusy-permission-to-users-calendar)
  - Regular OAuth 2.0 where each user individually authorizes limited scopes such as `calendar.freebusy` and `calendar.calendarlist.readonly` for your app via the consent screen. [googlecloudcommunity](https://www.googlecloudcommunity.com/gc/Workspace-Q-A/Scope-issue-Calendar-API/m-p/537751)

**Implication:** Your bottom‑up model is very viable with Google Calendar: each engineer can authorize only free/busy and calendar list scopes, preserving event privacy while exposing enough information to compute “out all day” plus leave type if you rely on event metadata such as calendar name or specific labels. [developers.google](https://developers.google.com/workspace/calendar/api/auth)

**BambooHR**

- BambooHR’s traditional API uses API keys tied to a BambooHR user; the official “Getting started” and partner docs show authentication as HTTP basic auth with an API key, not OAuth. [pipedream](https://pipedream.com/apps/bamboohr/integrations/azure-devops-microsoft-entra-id-oauth)
- A setup guide for TimeZest’s BambooHR integration explicitly states that “You will need to be an administrator in your BambooHR instance” to create an Access Level and a non‑employee user that will hold the API key; this user is then granted view‑only access to Time Off categories for all employees. [help.timezest](https://help.timezest.com/en/articles/9134504-step-1-creating-an-api-user-to-access-bamboohr)
- A more recent technical guide describes BambooHR adding OIDC for authentication, with an authorization endpoint at `https://[company].bamboohr.com/oidc/authorize`, but also notes that OIDC scopes are for authentication only, and “for full API operations, you still need API keys”; it calls OAuth “in limited rollout” and suggests a hybrid approach. [apideck](https://www.apideck.com/blog/how-to-get-your-bamboo-hr-api-keys)

**Implication:** For BambooHR, there is no clean “each engineer self‑connects their PTO” path today. You need at least one admin‑created API key user (or managed OIDC client) with org‑wide read access to time‑off data. That puts BambooHR squarely behind the Admin Wall and makes it unsuitable for a pure bottom‑up V0. [bindbee](https://www.bindbee.dev/blog/bamboohr-api)

**Grafana / PagerDuty**

- With the current information set, there is no direct documentation here about per‑user OAuth flows specifically targeting on‑call or schedule data, so they should be treated as a second‑wave integration pending deeper API review.  
- Practically, both ecosystems tend to use API tokens and/or SSO tied to org accounts, which frequently requires admin blessing in enterprise environments; expect similar Admin Wall characteristics to BambooHR rather than Google Calendar.

### Asana / Linear API surface for status & blockers

**User status**

- Asana clearly exposes an “Out of Office” status to users in the UI (multiple tutorials walk through setting dates and messages via profile settings), but these materials only discuss manual toggling via the web app. There is no mention in user‑facing documentation or these tutorials of API‑driven status updates, which is a strong signal there is no documented public endpoint for this. [youtube](https://www.youtube.com/watch?v=WEt6zkTdb8E)
- Linear’s own Google Calendar integration uses a private channel to update your Linear status based on OOO events once connected under “My Account → Connected Accounts,” again with no public API reference; status automation is described as a first‑party feature: “connect your calendar to automate your status.” [linear](https://linear.app/integrations/google-calendar)

Taken together, it is risky to assume you can programmatically drive Asana or Linear *native* status icons/messages as a third‑party. A safer pattern is:

- Represent availability as “ghost tasks / issues” or blocks on timelines/boards with a standard naming convention and custom fields for type (Sick, PTO, Public Holiday, On‑call, etc.).  
- Let your service own those artifacts via the normal tasks/issues APIs, which are stable and well‑documented, and render capacity in Asana’s Timeline / Workload and Linear’s roadmap/board views.

**Timeline blockers / ghost tasks**

- Flowsana demonstrates that Asana can be used to model PTO and holidays as regular tasks (in dedicated projects, multi‑homed into other projects) and that rules can then move due dates if they fall inside those blocks. This validates the “PTO as first‑class tasks” approach and suggests your engine can safely create and manage non‑billable OOO tasks acting as blockers without fighting the platform. [forum.asana](https://forum.asana.com/t/managing-holidays-and-time-off-with-flowsana/1057139)
- On the Linear side, Morgen’s ability to turn issues into calendar events and keep them in sync indicates that mapping between time blocks and issues is conceptually and technically accepted; your integration can mirror this pattern in reverse (calendar → blockers/issues) for capacity. [morgen](https://www.morgen.so/google-calendar-linear-integration)

**API stability & polling**

- The Calendars free/busy endpoint is stable and documented as a POST to `calendar/v3/freeBusy` with the scopes noted above. A sensible design is to poll per user at a coarse grain (e.g., once every few hours) and pre‑aggregate “full day off” ranges rather than high‑frequency polling; this keeps you comfortably below typical API quotas without needing domain‑wide delegation. [developers.google](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query)
- Asana/Linear APIs have long‑standing public usage for task/issue CRUD; while exact limits are not in the snippets above, the volume required to maintain a handful of PTO blockers per user is negligible relative to typical rate limits. With conservative polling and batch updates, API stability risk is low.

### Admin Wall risk summary

- **Low** for Google Calendar in a bottom‑up model, using narrow free/busy scopes and standard OAuth.  
- **High** for BambooHR and likely other HRIS: you will need admin‑provisioned credentials, which pushes those integrations into a higher‑touch, top‑down sales motion.  
- **Medium** for Asana/Linear themselves: most orgs allow users to authorize apps with standard OAuth scopes, but some enterprises restrict third‑party apps; there is no technical blocker, but you face normal security‑review friction.

***

## Competitive / substitute landscape (top 3 + Zapier alternative)

### 1. Flowsana (Asana automation add‑on)

- **What it does:** Automates Asana workflows using rules: one showcased pattern is checking a task’s due date against public holidays or whether a user is on PTO/OOO and then commenting or shifting due dates automatically. [forum.asana](https://forum.asana.com/t/managing-holidays-and-time-off-with-flowsana/1057139)
- **Strengths:** Deep Asana integration; can auto‑move dates around PTO/holidays; community visibility via Asana’s own forum. [forum.asana](https://forum.asana.com/t/managing-holidays-and-time-off-with-flowsana/1057139)
- **Limitations vs your concept:**  
  - No automatic ingestion from external calendars/HR; holidays and PTO must be modeled as tasks inside Asana (holiday projects, time‑off projects). [forum.asana](https://forum.asana.com/t/managing-holidays-and-time-off-with-flowsana/1057139)
  - No concept of leave types feeding velocity/capacity analytics; it’s purely workflow automation.

### 2. Linear’s native Google Calendar integration

- **What it does:** A built‑in integration that “allows you to connect your calendar and automate your status,” detecting out‑of‑office events and updating your Linear status when they are upcoming or active. [linear](https://linear.app/integrations/google-calendar)
- **Strengths:** Zero‑friction (first‑party); solves the basic “are they OOO according to their Google Calendar?” question within Linear. [linear](https://linear.app/integrations/google-calendar)
- **Limitations vs your concept:**  
  - Only supports Google Calendar; no HRIS, on‑call, or other sources. [linear](https://linear.app/integrations/google-calendar)
  - No typed absences (vacation vs sick vs training) or downstream capacity/velocity surfacing.  
  - Manager‑level analytics (capacity drift, forecasted velocity loss by sprint) are out of scope; it’s a presence/status feature.

### 3. Morgen (calendar + Linear)

- **What it does:** Connects Google Calendar and Linear to “transform Linear issues into schedulable calendar events,” protect deep work time from meetings, and show meeting load alongside Linear issues. [morgen](https://www.morgen.so/google-calendar-linear-integration)
- **Strengths:** Strong for individual developers managing time; syncs due date changes both ways and finds available time slots. [morgen](https://www.morgen.so/google-calendar-linear-integration)
- **Limitations vs your concept:**  
  - Focuses on scheduling work, not on leave/PTO modeling.  
  - No notion of aggregated team capacity or typed time‑off categories; insight is at individual level.

### Zapier (DIY alternative) and cost

- Zapier now positions its main offerings around AI‑powered workflows and “Team” plans that start from about $69/month for 25 users, with shared Zaps, folders, and app connections. This roughly equates to <$3/user/month for generic automation capabilities, plus task quotas. [zapier](https://zapier.com/pricing)
- In principle, a team could:  
  - Use Zapier to watch Google Calendar events with specific titles (“PTO”, “Sick”) and create/update corresponding Asana tasks or Linear issues.  
  - Maintain their own scripts to compute rough capacity from those tasks.
- However, this approach is:  
  - Brittle (depends on event naming conventions and ad‑hoc zaps).  
  - Missing typed, cross‑source modeling and capacity UI.  
  - Likely more effort than your micro‑SaaS for non‑technical managers, despite being cheaper as a generic automation platform.

### Other relevant products (not counted as primary 3)

- **Vacation Tracker:** A leave‑management SaaS that integrates deeply with Google Workspace and can sync PTO to Google Calendar; its tutorial shows granting Google permissions and then seeing PTO events appear in GCal. This proves demand, but it stops at calendars; there’s no direct Asana/Linear overlay. [youtube](https://www.youtube.com/watch?v=XegwOxivJsg)
- **Everhour:** Time‑tracking and reporting tool that also offers scheduling and time‑off, priced at $10/user/month on the Team plan (or $8.5/user/month annually) with a minimum of five users; the Free plan supports up to 5 users but does *not* include native integrations. It’s a broader solution (time tracking, budgeting, invoicing) rather than a lightweight capacity‑intel add‑on to Asana/Linear. [support.everhour](https://support.everhour.com/article/383-everhour-pricing-plans)
- **Everhour Trello Power‑Up:** A distinct product line that prices at a flat $10/month for unlimited users within a Trello workspace, explicitly “no per‑user fees,” which is an interesting precedent for flat‑rate micro‑integrations. [everhour](https://everhour.com/trello-powerup/pricing)

***

## Where current tools fail (core gaps your product can own)

1. **Typed, source‑agnostic absences → capacity:**  
   - No existing app cleanly maps *typed* absences from multiple sources (personal calendars, HR, on‑call rotations) into Asana/Linear capacity views; available tools either live inside Asana and require manual task modeling (Flowsana) or only look at GCal and adjust status (Linear, Slack scripts). [reddit](https://www.reddit.com/r/Slack/comments/6u30i3/google_calendar_and_holidays_integration/)

2. **Asana PTO overlays via bottom‑up auth:**  
   - Asana users explicitly ask for GCal PTO → Asana visibility and acknowledge current Asana integrations are task/date‑focused one‑way syncs. There is no simple, per‑user‑authorized service that draws PTO blocks over their Asana timelines and workload graphs. [asana](https://asana.com/apps/google-calendar)

3. **Manager‑facing capacity intelligence (not just syncing):**  
   - Existing integrations are connectivity or automation primitives (Unito, Zapier) or all‑in‑one tools (Everhour, Vacation Tracker), but none turn absences into actionable metrics like *“we just lost 22% of backend capacity next sprint due to overlapping PTO and on‑call commitments.”* [zapier](https://zapier.com/pricing)

4. **Distributed, multi‑region holiday handling without manual projects:**  
   - Asana users handling multi‑territory holidays have to build region‑specific holiday projects and multi‑home people/tasks, which is error‑prone and high maintenance. Aggregating public holiday calendars by country and mapping them to Asana/Linear members automatically is an obvious value‑add. [forum.asana](https://forum.asana.com/t/managing-holidays-and-time-off-with-flowsana/1057139)

***

## Pricing & monetization benchmarking

### Benchmarks from adjacent tools

- **Everhour (full time‑tracking + PTO etc.):**  
  - Team plan at $10/user/month (monthly) or $8.5/user/month (yearly) with a 5‑user minimum (so practical floor of $50/month). [support.everhour](https://support.everhour.com/article/383-everhour-pricing-plans)
  - Free plan for up to 5 users but *without native integrations* and with limited reporting. [support.everhour](https://support.everhour.com/article/383-everhour-pricing-plans)
- **Everhour Trello Power‑Up (micro‑integration):**  
  - Single plan at $10/month flat for unlimited users within one Trello workspace, marketed explicitly as “one price, no per‑user fees.” [everhour](https://everhour.com/trello-powerup/pricing)
- **Zapier Team:**  
  - Starts around $69/month including up to 25 users, shared zaps, etc. Ton of flexibility, but the team must build their own capacity logic on top. [zapier](https://zapier.com/pricing)

From this you can infer:

- Fully‑featured, horizontal productivity platforms with strong PM integrations can command $8–$12/user/month, often with minimums. [support.everhour](https://support.everhour.com/article/383-everhour-pricing-plans)
- Single‑function micro‑integrations are viable at *flat workspace prices* in the $10–$30/month range for small teams. [everhour](https://everhour.com/trello-powerup/pricing)
- Generic automation platforms may be cheaper on a per‑seat basis but require substantial implementation work and do not provide domain‑specific UX. [zapier](https://zapier.com/pricing)

### Recommended V0 pricing structure

Given your product is *narrower* than Everhour but delivers high leverage for sprint planning, a hybrid of “micro‑SaaS flat pricing” plus value‑tiers fits well:

**1. Free tier (adoption wedge)**

- Target: small squads, trial usage inside larger orgs.  
- Limits (roughly mirroring Everhour’s free plan and Trello Power‑Up patterns):  
  - Up to 5 users in one workspace/team. [support.everhour](https://support.everhour.com/article/383-everhour-pricing-plans)
  - Google Calendar only (no HR integrations).  
  - Asana *or* Linear, not both.  
  - Features: Full‑day PTO/holiday blockers automatically created as ghost tasks/issues, basic “who’s out when” view per week/sprint.  
- Rationale: Lets an EM or tech lead experiment without budget approval; creates internal champions and data you can use in conversion messaging.

**2. Pro tier (primary revenue)**

- Pricing model: **per active user, with a minimum team price.**  
  - Example: $4/user/month with a 5‑user minimum ($20/month floor), which positions you competitively vs $8.5–$10/user/month for full time‑tracking stacks. [support.everhour](https://support.everhour.com/article/383-everhour-pricing-plans)
- Entitlements:  
  - Both Asana and Linear connections per user.  
  - Typed absence classification (Vacation, Sick, Training, On‑call) from calendar naming rules and/or simple per‑user mappings.  
  - Multi‑region public holiday ingestion (auto‑pull by country and assign members to regions).  
  - Simple capacity charts per sprint/iteration: planned vs available story‑points/hours, and “velocity loss” attribution to leave types.  
- Rationale: For an engineer costing thousands per month, a $4/month uplift is trivial if it prevents even one badly planned sprint, but still feels like a lightweight, “expense‑report‑safe” SaaS compared to heavyweights.

**3. Insights / Enterprise tier (future)**

- Model: Either  
  - $2–$3/user/month add‑on on top of Pro for org‑wide capacity analytics, or  
  - Flat $99–$199/month per workspace for advanced insights & HR integrations.  
- Advanced features:  
  - BambooHR and other HRIS integrations (admin‑required setup). [help.timezest](https://help.timezest.com/en/articles/9134504-step-1-creating-an-api-user-to-access-bamboohr)
  - Org‑level dashboards (capacity drift over quarters, cross‑team dependency risk).  
  - SSO, audit logs, custom data‑retention policies.  
- Rationale: This is where you monetize the Admin Wall work and security reviews; clearly separate it from the bottom‑up Pro tier.

At the **team/project** level, $10–$20/month per team is entirely reasonable for “automated timeline accuracy,” given the precedent of the $10/month Trello Power‑Up flat plan and Zapier’s far higher organization‑level minimums. That translates to roughly $2–$4/user/month for typical team sizes, which aligns well with perceived value. [everhour](https://everhour.com/trello-powerup/pricing)

***

## Go‑to‑market wedge (for a fast solo‑dev V0)

Given all the above, the most compelling wedge that:

- Avoids the Admin Wall,  
- Hits a real, demonstrated pain, and  
- Is not already mostly solved by first‑party features,

is:

### “Google Calendar → Asana PTO overlays with capacity impact, no admin required.”

Concretely:

- Bottom‑up: Each engineer connects their Google Calendar using narrow free/busy + calendarlist scopes; no Workspace admin needed. [developers.google](https://developers.google.com/workspace/calendar/api/auth)
- V0 scope:  
  - Detect all‑day and multi‑day OOO events from designated calendars (e.g., “PTO”, “Vacation”, “Sick”) using heuristics.  
  - Create/update ghost tasks in a dedicated Asana project per person (or per team), multi‑homed into the work projects, so they appear on Timeline and Workload as non‑billable blockers. [forum.asana](https://forum.asana.com/t/tracking-pto-in-asana/86062)
  - Provide a simple capacity bar for the next N sprints/iterations: “Backend team capacity next sprint: 73% (–2 people on PTO, –1 on training).”
- Messaging:  
  - “Stop planning sprints over your team’s vacations.”  
  - “Make PTO and public holidays visible in Asana timelines, automatically.”  
- Differentiation vs existing tools:  
  - Flowsana users still have to model PTO and holidays manually in Asana projects, and it doesn’t compute velocity loss; your service automates the ingestion and surfaces quantitative capacity impact. [forum.asana](https://forum.asana.com/t/managing-holidays-and-time-off-with-flowsana/1057139)
  - Asana’s own calendar integration only pushes tasks to GCal and lets you link events, not pull availability back in. [asana](https://asana.com/apps/google-calendar)
  - Linear already covers GCal→status; your Asana‑first wedge avoids competing head‑on with a native Linear feature in V0. [linear](https://linear.app/integrations/google-calendar)

Once that wedge has traction, you can iteratively:

1. Add Linear as a second surface, focusing on typed OOO blocks and capacity dashboards rather than status (to avoid direct sherlocking by their existing integration). [morgen](https://www.morgen.so/google-calendar-linear-integration)
2. Introduce optional HRIS connectors (BambooHR first) as admin‑enabled upgrades, clearly positioned as premium Insights/Enterprise features to justify the added integration overhead. [apideck](https://www.apideck.com/blog/how-to-get-your-bamboo-hr-api-keys)

***

## Summary of feasibility and risk

- **Feasibility:** High for a GCal↔Asana V0 using per‑user OAuth and ghost tasks/timeline blockers. APIs and scopes needed are mature and well‑documented, and you can stay safely below rate limits with coarse‑grain polling and aggregation. [developers.google](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query)
- **Admin Wall risk:** Very low for personal calendars; high for HRIS like BambooHR (treat as post‑MVP enterprise upsell). [bindbee](https://www.bindbee.dev/blog/bamboohr-api)
- **Sherlocking risk:**  
  - Asana: moderate – they already ship OOO status and richer GCal integrations, but the sustained forum demand for PTO visibility suggests it’s not currently a priority. [youtube](https://www.youtube.com/watch?v=IyFWEbAuOnc)
  - Linear: higher – they already do calendar‑driven status; differentiate on cross‑source, typed capacity analytics instead of raw availability. [morgen](https://www.morgen.so/google-calendar-linear-integration)
- **Economics:** A micro‑SaaS at ~$4/user/month (with a small‑team minimum) and a free tier up to 5 users fits well between $10/user/month time‑tracking suites and generic automation platforms, and is very defensible if you nail the “velocity loss & capacity drift” UX. [zapier](https://zapier.com/pricing)

If you want, the next step can be sketching the exact data model (per‑user calendars, leave types, ghost‑task schemas) and a concrete polling/update architecture that minimizes rate‑limit and consistency issues.