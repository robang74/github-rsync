## github-rsync

A YML file for GitHub Actions that provides on-demand and daily scheduled resync w/ a remote git repository

```
#
# (c) Roberto A. Foglietta <roberto.foglietta@gmail.com>, MIT license
#
# RATIONALE
#
# Sync a remote git repository via GitHub action, with various options
# when called on-demand and with the cron support for everyday updates.
# It is strongly suggest to change the hour-minute for each instance to
# avoid herd behaviour when deployed in large numbers or many users.
#
# USAGE
#
# 1. Deploy this YML as new in the Actions of your repository
# 2. Create a fine-grained Personal Access Token restricted to:
#   - the current repository to keep sync, 30 or 90 days of validity
#   - give to it: Contents and Workflows "Read and Write" permissions
# 3. In the controller repository, create an Actions secret:
#   - Settings → Secrets and variables → Actions → New repository secret
#   - Name it as `SYNC_TOKEN` and include the secrete generated for it
# 4. Test it by on-demand invocation without any option or parameter
# 5. Keep watching every failure and/or report back to (me) the author.
#
```

> [!WARNING]
>
> Please, take seriously in consideration the idea of change the hour:minutes of daily schedule. I wish not being notorious for having shot down the platform due to the adoption of this YML for sync out-of-github hosted projects. Or let it be, as you wish... ;)
