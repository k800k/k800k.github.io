---
layout: default
title: Manko Privacy Policy
---

# Privacy Policy

Last updated: August 14, 2026

Manko is designed to work without a Manko account, advertising, analytics, or telemetry. We do not sell personal information and do not use third-party advertising or analytics SDKs.

## Data on your device

Your library, reading progress, history, categories, bookmarks, annotations, settings, server and repository configurations, installed-source metadata, and imported files are local-first and remain available on your device. Server and extension credentials are stored in Apple Keychain. Downloaded extension scripts and ordinary extension state use protected, backup-excluded per-source storage. Extension cookies, credentials, and secure state use non-synchronizing, device-only per-source Keychain namespaces. Incognito reading does not write automatic progress, history, tracker updates, or insights. Bookmarks, highlights, and notes that you explicitly save remain normal local-first records and can sync through your private CloudKit database.

An extension's primary JavaScript runtime remains a replaceable, non-persistent `WKWebView`. If a source presents Cloudflare verification, Manko can open a separate, user-visible browser using a deterministic persistent WebKit data store isolated to that source. Manko records the verified WebKit user agent and transfers that exact WebKit session to the native broker. WebKit remains authoritative for its partitioned and unpartitioned cookies; Manko seeds one stored clearance only when WebKit has none and imports only cookies applicable to the challenged HTTPS origin into that source's secure state. Other sources cannot use that browser state. The profile, website data, and cookies are device-only, excluded from Manko logical backups and CloudKit, and deleted when you remove the source or its repository. Removal also stops any active transfer still carrying that source's browser identity; completed downloaded files remain local.

## Connections you choose

When you add an OPDS, Komga, Kavita, or Suwayomi server, Manko connects directly from your device to that server. Those services have their own privacy policies. Manko does not operate a proxy or receive this traffic.

Manko bundles no tracker providers. If you install and enable a tracker extension from a repository, that extension can send the reading updates you choose through Manko's brokered HTTP(S) client. Updates are delivered from a protected on-device queue, and disabled or removed tracker extensions cannot receive them. OAuth presentation, callback validation, refresh, logout, and device-only Keychain storage are owned by the app. The tracker service and repository publisher have their own privacy policies.

Manko does not add a repository automatically. Add Source → Extensions and Settings → Trackers offer the open-source [`k800k/extensions`](https://github.com/k800k/extensions) catalog as a featured entry; its `versioning.json` manifest is fetched and saved only after you choose it. Manual repository URLs remain supported. When you add or refresh a repository, Manko downloads its manifest and the icons you view; refresh does not install or update extensions. When you choose Get or Update, the repository serves a versioned JavaScript file. Manko checks its declared byte count and SHA-256 before staged initialization. Installed extension code can request HTTP(S) destinations and redirects accepted by URLSession and ATS, including local or private destinations, through Manko's native broker. Those destinations receive ordinary connection information such as your IP address and request headers. Repository/script data, extension state, cookies, credentials, and OAuth data are not sent to Manko's developer and are not synchronized through CloudKit.

Cloudflare verification is performed by you in the visible browser. After a verified session is handed to the native broker, Manko retries an exact-origin `GET` or `HEAD` with app-owned code in WebKit's isolated client world. A definitive Cloudflare fetch response permits one foreground, same-origin top-level navigation for a text document; source-authored JavaScript is disabled, cross-origin redirects and binary responses are rejected, the response is capped at 16 MiB, and the app-owned document is restored afterward. If that navigation is challenged, Manko stops and explains that the source uses browser-only protection. Manko does not use challenge-solving services, traffic proxies, headless browser automation, or clearance cookies obtained from third parties.

## iCloud

In a release build provisioned with Manko’s iCloud container, iCloud sync stores supported library and reading state plus an allowlisted set of non-sensitive preferences in your private CloudKit database. Library state includes saved titles, installments, categories, reading position, bookmarks, and annotations. Reading a title that is not in your Library can store a separate history-only content record containing sanitized title and installment metadata—such as title, author, summary, tags, source identifier, remote content identifiers, publication format, and a remote cover URL—so its reading state can be understood on another device without adding it to your Library. It does not contain source configuration, credentials, acquisition/download URLs, custom-cover paths, or local file URLs, and receiving it never creates Library membership.

Each saved reading session has its own record containing the related title and installment identifiers, start and end times, duration, and start and end progression. Clearing History deletes these session records across devices while preserving reading position, bookmarks, annotations, and the title metadata required by that preserved state. The preference record can include library grid/list and sorting, appearance, and reader layout/typography controls. It excludes incognito state, source accounts and configured endpoints, credentials, download/network policy, queues, search queries, and the imported-file transfer opt-in. Incognito reading creates no automatic reading-content, session, or position records. Bookmarks, highlights, and notes that you deliberately save remain ordinary CloudKit-synced records.

Imported-original transfer through iCloud Drive is off by default, with an optional per-title override. When enabled, the CloudKit descriptor contains stable library identifiers, publication format, SHA-256 digest, byte count, modification time, and a device identifier. It does not contain a local path, original filename, credential, server endpoint, or remote-download URL. Publication bytes are stored by digest in Manko’s iCloud Drive container. Turning off the inherited policy stops transfer and removes its descriptor, but does not delete the local original or any content-addressed cloud byte already stored; a title explicitly set to sync remains enabled until its per-title policy changes. Account switching clears account-scoped descriptor state while preserving local files.

Credentials, downloaded extension scripts, cookies, extension state, Cloudflare verification profiles and WebKit website data, and intentional remote-server downloads are never synced. Logical backups created by this product identity may contain repository references and installed-extension metadata, but never JavaScript, cookies, credentials, OAuth data, secure state, or browser verification state. Restored executable scripts must be downloaded and compatibility-checked again. Backups from the former product identity are not accepted. Apple’s iCloud terms and privacy policy apply. The release gates require signed multi-device validation before public distribution.

## Diagnostics and support

Manko does not automatically transmit crash reports or diagnostics to us. If you open a support issue, you choose what information to share publicly with GitHub. Remove credentials, cookies, private addresses, reading history, and publication data before posting.

## Contact

For privacy questions, use [Manko Support](../support/) or email `k800k67@gmail.com`.
