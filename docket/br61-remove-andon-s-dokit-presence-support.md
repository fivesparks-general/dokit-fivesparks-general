+++
kind = "step"
created = 2026-12-04T20:15:29Z
state = "closed"
resolution = "done"
priority = "low"
+++
# Remove andon's dokit presence support

Delivers: andon drops the plumbing it carried only for dokit's batch pages: the site `presence` command and the presence.json polling it fed, and the request-log handling tuned for presence polls. Sites keep `refresh` and serving.

Why: on 2026-12-04 the owner dropped dokit's rollback window (dokit D142). dokit's batch renderer and its presence overlay leave dokit (dokit UNIT-059), and every domain's dokit page is the live service behind the host's web front. No andon site runs `dokit presence` once the fivesparks site is gone.

Not before: the fivesparks andon site is removed and dokit UNIT-059 is released. Check that no other site, SOLIP's included, sets `presence`.

Done when: andon builds and its tests pass without the presence code, it is released to the host, and every andon instance still serves its sites.
