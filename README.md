# UAE Dental Clinic WhatsApp Booking Bot

Built by **Nihal Singh Rai**, Automation Developer · [Portfolio](https://nihalsinghrai.github.io) · [GitHub](https://github.com/nihalsinghrai) · [LinkedIn](https://www.linkedin.com/in/nihalsinghrai/)

Patients message your clinic on WhatsApp, and this n8n workflow takes care of the rest: booking a slot, asking the admin to confirm, answering common questions, and flagging emergencies. Google Sheets holds the data and Google Calendar holds the appointments. It works in both English and Arabic, and the repo includes a ready-to-copy Sheets template so you don't start from scratch.

**بوت حجز المواعيد عبر واتساب لعيادات الأسنان في الإمارات**

يتواصل المرضى مع العيادة عبر واتساب، ويتولى سير العمل في n8n الباقي: حجز الموعد، وطلب موافقة الإدارة، والرد على الأسئلة الشائعة، والتنبيه في حالات الطوارئ. تُحفظ البيانات في جداول Google ويُدار الموعد في تقويم Google. يعمل بالعربية والإنجليزية، ويتضمن المستودع قالبًا جاهزًا للنسخ حتى لا تبدأ من الصفر.

**Topics:** `n8n` `whatsapp` `whatsapp-business-api` `dental-clinic` `uae` `arabic` `english` `google-sheets` `automation`

## What's included

| File | Purpose |
|---|---|
| `UAE_Dental_WhatsApp_Template.json` | The n8n workflow (95 nodes). Import into n8n. |
| `UAE_Dental_Clinic_Template.xlsx` | Google Sheets template with all required tabs, headers, sample rows and dropdowns. |
| `README.md` | This file. |

## Features

- Patient booking flow: service, date, slot, name, then admin confirmation
- Admin approval or rejection of bookings and cancellations from WhatsApp
- Slot holds with expiry, so two patients cannot book the same slot
- AI assistant for FAQs (clinic hours, address, fees), with human handoff
- Emergency keyword and AI detection, with alerts to admins
- Duplicate message protection (Processed_Messages tab)
- Audit log of admin actions
- Google Calendar event creation for confirmed bookings

## Prerequisites

- An n8n instance (self-hosted or cloud)
- A Meta WhatsApp Business account with a phone number and a WhatsApp Trigger webhook
- A Google account with Google Sheets and Google Calendar access
- An OpenAI API key (or n8n AI gateway credits)

## Setup

### 1. Create the Google Sheet

1. Open `UAE_Dental_Clinic_Template.xlsx` and upload it to Google Drive, or use File > Import in Google Sheets.
2. Keep the tab names and headers exactly as they are. The workflow reads them by name.
3. Fill in:
   - **Services:** your services, durations and prices from `price_from_aed`
   - **Slots:** your available slots (`status` = `FREE`)
   - **FAQ:** clinic hours, address and other answers
   - **Admins:** your admin WhatsApp number(s) in `+971XXXXXXXXX` format, with no spaces
4. Delete the yellow sample rows before going live.
5. Leave these tabs empty; the workflow fills them: `Bookings`, `Sessions`, `Processed_Messages`, `Audit_Log`, `Emergency_Logs`.
6. Copy the Sheet ID from the URL (the part between `/d/` and `/edit`).

### 2. Import the workflow into n8n

1. In n8n, go to **Workflows > Import from file** and select `UAE_Dental_WhatsApp_Template.json`.
2. Replace these placeholders in the nodes:

| Placeholder | Replace with |
|---|---|
| `{{GOOGLE_SHEET_ID}}` | Your Google Sheet ID |
| `{{WHATSAPP_PHONE_NUMBER_ID}}` | Your WhatsApp Business phone number ID from Meta |
| `{{CLINIC_NAME}}` | Your clinic's name |
| `{{CITY}}` | Your city |
| `{{OWNER_EMAIL}}` | Your contact email |
| `{{CREDENTIAL_ID}}` | Re-select the credential in each node after import |
| `{{WEBHOOK_ID}}`, `{{WORKFLOW_ID}}`, `{{INSTANCE_ID}}`, `{{VERSION_ID}}` | Leave as is or remove; n8n generates these on import |

3. Connect credentials for:
   - Google Sheets (OAuth2)
   - Google Calendar (OAuth2)
   - WhatsApp Business Cloud and WhatsApp Trigger
   - OpenAI (or AI gateway)

### 3. Activate

1. Set the WhatsApp Trigger webhook in your Meta app to the URL n8n shows.
2. Send a test message from a patient number and check that the flow replies.
3. Activate the workflow.

## Status values

| Tab | Column | Values |
|---|---|---|
| Slots | `status` | `FREE`, `HOLD`, `BOOKED` |
| Bookings | `status` | `PENDING_ADMIN`, `CONFIRMED`, `CANCELLED` |
| Bookings | `cancel_decision` | `CANCEL_REJECTED` (blank otherwise) |
| Sessions | `state` | `IDLE`, `ASK_NAME`, `ASK_SERVICE`, `ASK_DATE`, `ASK_SLOT`, `WAIT_ADMIN`, `WAIT_CANCEL_REASON`, `WAIT_CANCEL_ID` |

`Admins.role` is a label only and is not used in the workflow logic.

## Privacy and compliance

- This is a template. Do not put real patient data in a public copy of the sheet.
- Patient health data is sensitive under UAE health data rules. Store it only in your own, access-controlled sheet.
- Review consent fields (`consent_marketing`, `consent_service_at`) against your local requirements before use.

## Customising

- **Language:** FAQ and service names support English and Arabic (`service_name_ar`, `language`).
- **AI replies:** edit the system prompt in the `Dental Conversation AI` node. Keep the rules about not giving medical diagnoses.
- **Emergency keywords:** update the detection nodes to match your local terms.

## Limitations

- Slot holds expire on a timer; very high traffic may need a faster trigger.
- Google Sheets has row and API quota limits, so this suits a single clinic, not a large chain.
- The workflow was built for a single clinic and single WhatsApp number.

## Disclaimer

This template is provided as-is, without warranty. Test thoroughly with dummy data before using it with real patients. It is not medical advice, and it does not replace clinical judgement.

## License

MIT. See `LICENSE`.
