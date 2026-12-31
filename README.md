# mise monorepo `path_aliases` + `mise-tasks` reproduction

Minimal cross-platform reproduction for `mise` monorepo `[monorepo.path_aliases]` failing to resolve extension-stripped file tasks and task-level aliases.

## Layout

- `mise.toml` — monorepo root (`config_roots = ["create/hello_world"]`, `[monorepo.path_aliases]` `h = "create/hello_world"`, `[task_config] shell = "mise"`)
- `create/hello_world/mise.toml` — TOML task `toml` (`alias = "t"`)
- `create/hello_world/mise-tasks/hello.sh` — file task with `.sh` extension
- `create/hello_world/mise-tasks/sub/ping.sh` — nested file task with `.sh` extension
- `create/hello_world/mise-tasks/say_hi.sh` — file task with `#MISE alias="hi"`
- `create/hello_world/mise-tasks/noext` — extensionless file task

## Reproduce

```sh
mise trust --all
mise tasks ls --all --json

# Works:
mise run //create/hello_world:hello
mise run //create/hello_world:sub:ping
mise run //create/hello_world:say_hi
mise run //create/hello_world:hi
mise run //create/hello_world:t
mise run //h:toml
mise run //h:noext
mise run //h:hello.sh
mise run '//h:*'

# Fails (expected to work):
mise run //h:hello
mise run //h:sub:ping
mise run //h:say_hi
mise run //h:hi
mise run //h:t
```
