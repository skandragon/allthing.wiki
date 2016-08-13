##

Terminology:

Event:  The master thing.  For example, "Pennsic"
"Event Administrators" can make any change to the database.

EventInstance:  One instance of an event.  For instance, "Pennsic 45".
Events have locations, which are assigned to one or more Schedule.

Schedule:  A major section of an EventInstance.  For example, "Pennsic University".
These are tied to a specific EventInstance in some way.  Schedules have tracks.
Schedules are managed by a "schedule administrator" who can make changes to anything
on the schedule, including forcing particular things into locations outside their
normal track.

Track:  A subset of a Schedule.  For example, "Middle Eastern" track under the
"Pennsic University" schedule.  Tracks have "Locations" assigned to them from
their schedule.  "Track coordinators" manage the schedulable items under their
track by assigning locations and times for instances.

<<<this all needs work of course>>>

## Schema

While MongoDB is a schemaless database, it helps to define what we will put
in and expect to find.  This is hard to keep up to date, but we shall try,
right?

### Instances

Instances are the "base class" of all things that are assigned to a location
at some time.  Other than location and time, the fields required should
be minimal.

Each subclass of an instance will store scheduled items in a similar way.

    "instances": [
        {
            "starttime": "20160823T090000Z",
            "endtime": "20160823T100000Z",
            "location": "Blue Tent"
        }, {
            "starttime": "20160826T090000Z",
            "endtime": "20160826T100000Z",
            "location": "Blue Tent"
        }
    ]

For each item, "starttime" must come before "endtime".  If any fields are blank,
the instance is not scheduled.  UIs should present the partial data when
appropriate, but should not provide the instances in master schedules or
calendars.
