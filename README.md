# Specification as source template

A template for publishing a software project as a design specification
instead of a codebase. The spec describes what the project does, the parts
it is made of and the decisions behind it, so that a reader, or their coding
agent, can build their own version in their own language for their own
system. The specification is the source that gets published and kept up to
date, and any codebase built from it is one translation of it.

It's commonplace now to port a project to your own stack before you use it,
so published code mostly gets read as a very detailed spec anyway.
Publishing the spec directly skips that step and keeps the parts worth
sharing: what the project is for, how it's split up and why it works the way
it does. I wrote more about this in
[I don't want to see your code. Why do you want to see mine?](https://jae.sh/the-death-of-the-public-codebase).

> Everything below this point is written for coding agents, not people, so
> you don't need to read it. Point your agent at this repository and tell it
> whether you want a spec written for your project or a project built from
> someone else's spec. Writing one is interactive, so expect questions.

## Writing a spec

1. Copy [TEMPLATE.md](TEMPLATE.md) into the project as `SPEC.md`.
2. Read the project's code, history and docs, then go through what they
   don't hold with the author, over as many rounds of questions as it takes:
   what the project deliberately doesn't do, the reasons behind choices and
   the alternatives, where numbers came from, which parts are barely tested,
   problems hit, and anything in the code that looks unintended. Only ask
   what would change what gets built or published, and ask in plain terms,
   not the code's names. Where an answer changes the design, write the spec
   as intended and give the author a list of what the code needs to catch up
   on.
3. Replace each note in the template with the project's details, following
   what the note says.
4. Have an agent that hasn't seen the code build from the spec and list what
   it had to guess. Answer the guesses that change behaviour or a fixed
   format, and leave free choices free.
5. Read the whole spec once more for anything private. Copied text and
   examples are where it hides.
6. Bring the spec up to date in a pass every so often, not with every
   change to the project. Each pass repeats steps 2 to 5 for what changed.

## Building from a spec

- Ask which language and platform to use if it hasn't been said.
- Ask before building a part marked (planned) or (optional).
- Start from the rules at the top and the Map, then the parts and any files
  under `spec/`.
- Treat Working setups as examples, not requirements. Make native choices for
  the new stack.
- Follow Knowledge.
- Keep fixed formats and exact text exactly as given.
- Check the design against the pitfalls before writing any code.

## Testing

Don't add tests or CI to a spec. Test a build the way the rest of the work is
tested.

## Where it comes from

The sections draw on three existing formats:

- [Google design docs](https://www.industrialempathy.com/posts/design-docs-at-google/)
  for stating what a system deliberately doesn't do, and for recording the
  alternatives considered.
- [arc42](https://arc42.org/) for breaking the system into building blocks.
- Michael Nygard's
  [architecture decision records](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
  for the short entries with their context and consequences.

## Changes and ideas

The template will change as more projects are published with it. Ideas and
published specs are welcome as issues or pull requests.

## Licence

[CC0](LICENSE). Change and publish the template however you like, with no
need to credit anyone, who cares anymore.
