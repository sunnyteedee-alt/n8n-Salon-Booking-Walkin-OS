Automated Salon Booking, Walk-In Conflict & Retention OS (n8n)
An end-to-end operations and customer retention system engineered in n8n for service businesses (barbershops, salons, spas, and clinics). It synchronizes online appointments, prevents walk-in vs. online double-bookings via REST API, automates post-visit status tracking, and drives customer reviews via zero-cost WhatsApp deep links.

The Business Problem
High-touch local service businesses lose 20–30% of daily revenue to three recurring operational bottlenecks:
1. Walk-in vs. online booking collisions when staff are actively serving a client in the chair.
2. Duplicate or missed schedule changes when customers reschedule or cancel appointments.
3. Forgotten post-visit follow-ups that leave 5-star reviews and repeat bookings on the table.

System Architecture (3 Integrated Engines)
1. Online Booking, Reschedule & Cancellation Sync
• Multi-Event Webhook Ingestion: Listens for BOOKING_CREATED, BOOKING_RESCHEDULED, and BOOKING_CANCELLED events from Cal.com.
• Data Normalization & Localization: Standardizes regional phone formats (080... → +23480...), generates human-readable booking references (PJ-XXXXXX), captures ISO end timestamps, and builds dynamic status banners.
• Idempotent Database Upsert: Uses Append or Update Row in Google Sheets matched on Booking ID so reschedules and cancellations update existing records in place with zero duplicates.
• Instant Staff Alert + One-Tap Confirmation: Dispatches a formatted Telegram alert containing a URL-encoded wa.me link for one-tap WhatsApp confirmation.
2. Real-Time Walk-In Conflict Engine (“busy” Command)
• Chat-Triggered Availability Check: When staff text “busy” to Telegram, n8n queries Cal.com’s v2 REST API (GET /v2/bookings) to inspect the upcoming hour.
• Conditional Slot Locking & Limit Override:
 • Slot Free: Calls POST /v2/bookings with “skipBookingLimits”: true to bypass the public 1-hour minimum notice buffer and immediately lock the chair for the walk-in client.
 • Slot Booked: Blocks double-booking and dispatches an immediate conflict alert with the scheduled client’s name and service details so staff can verify attendance.
3. Automated Post-Visit Completion & Review Loop
• Hourly Lifecycle Audit: A Schedule Trigger scans the booking ledger every hour for confirmed visits whose end timestamp passed over 60 minutes ago.
• One-Tap Review Prompt & Ledger Update: Sends a structured Telegram reminder containing a multi-paragraph, pre-encoded wa.me review request link and automatically updates the database row to Status = Completed and Follow-Up Sent = Yes.
4. Production Reliability
• Centralized Error Monitoring: Linked to a global Error Trigger workflow (Global Error Alert) that immediately notifies the administrator with the workflow name, error message, and direct execution inspection URL on any failure.

Tech Stack
• Workflow Orchestration: n8n (Self-Hosted Docker)
• Scheduling & REST API: Cal.com API v2 (GET /v2/bookings, POST /v2/bookings)
• State & Ledger Management: Google Sheets (Idempotent Upsert & Hourly Polling)
• Messaging & Deep Links: Telegram Bot API & URL-Encoded WhatsApp wa.me Links

Quick Setup Guide
1. Download workflow.json and import it into your n8n instance (Workflows → Import from File).
2. Connect credentials for Cal.com Trigger, Google Sheets, and Telegram.
3. In the HTTP Request nodes, replace YOUR_CAL_API_KEY with your Cal.com Bearer token and update username and eventTypeSlug to match your calendar.
4. Create a separate Error Trigger workflow and link it under Workflow Settings → Error Workflow.
5. Toggle the workflow to Published.
