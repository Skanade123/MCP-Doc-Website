
T H E S U S


THESUS MCP & SIMBA COMPANION
Feature & Technical Specifications Document
An Enterprise-Grade Local-First AI Desktop Companion Platform, Combining a Model Context Protocol (MCP) Automation Hub with an Interactive Animated Desktop Presence

Prepared for Technical Documentation & Showcase Publication

Team: T H E S U S
Team Leader — Shounak Kanade
Members: Vaibhav · Pranamya · Tejswini · Snehal · Harshada · Pratik

Document Version 1.0  ·  July 2026


# Table of Contents


1.  Executive Summary & Overview	3
2.  System Architecture & Data Flows	4
2.1  Component Topology	4
2.2  Primary Sequence Flow — Tool Invocation	5
3.  Detailed Feature Breakdown	7
3.1  Interactive Desktop Mascot — Simba Engine	7
3.2  Gmail Live Tracking Daemon	9
3.3  Android SMS Gateway	11
3.4  Client Website Intelligence (RAG)	13
3.5  Teams Meeting MOM Exporter	15
4.  API & Protocol Specifications	17
5.  Security & Compliance	19
6.  Appendix A — Technology Stack Summary	21
7.  Costing & Value Proposition	22
8.  Key Takeaways	25


# 1. Executive Summary & Overview

THESUS MCP & Simba Companion is an enterprise-grade, local-first desktop automation platform that unifies background business-process automation with an approachable, animated on-screen presence. The platform is built around two cooperating subsystems: the THESUS MCP Server, an Express-based Model Context Protocol (MCP) hub exposing curated JSON-RPC tools over port 3001, and Simba, an HTML5 Canvas-driven animated lion companion that lives on the user's desktop and provides ambient feedback, wellness nudges, and visual confirmation of automation events.
The THESUS MCP Server acts as the single orchestration point for every automated capability in the platform. Rather than embedding business logic directly inside the Electron renderer, all data-producing operations — e-mail tracking, SMS dispatch, website intelligence gathering, and meeting-minutes generation — are exposed as discrete, independently invokable MCP tools. This mirrors the same architectural discipline used by production-grade hosted MCP servers: tools are curated, scoped, and auditable, and the client (Simba / the Electron renderer) can never perform an action that has not been explicitly registered on the server.

At a glance, the platform combines four automation pillars with one presence layer:
Gmail Live Tracking Daemon — a persistent Python IMAP process that watches the inbox in near real-time and classifies incoming mail using tracking-oriented regular expressions.
Android SMS Gateway — a local-network REST bridge that turns qualifying "urgent"-flagged events into SMS notifications delivered through a companion Android device.
Client Website Intelligence — an on-demand scraper and Retrieval-Augmented Generation (RAG) pipeline that evaluates a client's public web presence for Salesforce Cloud fit and Agentforce opportunity signals.
Teams Meeting MOM Exporter — a Microsoft Graph-integrated pipeline that retrieves meeting transcripts, restructures them with Gemini into a defined JSON schema, and renders a native Word document to the user's local Downloads folder.
Simba — the visual and emotional layer of the platform: a canvas-rendered lion mascot with a finite-state animation engine that reacts to MCP tool events and delivers unobtrusive, locally-computed wellness reminders.

This document specifies the architecture, feature behavior, protocol surface, and security posture of the platform in enough technical depth to serve as the authoritative reference for engineering, QA, and prospective technical reviewers.


# 2. System Architecture & Data Flows


## 2.1 Component Topology

The platform runs as a single Electron application composed of a privileged Main Process and a sandboxed Renderer Process, communicating exclusively through Electron's IPC bridge (contextBridge / ipcRenderer / ipcMain). The Renderer Process hosts the Simba Canvas UI and never has direct access to Node.js APIs, network sockets, or the filesystem — all such operations are proxied through a narrow preload API surface.
The Main Process is responsible for window lifecycle management (always-on-top, transparent, click-through toggling for Simba), spawning and supervising the THESUS MCP Server as a local Express application bound to 127.0.0.1:3001, and forking the persistent Python background daemon used for Gmail tracking. Every business capability the platform exposes is reachable only through the MCP Server's JSON-RPC endpoint, keeping a single, auditable choke point for all outbound and privileged operations.


## 2.2 Primary Sequence Flow — Tool Invocation

The sequence below illustrates the canonical request lifecycle for an MCP tool call — in this case check_tracked_emails — from the moment Simba's UI triggers a check through to the animated reaction once results are returned.


## 2.3 Transport & Messaging Summary


This topology intentionally mirrors the layered trust model used by production Salesforce-hosted MCP servers: the client (Simba) is never granted broader access than the specific tool it invokes, every tool runs under an explicit, admin-curated definition, and the server — not the animated companion — owns every credential, socket, and file write.


# 3. Detailed Feature Breakdown

This section documents each of the five core capabilities exposed by the THESUS platform. Each feature is described in terms of its runtime behavior, technical implementation, data flow, and the configuration surface an administrator or developer can tune.

## 3.1 Interactive Desktop Mascot — Simba Engine

Simba is the platform's visual identity: a fully animated lion character rendered on an HTML5 <canvas> element hosted inside a transparent, always-on-top, click-through-toggleable Electron BrowserWindow. Simba walks along screen edges, reacts to MCP tool events, and delivers ambient wellness reminders — all without requiring the user's direct attention.

### Canvas Render Loop

Simba's animation is driven by a requestAnimationFrame (rAF) loop rather than setInterval, ensuring frame pacing is synchronized to the display's refresh rate and automatically throttled when the window is backgrounded. Each tick performs four steps: (1) compute elapsed delta-time, (2) advance the current sprite animation frame index, (3) update position/physics (walk velocity, gravity for jump-style states, edge collision against the active display's work-area bounds), and (4) clear and redraw the canvas region.

### Sprite State Machine

Simba's behavior is modeled as a finite-state machine. Each state owns a dedicated sprite-sheet strip, a playback speed, and a set of valid transitions. External events — MCP tool completions, IPC messages from the main process, or internal wellness timers — enqueue state-transition requests that are resolved on the next animation tick to avoid interrupting an in-progress animation mid-frame.


### Local Wellness Reminders

Independently of MCP activity, Simba runs a lightweight local timer bank that periodically transitions into an attention-getting state (wave or excited) paired with a small tooltip toast — for example, a hydration nudge, a posture check, or a suggestion to take a short break. These reminders are computed entirely inside the renderer using local wall-clock timers and configurable interval settings stored in the app's local preferences store; no network call or MCP tool invocation is involved.


### HSL Design System

All chrome surrounding Simba — tooltip toasts, the settings panel, and the tray menu — is themed using an HSL-based CSS custom-property design system rather than fixed hex values. Base hue, saturation, and lightness tokens are defined once at the root and every surface, border, and accent color is derived from them, which allows the entire companion UI to support light/dark themes and accent-color customization by adjusting a small number of root variables.


## 3.2 Gmail Live Tracking Daemon

The Gmail Live Tracking Daemon is a persistent Python background process, forked and supervised by the Electron main process, that maintains a continuous view of the user's inbox and surfaces mail matching tracking-relevant patterns (shipment confirmations, order numbers, delivery updates, and similar transactional content) to the THESUS MCP Server.

### Persistent IMAP Session Design


On startup, the daemon opens a single imaplib.IMAP4_SSL connection to imap.gmail.com, authenticates using an application-scoped credential (see Section 5, Security & Compliance), and enters an infinite polling loop. Each iteration re-selects the INBOX folder, which both refreshes Gmail's view of the mailbox and confirms the session is still alive, then performs a bounded SEARCH for messages newer than the last processed timestamp.

### Tracking Regex

Incoming subject lines and message snippets are evaluated against a compiled pattern set tuned to detect shipment and order-tracking language (carrier names, tracking-number formats, and status keywords), alongside a secondary urgency pattern used downstream by the SMS Gateway (see Section 3.3).

### Processed Email Cache

To guarantee idempotent notifications and avoid re-processing the same message across daemon restarts, every handled message UID is written to a local, on-disk cache (a JSON file keyed by mailbox UID, with periodic compaction). The cache is loaded on daemon start and consulted before any message is dispatched to the MCP Server, preventing duplicate Simba reactions or duplicate SMS notifications for the same e-mail.


## 3.3 Android SMS Gateway

The Android SMS Gateway extends urgent, tracking-relevant notifications beyond the desktop by forwarding them to a companion Android device running a local REST-based SMS-sending service on the same local network. This gives the platform an out-of-band notification channel for events flagged as time-sensitive.

### Trigger Criteria

A message becomes eligible for SMS forwarding only when it has already passed the Gmail daemon's tracking classification and additionally matches the urgency pattern (keywords such as urgent, asap, immediately, or time-sensitive) in either the subject line or the leading snippet of the message body. This two-stage filter keeps SMS volume low and reserved for genuinely time-critical events.
Stage 1 — Tracking match: message matches TRACKING_PATTERN (see Section 3.2).
Stage 2 — Urgency match: message additionally matches URGENCY_PATTERN.
Stage 3 — Dedup check: UID has not already triggered an SMS in the processed cache.


### Basic Auth Payload & REST Dispatch

Once a message clears all three stages, the MCP Server's SMS module issues a REST call to the Android device's local SMS-gateway endpoint, authenticated with HTTP Basic Auth using a device-local username and password pair configured during pairing. The payload is a compact JSON object containing the destination number and a truncated, human-readable message body.
The dispatch itself is performed by a small REST client module inside the MCP Server (built on a standard HTTP client such as axios or node-fetch) that wraps the call with a bounded timeout and a single retry on network failure, logging the outcome to the local audit log regardless of success or failure.

### Local Network Forwarding Logic

Because the Android device and the desktop application must reside on the same LAN, the gateway supports two device-discovery modes: a statically configured IP address (default, simplest to operate) or mDNS/Bonjour discovery for environments where DHCP leases change frequently. If the configured or discovered endpoint is unreachable, the dispatch is queued locally and retried on the next tracking cycle rather than being silently dropped.


## 3.4 Client Website Intelligence

The Client Website Intelligence feature lets a user hand the platform a prospective or existing client's public website and receive back a structured assessment of Salesforce Cloud fit and potential Agentforce use cases, grounded in the client's own published content via Retrieval-Augmented Generation (RAG).

### Scraping Mechanism

On invocation, the MCP Server's website module performs a bounded crawl of the supplied domain — retrieving the homepage plus a small set of linked pages that match business-relevant patterns (about, products, services, industries, careers, and press/news paths) — and extracts clean text content while discarding navigation chrome, scripts, and boilerplate. Pages are fetched with a polite crawl delay and a capped page budget to avoid placing load on the target site.

### Salesforce Cloud Fit & Agentforce Opportunity Signals

Extracted content is scanned for domain signals that correlate with specific Salesforce Cloud products, and each signal is surfaced back to the requesting user as a scored suggestion rather than a hard classification.


### Vector Database Storage for RAG


Cleaned page content is chunked (target ~500 tokens per chunk with slight overlap), embedded using the Gemini embedding endpoint, and upserted into a local/embedded vector store keyed by client domain and page path. At query time, the tool embeds the analysis request, retrieves the top-K most similar chunks from the vector store, and passes them as grounding context to the Gemini generation call that produces the final Cloud-fit and Agentforce recommendations.


## 3.5 Teams Meeting MOM Exporter

The Teams Meeting MOM (Minutes of Meeting) Exporter converts a recorded and transcribed Microsoft Teams meeting into a polished, structured Word document — automatically generated and saved locally — without requiring the user to manually copy, format, or summarize meeting content.

### MS Graph Transcript Retrieval

The exporter authenticates against Microsoft Graph using delegated OAuth 2.0 permissions scoped to OnlineMeetings.Read and CallRecords.Read.All (as applicable to the tenant's admin consent policy). Given a meeting identifier, the MCP tool lists available meeting transcripts via the Graph /me/onlineMeetings/{id}/transcripts endpoint and downloads the selected transcript content in VTT format for parsing.

### Structured LLM Generation

The raw VTT transcript is parsed into speaker-attributed segments and passed to the Gemini API with a response schema constraint, so the model returns a strictly structured JSON object rather than free-form prose. This structured object becomes the single source of truth for populating the Word document, ensuring consistent section ordering and formatting across every generated MOM.

### Automated Word (.docx) Local Delivery

Once the structured JSON is returned, the MCP Server's document module maps each field onto a pre-defined Word template (using a docx-generation library) — populating title, attendee table, agenda list, discussion narrative, decisions, and an action-items table with owner/due-date columns. The resulting .docx buffer is written directly to the local filesystem at the OS-resolved Downloads directory, and the file path is returned to Simba so a confirmation toast (accompanied by the dance animation state) can be shown.


# 4. API & Protocol Specifications

The THESUS MCP Server exposes a single HTTP endpoint, POST /mcp, implementing JSON-RPC 2.0 semantics consistent with the Model Context Protocol specification. Clients discover available capabilities via tools/list and invoke them via tools/call. Every tool below is individually registered, individually scoped, and individually logged.

## 4.1 Transport Envelope

All requests and responses share a common JSON-RPC envelope. A representative tools/call request and its corresponding result are shown below.

## 4.2 Registered MCP Tools

The table below enumerates every tool currently registered on the THESUS MCP Server, its purpose, its expected arguments, and its return shape.


## 4.3 Tool Annotations

Following the same best practice documented for Salesforce-hosted MCP servers, every THESUS tool carries annotations describing its safety profile so that any MCP-compatible client — including future integrations beyond Simba — can reason about how to present or gate the tool.


# 5. Security & Compliance

THESUS follows a defense-in-depth posture modeled on the same layered principle used by enterprise MCP deployments: the animated companion client can never act beyond what the server explicitly exposes, every credential is held server-side, and every privileged action is logged.

## 5.1 Local Credential Handling

All third-party credentials — the Gmail application password, the Android SMS Gateway's Basic Auth pair, the Microsoft Graph OAuth client secret and refresh token, and the Gemini API key — are stored exclusively in a local .env file loaded by the Node.js/Python processes at startup. Credentials are never bundled into the Electron renderer, never embedded in the compiled application, and never transmitted to any endpoint other than the specific provider they authenticate against.

## 5.2 Process & Renderer Sandboxing

contextIsolation: true — the Simba renderer runs in an isolated JavaScript context; Node.js globals are not exposed.
nodeIntegration: false — renderer-side scripts cannot require Node modules directly.
Narrow preload surface — a preload script exposes only a whitelisted set of IPC channels (e.g., mcp:call, simba:setState) via contextBridge.exposeInMainWorld, with no generic "run arbitrary command" channel.
Loopback-only MCP binding — the Express server binds to 127.0.0.1:3001 and does not accept connections from outside the local machine.
Least-privilege tool design — each MCP tool performs exactly one narrowly scoped operation; there is no general-purpose "execute shell command" or "arbitrary file read/write" tool exposed to the client.


## 5.3 Data Protection Principles



## 5.4 Audit Logging

Every MCP tool invocation is written to a local, append-only audit log capturing the tool name, timestamp, truncated arguments, and outcome status. This mirrors the same principle used in enterprise MCP deployments where every AI-driven action is attributed and traceable — here, attribution is to the local authenticated desktop session rather than a shared service identity.

## 5.5 Core Security Principle



# 6. Appendix A — Technology Stack Summary



# 7. Costing & Value Proposition

This section translates the technical scope described above into an indicative commercial view — what it costs to build and run the platform, and what value it returns in exchange. Figures are presented in INR (₹) as planning-stage estimates for client conversations and proposal drafting; they should be refined against final scope, integration count, and support-tier commitments before being issued as a formal quote.


## 7.1 One-Time Build Investment

Covers design, engineering, integration, QA, and packaging for each module described in Section 3. Effort is scoped per-module so individual features can be phased in or descoped independently.

Total One-Time Investment:  ₹9,60,000 (indicative)

## 7.2 Recurring Operational Costs

Monthly running costs are driven almost entirely by third-party API consumption and licensing rather than by THESUS-owned infrastructure, since the platform is local-first by design — most data never leaves the user's machine, which keeps hosting costs minimal.

Typical Blended Monthly Run Rate:  ₹28,700 – ₹38,700 (single-user deployment)

## 7.3 Value Delivered — What The Client Is Actually Buying

Each automation pillar replaces a recurring manual task. The table below converts avoided manual effort into a comparable monthly value, using a conservative fully-loaded cost of ₹700/hour for the effort displaced.



## 7.4 Total Cost of Ownership — Year 1


These figures are intended as a starting point for scoping conversations. Final pricing should reflect the actual number of mailboxes, Teams users, client domains under analysis, and any SLA or support commitments agreed with the client.


# 8. Key Takeaways

Server-owned privilege: every credential, network call, and file write is executed inside the THESUS MCP Server or its daemons — never inside the Simba renderer.
Rate-limit-aware design: the Gmail daemon authenticates once and re-syncs via mail.select("INBOX") every 3 seconds, avoiding Gmail's aggressive IMAP login throttling.
Grounded intelligence: client website analysis and Agentforce opportunity suggestions are always retrieved from a Vector Database via RAG rather than generated from unaided model knowledge.
Zero-touch documentation: Teams meeting minutes are retrieved, structured into a fixed JSON schema by Gemini, and rendered directly into a native Word document delivered to the local Downloads folder.
Curated, auditable tool surface: every capability is a discrete, annotated MCP tool — check_tracked_emails, send_urgent_sms, analyze_client_website, generate_mom, and others — individually logged and individually scoped.
Presence with purpose: Simba's canvas-driven state machine turns background automation into ambient, glanceable feedback without requiring the user to context-switch into a dashboard.

### Table 1
Core Design Principle
The Simba UI and Electron renderer process are treated as untrusted MCP clients. Every privileged operation — reading e-mail, sending an SMS, scraping a website, or writing a file to disk — is executed exclusively inside the THESUS MCP Server or its background daemons, never inside renderer-side JavaScript. This keeps the attack surface of the animated companion strictly presentational.

### Table 2
┌──────────────────────────────────────────────────────────────────────────┐
│                          ELECTRON APPLICATION SHELL                       │
│                                                                            │
│   ┌─────────────────────────┐        IPC (ipcMain ⇄ ipcRenderer)          │
│   │     Renderer Process      │◄──────────────────────────────┐           │
│   │  Simba Canvas UI (HTML5)  │      contextBridge / preload   │           │
│   │  - render loop (rAF)      │─────────────────────────────►  │           │
│   │  - sprite state machine   │                                 │           │
│   │  - HSL design system CSS  │                                 │           │
│   └────────────┬──────────────┘                                 │          │
│                │                                                │          │
│                ▼                                                │          │
│   ┌─────────────────────────┐        child_process.spawn         │        │
│   │       Main Process         │──────────────────────────────► │        │
│   │   (Node.js Runtime, BrowserWindow, tray, always-on-top)      │        │
│   └────────────┬──────────────┘                                 │        │
│                │  HTTP :3001  (JSON-RPC 2.0 over /mcp)           │        │
│                ▼                                                │        │
│   ┌────────────────────────────────────────────────────────┐    │        │
│   │             THESUS MCP SERVER  (Express, :3001)          │   │        │
│   │  POST /mcp   →  tools/list · tools/call · resources/*    │   │        │
│   │  Registered Tool Router  →  dispatches to service modules│   │        │
│   └───┬────────────┬─────────────┬─────────────┬────────────┘   │        │
│       │            │             │             │                │        │
└───────┼────────────┼─────────────┼─────────────┼────────────────┼────────┘
        │            │             │             │                          
        ▼            ▼             ▼             ▼                          
 ┌─────────────┐ ┌──────────┐ ┌───────────────┐ ┌─────────────────┐         
 │  Gmail IMAP │ │ Android  │ │  Website       │ │  MS Graph API   │         
 │  Daemon     │ │ SMS      │ │  Scraper +     │ │  (Teams / MOM)  │         
 │  (Python)   │ │ Gateway  │ │  Vector Store  │ │                 │         
 └──────┬──────┘ └────┬─────┘ └───────┬────────┘ └────────┬────────┘        
        │             │               │                    │                
        ▼             ▼               ▼                    ▼                
  ┌───────────┐ ┌───────────┐  ┌──────────────┐    ┌──────────────────┐    
  │  Gmail    │ │  Android  │  │  Gemini API   │    │  Gemini API       │    
  │  IMAP     │ │  Device   │  │  (Embeddings  │    │  (Structured JSON │    
  │  Server   │ │  (LAN)    │  │   + RAG Query)│    │   → docx render)  │    
  └───────────┘ └───────────┘  └──────────────┘    └──────────────────┘

### Table 3
Simba (Renderer)   Main Process     THESUS MCP Server      Python Daemon        Gmail IMAP
      │                 │                   │                    │                  │
      │ ipcRenderer     │                   │                    │                  │
      │ .invoke(        │                   │                    │                  │
      │  'mcp:call',    │                   │                    │                  │
      │  tool, args)    │                   │                    │                  │
      │────────────────►│                   │                    │                  │
      │                 │ POST /mcp         │                    │                  │
      │                 │ {method:'tools/call',                  │                  │
      │                 │  params:{name:'check_tracked_emails'}} │                  │
      │                 │──────────────────►│                    │                  │
      │                 │                   │ read local cache / │                  │
      │                 │                   │ query live daemon  │                  │
      │                 │                   │───────────────────►│                  │
      │                 │                   │                    │ mail.select(     │
      │                 │                   │                    │  'INBOX') loop   │
      │                 │                   │                    │ every 3 seconds  │
      │                 │                   │                    │─────────────────►│
      │                 │                   │                    │◄─────────────────│
      │                 │                   │◄───────────────────│                  │
      │                 │◄──────────────────│  JSON-RPC 2.0 result                   │
      │                 │   { jsonrpc:'2.0', id, result:{ emails:[...] } }           │
      │◄────────────────│                   │                    │                  │
      │ setState('excited') → sprite swap → tooltip toast        │                  │
      │                 │                   │                    │                  │

### Table 4
Link | Transport | Format | Notes
Renderer ⇄ Main | Electron IPC | structured clone | contextIsolation enabled; no direct Node access from renderer
Main ⇄ MCP Server | HTTP (loopback 127.0.0.1:3001) | JSON-RPC 2.0 | Single local endpoint: POST /mcp
MCP Server ⇄ Python Daemon | stdio / local queue file | JSON line-delimited | Daemon polls IMAP independently of request lifecycle
MCP Server ⇄ Android Device | HTTP (LAN) | REST + Basic Auth | Static or mDNS-discovered LAN IP
MCP Server ⇄ Gemini API | HTTPS | REST / structured JSON | Used for RAG embedding + generation and MOM structuring
MCP Server ⇄ MS Graph API | HTTPS | REST + OAuth 2.0 | Delegated permissions for Teams transcript retrieval

### Table 5
function renderLoop(timestamp) {
  const dt = timestamp - lastTimestamp;
  lastTimestamp = timestamp;
 
  simba.stateMachine.update(dt);        // advance FSM timers / transitions
  simba.sprite.advanceFrame(dt);        // cycle sprite-sheet frame index
  simba.physics.step(dt, screenBounds); // position, walk velocity, collisions
 
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  drawSprite(ctx, simba.sprite.currentFrame, simba.position);
 
  requestAnimationFrame(renderLoop);
}
requestAnimationFrame(renderLoop);

### Table 6
State | Trigger | Behavior | Typical Duration
idle | Default / no activity | Slow breathing loop, occasional blink | Indefinite (looping)
walk | Periodic wander timer or drag-release | Horizontal traversal along the taskbar edge | 2 – 8 s per leg
sleep | Extended inactivity (user AFK) | Lies down, closed eyes, slowed breathing loop | Until user activity resumes
wave | New tracked e-mail / MCP tool success | Raises paw, short greeting animation | ~1.5 s
dance | MOM export completed / celebratory event | Looping celebratory animation with particle sparkle overlay | ~3 s
excited | Urgent-flagged e-mail / SMS dispatched | Rapid bounce with exclamation icon overlay | ~2 s

### Table 7
Reminder | Default Interval | Animation Used | Configurable
Hydration nudge | 45 minutes | wave | Yes — interval + on/off
Posture check | 30 minutes | idle → wave | Yes — interval + on/off
Screen-break suggestion | 60 minutes | walk → sleep | Yes — interval + on/off
End-of-day wind-down | User-defined clock time | dance | Yes — time-of-day picker

### Table 8
:root {
  --simba-hue: 262;
  --simba-sat: 45%;
  --surface-bg:     hsl(var(--simba-hue), 20%, 97%);
  --surface-border: hsl(var(--simba-hue), var(--simba-sat), 85%);
  --accent:         hsl(var(--simba-hue), var(--simba-sat), 52%);
  --accent-hover:   hsl(var(--simba-hue), var(--simba-sat), 46%);
  --text-primary:   hsl(var(--simba-hue), 15%, 15%);
}

### Table 9
Rate-Limit Mitigation Strategy
Gmail aggressively rate-limits repeated IMAP LOGIN attempts. To avoid triggering throttling or temporary lockouts, the daemon authenticates once at process start and then keeps the IMAP session alive indefinitely, issuing a lightweight mail.select("INBOX") call every 3 seconds to re-sync mailbox state instead of reconnecting or re-authenticating on every poll cycle.

### Table 10
import imaplib, time, re, json
 
conn = imaplib.IMAP4_SSL('imap.gmail.com')
conn.login(GMAIL_USER, GMAIL_APP_PASSWORD)   # single authentication for process lifetime
 
while True:
    conn.select('INBOX')                      # cheap re-sync, NOT a re-login
    status, data = conn.search(None, 'UNSEEN')
    for uid in data[0].split():
        if uid in processed_cache:
            continue
        msg = fetch_and_parse(conn, uid)
        if TRACKING_PATTERN.search(msg.subject) or TRACKING_PATTERN.search(msg.snippet):
            enqueue_tracked_event(msg)
        processed_cache.add(uid)
 
    persist_cache(processed_cache)
    time.sleep(3)                              # fixed 3-second poll interval

### Table 11
TRACKING_PATTERN = re.compile(
    r'\b(track(ing)?( number| id)?|shipment|order\s*#?\d+|out for delivery|'
    r'has shipped|delivered|awb\s*[:#]?\s*\w+)\b',
    re.IGNORECASE
)
 
URGENCY_PATTERN = re.compile(r'\b(urgent|asap|immediately|time[- ]sensitive)\b', re.IGNORECASE)

### Table 12
Cache Field | Type | Purpose
uid | string | Gmail IMAP UID — primary dedup key
message_id | string | RFC 822 Message-ID, secondary dedup safeguard
processed_at | ISO-8601 timestamp | Used for cache pruning / TTL rotation
classification | enum: tracked | urgent | ignored | Result of regex classification for audit purposes

### Table 13
POST http://192.168.1.42:8080/api/v1/send-sms
Authorization: Basic <base64(username:password)>
Content-Type: application/json
 
{
  "phoneNumber": "+91XXXXXXXXXX",
  "message": "[THESUS] Urgent: 'Shipment delayed - Order #48213' just arrived.",
  "priority": "high"
}

### Table 14
Parameter | Default | Description
discovery_mode | static_ip | static_ip | mdns
endpoint_port | 8080 | Port exposed by the Android SMS-gateway app
request_timeout_ms | 4000 | Per-request timeout before retry
retry_count | 1 | Number of automatic retries on network failure
max_message_length | 160 chars | Truncation limit applied before dispatch

### Table 15
const pages = await crawlSite(domain, {
  maxPages: 12,
  matchPaths: [/about/i, /product/i, /service/i, /industr/i, /solution/i, /news/i],
  crawlDelayMs: 500,
  userAgent: 'THESUS-Intelligence-Bot/1.0 (+internal use)'
});
const cleanedText = pages.map(p => extractMainContent(p.html));

### Table 16
Signal Category | Example Content Cues | Suggested Cloud / Product
Direct B2C storefront, checkout flow | cart, checkout, product catalog, shipping | Commerce Cloud
Lead capture forms, campaign language | "request a demo", newsletter, campaigns | Marketing Cloud
Support center, ticketing references | "support portal", knowledge base, SLAs | Service Cloud
Sales team / territory language, pipeline mentions | "our sales team", quote, proposal | Sales Cloud
High support-volume + FAQ + chat widget presence | live chat, FAQ, self-service | Agentforce (Service Agent)
Repetitive structured inquiry forms (e.g., quoting) | structured intake forms, calculators | Agentforce (Sales/Custom Agent)

### Table 17
Design Assumption
All client intelligence suggestions and Agentforce opportunity assessments assume the bot's underlying knowledge — scraped page content, prior analyses, and Salesforce product reference material — is stored as embeddings in a Vector Database. Every recommendation is generated by retrieving the most semantically relevant stored context and grounding the Gemini API's response in it, rather than relying on the model's unaided prior knowledge.

### Table 18
// Ingestion
for (const chunk of chunkText(cleanedText, { size: 500, overlap: 50 })) {
  const embedding = await gemini.embedContent(chunk);
  await vectorDB.upsert({
    id: hash(domain + chunk.offset),
    values: embedding,
    metadata: { domain, path: chunk.path, text: chunk.text }
  });
}
 
// Retrieval + Generation (RAG)
const queryEmbedding = await gemini.embedContent(analysisPrompt);
const topMatches = await vectorDB.query({ vector: queryEmbedding, topK: 8, filter: { domain } });
const grounded = await gemini.generateContent({
  prompt: buildGroundedPrompt(analysisPrompt, topMatches),
  responseMimeType: 'application/json'
});

### Table 19
GET https://graph.microsoft.com/v1.0/me/onlineMeetings/{meetingId}/transcripts
Authorization: Bearer <graph_access_token>
 
GET https://graph.microsoft.com/v1.0/me/onlineMeetings/{meetingId}/transcripts/{transcriptId}/content?$format=text/vtt
Authorization: Bearer <graph_access_token>

### Table 20
{
  "meetingTitle": "Q3 Salesforce Rollout Sync",
  "date": "2026-07-02",
  "attendees": ["Shounak Kanade", "Vaibhav", "Client Stakeholder A"],
  "agenda": ["Rollout timeline review", "Agentforce pilot scope"],
  "discussionSummary": [
    { "topic": "Rollout timeline", "summary": "..." }
  ],
  "decisions": ["Pilot start date confirmed for Aug 3"],
  "actionItems": [
    { "owner": "Vaibhav", "task": "Prepare sandbox org", "dueDate": "2026-07-10" }
  ]
}

### Table 21
const buffer = await renderMomDocx(structuredJson);   // docx-js template render
const downloadsDir = path.join(os.homedir(), 'Downloads');
const fileName = `MOM_${slugify(structuredJson.meetingTitle)}_${structuredJson.date}.docx`;
fs.writeFileSync(path.join(downloadsDir, fileName), buffer);
return { status: 'success', filePath: path.join(downloadsDir, fileName) };

### Table 22
Stage | Technology | Output
Transcript retrieval | MS Graph API (OAuth 2.0) | Raw .vtt transcript
Structuring | Gemini API (JSON response schema) | Structured MOM JSON object
Rendering | docx (Node.js library) | Formatted .docx buffer
Delivery | Node fs module | File saved to local Downloads folder

### Table 23
// Request
POST /mcp HTTP/1.1
Content-Type: application/json
 
{
  "jsonrpc": "2.0",
  "id": "req-0042",
  "method": "tools/call",
  "params": {
    "name": "check_tracked_emails",
    "arguments": { "since": "2026-07-04T09:00:00Z" }
  }
}
 
// Response
{
  "jsonrpc": "2.0",
  "id": "req-0042",
  "result": {
    "content": [
      { "type": "json", "json": { "emails": [ /* ... */ ], "count": 3 } }
    ],
    "isError": false
  }
}

### Table 24
Tool Name | Description | Key Arguments | Returns
check_tracked_emails | Returns newly classified tracking / urgent e-mails since a given timestamp. | since (ISO-8601, optional) | { emails: [...], count }
get_email_detail | Fetches full parsed detail for a single tracked message. | uid (string) | { subject, from, snippet, classification }
send_urgent_sms | Forwards a message to the Android SMS Gateway. | phoneNumber, message | { status, dispatchedAt }
analyze_client_website | Runs the scrape + RAG pipeline against a client domain. | domain (string), forceRescrape (bool, optional) | { cloudFitSuggestions, agentforceOpportunities }
query_client_knowledge | Ad-hoc RAG query against a previously ingested client's vector store. | domain, question | { answer, sourceChunks }
list_meetings | Lists recent Teams meetings available for MOM export. | top (int, optional) | { meetings: [{ id, subject, start }] }
generate_mom | Retrieves transcript, structures it, and renders/saves the MOM docx. | meetingId (string) | { status, filePath }
get_simba_status | Reports the Simba engine's current FSM state and last event. | — (no arguments) | { state, lastEvent, uptimeMs }
set_wellness_preferences | Updates local wellness reminder intervals. | hydrationMin, postureMin, breakMin | { status: 'updated' }

### Table 25
Tool | Read-only | Destructive | Idempotent | Open-world (external call)
check_tracked_emails | Yes | No | Yes | No (local cache read)
send_urgent_sms | No | No | No | Yes (Android device)
analyze_client_website | No | No | No | Yes (public web + Gemini)
generate_mom | No | No | No | Yes (Graph API + Gemini)
get_simba_status | Yes | No | Yes | No

### Table 26
# .env (local only — excluded from version control via .gitignore)
GMAIL_USER=...
GMAIL_APP_PASSWORD=...
SMS_GATEWAY_HOST=192.168.1.42
SMS_GATEWAY_USER=...
SMS_GATEWAY_PASSWORD=...
MS_GRAPH_CLIENT_ID=...
MS_GRAPH_CLIENT_SECRET=...
MS_GRAPH_TENANT_ID=...
GEMINI_API_KEY=...
VECTOR_DB_PATH=./data/vector-store

### Table 27
Data Category | Storage Location | Protection Measure
Gmail credentials / tokens | Local .env, process memory | Never logged; excluded from crash reports
Processed e-mail cache | Local JSON cache file | Contains UIDs + classification only, not full message bodies
Client website content / embeddings | Local vector database | Scoped per client domain; not shared across tenants
Meeting transcripts / MOM output | Local Downloads folder | Written only to the authenticated user's own filesystem
SMS Gateway credentials | Local .env | Basic Auth restricted to LAN-only endpoint

### Table 28
{"ts":"2026-07-04T10:12:03Z","tool":"send_urgent_sms","status":"success","durationMs":812}
{"ts":"2026-07-04T10:14:41Z","tool":"generate_mom","status":"success","durationMs":9034}
{"ts":"2026-07-04T10:20:07Z","tool":"analyze_client_website","status":"success","durationMs":6120}

### Table 29
Inherited, Not Reimplemented
Just as Salesforce-hosted MCP servers ensure an AI client can never do more than the authenticated human user is already permitted to do, THESUS ensures Simba — and any future MCP client connecting to the local server — can never exceed the fixed set of admin-defined tools. Security boundaries live in the server's tool registry, not in the presentation layer.

### Table 30
Layer | Technology | Role
Desktop shell | Electron (Main + Renderer) | Cross-platform always-on-top companion window & IPC bridge
Companion runtime | Node.js | Main process runtime; hosts the Express MCP server
Background automation | Python 3.x | Persistent Gmail IMAP tracking daemon
Presence rendering | HTML5 Canvas | Simba sprite rendering & animation loop
Companion styling | HSL CSS design system | Theme-consistent, tokenized UI chrome
Automation hub | Express (Node.js), JSON-RPC 2.0 | THESUS MCP Server on port 3001
Semantic memory | Vector Database | RAG storage for client website intelligence
Generative intelligence | Gemini API | Embeddings, RAG generation, structured MOM JSON
Meeting integration | Microsoft Graph API | Teams transcript retrieval
Document generation | docx (Node.js library) | Native Word (.docx) MOM rendering
Notification bridge | Android REST SMS Gateway | LAN-based urgent SMS delivery

### Table 31
How To Read This Section
Costs are split into two layers, matching how the platform itself is architected: a One-Time Build Investment that covers engineering the MCP Server, the daemons, and Simba, and a Recurring Operational Cost that covers the third-party services (Gemini, Microsoft Graph, SMS, hosting) the running platform depends on. The value section that follows converts avoided manual effort into a comparable monthly figure.

### Table 32
Module | Scope Covered | Indicative Cost (₹)
Simba Engine | Canvas render loop, sprite state machine, HSL design system, wellness reminders | 1,80,000
THESUS MCP Server Core | Express JSON-RPC hub, tool registry, IPC bridge, logging | 1,50,000
Gmail Live Tracking Daemon | Persistent IMAP daemon, regex classification, processed-email cache | 90,000
Android SMS Gateway | REST bridge, Basic Auth pairing, LAN discovery, retry logic | 60,000
Client Website Intelligence | Scraper, chunking/embeddings pipeline, Vector DB integration, RAG query tool | 2,20,000
Teams Meeting MOM Exporter | MS Graph integration, structured Gemini prompting, docx rendering & delivery | 1,60,000
QA, Security Hardening & Packaging | Sandboxing review, audit logging, installer packaging, cross-checks | 1,00,000

### Table 33
Cost Item | Driver | Indicative Monthly Cost (₹)
Gemini API usage | Embeddings (RAG ingestion) + generation (MOM structuring, analysis) | 8,000 – 15,000
Microsoft 365 / Graph licensing | Per-user license required for Teams transcript access | 1,200 / user
Vector Database hosting | Local/embedded by default; managed tier optional for scale | 0 – 3,000
SMS Gateway data/device | Android device data plan for local SMS dispatch | ~500
Optional cloud hosting | Only if the MCP Server is deployed off-device for a team | ~4,000
Maintenance & support retainer | Bug fixes, daemon monitoring, quarterly reviews | 15,000

### Table 34
Capability | Manual Effort Replaced | Est. Hours Saved / Month | Est. Monthly Value (₹)
Gmail Live Tracking | Manually scanning inbox for shipment/order updates | 8 – 10 hrs | 5,600 – 7,000
Android SMS Gateway | Manually flagging & forwarding urgent items while away from desk | 3 – 5 hrs | 2,100 – 3,500
Client Website Intelligence | Manual research + Cloud-fit assessment per prospect | 10 – 15 hrs | 7,000 – 10,500
Teams MOM Exporter | Manual note-taking, formatting, and distribution per meeting | 12 – 18 hrs | 8,400 – 12,600
Simba wellness layer | Reduced fatigue-driven errors & missed breaks (qualitative) | — | Indirect / retention value

### Table 35
Headline Number For The Client
At conservative estimates, the platform displaces roughly 33 – 48 hours of manual effort per month — worth approximately ₹23,000 – ₹33,600/month — against a blended run rate of ₹28,700 – ₹38,700/month. Value scales with team size and meeting/e-mail volume, while the recurring cost base stays largely flat because the platform is local-first and API-usage-driven rather than per-seat infrastructure-driven.

### Table 36
Line Item | Amount (₹)
One-Time Build Investment | 9,60,000
Recurring Costs (12 months, midpoint ₹33,700/mo) | 4,04,400
Total Year 1 Investment | 13,64,400
Year 2 Onward (recurring only, indicative) | ~4,04,400 / year