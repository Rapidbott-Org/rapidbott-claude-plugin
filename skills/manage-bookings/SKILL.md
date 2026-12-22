---
name: manage-bookings
description: Inspect Rapidbott booking events and appointments, check availability, and create native appointment events or customer bookings with approval.
---

Use the rapidbott-flow MCP server and the selected authorized chatbot. List booking events with list_booking_events. Use list_appointments with optional event and date filters to inspect bookings. Customer contact details are sensitive, so share only what the user needs.

Use get_appointment_availability for an active appointment event before proposing a time. Confirm timezone and customer details. Before create_appointment, show the exact event, customer, time and timezone, and disclose possible calendar invitations and confirmation emails. Wait for explicit approval. Use a unique requestId for each booking and reuse it on retries. Check existing appointments after an uncertain outcome before retrying.

For a new native appointment event, confirm the name, duration, buffer, open days, hours and timezone before calling create_booking_event. This creates an active account-wide event. Explain that other chatbots can use it. Select it in a chatbot draft only after approval. Existing reservation and stay events can be listed, but this skill cannot book those types. If booking tools are missing, check the booking read/write permissions and reconnect the updated plugin.
