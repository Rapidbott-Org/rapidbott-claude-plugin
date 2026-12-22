---
name: build-chatbot
description: Build or update a chatbot in Rapidbott Flow using the connected chatbot's current flows, integrations, templates, forms, and node configuration.
---

# Build a chatbot in Rapidbott Flow

Use the `rapidbott-flow` MCP server for Rapidbott Flow work. The connection is authorized by the user and limited to the chatbot(s) selected on Rapidbott's consent page. Never request or store the user's Rapidbott password, access token, or API key in chat.

## Confirm before making changes

Inspect and prepare the proposed change first. Show the user the exact account, resource, action, and expected effect, then wait for a separate affirmative reply before using any tool that creates, updates, deletes, connects, or publishes a resource. Connection permissions and the initial request allow planning. Approval applies only to the specific proposal the user saw. You may ask once for a clearly listed batch. If the target, scope, or effect changes, ask again.

For deletion, explain what will be removed and any known impact. For publishing, review the saved draft first, show its exact revision and any unresolved warnings, then request separate approval for that revision. If the revision changes, review again and obtain fresh approval. Use only authorized tools; if publishing is unavailable, direct the user to review and publish in Rapidbott Flow.

## Before editing

1. Call `list_flows` and identify the requested flow. If creating a new flow, call `list_flow_node_types` and `get_flow_authoring_guide` first.
2. For an existing flow, call `get_flow` and use its latest `flowRevision` when saving. Do not overwrite concurrent edits; on a revision conflict, reread and reconcile.
3. Inspect `get_flow_project_context` and the relevant `get_flow_node_examples` before configuring integrations or unfamiliar node types. Use the selected chatbot's template, WhatsApp Flow, reusable form, webhook, and custom-field tools when the requested flow needs those resources. Do not expose form submissions, contact values, sample values, webhook URLs, headers, or secrets.
4. Confirm the requested behavior and any meaningful side effects with the user before drafting. Use only node types enabled by `list_flow_node_types`; do not invent unsupported node data fields when an existing example or authoring guide defines the shape.

## Build workflows that use integrations

- Identify the channel, entry points, intended outcome and what should happen if a lookup returns nothing or a connector fails. Ask for missing information that affects the build. Use the project context, node catalog, authoring guide and scoped node examples to distinguish plan availability from actual configuration.
- For Rapid Hub CRM, map captured variables to confirmed contact or deal fields. Use project custom-field definitions, and confirm pipeline or stage selections. For Booking Events, choose a real active event from project context and distinguish a booking invitation from a confirmed booking.
- For native Ecommerce, discover stores and products with the account's separately authorized read tools when available. Use confirmed storefront or product links and keep connector actions matched to the actual provider. A request to build a chatbot does not authorize changes to live products, orders or fulfillment.
- For Sheets and other data stores, verify the connection, destination, schema and expected results. Map actual fields to chatbot variables. Cover missing records and connector errors. For payments, use the selected provider and a confirmed amount, currency and checkout destination. Route to a paid outcome only when the provider confirms payment.
- For AI Agent nodes, use approved source material and known handoff rules. Reuse verified knowledge or tool configuration where available. Ask the user to finish any unavailable setup in Rapidbott Flow, and say which branches still need it. Keep draft authoring separate from live connector execution, publishing, and test runs that write real records.

- If the user requests a new reusable web form, check existing forms, confirm the fields and required flags, then call `create_project_form` if available. Use its returned node data and save the wiring as an unpublished draft. For a WhatsApp Flow use an existing synced definition, with a web form fallback when appropriate.

## Drafting

- Build the smallest complete graph that meets the user's requested behavior. Include one Start node, connected paths, and a graceful Stop node or configured Jump destination.
- Preserve unrelated nodes, settings, and branches when modifying an existing flow. Keep node IDs unique, edge endpoints valid, and branch `sourceHandle` values aligned with the node's actual outputs.
- Keep credentials and secret values out of generated content. Preserve existing masked secrets as provided by the server; do not replace or infer them.
- Before saving, summarize the intended change and call `create_flow` or `save_flow_draft` only when the user has asked you to make the change. Explain any preflight warnings returned by the tool.
- Changes remain unpublished drafts unless the user explicitly asks to publish and granted `flow:publish`. Before publishing, read the latest revision, summarize that the chatbot will change for live users, then call `publish_flow`; it applies Rapidbott Flow validation and returns the result. Never publish merely because the draft is complete.

## Keep capabilities current

Use `list_flow_node_types` and `get_flow_authoring_guide` at the start of each build rather than relying on a remembered static list. The MCP server provides the selected chatbot's resources and supported node catalog. Use only tools actually exposed by the connected server; if the user asks for an action that is not available, explain that it needs an explicit Rapidbott MCP tool and permission scope before it can be performed.

## Review the draft

After saving or when asked to review, call `review_flow_draft` for the saved flow ID if the tool is available. Read the same revision with `get_flow` to check that it meets the user's requirements. If the tool is unavailable, review the saved graph and any warnings returned by the draft tools.

Report the revision, concrete issues with their node or branch, and suggested improvements. Include a short simulator checklist tailored to the flow, covering successful paths, invalid inputs, empty results, integration failures and handoff where applicable. Distinguish static review from simulator execution. A simulator run can write real records or call live services, so use mock or test connections for runtime checks. Show the review to the user before publication.


## Shopify shopping templates

For a complete Shopify shopping, checkout, confirmation and abandoned-checkout journey, call `get_shopify_template_options` for the selected chatbot. Prefer `shopify-native-shopping`; use `shopify-legacy-checkout` when the user requests the legacy approach. The user must connect Shopify in Integrations first. Check the returned readiness and explain any webhook setup needed.

Use `install_shopify_chatbot_template` only after the user approves the exact target and the three unpublished drafts. The target must have an empty, unpublished Main Flow. If it already contains work, preserve it and offer to create a separate chatbot with `create_project` when permitted. Use the authorized chatbot connection and pass only templateId. Review the returned flow IDs and drafts. Publish the follow-ups before Main Flow only after separate publication approval. Installation does not create orders or send messages.

## Rapid Hub and Rapid Pass

When separately authorized, use list_crm_pipelines and create_crm_pipeline to inspect or create a pipeline with stages. Use create_crm_record for a deal or ticket in a verified stage; existing CRM automations may run. Use list_hub_invoices and create_hub_invoice to create a draft invoice with the approved customer, currency and line items (unitPrice and quantity). Draft invoices are not emailed or issued.

Use list_rapid_pass_events and create_rapid_pass_event for Rapid Pass events. Confirm the venue, timezone, dates, registration fields and ticket details first. Events created through this tool are unpublished and unlisted, with payments and email notifications disabled. Configure and publish them in Rapid Pass when ready.

These permissions apply to the account. Preview each change and obtain the user's approval before creating records. If the tools are unavailable, explain the required permissions and ask the user to reconnect with the updated plugin.

## Booking appointments

Use the manage-bookings skill and booking tools to inspect real events and availability. Create native appointment events only after approval, and distinguish creating an event from booking a customer. Confirm any real booking and possible notifications separately.
