# Project name

Rules for the whole system, one per line, each starting "Always" or "Never".
A "Never" rule is something a rebuild must not add. A known gap goes in
Knowledge with its cost, and anything about one part goes in that part.

## Map

Draw the parts and how they connect. If the spec is split into files, add
this table of where each part is specified.

| Part | Specified in |
|---|---|
| Part name | [Parts](#part-name) and a file under `spec/` |

## Parts

Give each part one job and a block of its own. Mark a part (optional),
(planned) or (minimally tested) where that applies.

### Part name

| Goal | What it's for |
|---|---|
| Does | What it's responsible for |
| Knows | What it holds, and what it must not know |
| Talks to | Which parts, and what passes between them |
| Fails | What it does when something it relies on is missing or wrong |

Put anything longer under the table. If that detail moves to `spec/`, keep
the table here.

Label each number that matters with where it came from: measured, tuned, a
first guess, a named source or not recorded. Define what a threshold is
compared with closely enough to reproduce, or give one real value it
produces.

## Flows

Draw how the system starts up and how its main job runs from start to
finish. Then draw any recovery that crosses parts. A failure handled inside
one part stays in that part's table.

## Interfaces

List every way into or out of the system, such as commands, endpoints,
tools, files and messages.

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| Name | Who | How | Free, or fixed and whose it is |

A format is fixed only when something outside the project depends on it,
such as another program or existing data a rebuild has to work with. Give
fixed ones exactly, or include or link the standard they follow.

## Data

List everything the system stores.

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| Name | What it holds | How long | Yes or no |

## Configuration

List every setting. A value that is a setting is given here, and its part
names the setting.

| Setting | Default | What it changes |
|---|---|---|
| Name | Value | Effect |

## Knowledge

### A lesson or choice

| Context | What came up |
|---|---|
| Choice | What the project does about it |
| Why | The reason, and the alternatives considered |
| Cost | What it gave up |

Keep entries that were replaced and say what replaced them.

## Pitfalls

Say what's likely to go wrong in a rebuild and how to avoid it. Include
the ones the project actually hit, which rarely show in the code.

## Exact text

Give word for word any text where rewording would change behaviour, such as
prompts. Replace anything private in it with a placeholder such as
`{device}`.

## Measurements

Give the results that shaped the design. If the project includes sample
data, say roughly what it should produce.

## Working setups

Describe each setup it's known to run on in rough outline. Nothing above
should depend on them.

---

<sub><em>Put the human overview in the project's README, not here. Use these
section names, delete empty ones, and only add a section when none of them
fits, so that specs read alike. Say each thing once, where it belongs, and
link to it from anywhere else. Describe behaviour and data rather than code:
"keeps the last 50 messages for each chat" translates to any language, but "a
`MessageCache` class" doesn't. A large section can move to a file of the same
name under `spec/`. Keep its heading here with a link to the file. Draw useful
diagrams where relevant. Omit details specific to the author's own
environment, such as people, accounts, hostnames and secret locations, without
noting the omission.</em></sub>
