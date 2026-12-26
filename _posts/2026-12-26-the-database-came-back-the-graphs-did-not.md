---
layout: post
title: The database came back, the graphs did not
date: 2026-12-26
description: A small Home Assistant fix, and why reconnecting is not the same as recovering.
---

Someone [reported](https://github.com/home-assistant/core/issues/179983) that
their Home Assistant history graphs broke every night. A backup job stopped
their database for about two minutes. Home Assistant reconnected, went back to
recording, and logged nothing else. From then until the next restart, every
graph started at the first change inside the window instead of at the left edge.
Anything that had not changed that day was an empty row.

No data was missing. The recorder had forgotten how far back its data went.

It keeps the timestamp of the oldest state in memory, and history queries use it
to decide whether an earlier state could exist. A database error sent the
recorder through a reset that cleared that timestamp. The next state to arrive
filled it in with its own time. As far as the recorder knew, history now began a
few seconds ago, so there was nothing to draw at the left edge.

The reset was written for a database that had been replaced. It was also running
when the connection had only dropped, and nothing in the table had changed.

The obvious fix is to read the timestamp again during recovery. The report
pointed out the catch: that is exactly when the database may still be down. So
[my fix](https://github.com/home-assistant/core/pull/181615) does less. It stops
throwing away a value that is still true. Startup, a purge, or a replaced
database still reload it.

Most of the pull request is tests. One forces a database error, lets the
recorder recover, and checks that the graph still has its left edge. The better
test was not mine. The person who reported it patched their own install and left
the nightly backup running. Three nights later the graphs were still full.

The recorder had already done the hard part. It noticed the failure, reconnected,
and kept writing. The bug was one remembered number, and nothing in the log
mentioned it. When something says it has recovered, check what it still believes.
