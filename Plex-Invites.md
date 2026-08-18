# Plex Invites

Linked users can run `/invite` to bring a friend onto the Plex server. The bot asks for the friend's Plex email and issues a **real Plex share**, so **Plex emails the friend** the invite — Discord only triggers it.

## Gating

Invites are gated three ways:

1. An **admin** must connect Plex and enable invites.
2. The inviter must have **linked** their own account ([[Account Linking]]).
3. Each user has a configurable **cap** (default **3**, overridable per-user on the dashboard Links page).

## Admin setup

1. On the [[Admin Dashboard]] Settings page, use **Login with Plex** (PIN OAuth — no token to copy).
2. Pick which **server** and which **libraries** to share.
3. Enable the invites toggle and set the default per-user cap.

Sent invites are listed on the dashboard **Invites** page.
