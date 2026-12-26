# Reservix automation platform

**Role:** Founder & automation developer

**Status:** Pilot built and validated; source code and customer information are not public.

## Problem

Service businesses can lose booking opportunities when customers call while staff are occupied. Reservix explored ways to automate customer follow-up and reduce manual communication.

## Implementation

Built a missed-call recovery workflow that sends an automated follow-up text after an unanswered business call. Integrated Twilio and Make.com using REST APIs, HTTP requests, structured JSON and webhooks.

The workflow incorporated conditional logic, state management, error handling and reporting. A barbershop pilot was used to validate the workflow in a real business setting.

## Engineering takeaways

- Reliable automation requires explicit workflow states and clear handling of failed or unexpected events.
- External systems need well-defined API and webhook contracts.
- Product validation is separate from implementation: a workflow must address an actual business process, not merely execute successfully in a test.

Proprietary workflow details, credentials, customer data and business records are intentionally excluded.
