# Event Context And Online Lookup

Use this when the uploaded result/certificate does not contain enough visual evidence, or when event/city details can make the poster more specific.

## Required Context

Extract or ask for:

- sport type
- event/activity name
- city/location
- year/date
- category, distance, division, or class
- personal result fields from the user's result source

If event name, city, or category is missing, tell the user those fields will improve route/course lookup and local poster details.

## Source Priority

1. User-uploaded certificate/result screenshot for personal data.
2. User-provided links or files.
3. Official event website, official result page, organizer page, course/map page.
4. Recognized sport/course platforms such as ITRA, Trace de Trail, Strava route pages, ride/run event pages, HYROX official pages, timing-result platforms.
5. General web/image search only for non-critical mood or city landmark references.

## Match Rules

Use online evidence only when at least two high-signal fields match:

- event/activity name
- city/location
- year/date
- category/distance/division
- organizer or venue

For route/course assets, prefer exact category match. If only a nearby category is found, mark it uncertain and do not present it as the user's exact course.

## Conflict Rules

- Personal finish data, rankings, bib, name, and category come from the user's certificate/result source unless the user confirms a correction.
- Online course distance/elevation may differ from certificate values; use it for visual course geometry/context, not to overwrite personal result data.
- If online evidence conflicts with the certificate, report both briefly and keep the certificate data on the poster.

## City And Venue Details

Use city/venue information to add lightweight local context:

- skyline or landmark line art
- venue label, country/city stamp, map pin, coordinate-like tag
- local terrain cue: mountain ridge, river, coast, stadium, gym floor, pool lanes, court lines

Do not invent a city or landmark. If uncertain, use generic terrain/venue elements instead.
