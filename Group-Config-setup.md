This page will cover simple group configuration with the Rankup plugin.

So firstly, lets look at how group configuration works in Rankup! Firstly, Rankup uses a "track" system, a track is a group of Groups to rankup along E.G. one track could be: `default->ranker->ranked`. Each track is contained within a single group config file under the `group-configs` dir. Now that we've covered that lets actually go through a config file!

## The config file

The config file is split into two main sections, the Groups, and the track info. The track info has two vars:
`group-rank=` and `track-name=` (Track name is at the bottom of the file, sorry).

These two vars are pretty self explanatory, the `group-rank` is the rank of the track, the lower the rank the less important. So if a player has multiple groups within multiple tracks, the track with the highest rank will be used. The `track-name` is just what will be displayed for a players track, it is unimportant.

Now for the Groups section, a  little more complicated, so here goes nothing. The `groups {}` section has all your groups for your track, when a new groups.conf is added to the Rankup.conf `track-configs` a new file will be generated with all groups contained within. Make sure to delete groups you do not want people to rankup into

## Vars for groups:

Var                           | Description
------------------------------|:------------
`economy-money-needed` | Used by money based modules to know how much money is needed to rankup into the group.
`group-commands-on-rankup` | These commands are run when a player is ranked up into them. Don't put your rankup commands in here (Ones that add / take groups) unless you are using a very unusual system. you don't need to include the "/" here.
`group-enabled` | Whether the group is enabled in this track or not. if not it WILL be removed from the config on next loadup
`group-rank` | The rank of the group within the track, these are lowest to highest, you start at 0 and go to the top.
`timing-rankdown` | Whether to remove this group if the player no longer has the play time required for it (For e.g. if you remove time from players as "punishment")
`timing-time` | The amount of time required of a player to enter the group.

