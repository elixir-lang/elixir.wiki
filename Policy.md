This page documents various decisions, policies, etc. It's intended to serve as a memory aid for what the verdict is on various proposals.

## Record field puns (POSTPONED)

### Proposal

There was a [proposal](https://groups.google.com/d/topic/elixir-lang-core/4w9eOeLvt-8/discussion) to allow record field puns so that `Tree[value, left, right]` would have the same meaning as `Tree[value: value, left: left, right: right]`.

### Decision

On IRC @josevalim said this change will be postponed until maps go in in Erlang as there will be syntax changes changes when those become available.