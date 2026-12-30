# SWIFT Sync log format

For a program that reads SWIFT Sync schedule files to report on an office. Admin only: this describes the change log.

## Opening a file

A `.swiftsync` file is JSON text compressed with gzip. Decompress it, then read the JSON. Each file is one office.

| Key | What it holds |
|---|---|
| `selectedOffice` | The office's name |
| `timestamp` | When the file was saved |
| `logFormat` | `2` for the format described here. Missing on older files. |
| `changeLog` | Every change made, oldest first |
| `dutyLog` | What happened each day, by date |
| `dutyArchive` | Daily records cleared by a counter reset, same layout as `dutyLog`. If a date is in both, use `dutyLog`. |
| `logPeople` | `{ empId: { name, title } }` for everyone ever on the roster, so an ID always has a name |
| `roles` | The office's assignments. `id` is used in `dutyLog`; `name` is used in positions and the change log. |

Dates are `YYYY-MM-DD`. Times are 24-hour `HH:MM`, except break and lunch times in `__shifts`, which are written like `9:30 AM`. `at` times are UTC.

## changeLog: what people changed

```json
{
  "id": "…", "batch": "…", "at": "2026-12-28T15:04:05.000Z",
  "acid": "JD01234", "who": "Office", "day": "2026-12-28",
  "type": "override", "action": "added",
  "empId": "…", "name": "Smith, Ann",
  "what": "Smith, Ann: put on Banker 10:00 AM–12:00 PM on …",
  "detail": { }
}
```

- `batch` is the same for everything that came from one edit: the change and everyone it moved.
- `who` is `Admin` when admin mode was on, otherwise `Office`.
- `day` is the day the change is for, not the day it was made. A change with no date of its own has the day the schedule was on.
- `action` is `added`, `removed` or `changed`.
- `what` is the sentence shown in the app. Use the other fields for reporting, because the wording can change.
- Entries made before `logFormat` 2 have only `at`, `acid`, `who`, `day` and `what`.

| `type` | Meaning | Main `detail` fields |
|---|---|---|
| `override` | Someone put on an assignment for a day or some hours | `assignment`, `allDay`, `start`, `end`, `swap` (`automatic`, `picked`, `none`), `withId`, `with`, `reason`, `repeats` |
| `move` | Someone's position on the current day changed because of the edit | `from`, `to`, `via`, `withId`, `with`, `forId`, `for` |
| `swap` | Someone's timed swaps on the current day changed | `before`, `after` (see `__steps`) |
| `time-off`, `call-out` | Time off, or called out | `allDay`, `start`, `end`, `reason` |
| `secondary-assignment` | A secondary assignment booked on the calendar | `allDay`, `start`, `end`, `task`, `where`, `reason` |
| `secondary-duty` | Secondary roles a person carries for the week | `from`, `to` (lists of names) |
| `week-assignment` | A person's assignment set for a whole week | `week`, `from`, `to` |
| `qualification` | An assignment selected or unselected on a card, or typing | `assignment`, or `field`, `from`, `to` |
| `group` | A person moved to another Schedule Group, Shift Group or Rotation Group | `level` (`schedule`, `shift` or `rotation`), `from`, `to`; `in` is the Shift Group for a `rotation` entry. The weekly turns are not logged. |
| `roster` | Added, removed, made inactive or active | The person's `title` (Schedule Group), `group` (Shift Group) and assignments, or `active` |
| `person` | Another change to a card: name, notes, frozen | `field`, `from`, `to` |
| `quota`, `settings` | Required and rotation numbers; office settings | `setting`, `from`, `to` |
| `counter`, `group-setup` | Counters; Schedule Groups, Shift Groups, Rotation Groups and priority order | In `what` only |
| `calendar` | Office closed, half days, blocked hours | `entries` |
| `schedule` | Day advanced or gone back, records reset | |
| `session` | File opened, user changed, admin sign-in and exit, all data cleared | `cleared` (the office and number of employees erased), only when all data was cleared. It is the first entry of the new log; the old log is erased. |

Repeating bookings have one entry for each day, plus one with `first`, `repeat` and `until`.

`move` and `swap` entries cover the day the schedule was on when the edit was made. For an edit to a later day, the result is in that day's `dutyLog` record.

## Group names

The app and the saved file use different words for the three levels:

| In the app | In the file |
|---|---|
| Schedule Group | `title` on a person or group (blank is Everyone, only in offices set up before the setup wizard asked for a Schedule Group); short names in `config.scheduleGroups` |
| Shift Group | `config.rotationGroups`; a person's `breakGroup` |
| Rotation Group | The shifts inside a Shift Group (`moreShifts`); a person's `shiftSeat` |

Entries made before December 29, 2026 say "title" for Schedule Group, "rotation group" for Shift Group and "shift" for Rotation Group. A title change was then a `person` entry.

## dutyLog: what each day ended up as

`dutyLog["2026-12-28"]` is written when the schedule is advanced past that day. Going back over a day removes it until it is advanced again. Closed days and supervisory staff are not recorded.

Keys that do not start with `__` are employee IDs. The value is a role `id`, or `T` typing, `U` unassigned, `O` out, `A` out all day on a secondary assignment.

| Key | What it holds |
|---|---|
| `__positions` | `{ empId: "Banker (Counter 12)" }`, the position at the start of the day |
| `__why` | `{ empId: { via, with, for, noSwap } }`, how they came to it (below) |
| `__steps` | `{ empId: [ { time, to, via, withId, back, unpaired } ] }`, timed swaps. `via` is `override` or `group`. `back` means returning to their own place. `unpaired` means nobody was there to swap with. |
| `__overrides` | `{ empId: [ { assignment, start, end, partner, reason } ] }`. Blank times mean all day. `partner` is an employee ID, `none` for no swap, or blank for automatic. |
| `__shifts` | `{ key: { group, shift, start, am, lunch, pm, end, people: [empId] } }`, who worked which Shift Group (`group`) and Rotation Group (`shift`, blank if there is only one), with that day's times |
| `__away` | `{ empId: { type, task, where, note } }`, all-day absences. `type` is `off`, `callout` or `alt` (secondary assignment). |
| `__parts` | `{ empId: [ { start, end, type, task, where, note } ] }`, part-day absences |
| `__secondary` | `{ empId: [role id] }`, secondary roles carried |
| `__calendar` | Office calendar entries for the day |
| `__recorded` | `{ at, acid }`, when the day was recorded and by whom |
| `__swaps` | The swaps as sentences, for display |

Days recorded before this version do not have `__why`, `__steps`, `__overrides`, `__shifts`, `__calendar` or `__recorded`.

`via` is one of:

| `via` | Meaning |
|---|---|
| `weekly` | Their assignment for the week |
| `typing` | Typing at a station |
| `override` | Put there by an override. `with` is who they swapped with. |
| `swap` | Gave up their place to an override. `with` is who took it. |
| `cover` | Covering an open place. `for` is who was out, if someone was. |
| `frozen` | Frozen in their position |
| `out`, `unassigned` | Out all day, or no station |

## Privacy

These files hold real names, call-outs, reasons and private notes. Treat an export or any report made from one as personnel information.
