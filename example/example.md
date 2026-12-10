# manage_calendar_events example

This walks through the whole API, from permissions to attendees. A full working app
that does all of this on screen is in
[example/lib](https://github.com/lakshmanaprabhu/manage_calendar_events/tree/master/example/lib).

Before running it, add the calendar permissions described in the
[README](https://pub.dev/packages/manage_calendar_events#getting-started).

```dart
import 'package:flutter/material.dart';
import 'package:manage_calendar_events/manage_calendar_events.dart';

final calendarPlugin = CalendarPlugin();

Future<void> calendarDemo() async {
  // 1. Permissions
  if (!(await calendarPlugin.hasPermissions() ?? false)) {
    await calendarPlugin.requestPermissions();
    if (!(await calendarPlugin.hasPermissions() ?? false)) return;
  }

  // 2. Calendars: list them, or create a local one for your app
  final calendars = await calendarPlugin.getCalendars() ?? [];
  debugPrint('Found ${calendars.length} calendars');

  final calendarId = await calendarPlugin.createCalendar(
    calendarName: 'My App Calendar',
    color: Colors.blue,
  );
  if (calendarId == null) return;

  // 3. Create an event with a reminder 15 minutes before it starts
  final event = CalendarEvent(
    title: 'Team standup',
    description: 'Daily sync',
    startDate: DateTime.now().add(const Duration(hours: 1)),
    endDate: DateTime.now().add(const Duration(hours: 2)),
    reminder: Reminder(minutes: 15),
  );
  final eventId =
      await calendarPlugin.createEvent(calendarId: calendarId, event: event);
  if (eventId == null) return;

  // 4. Read events back
  final thisWeek = await calendarPlugin.getEventsByWeek(
    calendarId: calendarId,
    findDate: DateTime.now(),
  );
  debugPrint('Events this week: ${thisWeek?.length}');

  // 5. Update the event and its reminder
  event
    ..eventId = eventId
    ..title = 'Team standup (moved)';
  await calendarPlugin.updateEvent(calendarId: calendarId, event: event);
  await calendarPlugin.updateReminder(
    calendarId: calendarId,
    eventId: eventId,
    minutes: 10,
  );

  // 6. Attendees
  await calendarPlugin.addAttendees(
    eventId: eventId,
    newAttendees: [Attendee(name: 'Jane Doe', emailAddress: 'jane@example.com')],
  );
  final attendees = await calendarPlugin.getAttendees(eventId: eventId);
  debugPrint('Attendees: ${attendees?.map((a) => a.name).join(', ')}');

  // 7. Clean up. deleteCalendar only works on local calendars like this one,
  // never on a user's synced Google or iCloud calendar.
  await calendarPlugin.deleteEvent(calendarId: calendarId, eventId: eventId);
  await calendarPlugin.deleteCalendar(calendarId: calendarId);
}
```
