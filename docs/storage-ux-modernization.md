# ClipTown stability and storage modernization (draft)

Tracking: #25. Independent Flutter and native Rust/GPUI desktop clients.

| Order | Workstream | Issue |
|---|---|---|
| 1 | Aggregate 800,000,000-byte desktop RSS target, soft pressure at proposed 600 MB | cliptown/cliptown-flutter#44 |
| 2 | Plain local SQLite + FTS5, staged legacy migration | cliptown/cliptown-flutter#45 |
| 3 | Cloudflare D1 ciphertext hot cache | cliptown/cliptown-infra#23 |
| 4 | Neon ciphertext durable archive; Supabase secondary | cliptown/cliptown-infra#24 |
| 5 | Five-item translucent quick-paste overlay | cliptown/cliptown-flutter#46 |
| 6 | One-time remote surprise guard | cliptown/cliptown-flutter#47 |
| 7 | Bounded double-click expansion | cliptown/cliptown-flutter#48 |
| 8 | Offline doctor, dry-run pruning, compaction | cliptown/cliptown-cli#20 |
| 9 | Reactive reducer, stable row identity, formal model and differential traces | cliptown/cliptown-e2e#33 |

Native parity: cliptown/cliptown-desktop.rs#8. This proposed contract supersedes conflicting earlier local-encryption and Cloudflare-only directions only upon review.

## Execution order and safeguards

Recovery diagnostics and memory measurements first; safe migration, pure state/picker integration and indexed pagination in parallel. Cloud archive before automatic local eviction. Proposed configurable local defaults: 10,000 entries, 1 GB target, prioritize entries over 1 MiB for eviction. Pinned and unsynced entries protected; if budget cannot be met safely, report pressure and stop admitting large entries rather than deleting unverified data. D1 alone is not durable. Distinguish local eviction, trash retention and global tombstones.

Migration uses existing valid keys; no reset or silent fallback. Stage with free-space checks, verify identity and data integrity, rebuild indexes, atomic swap and rollback. Ordinary local SQLite is readable by authorized local processes and backups; preserve restrictive permissions and encryption for off-device transfers including Bluetooth.

Use metadata pages and stable row keys; recopy updates effective clipboard and last-used, does not reorder visible rows by default or invalidate all rows. Use per-row RxDart selectors, cancellation and bounded queues. Guard remote paste by immutable version; stale picker selection cannot clear a newer surprise. Cancel does not consume it. On unsupported global interception platforms, keep the local clipboard unchanged and offer the picker.

## Acceptance

Run both clients on macOS, Windows, Linux; synthetic 10 GB store, sustained copy/search/scroll, memory pressure, crash and disk-full migration/recovery, 0–5 picker items, focus/permissions/shortcut conflict and BLE hardware tests. Formal model checks are bounded, not proof of runtime integration. Record exact heads and actual outcomes, no simulated provider or radio test claimed as live proof. No production rollout from this draft.
