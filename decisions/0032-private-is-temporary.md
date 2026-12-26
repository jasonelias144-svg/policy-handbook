# 0032. Private is temporary: corrected versions go public

- **Status:** accepted
- **Date:** 2026-12-26
- **Decided by:** founder and director, Jason
- **Recorded by:** Claude, technical lead
- **Builds on:** [decision 0016](0016-public-by-default.md) (public by
  default) and [decision 0017](0017-open-inquiry-is-the-public-record.md)
  (Open Inquiry is the public record)

## Context

[Decision 0016](0016-public-by-default.md) made everything the project makes
public by default, with three exceptions: personal or financial data, other
people's privacy, and security. It left open how long something examined but
not yet published may stay private, and what becomes of a private record once
it has been examined.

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

**Private is a temporary state, not a place to keep the project's records.**

1. **Where records live:** the project's records live in public repositories,
   so that the full record is open.
2. **What private is for:** material is held privately only while it is
   examined and corrected.
3. **What each private holding becomes:** a corrected version in a public
   repository.
   - The correction removes only what decision 0016's three exceptions, and
     other people's rights, require.
   - The public version says what kind of thing was removed and where,
     without repeating it, as Open Inquiry's rule for public editions already
     asks.
4. **The originals stay private,** in the private repositories and the
   Drive's `Private-Records/`, as the source the corrected versions are built
   from.

## Consequences

- **Every private holding has a path to a public version.** On 2026-12-26 the
  project's private repositories were the five below. Each is examined, and
  either goes public itself or gets a corrected public version built from it.
  The founder sees each before any visibility changes, as decision 0016 says.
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
  circumstances, and other people's details. When something is held back only
  until an event, the event is written down with it.
- **The list is kept current.** The handbook's STATUS lists what is private,
  why, and the next step for each.
- **What doesn't change:** decisions 0010, 0014 and 0016 stand. So does the
  rule that changing a repository's visibility waits for the founder to have
  seen what is in it.

## Dissent

None recorded.
