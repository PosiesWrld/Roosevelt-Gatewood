# Reservix | Event-driven customer automation

**Role:** Founder & automation developer  
**Status:** Pilot built and validated; public portfolio reconstruction of the R2 Event workflow.  
**Stack:** Make.com · Google Sheets · Twilio · REST APIs · JSON · Webhooks

## Problem

Service businesses can miss booking opportunities when staff are occupied and customers cannot reach them. Reservix explored automated follow-up and intent-based customer messaging to reduce manual communication. A barbershop pilot was used to validate the missed-call recovery workflow in a real business setting.

## Workflow architecture

The R2 Event scenario was built around an incoming webhook, JSON parsing and conditional dispatch. Google Sheets provides record lookups and state storage, while HTTP requests integrate with Twilio for customer messages. The following diagram groups the actual workflow modules into labeled stages and four event routes.

![Reservix R2 architecture: event intake, JSON parsing, routing, four event paths, Sheets state, Twilio requests, and webhook responses](reservix/architecture.svg)

### Explore the implementation

| Public artifact | Purpose |
| :--- | :--- |
| [Architecture diagram (SVG)](reservix/architecture.svg) | Enlargable, labeled overview reconstructed from the original scenario screenshot and export. |
| [Offline workflow simulator (HTML + JavaScript)](reservix/workflow-demo.html) | Choose an event type, record state and, for questions, business availability to see an illustrative event trace with fictional inputs and standalone example logic. Download the HTML file using GitHub's download/raw controls and open it locally in a browser. No installation or API key is needed. |

## Processing routes

| Route | Logic and purpose |
| :--- | :--- |
| **Missed call** | Checks state to avoid duplicate follow-ups and integrates messaging for unanswered calls. |
| **Customer question** | Routes customer questions using record existence and availability, updating state and sending messages on eligible branches. |
| **Booking intent** | Handles booking-related messaging and manages customer state. |
| **Menu intent** | Handles menu-related messaging and manages customer state. |

## Verified implementation scope

The supplied R2 Event scenario contains **42 modules** across four primary event routes. The architecture makes the principal integration and state-management responsibilities visible without publishing the detailed module graph. The public demonstration was tested across all 16 illustrative event, record and availability combinations.

The scenario was inactive in the supplied screenshot; the portfolio documents the historical implementation, not a currently running production service.

## Engineering takeaways

- **Event-driven integration:** Webhooks and structured JSON separate event intake from conditional processing.
- **State and duplicate prevention:** Record lookups, conditional insert/update logic and business-state branches influence how an event is processed.
- **External API integration:** HTTP requests demonstrate the connection between the automation workflow and Twilio messaging; webhook responses are part of its event interface.
- **Validation:** A workflow's ability to run is not the same as validating that it addresses a real business problem.

## Public-safe documentation

The labeled diagram is an architectural summary of the supplied scenario. The standalone JavaScript simulator is illustrative code written for this portfolio with fictional inputs, state and messages. The original Make.com blueprint, module identifiers, configuration mappings, live URLs, credentials, connection IDs, message templates and customer information are excluded. The simulator sends no messages, makes no network requests and does not reproduce production execution.
