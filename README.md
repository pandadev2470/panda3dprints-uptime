<!--
FILE: README.md
PURPOSE: What this repository is for.
-->
# panda3dprints-uptime

An outside check for [panda3dprints.com](https://panda3dprints.com). Every 15 minutes a GitHub Actions run checks that:

1. the site answers and can reach its database and file storage (`/healthz/deep`), and
2. its scheduled jobs are running (`/healthz/jobs`).

If either check fails after its retries, the run fails and GitHub emails the account owner. The repository is public so the checks use no paid Actions minutes; it holds no secrets. It is read-only: no secrets, no write permission, only `curl`. GitHub may pause the schedule after 60 days without activity; it emails first and one click turns it back on. The site runs normally whether or not this check runs.

<!--
END OF FILE
FILE NAME: README.md
Signed: PandaDev LLC
-->
