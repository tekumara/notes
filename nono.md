# nono

run pi (after)

```
nono run --profile nolabs-ai/pi --allow-cwd -- pi --extension ~/.config/nono/packages/nolabs-ai/pi
```

Then accept the runtime requests and in follow up invocations run:

```
nono run --profile pi --allow-cwd -- pi --extension ~/.config/nono/packages/nolabs-ai/pi
```

Keep accepting requests and re-running.

## profiles

`filesystem.allow` grants read + write access to a directory. `filesystem.write` grants write-only access to a directory; it does not also grant permission to read its contents.

## review denied paths

grant - allow
suppress - don't allow and don't ask again
skip - will neither grant or supress
