# M005 — Team & Access Management

## Use when
Building a multi-tenant SaaS team settings page with membership, invitations, roles, and seat limits.

## Principles
1. **Pending gets its own section:** distinguish pending invitations from active members.
2. **Seats next to Invite:** make capacity and invitation limits clear at the action point.
3. **One line per role:** summarize roles and permission scope in understandable language.
4. **Last active, relative:** display readable recent activity; disclose when unavailable.
5. **Remove lives in the menu:** use contextual actions and confirmation for destructive or disruptive changes.
6. **Invites expire:** show expiry, resend, and status; seven days is an example policy, not a universal requirement.
7. **Last owner stays:** block removal or demotion of the last owner until a validated ownership transfer is committed.

## Security and consistency
- Enforce tenant isolation, permissions, last-owner constraints, and seat capacity server-side.
- Make ownership transfer transactional and audit significant membership changes.
- Use securely generated invitation tokens with explicit expiry and revocation.
- Define whether pending invitations reserve seats; never assume this policy.
- Guard concurrent invites against exceeding seat capacity.
- Use accessible confirmations and display state changes after authoritative server responses.

## Audit checks
- Can unauthorized users change membership via direct API calls?
- Can races create excess seat allocation or remove the last owner?
- Can expired/revoked links be reused?
- Are active and pending users distinguishable?
