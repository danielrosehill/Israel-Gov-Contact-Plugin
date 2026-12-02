---
name: jerusalem-mayor-office-inquiry
description: Write to the Jerusalem Mayor's office (לשכת ראש העיר, עיריית ירושלים) - draft the letter in Hebrew, collect the applicant's details (asking for their address), fill the office's official online inquiry form, hand the ID number and reCAPTCHA to the user, submit, and record the confirmation. Optional email copy to the office's address found via Hunter. Use on "write to the mayor", "escalate to the mayor's office", "pniya le-lishkat rosh ha-ir", "complain to Moshe Lion's office", or when 106 and department channels have gone unanswered.
---

# Jerusalem Mayor's office inquiry (פניות ציבור – לשכת ראש העיר)

The escalation route above 106 and the departments. The office publishes **no email address**: its own page
(`https://www.jerusalem.muni.il/he/city/mayor/`) links only to the form below ("לפניות אישיות לראש העיר לחצו כאן").

## Form

`https://www.jerusalem.muni.il/he/contactus/inquiry/?formtype=100` (title: "פניות ציבור - לשכת ראש העיר").
An older ASP version exists at `https://rrjeronlineformsgen.jerusalem.muni.il/default.asp?Type_complaint=100`
(3,800-character body); use the main one.

Fields as read from the DOM on 2026-12-02 (element `id` in brackets; `*` = required):

| Section | Label | id | Notes |
|---|---|---|---|
| פרטי הפונה | שם פרטי* | `cFirstName` | max 40 |
| | שם משפחה* | `cLastName` | max 40 |
| | אמצעי זיהוי* | `cType` | select: תעודת זהות / דרכון / ע.ר / ח.פ |
| | מספר זיהוי* | `cTZ` | max 12, with check digit. **The user types it**; never store it |
| כתובת הפונה | יישוב* | `cCity` | **autocomplete**: type, then click the suggestion |
| | רחוב* | `cStreet` | **autocomplete**, same; it clears if the city is re-picked after it |
| | מספר בית* | `cHouse` | |
| | מספר דירה | `cApt` | |
| | תא דואר | `cMail` | |
| פרטי יצירת קשר | מספר טלפון | `cPhone1` | digits only |
| | מספר טלפון נוסף | `cPhone2` | |
| | דואר אלקטרוני* | `cEmail` | max 40 |
| כתובת האירוע | יישוב | `cCity2` | pre-set to ירושלים, greyed |
| | רחוב | `cStreet2` | autocomplete |
| | מספר בית | `cHouse2` | |
| תיאור הפנייה | תוכן הפנייה* | `cBody` | **max 4,000 chars**; a counter "נותרו N תווים" below |
| | צירוף קובץ | `customFile` | up to 3 files: png, doc, pdf, tif, jpg, gif |
| | reCAPTCHA | – | **the user solves it** |
| | שליחה | `btnSubmit` | |

## Procedure

1. **Collect the applicant's details. Ask; don't guess:** first and last name in Hebrew, **home address (city,
   street, house, flat)**, phone, email, and the address the matter concerns, if it differs. Don't ask for the
   ID number in chat. The user types it into the form.
2. **Draft the letter in Hebrew**, formal register, under 4,000 characters (count it). Structure: לכבוד לשכת ראש
   העיר / הנדון / who is writing and why the office (other channels failed) / the facts, dated, with every
   reference number of earlier 106, department or FOI requests and what came of each / numbered requests (בקשות)
   / signature block with name, address and phone. Facts only, from the user's records. Measurements are
   stated with their instrument ("מד רעש ידני") and never dressed up as certified. Give the user an English gloss
   and get their OK on the text before filing.
3. **Fill the form** in the user's Chrome (claude-in-chrome). Plain `.value =` does not register; set values with
   the native setter and fire `input`/`change`/`blur`:
   ```js
   function setv(id,v){const e=document.getElementById(id);const p=e.tagName==='TEXTAREA'?HTMLTextAreaElement.prototype:e.tagName==='SELECT'?HTMLSelectElement.prototype:HTMLInputElement.prototype;Object.getOwnPropertyDescriptor(p,'value').set.call(e,v);['input','change','blur'].forEach(t=>e.dispatchEvent(new Event(t,{bubbles:true})));}
   ```
   Then **click the autocomplete suggestion** for `cCity`, `cStreet` and `cStreet2` (screenshot, click the
   matching line), city before street. Finally click into `cBody` and press a key (space, then Backspace) so the character counter
   updates. Check it shows 4000 minus the length.
4. **Hand over:** the user enters the ID number (`cTZ`) and solves the reCAPTCHA. Attach files only if the user
   chose them. A longer formal letter goes best as a PDF attachment (typeset with `rtl-skills:write-hebrew-letter`,
   Hebrew first, English edition after a page break, both dated in Gregorian and Hebrew), with the form body as
   a summary that ends "מצורף מכתב מפורט". Upload via the hidden `input[type=file]` (claude-in-chrome
   `file_upload`), then check the file name is listed under צירוף קובץ.
5. **Submit** (`שליחה`) once the user says so. Success replaces the form with (confirmed 2026-12-02):
   "תודה רבה על פנייתך. פנייתך הועברה בהצלחה לעיריית ירושלים בתאריך DD.MM.YYYY / מספר הפנייה שלך הוא:
   NNNN-NNNNNNN" (format `YYMM-` + 7 digits, the same series as 106). Screenshot it and save the text, the
   reference number, the exact body and the attached PDF with the user's case records. The reCAPTCHA expires after
   about two minutes; if the user ticked it early, the form shows "פג תוקף האימות" and they tick it again.
6. **Optional email copy.** Hunter (`hunter-io:domain-lookup` on `jerusalem.muni.il`, 2026-12-02) lists
   `mayor@jerusalem.muni.il` at confidence 86, but its sources are pages from about 2003 and the domain is not
   verified. Send only as a copy that says the form was filed, Hebrew RTL HTML via `rtl-skills`, and record
   whether it bounces.

## Follow-up

Expect an acknowledgement by email. If nothing arrives in 14 working days, chase through the same form, quoting the
first submission's date and any reference number. Further steps up: a city council member, the deputy mayor
holding the relevant portfolio, then the Public Complaints Commissioner (`.../residents/inquirynew/`, the city
ombudsman).
