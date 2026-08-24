---
layout: default
title: Manko Support
---

# Support

For help, bug reports, or accessibility feedback, [open a GitHub Issue](https://github.com/k800k/manko/issues).

Before posting, please include:

- the device and OS version;
- the Manko version;
- the publication format or server type;
- steps that reproduce the problem; and
- any error message, with credentials and private server addresses removed.

For an installed repository source, use its context menu to Retry, Disable, or Remove it. Repositories, installed sources, trackers, and manual servers also expose a trailing swipe Remove action. Manko asks for confirmation and describes what will be disconnected before cleanup begins.

If a source requires Cloudflare verification, complete it in Manko's visible browser. The handoff finishes automatically only after the challenged page is clear and a clearance cookie for that source is present; the interrupted foreground action is then retried in the same verified WebKit session. Manko first uses a private app-owned fetch. If Cloudflare definitively challenges that fetch, Manko may try one same-origin top-level navigation for HTML, JSON, XML, or text. Concurrent requests for the same source share that verification session. If that navigation is also challenged, the site is enforcing browser-only protection: choose another source or use the site in a browser. Repeated Retry actions will not automate around that protection.

Verification state is isolated per source and may persist across launches so Cloudflare sees the same WebKit identity, including WebKit-managed partitioned and unpartitioned cookies. The navigation fallback is foreground-only, never crosses origins, never accepts a download or binary body, never exceeds 16 MiB, and never repeats. Removing the source or its repository deletes that source's verification profile, website data, and secure cookies, and stops active downloads that still carry that identity. Completed downloaded files remain available. Manko does not support solver services, proxies, headless automation, or imported third-party clearance cookies.

For a problem with the featured catalog metadata or one of its extensions, use the issue tracker in [`k800k/extensions`](https://github.com/k800k/extensions). Manko does not add that catalog until you choose **k800k Extensions**, and you can remove it or use a manual repository URL at any time.

Do not attach copyrighted publications, passwords, access tokens, backup archives, or private reading notes to a public issue.

You can also contact `k800k67@gmail.com`.
