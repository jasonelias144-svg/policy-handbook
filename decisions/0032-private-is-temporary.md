# 0032. Private is temporary: corrected versions go public

- **Status:** accepted
- **Date:** 2026-12-26
- **Decided by:** founder, Jason (the rule); technical lead (how it is
  carried out)
- **Recorded by:** Claude, technical lead
- **Builds on:** [decision 0016](0016-public-by-default.md) (public by
  default), [decision 0017](0017-open-inquiry-is-the-public-record.md) (Open
  Inquiry is the public record) and
  [decision 0019](0019-five-minutes-then-judgment.md) (what waits for the
  founder's word)

## Context

[Decision 0016](0016-public-by-default.md) made everything the project makes
public by default, with three lasting exceptions: personal or financial data,
other people's privacy, and security. It said each private repository and
Drive folder is examined first: what falls under the exceptions is removed or
kept back in the Drive's `Private-Records/`, and everything else is prepared
for publication. [Decision 0017](0017-open-inquiry-is-the-public-record.md)
set out how public editions of Open Inquiry's private records are built, by
script and with a change log. Neither said, as a principle for every private
holding, that private is only a stage on the way to a corrected public
version.

On 2026-12-26, when the technical lead had said Open Inquiry was private (it
was already public), the founder answered:

> Open Inquiry should be public. We are close enough now to move to public
> repos once they are scrubbed of private data, in general. Leaving only
> private some files temporarily while being evaluated, but corrected versions
> should then be uploaded to a public repo for the sake of keeping full and
> open records as a principle.

## Options considered

None. How much the organization makes public is the founder's decision
([P8](../protocols/P8-access.md#peoples-data)).

## Decision

**Private is a stage on the way to a public, corrected version, except for
what decision 0016 keeps private.**

1. **Where records live:** as a rule, the project's records live in public
   repositories, so that the full record is open.
2. **What private is for:** files are held privately only while they are
   examined and corrected. What decision 0016's three exceptions keep private
   stays private for good.
3. **What each private holding becomes:** a corrected version in a public
   repository.
   - The correction removes only what decision 0016's three exceptions and
     other people's rights require, or what the founder has asked to hold
     until a stated event.
   - The public version says what kind of thing was removed and where,
     without repeating it, as [decision 0017](0017-open-inquiry-is-the-public-record.md)
     already asks.
4. **The originals:** where a holding can't go public as it is, its original
   stays private, in its private repository or the Drive's `Private-Records/`,
   as the source the corrected version is built from.
5. **When:** the move begins now, one holding at a time, as each is scrubbed.

## Consequences

- **The founder sees each corrected version before it is published, and each
  repository before its visibility changes,** as decisions
  [0016](0016-public-by-default.md) and
  [0019](0019-five-minutes-then-judgment.md) and
  [P9](../protocols/P9-repositories.md#renaming-or-making-public) say.
- **Every private holding has a path to a public version.** On 2026-12-26 the
  project's private repositories were the five below. Each is examined, and
  either goes public itself or gets a corrected public version built from it.
  - `ebook-press`: the publishing tools. A public guide is in Open Inquiry.
  - `a-mathematical-theory-of-opposites`: the book's source package.
    Revision 20 is public in Open Inquiry.
  - `involute-records`: the collaborators' conversation records for project
    013.
  - `open-inquiry-private`: the original Open Inquiry records, from which the
    public editions are built (OP-50).
  - `open-worlds-private`: the restricted Open Worlds source and run records.
- **Material that is personal stays out of every public version.** Examples
  are the family material behind Silver Tide Cove, the founder's personal
  circumstances, and other people's details.
- **The technical lead adds two ways of carrying this out:**
  - when something is held back only until an event, as the founder has asked
    for some records "for now", the event is written down with it;
  - the handbook's STATUS lists what is private, why, and the next step for
    each.
- **What doesn't change:** decisions 0010, 0014 and 0016 stand. Publishing
  anything that might be private waits for the founder's word (decision 0019),
  and so does changing a repository's visibility.

## Dissent

None recorded.
