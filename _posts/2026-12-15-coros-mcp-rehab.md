---
layout: post
title:  "Planning my hamstring rehab through the COROS MCP server"
date:   2026-12-15 12:35:00 +0000
last_modified_at: 2026-12-15 12:35:00 +0000
categories: running
excerpt: I'm 11 weeks into rehab after open surgery hamstring tenotomy. The COROS MCP server lets my agent read my training data and write structured sessions straight back onto my watch. Here's what it can and can't do.
---

# Motivation

On October 1st I had an open surgery hamstring tenotomy. Eleven weeks later I'm back to running - carefully. The plan lives in a mix of physio notes, my own head, and whatever the COROS app remembers. But COROS shipped an MCP server, so my coding agent can read my training data *and* write sessions back into my schedule, and they sync to the watch like anything else.

[![COROS MCP server connection screen](/images/Screenshot_20261214_203440_COROS.jpg)](/images/Screenshot_20261214_203440_COROS.jpg)

For the unfamiliar - MCP is the protocol that lets LLM agents call tools. In practice it means I sit in my editor, ask questions in plain English, and the agent pulls my activities, heart rate data, training load and recovery status, then builds next week's intervals and pushes them to my PACE 4. As I do or don't make progress - my agent can see that in the data and tune the plan to match.

# The setup URL mismatch

One gotcha before anything works. COROS hands you an endpoint URL when you connect the MCP server - and there is more than one. My account authorises against the EU endpoint, `https://mcpeu.coros.com/mcp`, but if your config points at a different COROS hostname the client refuses to register the server at all: URL mismatch, no tools, no error that tells you why. If your MCP client complains about mismatching URLs, check which region your COROS account actually serves before you blame the server.

# What it can do

**Reading is the strong half.** Activity history with per-lap detail - pace, HR, cadence, stride length, ground contact time, left/right power balance. Daily health: resting HR, HRV, stress, sleep, recovery percentage, training load ratio. Sport records by date range. I pulled everything back to May and rebuilt my pre-injury baseline in a few minutes: normal week ~200km of riding plus a 5k parkrun, tour weeks 700-900km.

The lap data is where it gets useful. My first post-surgery "run" was recorded as a 27-minute session averaging 6:58/km. The agent split it into laps and found the running bursts inside it were at half-marathon pace - 4:20/km, with max HR 161 and cadence spiking to 182. Two days later my distal hamstring (the knee end) flared up. Walking for seven weeks had never bothered it; uncontrolled surges did. The km averages never showed the spikes. Per-lap data did.

**Writing is the surprise.** Structured workouts with per-section targets - pace windows, HR ranges, power zones, distance or time blocks, interval groups with repeats. The watch then enforces them: it vibrates when I drift outside the pace window.

So Tuesday's session looks like this, built and scheduled through a couple of tool calls:

- 5 min walk warm-up
- 2 "governor" reps: 60s at 5:45-6:00/km (the watch alerts if I go faster)
- 8 reps: 60s at 5:15-5:30/km with 60s walk recovery
- 5 min walk cool-down

[![Scheduled session in the COROS app](/images/Screenshot_20261214_222632_COROS.jpg)](/images/Screenshot_20261214_222632_COROS.jpg)

Building that in the COROS app itself is a ball-ache. The workout builder is a phone-sized form with a nested section editor; getting ten intervals with per-rep pace windows in is 20+ taps. MCP hides all that. And editing later is the same zero friction.

# What it can't do

- **No creating strength sessions.** It can only create running, cycling and trail-running workouts. Workaround: build a strength session once in the app, save it to the workout library, and the MCP can then schedule that library workout onto any date. My Thursday sessions work this way - the agent copies the library template onto the calendar each week.
- **No FTP read.** Your cycling FTP lives in power zone settings and isn't exposed. (You can infer it from ride data - intensity factor is normalized power over FTP - but the tool can't just tell you.)
- **No deleting or moving scheduled workouts.** Create and edit, yes; reschedule needs the app.
- **Training load history is short** - about 30 days of daily load values, not the long history the app shows.
- Activity FIT file downloads have a daily limit, and the activity list tool itself is a bit hidden - I get sessions through the sport records query by date range.

# A small gotcha worth knowing

The app shows me a VO2max of 44. The MCP's fitness assessment tool reports 49. Both are correct: the app displays the VO2max from your dominant sport (mine's cycling, since I currently ride far more than I run), while the MCP tool returns the running assessment. If the two disagree, that's usually why.

# The price of admission

This is free to all COROS users - you just connect your existing COROS account. Compare and contrast with Strava, whose MCP server exists but sits behind the subscriber paywall. If you're already in the COROS ecosystem there's genuinely no reason not to wire it up.

# The verdict

An agent with read access to your training data and write access to your watch is a good division of labour. I know my plan; the agent handles the tedious UI, the data pulls, and the per-rep forensics. The interesting part is the feedback loop: every session now has a known dose (structured reps with pace windows) and a measurable reaction (next-day resting HR, recovery status, and pain scores I report). That dose-response table is what turns rehab from vibes into engineering.

Next stop: 3x8km a week with strength and cycling on top. The hamstring gets a vote.
