# Features

## Differences from "thing"

This project will duplicate the functionality available on
the current "thing" project, with notable changes:

* It needs to be designed such that it is easy to change the name of what
it is.  That is, while The Pennsic All-Thing may be great for Pennsic,
Gulf Wars and other SCA and non-SCA events may not like that name everwhere.

* It needs to be easy to add new event types.  Ideally, each event will
have some basic characteristics such as a name, description, times and
places.  However, other characteristics such as the Pennsic University
subject matter covered is specific to only one type of event, a scheduled
class event.

* Repeated events (this SAME thing occurs more than one time) must be
supported easily, and displayed in all cases in such a way to make it easy
to see this.  Additionally, sequences of events (part 1, part 2, part 3)
where it is expected that people attend from the start need to be easily
linked.

* Most of the work will be client-side.  Heavy lifting like PDF production
may remain server side, but written in Meteor.js and React.js, it should
push most of the UI work and avoid page reloads.

* Mobile friendly for Android and iOS devices.  While we won't make it
impossible to work on Windows phones or Blackberry devices, we won't
go far out of our way to support these either.  A native app is not out of
the question for the supported devices.

## So, what does it need to actually do?

This is a general feature list, not a priority ordered list.  It's
very ambitious.

### Definitions

* Event:  the thing that occurs, such as a specific class, meeting, or
battle.

* User:  Someone who has no or very limited access to administrative
functions.  They may have access to create personal items, or request
events of certain types.

* Event Coordinator:  Someone who has access to space, and may choose to schedule
events which fall under their domain into this space, at a time they choose.
They are also a User, and maintain all that functionality.

* Event Administrator:  Someone who has locations, and may choose to delegate
placement of Events into these spaces to Event Coordinators.  They may also
place Events into their spaces directly.  They are also an Event Coordinator,
and maintain all that functionality.

* Site Administrator:  They can do just about anything, including global
site configuration and maintenance.  They are in effect able to do anything,
but protections should be in place to require them to use this power on
purpose.  An example of this is if an Event were to be placed outside its
normal locations.  The system should allow this, but require a deliberate
decisions to be made to do it.

### Support Pennsic events

#### Things all event types share

* The general public may sign up for an account.  Local password, Facebook,
Twitter, and perhaps other 3rd party aignups may be allowed.

* Anyone with an account may create a personal calendar
and select events to place on it.
This should be in standard formats:  iCal, PDF, Excell, and CSV.
It should work and play well with Google Calendar,
desktop software, and mobile devices.

* Creation of events by some set of people.  Each type of event may have
a different group that may do this.  What data is gathered beyond the basics
is highly event specific.

* Placement of these events into locations and assigning times to them.
This is done by event-type specific coordinators, event-type administrators,
or global site administrators.  Locations may be restricted depending on
who is doing the assigning.  Eg, a coordinator may have access to a certain
subset of all event space.  An event-specific coordinator may have access
to all spaces available for their event type, while a site admin may have
access to all locations.

* Sometimes, events must be entered by one person but are logically owned
by another.  This needs thought.  Examples are list field events, where
it may not be required for someone to sign up to request an event, but
email about its scheduling may be sent to someone else, in addtion to the
coordinators for that event type.

* Limited formatting capability should be provided for titles and descriptions,
such as *bold*, _italic_, etc.

* As much as possible, event history should be mainained about changes.

* A change-list from point 1 to point 2 in time of all events of a given type
must be able to be produced.  e.g, "since the printing of the site book,
here are all the changes to date" and "site the printing of the site book,
here are all the changes for this date."

* Conflict of location, "instructor" other required-to-be-present people
must be presented during and after scheduling an event.  Example, PU class
"foo" and "bar" are taught by the same person, so they cannot both be at noon
on Monday.  Or, "foo" and "bar" are taught by the same person, but one is
in one area and the other is far from it, so scheduling back to back events
would conflict because of an area change (tavel time.)  Other types of
conflicts may be needed.

* Events can have an arbitrary tagging system applied. which must support
"any of these", "one of these", "zero or more of these", "at least one of these",
etc.  These are intended to replace University's current topic/sub-topic/culture
scheme with something more general.  In that context, "exactly one of these"
may be tag values that indicate the main topic, while "cultures" may be "zero
or more of these."

* Some tag type smay need to be disallowed by certain locations.  For example,
"loud" University classes may need special locations, or be forced into one
by someone with more authority.

* If the event type warrants, set-up and tear-down times must be included
for scheduling padding, but these times will not (generally) appear on any
printed schedule.  For example, a Performing Arts event may be a singer, who
needs 20 minutes prior and 20 minutes following to prepare and clean up the
area, for crowds to enter and leave, etc.

#### Pennsic University

* Allow Users to request a class.  Classes should have basically what is
asked for in "Thing".

* Classes taught previously, it should be able to be requested again for the
current year.  Basically, this means if a User taught a class in cy2012,
they can request it in cy2015.  This is done by bringing it up in a new
edit form, copying fields as possible, presenting warnings when something
does not directly map, and ensuring all required information is still
required prior to submission.

* Classes are assigned to a Track, which allows a Track Coordinator
(aka Event Coordinator) to place it into locations and time slots.

* Track coordinator room spaces are defined by Pennsic University admin.
Also, making someone a Track Coordinator or removing access may be done
by Pennsic University admin.

* Limited editing capability is given to a new class of Users:
Proofreaders.  They may edit certain fields, such as the title and
description.  PU Staff may assign this role to any User.  How many
proofreaders are required before something is "proofread" may be selected
as well, eg. 2.  This means once 2 proofreaders have said "yep, go with this"
without changes, it will be considered proofread.  If anyone changes these
items, it is no longer proofread, and the process begins again.

* Location-based sheets for per-day activities need to be created.

* Output suitable for the change/add/delete board must exist.

* Output suitable for the publishing in the Pennsic Independent must be
created.

#### Parties!

* Anyone can request one.

* Basics of where are pretty much locked in place, and generally so is the
time.

* Basic approval to be on this list is done by coordinators/admin although
the scheduling of them into spaces or times is generally not.

#### Courts

* Same bsaic rule as parties, probably.

#### Martial Activities

* The main battlefield is complicated.  In some cases, the main battlefield
is divided into 1 big area, 2 smaller ones (North and South, or East and West),
and in others it's 4 smaller spaces (NE, SE, NW, SW), or pretty much any
non-overlapping area.

* List fields are also somewhat complicated.

* A refresher on what this means is likely needed.  However, this may simply
mean that tags can conflict, and locations are in effect tags.  Something
like "Tags are NE, SE, NW, and SW.  Events are put into one or more of these.
If another event in the same time conflicts, disallow it or at least make it
obvious!"

####  Performing Arts

* Same basic thing, excepting that all events are likely created by a limited
number of people, with Performer names listed rather than the person who
entered the event.
