# The possible leaders are an approximation

## What

**The possible leaders are an approximation.** The converter simulates the
`ChangePartyMembers` of the pages that compile to know which actors can be
first in the party.

## Why

There is no static way to know it exactly, and which actors get a palette
reserved depends on it. **If a character is ever drawn without graphics,
this is the first place to look**; the converter's own tests
(`scan.rs` in `rm2k-snes/convert/`, in the-advocate) guard the part that
already failed once, with ABL's opening made small.

## How it applies

The party is reset to the cartridge's at each map, because the order of
the files is not the order of play (Kersh, in ABL's opening). Each map is
played four ways, and whoever leads after any batch of consecutive
`ChangePartyMembers` counts: all its pages in file order on one party; each
page on its own from the cartridge's party; each page on its own from an
empty party, if some page ends with nobody in it; and the fourth, below.
The second and third came on 2026-10-16 with Dooms 2: its first map is a row of alternatives —each
candidate's page takes the narrator out and puts its character in, or takes
him out alone and teleports, and the character joins an empty party on
their first map—, and played only in file order every story's hero but one
walked undrawn
([the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/dooms-2-the-hero-is-not-drawn-on-some-maps.md)).

And a fourth way, since 2026-12-03: each page on its own from **the party
it presumes** —the actors it takes out before it puts them in, in that
order—, where only a hand-over counts: an actor the page puts in behind
someone, and its removals then leave in front.
It came with Vampires Dawn: its intro leaves the Boy alone through pages
of two other maps, and the Introhaus' page puts Asgar in and takes the Boy
out; played from the cartridge's party, Unsichtbar stayed in front, and
Asgar walked undrawn from there on
([the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-asgar-is-not-drawn.md)).
The presumed actors do not count for being presumed, since in which order
they stood is not known; nor does one put in after the presumed are all
gone —"take out whoever of these is there, then put this one in", which
ABL's debug room does to pick a companion, presumes nothing—; nor does a
page that takes out more actors than a party holds, who never stood
together: ABL's common event 35 takes each of Lerle's eighteen battle
shapes out and puts her back after each, and cut to four presumed shapes
it made her a leader, a row in every map that cost the cartridge its
last free bank. Playing every page from every party some page
leaves, to a fixed point, found Asgar too, but ignoring the story's order
it made eight of ABL's actors leaders the game never puts first.

**The common events count where they can run**, since 2026-12-10: a
`CallEvent` to a common event is played in place, in the page that calls
it and from the party that page left, and so are the calls inside it, at
any depth; a loop of calls is walked once, cut where it closes. The
parallel and autostart common events, which run on whatever map their
switch is on in, are played as one more map's pages. One nothing runs
adds no leader. Until then only the maps' pages counted, and an actor
only a common event puts first walked undrawn
([the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/an-actor-who-joins-only-through-a-common-event-is-left-out.md)).
Which maps call it does not narrow who gets a row: the leaders are one
list for the whole cartridge, because the party outlives the map, and a
leader one map's page puts first still leads on the next.

Counting too many is not free either: a leader that stands as an event on
a map takes a sprite palette of its own there, and the other events may
lose theirs. That is why the empty start asks for a page that **ends**
empty —ABL's car chase empties the party and fills it again in the same
page— and why the parties the test pages start with are played in file
order only: played the other two ways they made leaders of actors the game
never puts first, and the Paradise celebration lost the colours of three
villagers. Counting too few is a hero drawn without a graphic.
