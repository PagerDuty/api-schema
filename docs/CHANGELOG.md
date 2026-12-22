# Changelog

PagerDuty aims to have no breaking changes to its API. We do fix bugs and add new functionality continuously. This document serves as a reference for any bug fixes or additions to our API.

### 2026-12-21
- Documented that new services on PD Reliability Platform (PDRP) accounts have Signal Intelligence disabled by default, on `POST /services` and `GET /services/{id}/enablements`. Documented the same default for new Event Orchestrations on `GET /event_orchestrations/{id}/enablements`.

### 2026-12-14
- Added `POST /incidents/{id}/review/ai_draft` to start an AI draft of a Post-Incident Review, and `GET /incidents/{id}/review/ai_draft/{draft_id}` to poll it until it is `completed` or `failed`. Only one draft runs on a Post-Incident Review at a time; another request returns `409` with a `Location` header pointing at the running draft

### 2026-12-11
- *BREAKING* Post-Incident Review section `content` is now markdown instead of Tiptap editor JSON, on `GET`, `POST`, and `PUT /incidents/{id}/review`
- Added the optional `warnings` array to the responses of `POST` and `PUT /incidents/{id}/review`. A `CONTENT_CONVERSION_UNAVAILABLE` warning means the change was saved but section content could not be converted to markdown, so that section's `content` and every later section's `content` are `null`; get the Post-Incident Review to read it
- Added `GET /incidents/{id}/review/markers` and `GET /incidents/{id}/review/markers/{marker_id}` to read a Post-Incident Review's markers and the events and attachments they cite
- Added `summary`, `start_time`, `end_time`, `ai_generated`, `attachments`, and `updated_at` to the marker returned by `POST /incidents/{id}/review/markers`. Added `timestamp`, `source`, `subtype`, `link`, `user_id`, and `user_name` to its events

### 2026-12-10
- Added the optional `channel.id` to `POST /integration-slack/incidents/{incident_id}/dedicated_channel`. It sets an existing Slack channel as the incident's dedicated channel. It is used only when `channel.name` is not sent or is empty
- Added the `channel_not_found`, `channel_archived`, `not_a_channel`, `already_dedicated_channel`, `is_notification_channel`, and `join_bot_to_channel_failed` 422 errors to `POST /integration-slack/incidents/{incident_id}/dedicated_channel`
- Documented `is_private` on the channel returned by `GET` and `POST /integration-slack/incidents/{incident_id}/dedicated_channel`. It can be `null`

### 2026-12-03
- Added `send_ochons_through_level` to the escalation policy object returned by `GET /escalation_policies`, `POST /escalation_policies`, `GET /escalation_policies/{id}`, and `PUT /escalation_policies/{id}`. It limits on call handoff notifications to escalation levels up to and including the given level; `null` (the default) sends them for all levels

### 2026-11-17
- *BREAKING* `targets` is now required on `POST /ip_allow_lists`. Each target is `{"type": "surface", "value": "web" | "mobile"}`; the array must be non-empty with no duplicates
- Added `targets` to the IP allow list object returned by `GET /ip_allow_lists`, `POST /ip_allow_lists`, `GET /ip_allow_lists/{id}`, and `PUT /ip_allow_lists/{id}`
- All request body fields (`state`, `cidr_entries`, `targets`) are optional on `PUT /ip_allow_lists/{id}`; any omitted field is left unchanged

### 2026-11-10
- Added the `incident_type` action to Global and Service Orchestration rules (and `catch_all`):
  - `GET /event_orchestrations/{id}/global`
  - `PUT /event_orchestrations/{id}/global`
  - `GET /event_orchestrations/services/{service_id}`
  - `PUT /event_orchestrations/services/{service_id}`

### 2026-10-21
- Added Post-Incident Review endpoints:
  - `GET /incidents/{id}/review`
  - `POST /incidents/{id}/review`
  - `PUT /incidents/{id}/review`
  - `GET /incidents/reviews`
  - `GET /incidents/{id}/review/action_items`
  - `GET /incidents/reviews/action_items`
  - `POST /incidents/{id}/review/markers`

### 2026-10-19
- Added the required `update_frequency_ms` field to the request examples for `POST /status_pages/{id}/posts/{post_id}/post_updates` and `PUT /status_pages/{id}/posts/{post_id}/post_updates/{post_update_id}`. It can be `null`
- Documented that `type` is required on every reference in Status Pages request bodies (`status_page`, `post`, `status`, `severity`, `service`, and `impact`)
- Documented that `POST /status_pages/{id}/posts` does not take a `post` reference in each entry of `updates`
- Documented that `message` on a Status Pages post update request has a maximum length of 7500 characters
- Added `limit`, `offset`, and `total` to the Status Pages list operations. `limit` defaults to 100 and has a maximum of 100
- Added `audience_specific` to the `status_page_type` values on Status Pages and on the `GET /status_pages` filter
- Added `suspended` to the `status` filter on `GET /status_pages/{id}/subscriptions`

### 2026-10-01
- Added `GET /incidents/{id}/scribe_transcripts` to retrieve download links for an Incident's completed Scribe transcripts, in `enhanced` (default) or `raw` format

### 2026-09-25
- Documented that `PUT /v3/schedules/{id}` requires `time_zone`; `name` and `description` are optional
- Documented that `PUT /v3/schedules/{id}/custom_shifts/{custom_shift_id}` replaces the full custom shift: `type`, `start_time`, `end_time`, and `assignments` are required. Added `type` to the request schema and example
- Corrected the maximum number of `assignment_strategy.members` on v3 schedule events from 20 to 60
- Documented that `type` is optional in `POST /v3/schedules/{id}/overrides`
- Documented that `GET /v3/schedules/{id}/overrides` and `GET /v3/schedules/{id}/custom_shifts` have no pagination: removed `limit`/`offset` parameters and the `limit`, `offset`, and `more` response fields
- Removed `since` and `until` from `GET /v3/schedules/{id}/rotations/{rotation_id}` and `GET /v3/schedules/{id}/rotations/{rotation_id}/events/{event_id}`; both endpoints ignore them
- Corrected `limit` on `GET /v3/schedules`: the default is 25 and the maximum is 100
- Corrected `limit` on `GET /v3/schedules/{id}/rotations` and `GET /v3/schedules/{id}/rotations/{rotation_id}/events`: the default is 100 and the maximum is 1000
- Documented the `since`/`until` rules on `GET /v3/schedules/{id}`: both must be sent together, `until` must be after `since`, `since` at most 3 years and `until` at most 3 years and 2 weeks in the future
- Documented the future limit on `since`/`until` for `GET /v3/schedules/{id}/overrides` and `GET /v3/schedules/{id}/custom_shifts`: 2 years for `since`, 2 years and 2 weeks for `until`
- Documented the future limits on v3 schedules: event `effective_since` at most 12 months ahead (create and update), override `start_time` within one year
- Documented that a v3 event `recurrence` RRULE can repeat at most once per hour (create and update)
- Documented that `shifts_per_member` must be omitted for `every_member_assignment_strategy`
- Documented that only `end_time` can be changed on a v3 override that has started
- Documented that a past `start_time` on `POST /v3/schedules/{id}/overrides` is set to the current time
- Documented `user_id` on `GET /v3/schedules`, `users` in `include[]` on `GET /v3/schedules/{id}`, and `teams` on `PUT /v3/schedules/{id}`
- Documented that `PUT /v3/schedules/{id}/rotations/{rotation_id}/events/{event_id}` replaces the full event: `name`, `start_time`, `end_time`, `effective_since`, `recurrence`, and `assignment_strategy` are required. Updated the request examples to send the full event.
- Documented that `PUT /v3/schedules/{id}/overrides/{override_id}` replaces the full override: `type`, `start_time`, `end_time`, and `overriding_member` are required, and an omitted `overridden_member` is cleared. Added `type` and `overridden_member` to the request schema and example.

### 2026-09-15
- Removed `X-EARLY-ACCESS` header requirement for all IP Allow Lists endpoints

### 2026-08-06
- Documented the User API Token / User OAuth Token requirement on every operation of the Slack Integration API (previously only shown at the page level)

### 2026-08-04
- Documented support for User OAuth Tokens (in addition to User API Tokens) for authenticating requests to the Slack Integration API
- Added `enabled` field to the `EmailContactMethod` model, and now return `enabled` for the `phone_contact_method` type (voice) in addition to the existing `sms_contact_method` and `whatsapp_contact_method` types.

### 2026-07-28
- PagerDuty no longer uses Gravatar for user profile photos. The `avatar_url` field on the User model now returns a PagerDuty-hosted image URL instead of a `secure.gravatar.com` URL. Documentation examples have been updated accordingly.

### 2026-07-16
- Document runbook limitations
  - `PUT sre_agent/memories/{memory_id}`
  - `DELETE sre_agent/memories/{memory_id}`

### 2026-07-08
- Added ServiceNow CMDB integration endpoints in early access:
  - `GET /enrichment/integrations/servicenow`
  - `POST /enrichment/integrations/servicenow`
  - `GET /enrichment/integrations/servicenow/{integration_id}`
  - `DELETE /enrichment/integrations/servicenow/{integration_id}`
  - `POST /enrichment/integrations/servicenow/{integration_id}/tables`
  - `PUT /enrichment/integrations/servicenow/{integration_id}/tables/{table_id}`
  - `DELETE /enrichment/integrations/servicenow/{integration_id}/tables/{table_id}`
  - `POST /enrichment/integrations/servicenow/{integration_id}/tables/{table_id}/enable`
  - `GET /enrichment/integrations/servicenow/{integration_id}/tables/{table_id}/test`
  - `POST /enrichment/integrations/servicenow/credentials`
  - `GET /enrichment/integrations/servicenow/credentials/{credentials_id}`
  - `PUT /enrichment/integrations/servicenow/credentials/{credentials_id}`
  - `DELETE /enrichment/integrations/servicenow/credentials/{credentials_id}`
- Added Enrichment Schema endpoints in early access:
  - `GET /enrichment/schemas`
  - `POST /enrichment/schemas`
  - `GET /enrichment/schemas/{schema_id}`
  - `PUT /enrichment/schemas/{schema_id}`
  - `DELETE /enrichment/schemas/{schema_id}`
  - `GET /enrichment/schemas/{schema_id}/records`
  - `POST /enrichment/schemas/{schema_id}/records`
  - `DELETE /enrichment/schemas/{schema_id}/records/{record_id}`
  - `POST /enrichment/query`
- Documented `http_cal_url` and `web_cal_url` on the User model (`GET /users/{id}` and `GET /users/me`). Fields are returned automatically when viewing your own profile with a user-level token, and for account admins with `can_update_user` when passing `include[]=calendar_urls`. These URLs are bearer credentials.
- Documented `include[]=calendar_urls` on `GET /users/{id}` and `GET /users/me`.
- Documented `POST /users/{id}/regenerate_private_url_key` for rotating the private URL key that backs the calendar feed URLs.

### 2026-07-06
- Added Event Enrichment endpoints in early access:
  - `GET /enrichment/event_enrichments`
  - `POST /enrichment/event_enrichments`
  - `GET /enrichment/event_enrichments/default`
  - `PUT /enrichment/event_enrichments/default`
  - `GET /enrichment/event_enrichments/{id}`
  - `PUT /enrichment/event_enrichments/{id}`
  - `DELETE /enrichment/event_enrichments/{id}`
  - `GET /enrichment/event_enrichments/{id}/rules`
  - `PUT /enrichment/event_enrichments/{id}/rules`
  - `GET /enrichment/event_enrichments/{id}/associations`
  - `POST /enrichment/event_enrichments/{id}/associations`
  - `DELETE /enrichment/event_enrichments/{id}/associations`

### 2026-06-29
- Documented behavior for accounts using the New Slack Configuration on the following Slack Connections endpoints:
  - `GET /workspaces/{slack_team_id}/connections` and `GET /workspaces/{slack_team_id}/connections/{connection_id}`: the `config.urgency` and `config.priorities` fields reflect the values last written through the REST API. Changes made through the Slack web UI will not be reflected in these fields.
  - `PUT /workspaces/{slack_team_id}/connections/{connection_id}`: submitting this request rebuilds the channel's PCL filter from the `config.urgency` and `config.priorities` values in the payload. Any PCL conditions previously configured through the Slack web UI will be overridden.

### 2026-06-25
- Added MS Teams dedicated chat endpoints:
  - `POST /integration-ms-teams/incidents/{incident_id}/dedicated_chat`
  - `GET /integration-ms-teams/incidents/{incident_id}/dedicated_chat`
  - `DELETE /integration-ms-teams/incidents/{incident_id}/dedicated_chat`

### 2026-06-11
- Documented UI editor compatibility constraints for rotation event fields in `POST /v3/schedules/{id}/rotations/{rotation_id}/events` and `PUT /v3/schedules/{id}/rotations/{rotation_id}/events/{event_id}`:
  - `recurrence`: must be an array with exactly one RRULE; the RRULE must include a `FREQ` parameter set to one of `WEEKLY`, `DAILY`, `MONTHLY`, or `HOURLY`; all `BYDAY` values must be standard two-letter day codes
  - `shifts_per_member`: when `FREQ=WEEKLY`, must be evenly divisible by the number of days in `BYDAY`
  - Events that violate these constraints are fully functional via the API but cannot be loaded in the web schedule editor

### 2026-06-08
- Added `ip_allow_lists` to the `root_resource_types[]` filter on `GET /audit/records`
- Added IP Allow Lists audit endpoint in early access:
  - `GET /ip_allow_lists/{id}/audit/records`

### 2026-06-02
- Documented `team_ids[]` query parameter for `GET /schedules` (List Schedules)
- Documented `team_ids[]`, `query`, and `total` query parameters for `GET /v3/schedules` (List Schedules v3)

### 2026-06-01
- Added AI Orchestrations recommended rules endpoints:
  - `GET /recommendations/event_orchestrations/rules`
  - `POST /recommendations/event_orchestrations/services/{service_id}/rules/{recommendation_id}/dismiss`
  - `POST /recommendations/event_orchestrations/services/{service_id}/rules/{recommendation_id}/accept`
  - `DELETE /recommendations/event_orchestrations/services/{service_id}/accepted_rules/{rule_id}`

### 2026-05-26
- Added IP Allow List management endpoints in early access:
  - `POST /ip_allow_lists`
  - `GET /ip_allow_lists`
  - `GET /ip_allow_lists/{id}`
  - `PUT /ip_allow_lists/{id}`
  - `DELETE /ip_allow_lists/{id}`

### 2026-05-18
- Removed `X-EARLY-ACCESS` header requirement for all Shift-Based Schedules (v3) endpoints

### 2026-05-07
- Added shift-based schedules audit endpoint in early access:
  - `GET /v3/schedules/{id}/audit/records`

### 2026-04-29
- Added resource references for the following shift-based schedules (early access) endpoints:
  - `GET /v3/schedules`
  - `GET /v3/schedules/{id}`
  - `GET /v3/schedules/{id}/rotations`
  - `GET /v3/schedules/{id}/rotations/{rotation_id}`
  - `GET /v3/schedules/{id}/rotations/{rotation_id}/events`
  - `GET /v3/schedules/{id}/rotations/{rotation_id}/events/{event_id}`
  - `GET /v3/schedules/{id}/custom_shifts`
  - `GET /v3/schedules/{id}/custom_shifts/{custom_shift_id}`
  - `GET /v3/schedules/{id}/overrides`
  - `GET /v3/schedules/{id}/overrides/{override_id}`

- Added resource references for the following layer-based schedules (legacy) endpoints:
  - `GET /schedules`
  - `GET /schedules/{id}`
  - `GET /schedules/{id}/audit/records`
  - `GET /schedules/{id}/overrides`
  - `GET /schedules/{id}/users`

### 2026-04-02
- Fixing documented request examples for the following notification rule endpoints:
  - `POST /users/{id}/notification_rules`
  - `PUT /users/{id}/notification_rules`
  - `POST /users/{id}/oncall_handoff_notification_rules`
  - `PUT /users/{id}/oncall_handoff_notification_rules`
  - `POST /users/{id}/status_update_notification_rules`
  - `PUT /users/{id}/status_update_notification_rules`

### 2026-03-25
- Increased Base Incident Type Custom Field limit from 30 enabled (35 including disabled) to 100 total fields for Enterprise Accounts.
- Introduced new Custom Field type, Paragraph, which allows up to 2000 characters.
- Introduced type-specific limits per Incident Type Hierarchy:
  - Tag fields: 5 maximum
  - Multiselect fields: 10 maximum
  - URL fields: 10 maximum
  - Paragraph fields: 5 maximum
- Increased Tag field value length from 70 to 255 characters.
- Increased Multiselect option value length from 70 to 100 characters.
- Increased field options limit from 100 to 200 for Multiselect and Singleselect fields.
- Enforcing Multiselect fields selection to a maximum of 100 value options out of a possible 200 options.
- Enforcing Tag field values limit to 55 values.
- Enhanced error messages to provide specific details when limits are exceeded.
- These changes affect the following incident type custom field endpoints:
  - `POST /incidents/types/{type_id_or_name}/custom_fields`
  - `PUT /incidents/types/{type_id_or_name}/custom_fields/{field_id}`
  - `POST /incidents/types/{type_id_or_name}/custom_fields/{field_id}/field_options`
  - `PUT /incidents/types/{type_id_or_name}/custom_fields/{field_id}/field_options/{field_option_id}`

### 2026-03-18
- Added shift-based schedules endpoints in early access:
  - `GET /v3/schedules`
  - `POST /v3/schedules`
  - `GET /v3/schedules/{id}`
  - `PUT /v3/schedules/{id}`
  - `DELETE /v3/schedules/{id}`
  - `GET /v3/schedules/{id}/rotations`
  - `POST /v3/schedules/{id}/rotations`
  - `GET /v3/schedules/{id}/rotations/{rotation_id}`
  - `DELETE /v3/schedules/{id}/rotations/{rotation_id}`
  - `GET /v3/schedules/{id}/rotations/{rotation_id}/events`
  - `POST /v3/schedules/{id}/rotations/{rotation_id}/events`
  - `GET /v3/schedules/{id}/rotations/{rotation_id}/events/{event_id}`
  - `PUT /v3/schedules/{id}/rotations/{rotation_id}/events/{event_id}`
  - `DELETE /v3/schedules/{id}/rotations/{rotation_id}/events/{event_id}`
  - `GET /v3/schedules/{id}/custom_shifts`
  - `POST /v3/schedules/{id}/custom_shifts`
  - `GET /v3/schedules/{id}/custom_shifts/{custom_shift_id}`
  - `PUT /v3/schedules/{id}/custom_shifts/{custom_shift_id}`
  - `DELETE /v3/schedules/{id}/custom_shifts/{custom_shift_id}`
  - `GET /v3/schedules/{id}/overrides`
  - `POST /v3/schedules/{id}/overrides`
  - `GET /v3/schedules/{id}/overrides/{override_id}`
  - `PUT /v3/schedules/{id}/overrides/{override_id}`
  - `DELETE /v3/schedules/{id}/overrides/{override_id}`

### 2026-03-12
- Removed the `Limited GA` banner from the Enablements endpoints, indicating that this feature is now generally available. Affects the following endpoints:
  - `GET /event_orchestrations/{id}/enablements`
  - `PUT /event_orchestrations/{id}/enablements/{feature_name}`
  - `GET /services/{id}/enablements`
  - `PUT /services/{id}/enablements/{feature_name}`

### 2026-03-02
- Added new endpoints to get details on a user's OAuth delegations
  - List a user's delegations `GET /users/{id}/oauth_delegations`
  - Show details on a specific delegation `GET /users/{id}/oauth_delegations/{delegation_id}`
- Deprecated `GET /users/{id}/sessions` - Please use the new OAuth delegations endpoints instead.
- Deprecated `GET /users/{id}/sessions/{type}/{session_id}` - Please use the new OAuth delegations endpoints instead.

### 2026-02-20
- Add WhatsApp contact method support. WhatsApp is now available as a contact method type alongside phone, SMS, email, and push notifications. Affects the following endpoints:
  - `GET /users/{id}/contact_methods`
  - `POST /users/{id}/contact_methods`
  - `PUT /users/{id}/contact_methods/{contact_method_id}`
  - `DELETE /users/{id}/contact_methods/{contact_method_id}`

### 2026-02-18
- Added new endpoint for cancelling pending responder requests on incidents:
    - `PUT /incidents/{id}/responder_requests/cancel` - Cancel responder requests for users and escalation policies

### 2026-01-20
- Add `action_tier` parameter to Workflow Integration Actions

### 2026-01-06
- Enhanced SCIM User roles documentation to clarify that the `roles` field accepts two formats: Format 1 using the `primary` field (required with `value`), and Format 2 using the `type` field (must be `"base"` with `value`). Affects the following endpoints:
  - `POST /scim/v2/Users`
  - `PUT /scim/v2/Users/{id}`
  - `PATCH /scim/v2/Users/{id}`
- Updated user schema documentation to clarify `primary` is always returned as part of the role object.

### 2025-12-08
- Add `apps` parameter to Workflow Integrations

### 2025-11-25
- Updated the upper bounds of allowed idle session timeout configurations.
  - `PUT /session_configurations?type={type}`

### 2025-11-07
- `GET /incidents/{id}/notes` - Including updated_at in response payload
- `POST /incidents/{id}/notes` - Including updated_at in response payload
- Added Edit and Delete Incident Notes API endpoints:
  - `PUT /incidents/{id}/notes/{note_id}` - Edit an existing incident note
  - `DELETE /incidents/{id}/notes/{note_id}` - Delete an existing incident note

### 2025-11-02
- Added Analytics API endpoints for user metrics:
  - `POST /analytics/raw/users` - Get raw user analytics data
  - `POST /analytics/metrics/users/all` - Get aggregated metrics for all users

### 2025-10-17
- Fixed the documentation link for SCIM User Provisioning to go to the correct web page

### 2025-10-06
- Introduced a new concept Session Configurations in API Concepts
- Added session configurations endpoints so users can manage their session timeouts for web and mobile
  - `GET /session_configurations?type={type}`
  - `PUT /session_configurations?type={type}`
  - `DELETE /session_configurations?type={type}`

### 2025-10-01
- Enhanced the `service` field in the `PUT /incidents/{id}` endpoint:
  - Removed the `[Early Access]` flag from the description, indicating that this feature is now generally available
  - Fixed the object schema

### 2025-09-24
- Added channel type schemas that were missing from the following pages' docs:
  - `GET /log_entries`
  - `GET /log_entries/{id}`
  - `Channel` schema

### 2025-09-22
- Added documentation on the MCP (Model Context Protocol) API for agentic use cases, try it out at `https://mcp.pagerduty.com/mcp`!

### 2025-09-18
- Updated documentation for the incident reopening feature on the `PUT /incidents/{id}` and `PUT /incidents` endpoints. Setting the status field to "triggered" or "acknowledged" on a resolved incident will now reopen it.
- Enhanced the `priority` field documentation in the `PUT /incidents/{id}` and `PUT /incidents` endpoints to clarify that it accepts either a priority object (with id, name, and type) or a string matching a priority name.

### 2025-09-17
- Added `enabled` field when creating or editing configurations of the Jira Cloud Integration. Affects the following endpoints:
  - `POST /integration-jira-cloud/accounts_mappings/{id}/rules`
  - `PUT /integration-jira-cloud/accounts_mappings/{id}/rules/{rule_id}`
- `enabled` field added to the configuration in response payloads. Affects the following endpoints:
  - `GET /integration-jira-cloud/accounts_mappings/{id}/rules`
  - `GET /integration-jira-cloud/accounts_mappings/{id}/rules/{rule_id}`
- Added `alert_id` as an optional param to `POST /automation_actions/actions/{id}/invocations`

### 2025-09-15
- Added the **PagerDuty SCIM API** reference section for new APIs at the path: `/scim/v2`.

### 2025-09-09
- Removed the deprecated `GET /response_plays`, `POST /response_plays`, `GET /response_plays/{id}`, `PUT /response_plays/{id}`, and `DELETE /response_plays/{id}` endpoints. This functionality has been replaced by the more robust [Incident Workflows](https://support.pagerduty.com/main/docs/incident-workflows) feature.

### 2025-08-29
- Marked the following endpoints as deprecated
  - `DELETE /users/{id}/sessions endpoint`
  - `DELETE /users/{id}/sessions/{type}/{session_id}`

### 2025-08-25
- Updated the `DELETE /oauth_delegations` endpoint to be synchronous and marked `GET /oauth_delegations/revocation_requests/status` as deprecated

### 2025-08-12
- Added `created_via_sso` field to User model in responses. This boolean field indicates whether a user was created via Single Sign-On (SSO).

### 2025-08-07
- Added Limited GA endpoints for Feature Enablement management for Services and for Event Orchestrations. These endpoints allow retrieving and updating feature enablement settings (currently AIOps) on either a service or an event orchestration.
  - `GET /services/{id}/enablements` - List feature enablement settings for a service
  - `PUT /services/{id}/enablements/{feature_name}` - Update feature enablement for a service
  - `GET /event_orchestrations/{id}/enablements` - List feature enablement settings for an event orchestration
  - `PUT /event_orchestrations/{id}/enablements/{feature_name}` - Update feature enablement for an event orchestration
- The `PUT /event_orchestrations/{id}/router` API will return new `warnings` when a user disables AIOps on an Event Orchestration and then has routes to a Service with AIOps enabled.

### 2025-07-25
- Added new OAuth client management endpoints for creating, retrieving, updating, and deleting OAuth clients for webhook subscriptions.

### 2025-07-23
- The `oauth_client` field is present in the Webhook subscription API responses, set to `null` when no OAuth client is associated.

### 2025-07-10
- Promoted Service Custom Fields API to General Availability (GA) by removing Early Access headers requirement. This affects all Service Custom Fields endpoints and responses.

### 2025-05-31
- Temporarily removed `default_value` field from Service Custom Fields endpoints during Early Access. This change only affects service custom fields and does not impact incident custom fields or incident types custom fields. The default values feature for services may be reintroduced with improvements in a future release.

### 2025-04-30
- Clarified behavior in Service Custom Field Value update model documentation

### 2025-04-14
- Added support for specifying `trigger_types` when configuring a Webhook or Automation Action on an Event Orchestration

### 2025-04-01
For the Service Custom Fields endpoints, the following clarifications were made:
 - Field default values are only applied to newly created Services. We now make that clearer in the API docs.
 - Field Options, when passed in the `PUT /services/custom_fields/{field_id}` endpoint work as an upsert. That's now also made clearer, for the API user.

### 2025-03-31
- Added Early Access endpoints for Service Custom Fields management. These endpoints allow creating, retrieving, updating, and deleting custom fields and their values for Services. All endpoints require the X-EARLY-ACCESS header.
  - Service Custom Fields endpoints:
    - `GET /services/custom_fields`
    - `POST /services/custom_fields`
    - `GET /services/custom_fields/{field_id}`
    - `PUT /services/custom_fields/{field_id}`
    - `DELETE /services/custom_fields/{field_id}`
  - Field Options endpoints:
    - `GET /services/custom_fields/{field_id}/field_options`
    - `POST /services/custom_fields/{field_id}/field_options`
    - `GET /services/custom_fields/{field_id}/field_options/{field_option_id}`
    - `PUT /services/custom_fields/{field_id}/field_options/{field_option_id}`
    - `DELETE /services/custom_fields/{field_id}/field_options/{field_option_id}`
  - Field Values endpoints:
    - `GET /services/{id}/custom_fields/values`
    - `PUT /services/{id}/custom_fields/values`

### 2025-03-18
- Added support for configuring a new type of Event Orchestration Cache Variable `external_data`
- Added endpoints for managing the data for an `external_data` cache variable on a service or global Event Orchestration
  - `GET /event_orchestrations/{ORCHESTRATION_ID}/cache_variables/{CACHE_VARIABLE_ID}/data`
  - `PUT /event_orchestrations/{ORCHESTRATION_ID}/cache_variables/{CACHE_VARIABLE_ID}/data`
  - `DELETE /event_orchestrations/{ORCHESTRATION_ID}/cache_variables/{CACHE_VARIABLE_ID}/data`
  - `GET /event_orchestrations/services/{SERVICE_ID}/cache_variables/{CACHE_VARIABLE_ID}/data`
  - `PUT /event_orchestrations/services/{SERVICE_ID}/cache_variables/{CACHE_VARIABLE_ID}/data`
  - `DELETE /event_orchestrations/services/{SERVICE_ID}/cache_variables/{CACHE_VARIABLE_ID}/data`

### 2025-03-10
- Deprecated the `Incident Custom Fields` endpoints in favor of the new endpoints for Custom Fields found in `Incident Types`.
- Clarified the usage of the `resolution` field when updating an Incident.
- Fix `summary` field value examples in the Response payload of the Incident Types Custom Fields endpoints.
- Added `allow_invocation_manually`, `allow_invocation_from_event_orchestration`, and `map_to_all_services` fields to Automation Actions endpoints.

### 2025-01-24
- Added `incident_type` as an allowed value for the `trigger_type` parameter in both `POST /incident_workflows/triggers` and `PUT /incident_workflows/triggers`
- Added `incident_types` to the trigger object in both `POST /incident_workflows/triggers` and `PUT /incident_workflows/triggers/:triggerId`
- Added `incident_type` as an allowed value for `trigger_type` in both `GET /incident_workflows/triggers` and `GET /incident_workflows/triggers/:triggerId`
- Added `incident_types` to the trigger response in both `GET /incident_workflows/triggers` and `GET /incident_workflows/triggers/:triggerId`

### 2025-01-23
- Added `is_enabled` property to Incident Workflows
- Deprecated `is_disabled` property on Incident Workflow Triggers

### 2025-01-13
- Released incident types endpoints to General Access (removing need for X-Early-Access header)

### 2025-01-10
- Introduced a new Early Access body attribute `service` to `PUT /incidents/:id` endpoint

### 2025-01-09
- Added support for filtering incidents by `incident_type_ids` in the API.
- Updated the request parameters to include `incident_type_ids` under the `filters` object in the `GET /incidents` endpoint.
- Added examples for the `incident_type_ids` parameter in the API documentation.

### 2025-01-07
- Added `recommended_timeout` field to `auto_pause_notifications_parameters` on all Service endpoints
- Added support for auto-selecting the `recommended_timeout` value when updating a Service with an `auto_pause_notifications_parameters.timeout` of `0`

### 2025-01-03
- POST /incidents was missing `urgency` as a valid body parameter.

### 2024-12-20
- Fix position of the `route_to` attribute in the request & response examples on the `PUT /event_orchestrations/{id}/global` and `PUT /event_orchestrations/services/{service_id}` documentation.

### 2024-12-12
- Add incident dedicated channel endpoints for slack integration API
  - GET /integration-slack/incidents/{incident_id}/dedicated_channel
  - POST /integration-slack/incidents/{incident_id}/dedicated_channel
  - DELETE /integration-slack/incidents/{incident_id}/dedicated_channel
- Add incident notification channels endpoints for slack integration API
  - GET /integration-slack/incidents/{incident_id}/notification_channels
  - POST /integration-slack/incidents/{incident_id}/notification_channels
  - PUT /integration-slack/incidents/{incident_id}/notification_channels
  - DELETE /integration-slack/incidents/{incident_id}/notification_channels/{channel_id}

### 2024-12-05
- Added support for `filter_type=account` to `/webhook_subscriptions`.

### 2024-11-25
- Added support for the `iag_fields` property to `/alert_grouping_settings` when using Intelligent Alert Grouping
- Updated the Service `alert_grouping_parameters` field to reflect that an Alert Grouping Setting reference will be returned for unsupported alert grouping configuration

### 2024-11-22
- Add `incident_type_ids` (array of obfuscated IDs) as a filter for `/analytics/raw/responders/:responder_id/incidents`

### 2024-11-21
- Add `incident_type_ids` (array of obfuscated IDs) as a filter for `/analytics/raw/incidents`

### 2024-11-18
- Introduced a new endpoint for analytics on PD Advance usage
  - `POST /analytics/metrics/pd_advance_usage/features`
- Added support for the `pd_advance_used` filter on `/analytics/metrics/incidents/all`

### 2024-11-08
- Introduced two new endpoints for managing OAuth delegations. In this initial release, this new functionality allows you to revoke a user's access to the mobile app
  - `DELETE /oauth_delegations`
  - `GET /oauth_delegations/revocation_requests/status`

### 2024-11-06
- Add `is_default` property to Workflow Integration Connection

### 2024-10-28
- Fixed descriptions for `POST /incidents/types/{type_id_or_name}/custom_fields/{field_id}/field_options` and `PUT /incidents/types/{type_id_or_name}/custom_fields/{field_id}/field_options/{field_option_id}`

### 2024-10-25
- Update the multi-update item limit in the Manage Alerts endpoint

### 2024-10-24
- Added `only_invocable_on_unresolved_incidents` field to Automation Actions endpoints.

### 2024-10-16
- Removed early access parameters from all status update notification rules endpoints; they are now in GA

### 2024-10-09
- Updated Incident Log Entries to include:
  - FieldValueChange
  - CustomFieldsValueChange

### 2024-10-07
- Added `incident_type_name` and `incident_type_id` to `analytics/raw/incidents` and `analytics/raw/incidents/:id`

### 2024-09-30
- Added endpoints for the configuration of the Jira Cloud Integration
  - `GET /integration-jira-cloud/accounts_mappings`
  - `GET /integration-jira-cloud/accounts_mappings/{id}`
  - `GET /integration-jira-cloud/accounts_mappings/{id}/rules`
  - `GET /integration-jira-cloud/accounts_mappings/{id}/rules/{rule_id}`
  - `POST /integration-jira-cloud/accounts_mappings/{id}/rules`
  - `PUT /integration-jira-cloud/accounts_mappings/{id}/rules/{rule_id}`
  - `DELETE /integration-jira-cloud/accounts_mappings/{id}/rules/{rule_id}`

### 2024-09-26
- Updated Incident endpoints to support Incident Types

### 2024-09-11
- Updated the [incident event webhook](https://developer.pagerduty.com/docs/db0fa8c8984fc-overview) to include the new Incident Type attribute.

### 2024-08-12
- Added endpoints for Workflow Integrations and Connections
  - `GET /workflows/integrations`
  - `GET /workflows/integrations/{id}`
  - `GET /workflows/integrations/connections`
  - `GET /workflows/integrations/{id}/connections`
  - `POST /workflows/integrations/{id}/connections`
  - `GET /workflows/integrations/{id}/connections/{id}`
  - `PATCH /workflows/integrations/{id}/connections/{id}`
  - `DELETE /workflows/integrations/{id}/connections/{id}`

### 2024-08-09
- Add OpenAPI array items' type specifications to response schema definitions
- Fix update Incident Workflow status code response
- Adding deprecation notice for alert grouping configuration via the Service resource. Alert Grouping Settings power a more robust version of alert grouping. All new alert grouping features will only be available via Alert Grouping Settings. This affects the following fields on the Service endpoints:

- `alert_grouping`
- `alert_grouping_parameters`
- `alert_grouping_timeout`

### 2024-07-22
- Added support for `dynamic_route_to` parameter to `/event_orchestrations/{orchestration_id}/router` endpoint
- Added support for `escalation_policy` parameter to `/event_orchestrations/{orchestration_id}/global` and `/event_orchestrations/services/{service_id}` endpoints

### 2024-07-10
- Add `is_disabled` query parameter and `is_disabled` response attribute to `GET /incident_workflows/triggers`, directly as _deprecated_.
These parameters have been returned but were not documented. Both query parameter and response attribute will be removed in later versions
of the API, and should not be used.

### 2024-06-17
- Corrected documentation of `PUT /incidents/{id}/alerts` endpoint
- Corrected documentation of `PUT /incidents/{id}/alerts/{alert_id}` endpoint

### 2024-06-13
- Implemented strict field validation for the `alert_grouping_parameters` object in the following endpoints:
  - `POST /services`
  - `PUT /services`

  A 400 error will be returned if extra or incorrect field names are included in this object.

### 2024-06-06
- Add a new 'unknown' value to the list of possible automation action invocation states
- Removed  `X-EARLY-ACCESS` header requirement for all Business Services (BIS) endpoints

### 2024-05-29
- Added `updated_after` filter to `POST /analytics/raw/incidents` endpoint
- Added `updated_at` column to `GET /analytics/raw/incidents/{id}` endpoint
- Added `updated_at` column to `GET /analytics/raw/incidents` endpoint

### 2024-05-08
- Added the query parameter `name` to the `GET /services` endpoint

### 2024-04-18
- Specified the maximum `limit` for List Incidents API

### 2024-04-15
- Added `action_id` parameter to Automation Actions invocation list
  endpoint, which filters results based on those associated with the specified action.
- Removed  `X-EARLY-ACCESS` header requirement for all Status Page endpoints

### 2024-04-12
- Added `webhook_subscriptions.read` scope to `GET /webhook_subscriptions` endpoint
- Added `webhook_subscriptions.read` scope to `GET /webhook_subscriptions/{id}` endpoint
- Added `webhook_subscriptions.write` scope to `POST /webhook_subscriptions` endpoint
- Added `webhook_subscriptions.write` scope to `PUT /webhook_subscriptions/{id}` endpoint
- Added `webhook_subscriptions.write` scope to `DELETE /webhook_subscriptions/{id}` endpoint
- Added `webhook_subscriptions.write` scope to `POST /webhook_subscriptions/{id}/enable` endpoint
- Added `webhook_subscriptions.write` scope to `POST /webhook_subscriptions/{id}/ping` endpoint

### 2024-04-04
- Updated the `escalation_policy_id` and `escalation_policy_name` columns at the `analytics/raw/incidents` and `analytics/raw/incidents/:id` endpoints to respect the escalation policy used in the incident as it changes. Previously these values showed the escalation policy associated with the incident's service. This change is also reflected in the aggregate Analytics endpoints.

### 2024-04-02
- Added documentation for managing Cache Variables for Global Event Orchestrations and Service Event Orchestrations
- Updated documentation around allowed values for warnings returned by Event Orchestrations and included examples

### 2024-04-01
- Added `joined_user_ids`, `joined_user_names`, and `active_user_count` columns to `analytics/raw/incidents` and `analytics/raw/incidents/:id`

### 2024-03-19
- Added addtional clarification for the different allowed values of event priorities when configuring Slack service connections.

### 2024-03-13
- Marked `alert_creation` within the service model as deprecated and add knowledge base reference for end-of-life documentation.

### 2024-03-07
- Added an `acknowledgment_count` column to `analytics/raw/incidents` and `analytics/raw/incidents/:id`

### 2024-03-06
- Added `acknowledged_user_ids`, `acknowledged_user_names`, `assigned_user_ids`, and `assigned_user_names` columns to `analytics/raw/incidents` and `analytics/raw/incidents/:id`

### 2024-02-26
- Added documentation for adding Incident Custom Field updates to Global Event Orchestration
- Added documentation for adding Incident Custom Field updates to Service Event Orchestration

### 2024-01-31
- Added external status page endpoints
  - `GET /status_pages`
  - `GET /status_pages/{id}/impacts`
  - `GET /status_pages/{id}/impacts/{impact_id}`
  - `GET /status_pages/{id}/services`
  - `GET /status_pages/{id}/services/{service_id}`
  - `GET /status_pages/{id}/severities`
  - `GET /status_pages/{id}/severities/{severity_id}`
  - `GET /status_pages/{id}/statuses`
  - `GET /status_pages/{id}/statuses/{status_id}`
  - `GET /status_pages/{id}/posts`
  - `POST /status_pages/{id}/posts`
  - `GET /status_pages/{id}/posts/{post_id}`
  - `PUT /status_pages/{id}/posts/{post_id}`
  - `DELETE /status_pages/{id}/posts/{post_id}`
  - `GET /status_pages/{id}/posts/{post_id}/post_updates`
  - `POST /status_pages/{id}/posts/{post_id}/post_updates`
  - `GET /status_pages/{id}/posts/{post_id}/post_updates/{post_update_id}`
  - `PUT /status_pages/{id}/posts/{post_id}/post_updates/{post_update_id}`
  - `DELETE /status_pages/{id}/posts/{post_id}/post_updates/{post_update_id}`
  - `GET /status_pages/{id}/posts/{post_id}/postmortem`
  - `POST /status_pages/{id}/posts/{post_id}/postmortem`
  - `PUT /status_pages/{id}/posts/{post_id}/postmortem`
  - `DELETE /status_pages/{id}/posts/{post_id}/postmortem`
- Added `total_user_defined_engaged_seconds` and `mean_user_defined_engaged_seconds` columns to the following analytics endpoints:
  - `POST analytics/metrics/incidents/incidents/all`
  - `POST analytics/metrics/incidents/services`
  - `POST analytics/metrics/incidents/services/all`
  - `POST analytics/metrics/incidents/teams`
  - `POST analytics/metrics/incidents/teams/all`
  - `POST analytics/metrics/incidents/escalation_policies`
  - `POST analytics/metrics/incidents/escalation_policies/all`

### 2024-01-30
- Added four percentile metrics each for time to acknowledge and time to resolve to the `POST /analytics/metrics/incidents/all` endpoint.

### 2024-01-24
- Clarified documentation on several Incident Workflows resources
  - IncidentWorkflowStep inputs, inline_steps_inputs, outputs
  - IncidentWorkflowInlineStep inputs, inline_steps_inputs, outputs

### 2024-01-19
- Fixed inconsistencies with the Custom Fields `Field` entity

### 2024-01-16
- Added external status page subscriptions endpoints
  - `GET /status_pages/{id}/subscriptions`
  - `POST /status_pages/{id}/subscriptions`
  - `GET /status_pages/{id}/subscriptions/{subscription_id}`
  - `DELETE /status_pages/{id}/subscriptions/{susbcription_id}`

### 2023-12-14
- Added `not_invocation_state` parameter to Automation Actions invocation list
  endpoint, which filters results based on those NOT in the specified state

### 2023-12-12
- Added Templates Fields endpoint:
  - `GET /templates/fields`

### 2023-11-29
- Added support for Incident Workflows inline steps inputs

### 2023-11-23
**Importing PagerDuty OpenAPI Specs into Postman**
- See Postman's [documentation](https://learning.postman.com/docs/integrations/available-integrations/working-with-openAPI/) on integrating Postman with OpenAPI
- Use [this URL](https://raw.githubusercontent.com/PagerDuty/api-schema/main/reference/REST/openapiv3.json) in the OpenAPI import tool
- The "Run in Postman" button was removed in favor of this more concrete workflow.

### 2023-11-13
- Documented `overflow` query parameter in `GET /schedules/{id}`

### 2023-11-06
**2023 REST API Rate Limiting Refresh**

The PagerDuty REST API uses rate limits to provide a consistent experience for all of our customers. As we have grown up, these limits have grown with us; sometimes in undocumented or difficult to understand ways.

Today we are announcing the upcoming rollout of a [refreshed rate limiting system](https://developer.pagerduty.com/docs/72d3b724589e3-rest-api-rate-limits) for the PagerDuty REST API. The primary goal of this refresh is to provide you with a more predictable and better documented set of rate limits. We are also delivering a new API feature for your application to more easily interact with the rate limits.

**Will my application change?**

In most cases, your application should experience similar or more generous rate limits than it does today. However, rate limiting can be complicated and there will be some exceptions based on your particular usage pattern.

If your application never experiences rate limiting today OR your code already gracefully responds to `429` HTTP response codes, you are likely already prepared.

**How to prepare?**

If your application is mission critical and does not gracefully handle rate limiting today; the most important change you can make is to start responding to `429` response codes by slowing down your request rate.

The refreshed rate limiting system also includes new rate limiting headers on HTTP responses from our REST API. These headers
will inform clients about their current rate limiting status.

Along with today's announcement we are enabling these new headers on requests that were evaluated by the new rate limiting system in a _passive mode_. You will not see these headers on all of the `429` responses you receive while the old system is still active. You may also see `200` responses where the headers indicate you have `0` remaining requests. These headers may be used to collect client-side telemetry about how close your application is getting to the new rate limiting system.

See the [REST API Rate Limits](https://developer.pagerduty.com/docs/72d3b724589e3-rest-api-rate-limits) page for best practices and more about the new rate limiting headers.

**When will this happen?**

The new rate limit headers are available for your applications to begin consuming today. Over the coming weeks we will begin enforcing these new limits, retiring the old system, and returning `429` responses when the limits are reached.

See the [REST API Rate Limits](https://developer.pagerduty.com/docs/72d3b724589e3-rest-api-rate-limits) page for more information.

### 2023-11-14
- Added Alert Grouping Settings endpoints:
  - `GET /alert_grouping_settings`
  - `POST /alert_grouping_settings`
  - `GET /alert_grouping_settings/{id}`
  - `PUT /alert_grouping_settings/{id}`
  - `DELETE /alert_grouping_settings/{id}`

### 2023-11-03
- Added new Analytics endpoints
  - `POST /analytics/raw/responders/{responder_id}/incidents`
  - `POST /analytics/metrics/responders/teams`
  - `POST /analytics/metrics/responders/all`
  - `POST /analytics/metrics/incidents/escalation_policies`
  - `POST /analytics/metrics/incidents/escalation_policies/all`
  - `POST /analytics/metrics/incidents/services/all`
  - `POST /analytics/metrics/incidents/teams/all`
- Added new escalation/reassignment metrics and filters to existing endpoints
- Removed  `X-EARLY-ACCESS` header requirement for all Analytics endpoints

### 2023-09-20
- Added `incident_workflow_reference` as possible agent type for Automation Action Invocation resources.

### 2023-09-18
- Removed Early Access warning from `POST /services/{id}/rules/convert`

### 2023-09-06
- Updated `service.html_url` field from `/services/{id}` to `/service-directory/{id}`.
- Updated `maintenance_window.html_url` field from `/maintenance_windows#/show/{id}` to `/service-directory/maintenance-windows/{id}`.

### 2023-09-01
-  Clarify sort order of timings attribute on automation action invocations

### 2023-08-23
- Added documentation to all Analytics endpoints for supported time zone formats

### 2023-08-29
- Added Standards endpoints:
  - `GET /standards`
  - `PUT /standards/:id`
  - `GET /standards/scores/{resource_type}`
  - `GET /standards/scores/{resource_type}/{id}`

### 2023-06-20
- Added documentation for including the `migrated_*` properties into the List Service's Event Rules endpoint response
- Added documentation for including the `migrated_*` properties into the Get the Service Orchestration for a Service endpoint response

### 2023-06-13
- Remove `X-EARLY-ACCESS` header for `/incidents/custom_fields` and `/incidents/:id/custom_fields` endpoints
- Added documentation for the Team `default_role` attribute, for public/private teams.
- Removed documentation for the Team `parent` attribute, since that is part of the team hierarchy feature which is still in EA.
- Added an API to convert a Service's Event Rules into equivalent Service Event Orchestration rules:
  - `POST /services/{id}/rules/convert`

### 2023-06-12
- Updated automation actions action API update endpoint to make previously mandatory fields be optional

### 2023-05-31
- Added services.read scope to `GET /business_services/:id/supporting_services/impacts`

### 2023-05-25
- Added services.read scope to `GET /business_services/priority_thresholds`
- Added services.write scope to `DELETE /business_services/priority_thresholds`
- Added services.write scope to `PUT /business_services/priority_thresholds`
- Added services.read scope to `GET /business_services/impacts`
- Added services.read scope to `GET /business_services/impactors`
- Added incidents.read scope to `GET /incidents/{id}/business_services/impacts`
- Added incidents.write scope to `PUT /incidents/{id}/business_services/impacts`

### 2023-05-22
- Added status_dashboards.read scope to `GET /status_dashboards`
- Added status_dashboards.read scope to `GET /status_dashboards/{id}`
- Added status_dashboards.read scope to `GET /status_dashboards/{id}/service_impacts`
- Added status_dashboards.read scope to `GET /status_dashboards/url_slugs/{url_slug}`
- Added status_dashboards.read scope to `GET /status_dashboards/url_slugs/{url_slug}/service_impacts`

### 2023-05-16
- Updated automation actions runner API update endpoint to make previously mandatory fields be optional
- Added description details for runbook_base_uri parameter
- Refactored runner documentation to make the above changes possible

### 2023-05-15
- Refactored Early-Access endpoints for Custom Fields based on customer feedback
   - `GET /custom_fields`
   - `POST /custom_fields`
   - `GET /custom_fields/{id}`
   - `PUT /custom_fields/{id}`
   - `DELETE /custom_fields/{id}`

   - `GET /custom_fields/{id}/field_options`
   - `POST /custom_fields/{id}/field_options`
   - `PUT /custom_fields/{id}/field_options/{option_id}`
   - `DELETE /custom_fields/{id}/field_options/{option_id}`

   - `PUT /incidents/:id/custom_fields/values`
   - `GET /incidents/:id/custom_fields/values`
   - `GET /incidents/:id/?include[]=field_values`

### 2023-05-10
- Add `workflow_name_contains` query parameter to `GET /incident_workflows/triggers`

### 2023-05-08
- `resolved_at` and `updated_at` fields added to the Incident model in response payloads. Affects the following endpoints:
  - `GET /incidents`
  - `POST /incidents`
  - `PUT /incidents`
  - `GET /incidents/:incident_id`
  - `PUT /incidents/:incident_id`
  - `POST /incidents/:incident_id/snooze`
  - `PUT /incidents/:incident_id/merge`
  - `GET /incidents/:incident_id/alerts?include[]=incidents`
  - `GET /incidents/:incident_id/log_entries?include[]=incidents`
  - `GET /log_entries?include[]=incidents`
  - `GET /log_entries/:log_entry_id?include[]=incidents`

### 2023-04-19
- Audit records can be published with new actor types: `app_reference` and `api_key_reference`

### 2023-04-11
- Added Event Orchestration Global Rules APIs:
  - `GET /event_orchestrations/{orchestration_id}/global`
  - `PUT /event_orchestrations/{orchestration_id}/global`
- Added Event Orchestration Integration APIs:
  - `GET /event_orchestrations/{orchestration_id}/integrations`
  - `POST /event_orchestrations/{orchestration_id}/integrations`
  - `GET /event_orchestrations/{orchestration_id}/integrations/{integration_id}`
  - `PUT /event_orchestrations/{orchestration_id}/integrations/{integration_id}`
  - `DELETE /event_orchestrations/{orchestration_id}/integrations/{integration_id}`
  - `POST /event_orchestrations/{orchestration_id}/integrations/migration`
- Updated Event Orchestrations APIs so that requests using features the account is ineligible for return a 200 OK instead of 403 Forbidden
  - `warnings` added to response payload of:
    - `PUT /event_orchestrations/{orchestration_id}/global`
    - `PUT /event_orchestrations/{orchestration_id}/router`
    - `PUT /event_orchestrations/{orchestration_id}/unrouted`
    - `PUT /event_orchestrations/services/{service_id}`
- Restored OAuth scope enforcement for Classic User OAuth apps

### 2023-04-04
- Added EOL warning message on each of `/rulesets/` and `/services/{id}/rules` endpoints

### 2023-03-20
- Updated description of Escalation Policy teams field to include the limit (1) team per Escalation Policy.

### 2023-03-08
- Clarified the wording around the limits of `since` and `until` parameters for the oncall API.

### 2023-03-07
- Added optional `process_automation_node_filter` property to:
   - `POST /automation_actions/actions`
   - `PUT /automation_actions/actions/{id}`
   - `GET /automation_actions/actions`
   - `GET /automation_actions/actions/{id}`
   - `POST /automation_actions/actions/{id}/invocations`
   - `GET /automation_actions/invocations`
   - `GET /automation_actions/invocations/{id}`

### 2023-03-06
- Log entry types are now explicity listed as their attributes may differ. The list will now show on the following endpoints:
  - `GET /log_entries`
  - `GET /log_entries/{id}`
  - `GET /incidents/{incident_id}/log_entries`

### 2023-03-03
- Added optional `sort_by` to `GET /templates` query parameters to sort templates by `name` or `created_at` fields in a (`asc`/`desc`) order.

### 2023-03-02
- Update description of `IncidentWorkflowTrigger.condition` to more clearly describe the impact around triggers starting either when an incident is created, or when conditions are met

### 2023-03-01
- Fix example for `POST /customfields/fields/{id}/field_options` endpoint

### 2023-02-22
- Adding deprecation notice to Response Plays. Because Incident Workflows are a more robust and powerful version of Response Plays, we will be working to upgrade accounts from Response Plays to Incident Workflows, ultimately culminating in a Response Plays end-of-life in late 2023. This affects the following endpoints:
   - `GET /response_plays`
   - `POST /response_plays`
   - `GET /response_plays/{id}`
   - `PUT /response_plays/{id}`
   - `DELETE /response_plays/{id}`
   - `POST /response_plays/{id}/run`

### 2023-02-14
- Allow `default_value` when `required` is false for the following endpoints
   - `POST /customfields/schemas`
   - `PUT /customfields/schemas/{id}`
   - `POST /customfields/schemas/{id}/field_configurations`
   - `PUT /customfields/schemas/{id}/field_configurations/{configuration_id}`

### 2023-02-13
- Remove `X-EARLY-ACCESS` header warning from `/incident_workflows` endpoints

### 2023-02-10
- Removed `name` from `PUT /customfields/fields/{id}` request body.

### 2023-02-09
- Update `IncidentWorkflowTrigger.permissions.team_ids` (string[]) => `IncidentWorkflowTrigger.permissions.team_id` (string)

### 2023-02-08
- Specify valid `type` property values on `IncidentWorkflow`, `IncidentWorkflowAction`, `IncidentWorkflowInstance`, `IncidentWorkflowStep` and `IncidentWorkflowTrigger`
- Add description to `steps` proprerty on `IncidentWorkflow`
- Specify `incident_workflow_instance.incident.id` is a required in `POST /incident_workflows/{id}/instances` request body
- Update `domain_name` and `name` property descriptions on `IncidentWorkflowAction`
- Remove currently unused `integration` as allowed enum value on `action_type` property on `IncidentWorkflowAction`

### 2023-02-03
- Fix type of `next_cursor` property on List Triggers and List Actions response bodies

### 2023-02-02
- Wording changes and typo correction for MS Teams Integration documentation
- Cleaned up the list of schemas in MS Teams Integration section

### 2023-02-02
- Added Early-Access endpoints for Custom Fields
   - `GET /customfields/fields`
   - `POST /customfields/fields`
   - `GET /customfields/fields/{id}`
   - `PUT /customfields/fields/{id}`
   - `DELETE /customfields/fields/{id}`

   - `GET /customfields/fields/{id}/schemas`

   - `GET /customfields/fields/{id}/field_options`
   - `POST /customfields/fields/{id}/field_options`
   - `GET /customfields/fields/{id}/field_options/{option_id}`
   - `PUT /customfields/fields/{id}/field_options/{option_id}`
   - `DELETE /customfields/fields/{id}/field_options/{option_id}`

   - `GET /customfields/schemas`
   - `POST /customfields/schemas`
   - `GET /customfields/schemas/{id}`
   - `PUT /customfields/schemas/{id}`
   - `DELETE /customfields/schemas/{id}`

   - `GET /customfields/schemas/{id}/field_configurations`
   - `POST /customfields/schemas/{id}/field_configurations`
   - `GET /customfields/schemas/{id}/field_configurations/{configuration_id}`
   - `PUT /customfields/schemas/{id}/field_configurations/{configuration_id}`
   - `DELETE /customfields/schemas/{id}/field_configurations/{configuration_id}`

   - `POST /customfields/schema_assignments`
   - `GET /customfields/schema_assignments`
   - `DELETE /customfields/schema_assignments/:id`

   - `PUT /incidents/:id/field_values`
   - `GET /incidents/:id/field_values`
   - `GET /incidents/:id/field_values/schema`
   - `GET /incidents/:id/?include[]=field_values`

### 2023-01-30
- Add `permissions` property to `IncidentWorkflowsTrigger` entity schema

### 2023-01-27
- Update Template API Documentation
  - Change render path to  /template/{id}/render, add `external` to request body and make `status_update.message` optional.
  - Add `template_type` filter to LIST endpoint
  - Remove Early Access flags

### 2023-01-26
- Update `GET /incident_workflows/triggers` endpoint to use cursor pagination
- Update `GET /incident_workflows/triggers` endpoint to include sort_by query parameter
- Update `GET /incident_workflows/actions` endpoint to use cursor pagination
- Remove `IncidentWorkflowAction.invoke_url` property
- Rename `IncidentWorkflowActionInput.default_value_serialized` property to `default_value`
- Rename `ActionInvocation.Inputs[].serialized_value` property to `value`
- Remove `IncidentWorkflowTrigger.workflow_id` and `IncidentWorkflowTrigger.workflow_name` properties
- Update `IncidentWorkflowTrigger.workflow` property to be a proper ResourceReference

### 2023-01-23
- Added `POST /incident_workflows/{id}/instances` endpoint

### 2023-01-16
- Added `POST /integration-ms-teams/incidents/{incident_id}/meeting` endpoint

### 2023-01-12
- Added optional `query` querystring parameter to `GET /incident_workflows`
- Added `DELETE /incident_workflows/{id}` endpoint

### 2023-01-09
- Added `GET /analytics/raw/incidents/{id}/responses` to the Analytics API

### 2022-12-22
- Added Early Access Incident Workflows endpoints including Triggers and Actions
- `GET /incident_workflows`
- `POST /incident_workflows`
- `GET /incident_workflows/{id}`
- `PUT /incident_workflows/{id}`
- `GET /incident_workflows/actions`
- `GET /incident_workflows/actions/{id}`
- `GET /incident_workflows/triggers`
- `POST /incident_workflows/triggers`
- `GET /incident_workflows/triggers/{id}`
- `PUT /incident_workflows/triggers/{id}`
- `POST /incident_workflows/triggers/{id}/services`
- `DELETE /incident_workflows/triggers/{trigger_id}/services/{service_id}`

### 2022-12-20
- Removed `integrations` key from the example response and response schema of `GET /event_orchestrations/`
- Replaced `integration` key with `integrations` in the example response of `GET /event_orchestrations/{id}`

### 2022-12-16
- Removed early access parameters from all automation_access endpoints; they are
  now in GA

### 2022-12-08
Clarified for service post/put the null option for alert_grouping_parameters.type will shut grouping off

### 2022-11-18
 - Added Automation Action Team Management endpoints.
 - `GET /automation_actions/action/{id}/teams`
 - `GET /automation_actions/action/{id}/teams/{team_id}`

### 2022-11-17
- Added Automation Action Management endpoints.
- `GET /automation_actions/actions/{id}/services`
- `GET /automation_actions/actions/{id}/services/{service_id}`

### 2022-11-14
- Added Automation Action Runner Management endpoints.
- `GET /automation_actions/runners/{id}/teams`
- `GET /automation_actions/runners/{id}/teams/{team_id}`

### 2022-11-09
- Updated specs of Automation Action Runner Management endpoints.
- `GET /automation_actions/runners`
- `POST /automation_actions/runners`
- `GET /automation_actions/runners/{id}`
- `PUT /automation_actions/runners/{id}`

### 2022-11-10
- Added Automation Action Invocation endpoints.
- `GET /automation_actions/invocations`
- `GET /automation_actions/invocations/{id}`
- `POST /automation_actions/actions/{id}/invocations`

---
### 2022-11-07
- Added Automation Action Management endpoints.
- `GET /automation_actions/actions`
- `POST /automation_actions/actions`
- `GET /automation_actions/actions/{id}`
- `DELETE /automation_actions/actions/{id}`
- `PUT /automation_actions/actions/{id}`
- `POST /automation_actions/actions/{id}/services`
- `DELETE /automation_actions/actions/{id}/services/{service_id}`
- `POST /automation_actions/actions/{id}/teams`
- `DELETE /automation_actions/actions/{id}/teams/{team_id}`

Added new fields within `alert_grouping_settings` for configuring Intelligent Alert Grouping with a flexible time window.
  - `POST /services`
  - `PUT /services/{id}`
  - `GET /services`
  - `GET /services/{id}`

### 2022-11-03
- Added Automation Action Runner Management endpoints.
- `GET /automation_actions/runners`
- `POST /automation_actions/runners`
- `GET /automation_actions/runners/{id}`
- `PUT /automation_actions/runners/{id}`
- `DELETE /automation_actions/runners/{id}`
- `POST /automation_actions/runners/{id}/teams`
- `DELETE /automation_actions/runners/{id}/teams/{team_id}`

### 2022-10-27
- Fixed the wording of the `query` query parameter. Previously it said it filtered over tags when it was actually filtering over an object's name field.
- `GET /schedules`
- `GET /escalation_policies`
- `GET /extensions`
- `GET /users`
- `GET /teams`
- `GET /tags`
- `GET /services`
- `GET /response_plays`
- `GET /maintenance_windows`

### 2022-10-24

Added documentation of Flexible Licensing within the API to support querying for License and License allocation information along with creating and updating Users with specified Licenses.

This introduces three new API endpoints:

- `GET /licenses` for retrieving the list of Licenses an Account has purchased along with usage and availability counts
- `GET /license_allocations` for retrieving what Licenses are allocated to what Users
- `GET /users/:id/license` for retrieiving the License assigned to an individual User

Additionally, two endpoints have been updated to support Licensing behavior:

- `POST /users` for assigning a License to a User when it is first created
- `PUT /users/:id` for assigning a new License to an existing User

### 2022-10-20
Added information on upcoming changes to [OAuth token expiries](https://developer.pagerduty.com/docs/f14c5f7a16fd5-o-auth-2-0-authorization-code-grant-flow#token-expiries)

All OAuth clients registered prior to October 30th 2022 will have the following settings:

 - access token expiry of one year
 - refresh token expiry of one year

After October 30th 2022, all newly registered OAuth clients will have the following settings:

 - access token expiry of 30 days
 - refresh token expiry of 210 days
 - rolling refresh window of 3 years

After April 30th 2023, we will apply the new expiry settings to all OAuth clients.
### 2022-10-05
- Added Templates API documentation
### 2022-09-13
- Updated Alerts definition in API Concepts
### 2022-09-13
- Updated Create Orchestration API to reference the correct endpoint and remove `id` as a required param
### 2022-09-02
- Updated Flex Service API to reflect new changes to allow bulk changes in Fields and Field Schemas
### 2022-08-18
- Updated Audit Trails params description with the new restriction of a max duration of 31 days.

### 2022-06-06
- Updated 'outlier_incident' documentation link to point to new 'Outlier Incident' documentation
  - `GET /incidents/{id}/outlier_incident`

### 2022-06-01
- Added `integrations` as option for `include[]` query parameter to the Get a Service endpoint.
  - `GET /services/{id}?include[]=integrations`

### 2022-05-27
- Provide example for how to query multiple incident statues.

### 2022-05-20
- Added custom html email documentation for Status Updates.

### 2022-05-12
- Added product limit documentation for Incident Notes.

### 2022-05-10
- Removed ended layer in schedule create example to guide users away from creating schedules with layers that are no longer in effect.
  - `POST /schedules`

### 2022-05-10
- Added rate limiting details for the "Manage incidents" endpoint. Only 500 requests per minute are allowed.

### 2022-05-10
- Fixed capitalization in the following routes
  - `POST /{entity_type}/{id}/change_tags`
  - `GET /{entity_type}/{id}/tags`
  - `GET /tags`
  - `POST /tags`
  - `GET /tags/{id}`
  - `DELETE /tags/{id}`

### 2022-05-09
- Expanded the description for `alerts.body.details` to indicate that this data can also be formatted as a string (not just as a JSON object)
  - `GET /incidents/{id}/alerts`

### 2022-05-05
- Changed description for "Manage incidents" to reflect the lower maximum of changed incidents. Only 250 incidents may be updated at a time.
  - `PUT /incidents/`

### 2022-04-29
- Updated definitions for Event Orchestration endpoints to include Automation Actions:
  - `GET /event_orchestrations/services/{id}`
  - `PUT /event_orchestrations/services/{id}`
- Added open Incidents limit description to documentation for service creation and update
  - `POST /services`
  - `PUT /services/{id}`

### 2022-04-18
- Updated definitions for Analytics endpoints.

### 2022-03-21
- Added product limit documentation for Services, Business Services, and Service Dependencies.

### 2022-03-17
- Removed reference to an incorrect statement in the documentation indicating a `password` property is accepted when updating a user.
  - `PUT /users/{id}`

### 2022-02-23
- Added new fields for configuring Auto-Pause Notifications to Services endpoints
  - `POST /services`
  - `PUT /services/{id}`
  - `GET /services`
  - `GET /services/{id}`

### 2022-02-23
- Updated documentation for JIRA Integration Rules API to indicate the maximum number of rules.

### 2022-02-17
- Added new endpoints for reporting counts on Incident Pause usage for a given reporting period for the requesting account or scoped to a service within the account. Can scope paused incidents on `rules` and `auto_pause`
  - `GET /paused_incident_reports/counts`
- Added new endpoints gettting the 5 most recent alerts that were triggered after being paused and the 5 most recent alerts that were resolved after being paused for a given reporting period for the requesting account or scoped to a service within the account. Can scope paused incidents on `rules` and `auto_pause`
  - `GET /paused_incident_reports/alerts`

### 2022-02-11
- Added documentation for Event Orchestration
  - `GET /event_orchestrations/services/{service_id}/active`
  - `PUT /event_orchestrations/services/{service_id}/active`


### 2022-02-09
- Updated link to the `API Concepts` page across all API Documentation (164 occurances) to point to the correct page, this link has been broken since the migration to the new API Documentation platform.


### 2022-01-31
- Removed reference to an incorrect statement in the documentation indicating a `password` property is required for user creation.
  - `POST /users`

### 2022-01-26
- Added missing documentation for the `Images` field
  - `POST /change/enqueue`

### 2022-01-24
- Fix missing `From` header requirement on response play endpoints.
  - `POST /response_plays`
  - `PUT /response_plays/{response_play_id}`
  - `DELETE /response_play/{response_play_id}`

### 2022-01-22
- Added documentation for `urgency` query parameter for `GET /users/{user_id}/notification_rules` endpoint.

### 2022-01-14
- *BREAKING* Beginning November 2021, newly issued oauth tokens are no longer included in the `users/{id}/sessions` endpoints

### 2022-01-13
- Added documentation for Event Orchestration
  - `GET /event_orchestrations`
  - `POST /event_orchestrations`
  - `GET /event_orchestrations/{orchestration_id}`
  - `PUT /event_orchestrations/{orchestration_id}`
  - `DELETE /event_orchestrations/{orchestration_id}`
  - `GET /event_orchestrations/{orchestration_id}/router`
  - `PUT /event_orchestrations/{orchestration_id}/router`
  - `GET /event_orchestrations/{orchestration_id}/unrouted`
  - `PUT /event_orchestrations/{orchestration_id}/unrouted`
  - `GET /event_orchestrations/services/{service_id}`
  - `PUT /event_orchestrations/services/{service_id}`

### 2022-01-06
- Updated how since and until parameters work for schedules GET API

### 2021-12-01
- Added documentation for `custom_headers` as part of the `delivery_method` on a `subscription_webhook`

### 2021-11-30
- Added documentation for `incidents_responders` and `responder_requests` as part of Incident responses

### 2021-11-03
- Added `user` to Log Entry
- Added `notification` to Channel
- Added `conferenceAddress` to Notification

### 2021-09-06
- Added the authorization section for Slack Connections
- Added `notification_type` to `SlackConnection` model.
   - The field allows users to set which format of slack card they would like to receive.
   - The field has been added to all `/workspaces/{slack_team_id}/connections` endpoints' request and response schema.
   - The field has two options `responder` and `stakeholder`, and defaults to `responder` on `PUT` and `POST`

### 2021-07-26
- Added documentation for HandoffNotificationRules
  - `GET /users/{user_id}/oncall_handoff_notification_rules/`
  - `POST /users/{user_id}/oncall_handoff_notification_rules/`
  - `DELETE /users/{user_id}/oncall_handoff_notification_rules/`
  - `GET /users/{user_id}/oncall_handoff_notification_rules/{oncall_handoff_notification_rule_id}`
  - `PUT /users/{user_id}/oncall_handoff_notification_rules/{oncall_handoff_notification_rule_id}`

### 2021-07-26
- Removed requirement for teams ability to use `team_ids` filter
  - `POST /analytics/raw/incidents`
  - `POST /analytics/metrics/incidents/all`
  - `POST /analytics/metrics/incidents/services`
  - `POST /analytics/metrics/incidents/teams`

### 2021-06-29
- Updated documentation for Incident Notes now that the API can differentiate between User-created Notes and system-created Notes.
  - `GET /incidents/{id}/notes`

### 2021-06-28
- Removed limits for `team_ids` and `service_ids` filters
  - `POST /analytics/raw/incidents`

### 2021-06-14
- Removed Early-Access for Related Change Events endpoint
  - `GET /incidents/{id}/related_change_events`

### 2021-06-09
- Added new API endpoint that returns Outlier Incident information for a given incident on its Service.
  - `GET /incidents/{incident_id}/outlier_incident`

### 2021-05-18
- Fixed typos in Slack Integration API documentation
- Added `incident.status_update_published` event to Slack Connection

### 2021-05-10
- Wording changes for past incidents documentation

### 2021-05-06
- Added new API endpoints that provide the ability to create Slack specific Webhook Subscriptions (Slack Connections). These endpoints are used to manage mappings between Slack channels and PagerDuty Services and Teams.
  - `GET /workspaces/{slack_team_id}/connections`
  - `POST /workspaces/{slack_team_id}/connections`
  - `GET /workspaces/{slack_team_id}/connections/{connection_id}`
  - `PUT /workspaces/{slack_team_id}/connections/{connection_id}`
  - `DELETE /workspaces/{slack_team_id}/connections/{connection_id}`

### 2021-04-28
- Fix missing From header requirement on response play endpoints.
  - `GET /response_plays`
  - `GET /response_plays/{id}`

### 2021-04-23
- Removed Early Access for webhook-v3. `webhooks_early-access`

### 2021-04-22
- Added documentation on the new acive field for webhook_subscriptions.

### 2021-04-20
- Added includes to list schedules endpoint with an example
  - `GET /schedules`

### 2021-04-12
- Added subdomain as part of includes
  - `GET /users/me`

### 2021-04-12
- Added Early-Access endpoint for Related Change Events
  - `GET /incidents/{id}/related_change_events`

### 2021-04-01
- Added bulk overrides functionality to `PUT /schedules/{id}/overrides`. This deprecates the original single-override request/response schema and semantics. We will continue to support unmanaged clients using the deprecated schema and semantics.

### 2021-03-30
- Fix assignee response format for AssignLogEntry and EscalateLogEntry

### 2021-03-24
- Added documentation on setting filters and parsers for generic email inbound integrations


### 2021-02-24
- Removed Early Access for User Subscription endpoints. `usms-early-access`

### 2021-02-05
- Added one new Early-Access endpoint for enabling a webhook subscription
  - `POST /webhook_subscriptions/{id}/enable`

### 2021-02-03
- Added nine new Early-Access endpoints for business impact monitoring and management.
  - `GET /business_services/impactors`
  - `GET /business_services/{id}/impactors`
  - `GET /business_services/impacts`
  - `GET /business_services/{id}/supporting_services/impacts`
  - `GET /incidents/{id}/business_services/impacts`
  - `PUT /incidents/{id}/business_services/{business_service_id}/impacts`
  - `GET /business_services/priority_thresholds`
  - `PUT /business_services/priority_thresholds`
  - `DELETE /business_services/priority_thresholds`

- Added five new Early-Access endpoints for Status Dashboards
  - `GET /status_dashboards`
  - `GET /status_dashboards/{id}`
  - `GET /status_dashboards/url_slugs/{url_slug}`
  - `GET /status_dashboards/{id}/service_impacts`
  - `GET /status_dashboards/url_slugs/{url_slug}/service_impacts`

### 2021-01-19
- Added a new public endpoint for the Related Incidents.
  - `GET /incidents/{id}/related_incidents`

### 2021-01-18
- Documented Offset Pagination more clearly.

### 2021-01-08
- Added a new public endpoint for Past Incidents.
  - `GET /incidents/{id}/past_incidents`

### 2021-01-05
- Added response examples for audit records endpoints
  - `GET /users/{id}/audit/records`
  - `GET /teams/{id}/audit/records`
  - `GET /services/{id}/audit/records`
  - `GET /schedules/{id}/audit/records`
  - `GET /escalation_policies/{id}/audit/records`

### 2020-12-23
- Added 14 new Early-Access endpoints for Status Update subscription management.
  - `GET /business_services/{id}/account_subscription`
  - `DELETE /business_services/{id}/account_subscription`
  - `GET /business_services/{id}/subscribers`
  - `POST /business_services/{id}/subscribers`
  - `POST /business_services/{id}/unsubscribe`
  - `GET /incidents/{id}/status_updates/subscribers`
  - `POST /incidents/{id}/status_updates/subscribers`
  - `POST /incidents/{id}/status_updates/unsubscribe`
  - `GET /teams/{id}/notification_subscriptions`
  - `POST /teams/{id}/notification_subscriptions`
  - `POST /teams/{id}/notification_subscriptions/unsubscribe`
  - `GET /users/{id}/notification_subscriptions`
  - `POST /users/{id}/notification_subscriptions`
  - `POST /users/{id}/notification_subscriptions/unsubscribe`

### 2020-12-16
- Updated Cursor for the Analytics Raw Incidents endpoint to be an opaque/encoded string instead of an id.
- Added ability to order by seconds_to_resolve in the Analytics Raw Incidents endpoint.
- Added ability to specify the sort order (asc/desc) in the Analytics Raw Incidents endpoint.

### 2020-12-14
- Updated how Alert Grouping can be configured for Services using Services API. New field are backwards compatible.

### 2020-12-01
- Updated record-level audit trail record listing endpoints to indicate that a 402 Payment Required response can be returned for unentitled accounts. This now matches the account-level audit trail record listing endpoint's behavior.

### 2020-12-01
- Changed timestamp field from required to optional for Event V2 `/change/enqueue` endpoint.

### 2020-11-25
- Removed Early-Access Header for all Change Events endpoints.
- Removed Early-access requirements for all audit records APIs.

### 2020-11-17
- Updated date_range documentation to reflect the maximum (6 month) and default (1 month) durations we enforce.

### 2020-11-05
- *BREAKING* The Subscriptions API used to manage V3 webhooks is now the Webhook Subscriptions API. You can find the details in their new home under the "Webhooks" tag.
  - `GET /webhook_subscriptions`
  - `POST /webhook_subscriptions`
  - `GET /webhook_subscriptions/{id}`
  - `PUT /webhook_subscriptions/{id}`
  - `DELETE /webhook_subscriptions/{id}`
  - `POST /webhook_subscriptions/{id}/ping`

### 2020-11-03
- *BREAKING* Restricted the set of valid actions in the Audit records query

### 2020-10-28
- *BREAKING* Changed audit record params for `resource_types` to `root_resource_types`.

### 2020-10-27
- Added Early-Access endpoints for Change Events
  - `GET /change_events`
  - `GET /change_events/{id}`
  - `GET /services/{id}/change_events`
  - `PUT /change_events/{id}`

### 2020-10-22
- *BREAKING* Changed top level attribute for `resource` to `root_resource` in audit record schema.

### 2020-10-20
- Removed the Early-Access headers from all the Service-level Event Rules endpoints.

### 2020-10-15
- *BREAKING* Removed Business Services filter from all `/analytics` endpoints.
- Improved error messaging for all `/analytics` endpoints
- Added documentation for expected behavior of `Incident.assignments` and `Incident.acknowledgments`.

### 2020-10-13
- Clarified the process of getting authorization headers for IntegrationJiraService API
- Added Early-Access endpoints for the Subscriptions API used to manage V3 webhooks.

### 2020-10-05
- *BREAKING* Updated pagination for Early-Access Audit records endpoints.

### 2020-09-28
- *BREAKING* Temporarily removing early-Access endpoints around incident subscription management.
   - `GET /users/{id}/notification_subscriptions`
   - `POST /users/{id}/notification_subscriptions`
   - `POST /users/{id}/notification_subscriptions/unsubscribe`
   - `GET /incidents/{id}/status_updates/subscribers`
   - `POST /incidents/{id}/status_updates/subscribers`
   - `POST /incidents/{id}/status_updates/unsubscribe`

### 2020-09-17
- *BREAKING* Changed `total_assignment_count` metric to `mean_assignment_count` in `/analytics` Early Access endpoints.
- Added `up_time_pct` and `user_defined_effort_seconds` metrics to `/analytics` Early Access endpoints.
- Updated response examples and some definitions in `/analytics` Early Access Endpoints.

### 2020-09-16
- Add [Change Events](https://developer.pagerduty.com/docs/events-api-v2/send-change-events/) to Events API V2

### 2020-09-16
- Added Early-Access endpoints for Service-level Event Rules
   - `GET /services/{id}/rules`
   - `POST /services/{id}/rules`
   - `GET /services/{id}/rules/{rule_id}`
   - `PUT /services/{id}/rules/{rule_id}`
   - `DELETE /services/{id}/rules/{rule_id}`
- Added Early-Access `variables` field to Event Rule model.
- Added Early-Access `template` style extraction action to Event Rule model.

### 2020-09-15
- Clarified `status` on `POST /services` endpoint.

### 2020-09-08
- Fixed a lot of example requests and responses.

### 2020-09-02
- Added Audit Record description in API CONCEPTS document.
- Clarified in the descriptions of audit record endpoints that records are returned in lists.

### 2020-08-28
- Added Early-Access endpoint for audit trail records
   - `GET /services/{id}/audit/records`

### 2020-08-27
- Added Early-Access endpoint for audit trail records
   - `GET /escalation_policies/{id}/audit/records`

### 2020-08-27
- Documented [Events V2 integration](https://developer.pagerduty.com/docs/events-api-v2/overview/) type on `/services/{id}/integrations` endpoints.
    - Note: This existed previously and was missing from this documentation.

### 2020-08-24
- Clarified `contact_method` on various User Contact Method management endpoints.
- Clarified Notification Subscription endpoints current under the Early Access.

### 2020-08-18
- Added Early-Access endpoints for audit trail records
   - `GET /schedules/{id}/audit/records`

### 2020-08-12
- Added `conference_type` param to `ResponsePlay` model

### 2020-08-10
- Added documentation on `config` and `headers` options for webhooks v2.
- Added Request Examples with custom headers.

### 2020-08-07
- Updated models to include standard fields such as `id`, `type`, `summary`, `html_url`, and `self`.
- Fixed inconsistencies with the `Reference` model.

### 2020-08-06
- Added Early-Access endpoints for audit trail records
   - `GET /audit/records`
   - `GET /teams/{id}/audit/records`
   - `GET /users/{id}/audit/records`

### 2020-08-04
- Added 6 new Early-Access endpoints around incident subscription management.
    - `GET /users/{id}/notification_subscriptions`
    - `POST /users/{id}/notification_subscriptions`
    - `POST /users/{id}/notification_subscriptions/unsubscribe`
    - `GET /incidents/{id}/status_updates/subscribers`
    - `POST /incidents/{id}/status_updates/subscribers`
    - `POST /incidents/{id}/status_updates/unsubscribe`

### 2020-07-24
- Updated the request sample for `POST /extensions` and `PUT /extensions/{id}`.
- Clarified Content-Type header for all endpoints.

### 2020-07-10
- Updated filters for all 5 `/analytics/metrics` and `/analytics/raw` endpoints. The `business_service_ids` filter is added as a possible optional filter choice. This filter accepts an array, to allow filtering by multiple business service IDs.

### 2020-07-08
- Add limit to the number of incidents or alerts that can be updated in a single API call to multi-update (i.e. `PUT /incidents`) above which the client receives status 413.

### 2020-07-08
- Updated filters for all 5 `/analytics/metrics` and `/analytics/raw` endpoints. The `priority` filter is replaced by `priority_ids` and `priority_names` filters. Both of these new filters accept an array, to allow filtering by multiple priority IDs or names.

### 2020-07-01
- Added documentation for configuring JIRA integration via API

### 2020-06-29
- Updated required headers, and filters for `POST analytics/raw/incidents`, `POST analytics/metrics/incidents/all`, `POST analytics/metrics/incidents/services` and `POST analytics/metrics/incidents/teams`.
- Added `GET`, `DELETE`, and `PUT /users/{user_id}/status_update_notification_rules/{status_update_notitication_rule_id}`
- Added `GET`, `POST /users/{user_id}/status_update_notification_rules`

### 2020-06-22
- Document `POST extensions/{id}/enable` for extensions that are temporarily disabled.

### 2020-06-18
- Added `POST analytics/metrics/incidents/all`, `POST analytics/metrics/incidents/services` and `POST analytics/metrics/incidents/teams` endpoints for Early Access.

### 2020-06-17
- Moved `POST analytics/incidents` and `GET analytics/incidents/{id}` to `POST analytics/raw/incidents` and `GET analytics/raw/incidents/{id}`

### 2020-06-15
- Added `POST analytics/incidents` and `GET analytics/incidents/{id}` endpoints for Early Access.

### 2020-06-05
- Modified `optional_total` query param to `total` on the business service list endpoint.
- `optional_total` field will continue to be supported.

### 2020-06-01
- Added `suspend` event rule action to the API.

### 2020-05-29
- Added `GET /response_plays`, `POST /response_plays`, `GET /response_plays/{id}`, `PUT /response_plays/{id}`, and `DELETE /response_plays/{id}` endpoints.
- Updated Response Plays description in API CONCEPTS document.

### 2020-05-27
 - Documented `total` query parameter on paginated endpoints.

### 2020-05-19
 - Added a `PUT log_entries/{id}/channel` endpoint to enable updates to log entry channel details.

### 2020-05-12
 - Fix Schema of `/teams/{id}/members` endpoint to match reality of behaviour.

### 2020-04-30
 - Add `teams` field to `Schedule` model, which is supported for updates and included in responses.
 - Clarified Reference Model, `id` field is required.

### 2020-04-27
 - Document `include[]=temporarily_disabled` for extensions.

### 2020-04-24
 - Add `type` fields to `Log Entry` models.
 - Fixed issue with Postman build. New version available, and new ones will continue to be published with each new update here.

### 2020-04-21
 - Fixed model `type` fields in schema definitions.
 - Fix issues with Request Examples

### 2020-04-15
 - Updated all reference schemas to better match reality of API.
 - Added examples to all Request and Response body's that were missing them.

### 2020-04-15
 - Added Events V1 and Events V2 APIs.

### 2020-04-13
 - Modified response and request examples to match OpenAPI 3.0.1 schema

### 2020-04-09
 - Added a `GET /service_dependencies/technical_services/{id}` endpoint.
 - *BREAKING* `POST /service_dependencies/associate` was changed from 204 to 200 for successful changes.
 - *BREAKING* `POST /service_dependencies/disassociate` was changed from 204 to 200 for successful changes.
 - *Documentation Change* Fixed a mistake in the documentation. The `relationships` property in the request for `POST /service_dependencies/associate` and `POST /service_dependencies/disassociate` is an array and not an object.
 - *Documentation Change* The `service_dependencies` endpoints can now be found at the top level instead of under the `Business Services` section.

### 2020-04-06
 - Added new Rulesets endpoints

### 2020-04-01
 - Added `since` and `until` parameters to `GET /incidents/{id}/log_entries`.

### 2020-03-24
 - Added `teams` to all `/business_services` endpoints.

### 2020-03-23
 - Clarified language on `GET /tags` query parameter to better explain how matching happens.

### 2020-03-02
 - Add new Business Services endpoints

### 2020-02-26
 - `GET /oncalls OnCalls[].end` will now correctly respond `null` only when the user does not go off call.

### 2020-01-27
 - Clarified `POST /escalation_policies` description.

### 2020-01-10
- Added `on_call_handoff_notifications` to `EscalationPolicy` model.
  - The field allow users to set whether they would like on-call handoff notifications for escalation policies that have no attached services.
  - The field has been added to all `/escalation_policies` endpoints' request and response schema.
  - The field has two options `always` and `if_has_services`, and defaults to `if_has_services` on `PUT` and `POST`
