# ExuArch plugin for Claude Code

A Claude Code plugin with a skill for designing, editing and debugging [ExuArch](https://www.exuarch.com) machine packages: hardware, microcode and programs, checked with the `exuarch` command line tool ([NuGet](https://www.nuget.org/packages/exuarch)).

## Install

```
/plugin install exuarch --marketplace olebru/exuarch-plugin
```

On older Claude Code versions, run `/plugin marketplace add olebru/exuarch-plugin` and then `/plugin install exuarch@exuarch`.

Other agents can use the skill on its own: [`plugins/exuarch/skills/exuarch/SKILL.md`](plugins/exuarch/skills/exuarch/SKILL.md).

## License

MIT
