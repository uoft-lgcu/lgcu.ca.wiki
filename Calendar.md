# Source

The calendar is the existing graduate google calendar(s). These are stored in the gmail account gradroom568<span>@</span>gmail.com (ask another grad student for password). Initial incarnation of LGCU webpage version of the calendar includes: Grad Room (SS568) booking, Computer Lab (SS569) booking, LGCU Projector booking, Speakers/conferences/meetings/receptions, LGCU Birthdays, Holidays in Canada, and LGCU Event calendar (newly created for this purpose).

Events from a calendar will only display if the user has permission to view them. If the user does not have permission, the events from the non-accessible calendar will not appear, and a notification reading "Events from one or more calendars could not be shown here because you do not have the permission to view them." will appear at the top of the calendar image.

Public calendars will appear for everyone. These include:
* Speakers/conferences/meetings/receptions
* Holidays in Canada
* LGCU Event calendar

Non-public calendars will appear for those with permissions (i.e. individuals currently signed in to a gmail account the calendar has been shared with). These include:
* Grad Room (SS568) booking
* Computer Lab (SS569) booking
* LGCU Projector booking
* LGCU Birthdays

**Note:** I left calendars with their existing privacy status, but it might be worth discussing in a future LGCU meeting which calendars should be public/private. One idea might be to create redundancy, for instance, and have private and public versions of some calendars (e.g. LGCU events). There are pros and cons to both: private calendars we can have more details about events (e.g. links) given; public calendars don't require people to be logged in to a gmail account to view (and can also be visible to new/prospective students who haven't shared the calendar with themselves).

People viewing the calendar from the website can see events and copy events to their own calendar (if public or they have permissions), but cannot add events to the calendar or alter existing events.

**Note:** Gmail gets upset after too many sign-ins and will refuse to sign you in without access to the recovery email. This means no one can access the account until we track down who is the current recovery email for the account (usually a member of the LGCU executive) and get them to open things up again. It's super annoying. Therefore, don't habitually use the gradroom568 account for booking, etc., but instead sign in once and share the calendars you want with your own gmail account, so you can access them that way.

# Code

To alter the calendars shown, sign into the gmail account above and follow [the instructions from google](https://support.google.com/calendar/answer/41207?hl=en "Add a google calendar to your website").

The current code for the embedded website (with current settings and included calendars) is:

`<iframe src="https://calendar.google.com/calendar/embed?height=600&amp;wkst=1&amp;bgcolor=%23ffffff&amp;ctz=America%2FToronto&amp;src=Z3JhZHJvb201NjhAZ21haWwuY29t&amp;src=azcxbDQwcGszZDhlaTRpMnBhbXF2MGpqZWNAZ3JvdXAuY2FsZW5kYXIuZ29vZ2xlLmNvbQ&amp;src=cXRqcGRyNW85dTBzZzFwb2ltcnA5bWR2ZzBAZ3JvdXAuY2FsZW5kYXIuZ29vZ2xlLmNvbQ&amp;src=ZjI5aXRhNmlmNWRtZGRwMW9uaGl2cDAyMmtAZ3JvdXAuY2FsZW5kYXIuZ29vZ2xlLmNvbQ&amp;src=aDZmamV1aGZwNms5bTNvdWp1anVqNGpjaTRAZ3JvdXAuY2FsZW5kYXIuZ29vZ2xlLmNvbQ&amp;src=bGppOHBpcDJvcjR2dWE2bGYzc2tzNmoxMm9AZ3JvdXAuY2FsZW5kYXIuZ29vZ2xlLmNvbQ&amp;src=ZW4uY2FuYWRpYW4jaG9saWRheUBncm91cC52LmNhbGVuZGFyLmdvb2dsZS5jb20&amp;color=%233F51B5&amp;color=%230B8043&amp;color=%23F09300&amp;color=%23F09300&amp;color=%23D81B60&amp;color=%23B39DDB&amp;color=%23F4511E&amp;showTitle=0" style="border:solid 1px #777" width="800" height="600" frameborder="0" scrolling="no"></iframe>`