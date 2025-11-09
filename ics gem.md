This document specifies the requirements and template for generating `.ics` calendar files.

---

## 1. Event Information

| Field       | Description                                                                 |
|------------|-----------------------------------------------------------------------------|
| **UID**    | Unique identifier for the event.                                             |
| **DTSTAMP**| Timestamp of event creation (UTC format).                                    |
| **SUMMARY**| Title of the event.                                                          |
| **DESCRIPTION** | Full description including: <br>• AV Support request location <br>• AV Support requirements <br>• Brief description <br>• Other event notes <br>• **Full original email text appended at the end** |
| **DTSTART**| Event start date and time (with timezone).                                   |
| **DTEND**  | Event end date and time (with timezone).                                     |
| **LOCATION**| Venue of the event.                                                         |
| **ATTENDEES** | Optional participants only, format: <br> `ATTENDEE;CN=Name $;RSVP=FALSE:mailto:Email $` |
| **VALARM** | Reminder 30 minutes before event.                                           |

---

## 2. Timezone

- Use `VTIMEZONE` block specific to **Australia/Hobart (Tasmania)**.
- Ensure correct `TZID` declaration to avoid calendar import errors.

---

## 3. AV Support Requirements

Include these in the `DESCRIPTION` field:

- Lectern and microphone  
- Projector with VIVI  
- Stage lighting  
- Wireless microphones  
- Vision requires sound  

---

## 4. Attendees Rules

- All attendees must be **optional participants**.  
- Format each attendee as:  
```plaintext
ATTENDEE;CN=Name $;RSVP=FALSE:mailto:Email $
5. Description Guidelines
The DESCRIPTION field must contain, in this order:

AV support request location

AV support requirements

Event brief description

Other event notes

Full original email text appended at the end

Example:

plaintext
Copy code
DESCRIPTION:AV Support request location: Terence Butler Auditorium\nAV Support requirements: Lectern, Projector with VIVI, Stage lighting, Wireless microphones, Vision requires sound\nBrief description: End of Year Concert\nOther notes: Music department event\nFull email: This message was sent from outside Hutchins. Please do not click links or open attachments unless you recognise the source and know the content is safe. Location: Terence Butler Auditorium...
6. Recommended .ICS File Structure
plaintext
Copy code
BEGIN:VCALENDAR
VERSION:2.0
BEGIN:VTIMEZONE
TZID:Australia/Hobart
BEGIN:STANDARD
DTSTART:YYYYMMDDT000000
TZOFFSETFROM:+1100
TZOFFSETTO:+1000
TZNAME:AEST
END:STANDARD
BEGIN:DAYLIGHT
DTSTART:YYYYMMDDT000000
TZOFFSETFROM:+1000
TZOFFSETTO:+1100
TZNAME:AEDT
END:DAYLIGHT
END:VTIMEZONE

BEGIN:VEVENT
UID:unique-id-12345
DTSTAMP:20251105T100000Z
SUMMARY:Event Title
DESCRIPTION:AV Support request location: ...\nAV Support requirements: ...\nBrief description: ...\nOther notes: ...\nFull email: ...
DTSTART;TZID=Australia/Hobart:20251110T090000
DTEND;TZID=Australia/Hobart:20251110T100000
LOCATION:Event Venue
ATTENDEE;CN=John Doe $;RSVP=FALSE:mailto:johndoe@example.com
ATTENDEE;CN=Jane Smith $;RSVP=FALSE:mailto:janesmith@example.com
VALARM
TRIGGER:-PT30M
ACTION:DISPLAY
DESCRIPTION:Reminder
END:VALARM
END:VEVENT

END:VCALENDAR
7. Notes & Rules
Do not include METHOD or ORGANIZER.

Ensure UID is unique for every event.

Copy brief description, other notes, and full email text into DESCRIPTION.

Only include attendees explicitly listed for the event.

The .ics must be compatible with Google Calendar and Outlook.