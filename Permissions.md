# Rankups Permissions for Commands:

### Key:

* Variables marked by <> are optional
* Variables marked by [] are necessary

## Core Commands:

Command                           | Permission
----------------------------------|:----------------------------------------
/ru check <Player> | rankup.check.base

## Timing Module Commands:

Command                           | Permission
----------------------------------|:----------------------------------------
/ru add [time] <Player> | rankup.timing.admin
/ru set [time] <Player> | rankup.timing.admin (If permissions should be split create an issue)
/ru top | rankup.top.base

## Database Module Commands:

Command                           | Permission
----------------------------------|:----------------------------------------
/ru conf-to-database | rankup.convert.base
/ru database-to-conf | rankup.convert.base

## Purchase module Commands:

Command                           | Permission
----------------------------------|:----------------------------------------
/ru buy | rankup.purchase.base