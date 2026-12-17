# Feudal — Privacy Policy

Effective December 17, 2026

This policy describes how PlayFeudal handles information when you use Feudal and its online services. See the [Terms of Service](TERMS.md) for conditions of use.

## Accounts and security

Feudal processes your display name, persistent player UID, password, account creation and name change information, equipped crest and color, and account progression. The server stores passwords as salted PBKDF2 password hashes rather than plaintext passwords. Saved sessions use generated authentication credentials stored locally; the relay stores hashes of these credentials. Local credentials should be protected like passwords.

Account registration, failed login attempts and display name changes are rate-limited to help prevent abuse. The server records the accepted Terms version, acknowledged Privacy Policy version and acceptance timestamp. Historical display names and their timestamps are retained for moderation and are not shown in public profiles.

## Online play and social features

Public and Private lobbies use a Cloudflare-hosted relay. The service processes connection information, room and match information, compatible game versions, player identities, chat and social interactions as needed to operate these features. Public room listings and player profiles expose relevant public game information, including display names and equipped crests and colors. Profile and social features also process friends, blocks, invitations and presence information. Friends-only direct messages are stored on the relay, expire after 7 days, and may be included in a player report. Typing notifications are not stored.

The relay uses IP addresses to derive keyed network identifiers for moderation and rate limiting. The most recent network association expires after 30 days without a new connection. Ban records and moderation audit records may be retained separately. Direct IP play exposes the network address needed to connect to the other player.

## Progression and local data

Completed Online and Normal Solo match progression synchronizes across devices using the same account. This includes match records, statistics, achievements and unlocked customization items. Local data, including settings, custom boards, saved replays and account credentials, is stored separately from the installation. Replays may contain player names and match information. Other players may retain their own copies of match history or replays.

## Reports and moderation

Reports may contain the reporter's and reported player's UIDs and names, timestamps, reasons, optional details, room codes and available recent chat evidence. Compatible relay chat sessions maintain a recent evidence buffer of up to 50 messages for up to 15 minutes; direct-message reports may include up to 50 messages from the preceding 7 days. Evidence included in a report is retained with that report. Reports expire after 30 days under the relay's retention rules. Moderation records, including historical names, bans and audit information, are available to authorized administrators. Reports do not automatically result in bans.

## Bug reports

If you submit a bug report, Feudal stores your account UID and display name, description (including any reproduction details), category, game and engine versions, operating system, submission time and review status. A saved replay is attached only if you explicitly select and confirm it; it may contain player names, match information and revealed roles. Reports and attachments are private to authorized administrators and are kept for development review until deleted; they do not follow the 30-day moderation report retention period. A confirmed report may qualify for the publicly visible Silk crest. Reports do not automatically grant the crest. Do not include passwords, credentials or unnecessary personal information.

## Optional Solo diagnostics and board submissions

You may opt in to sharing completed Normal Solo match summaries, full replay information (including hidden roles), and engine decision diagnostics to improve Feudal. Practice and incomplete matches are excluded. New diagnostic files omit player display names, UIDs, chat and notes; match identifiers, game versions, board information, gameplay events and engine decisions may remain. The relay processes a connection credential and a network-derived rate limit to prevent abuse. Submitted diagnostics expire after 90 days under the relay's retention rules. Solo remains playable offline, and diagnostic sharing is optional.

If you submit a custom board for official consideration, your board source, title, player identity, submission time and review status are stored for evaluation. This is separate from optional Solo diagnostic sharing.

## Sign out and account deletion

Signing out requires an internet connection and successful synchronization. Local data is retained if synchronization or integrity checks fail. Saved credentials and local account progression are removed on successful sign-out; replays, custom boards and settings are preserved. Local-only preferences and optional engine data may be removed. Logging back in restores synchronized progression.

Deleting an account requires password confirmation. The server removes the account, password hash, historical-name index, associated progression and social connections, releases the display name and invalidates account access. Local replays are archived and custom boards are preserved. Moderation records, deletion markers, other players' match history and previously submitted content or diagnostics may remain subject to their applicable retention rules.

## Service providers and access

Cloudflare provides infrastructure for the relay, account and moderation storage, and optional diagnostic storage. GitHub hosts game releases, update information and documentation. These services may process network and request information under their own policies: [Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/) and [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Authorized administrators can access information needed to operate the service, handle reports, assist with account requests and review submitted content. Passwords are not exposed through the account administration interface.

## Questions and requests

Use Profile to change your name or password, sign out or delete your account. Contact the PlayFeudal administrator for questions about your information, account recovery, access, correction or deletion requests. Email: [playfeudal@gmail.com](mailto:playfeudal@gmail.com).

This policy may be updated as Feudal changes. The current version will be published in this repository.
