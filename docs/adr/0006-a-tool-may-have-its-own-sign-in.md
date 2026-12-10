# A Tool may have its own sign-in, for people who are not People

## Status

proposed (2026-12-10). Amends ADR-0002's "two kinds of access": there are three.

## Decision

A **Tool** may be **Own sign-in**: anyone can use it, and they sign in with that Tool's
own accounts, not the Hub's. It lives at a path under `swavely.lol` like any other Tool
and has a tile on the Shelf, but the Hub holds nothing of the people who use it.

- **Its users are not People.** The Hub never learns who they are. They do not appear on
  the People page, a Hub Admin cannot see or remove them, and Hub sign-in does not reach
  them. ADR-0005 is unchanged: nobody becomes a Person except through a Tool's link to
  the Hub.
- **It signs people in however suits its job.** SlopChop, the first, signs in with
  GitHub, because anyone using it is installing a GitHub App on their own repositories.
- **It may charge.** Taking money is something an Own sign-in Tool may do. Open and
  Invite-only Tools do not.
- **It is still a Tool.** One job, on swavely.lol, in the shared look from the kit. Once
  it outgrows that (a business with its own name, a team, many features), it moves to
  its own domain and becomes a **Project**. Its accounts move with it, since they were
  never the Hub's.
- **Indexing follows Open.** Its front page is indexed like an Open Tool's. Whatever sits
  behind its own sign-in sends `noindex`.

## Context

The Hub's People are family and friends: there is no sign-up page, and a Hub Admin sees
every Person. A hosted SlopChop is meant for anyone with a repository, and may one day be
paid for. Letting strangers make themselves People would put customers on the family's
People page and bring in the open sign-up ADR-0005 turned down. Moving SlopChop to its own
domain as a Project overstates it: it does one job, and is not meant to be a SaaS
business like Showliner or Bedrock.

What separates the kinds of Tool is whose accounts the people using it have, not size or
domain.

## Considered Options

**Open sign-up to the Hub, only through this Tool.** Its users would become People.
Rejected: it mixes strangers with family on the People page, and makes the Hub a place
anyone can join.

**A new category between Tool and Project.** Considered, and dropped for a third kind of
access. The Shelf already describes Tools by who may use them, so this adds one more
answer to that question, not a new kind of thing.

## Consequences

- `Tile.access` in `src/lib/tools.ts` gains a third value when the first such Tool's tile
  is added, and the Shelf's tile foot gets a tag for it.
- An Own sign-in Tool needs no `HUB` service binding, `toolGuard`, `runRemovals` cron or
  `hub_cursor` migration. It holds nothing about a Person, so it has no one to remove.
- It keeps its own privacy and, if it charges, its own terms. The Hub's privacy page does
  not cover it.
- Being a Hub Admin grants nothing in it. Whoever runs it does so through its own
  accounts.
