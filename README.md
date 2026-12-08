## Salon Lead Capture and Alert System

A demo automation built with n8n that captures salon enquiries, saves every
one in a Google Sheet, and alerts the owner on Telegram when a big enquiry
arrives.

## What it does
Every enquiry submitted through an online form is saved automatically in one
Google Sheet. Enquiries for big services, or group bookings, also send an
instant Telegram message, so the owner can call the customer right away.

## The problem it solves
Small salons receive enquiries from Instagram and their website, and the
owner can forget to reply or miss the big bookings among small questions.
This system puts every enquiry in one place and makes sure the valuable ones
are noticed straight away.

## How it works
Trigger: a customer submits the enquiry form (n8n Form Trigger).

Steps:
1. The form collects name, phone, service, group booking, preferred date,
   message and how the customer heard about the salon.
2. Every enquiry is saved as a new row in Google Sheets, with a timestamp.
3. A Switch node checks the enquiry and sends it down one of three routes.

Decision rule:
- Big: service is Braids, Wigs or Bridal Makeup, OR group booking is Yes.
  A Telegram alert is sent to the owner.
- Normal: service is Wash or Other. It is logged only, with no alert.
- Fallback: anything that matches neither rule sends a "needs review" alert,
  so no enquiry disappears silently.

The workflow logs first and decides second, so the Sheet is always complete,
even if an alert fails.

## Tools used
- n8n Cloud (Form Trigger, Google Sheets, Switch, Telegram, No Operation)
- Google Sheets
- Telegram Bot API (through the Telegram node)

## Screenshot
![Workflow canvas](https://drive.google.com/file/d/1FPJ3KBW0Xz0OMLYEHG74wWWou8gnNGKP/view?usp=drive_link)

## Demo video
[https://drive.google.com/file/d/1-24816PJCPkQ4i3NHsjZPq1aTZAjagm5/view?usp=drive_link]

## Testing
Tested with fake data only. Cases covered: a big service, a group booking on
a normal service, a normal service, an unmatched service (fallback), blank
optional fields, special characters and emoji in names, a non-numeric phone
entry, and a deliberately broken Telegram setting to confirm the enquiry is
still saved.

## Bugs found and fixed
1. **Phone numbers lost their leading zero.** Google Sheets treated them as
   numbers. Fixed by setting the Phone column to plain text.
2. **Field names did not match.** The form sent "Phone " with a trailing
   space, "Braid" instead of "Braids", and "Group booking" instead of
   "Group Booking". The Switch compares exact text, so these would have
   broken routing. Fixed by correcting the form labels and options.
3. **The Switch never matched.** I had typed "OR" as plain text inside one
   value. n8n read it as literal text. Fixed by using an expression with a
   Boolean "is true" check.
4. **The fallback alert was silent.** The Telegram node on that route had not
   been built, and Continue On Fail hid the problem. Fixed by building the
   node and reading the output panel.
5. **The alert node paused the workflow.** It was set to "Send message and
   wait for response" instead of "Send a text message". Fixed by changing the
   operation.

## What I would add next
- WhatsApp alerts (requires Meta business verification)
- A spam check on the public form
- A weekly summary of enquiries, and an error-alert workflow so failures are
  reported automatically

## Author
Samuel
[08022646328]
