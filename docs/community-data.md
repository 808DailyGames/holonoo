# HOLONOʻO community data

This project uses the Supabase project `lybizivlsldjectxhjjw` for shared answer counts and moderated community suggestions.

## Public client configuration

- Project URL: `https://lybizivlsldjectxhjjw.supabase.co`
- Browser key: the `sb_publishable_...` key embedded in `index.html`.

A publishable key is designed to be public in a static website. **Never put a Supabase secret key or service-role key in HTML, JavaScript, GitHub, or a browser.**

## What the tables do

- `community_submissions`: one latest answer per anonymous player ID and stable question key. Raw submissions are not readable through the public API.
- `community_answer_stats`: public aggregate unique-player counts by question and canonical answer key. Public clients can read this table but cannot edit it.
- `community_answer_suggestions`: player-submitted answers awaiting manual review.
- `community_question_suggestions`: proposed questions awaiting manual review.

RLS is enabled on all four public tables. The public submission RPC is `submit_community_answer`; its internal writer and aggregate-maintenance trigger live in the non-exposed `private` schema. Suggestions are insert-only for public clients, and moderation status is constrained to `pending` at insert time.

## Anonymous player identity

The browser stores a random UUID in local storage under `808dailygames_community_player_v1`. No name, email, or profile is required. Clearing site data or using another browser/device creates a new ID. These are casual community estimates, not verified real-world unique-person counts; a determined visitor can spoof IDs. This system is deliberately not used for rankings, prizes, or anything security-sensitive.

A player's latest submitted answer for a question is counted. Replaying and changing the answer moves that player's count from the former answer to the new one rather than counting another player.

## Stable question keys

Do not use only the visible question number as a key. Daily editions can reset numbering to Q1–Q7, while the same prompt may recur. Keep these stable identifiers for the current seven prompt meanings:

| Prompt | Stable key |
|---|---|
| Hawaiʻi islands, islets, and atolls | `holonoo-hawaii-islands-islets-atolls` |
| Waikīkī streets and roads | `holonoo-waikiki-streets-roads` |
| Hawaiʻi populated places | `holonoo-hawaii-populated-places` |
| Hawaiʻi named waterfalls | `holonoo-hawaii-named-waterfalls` |
| Hawaiʻi named summits | `holonoo-hawaii-named-summits` |
| Hawaiʻi high schools | `holonoo-hawaii-high-schools` |
| Hawaiʻi hiking trails beginning K or M | `holonoo-hawaii-hiking-trails-k-m` |

These are also declared in `COMMUNITY_QUESTION_KEYS` in `index.html`. If an identical prompt returns in a later edition, reuse its stable key. For a materially different prompt, create a new key and add it to that map.

## Canonical answer keys and aliases

The game resolves a typed answer to an accepted answer-bank entry first. Only that entry's `canonical` name is sent to Supabase. The client derives the key by applying the game's Unicode normalization, removing apostrophes, converting runs of non-alphanumeric characters to hyphens, and trimming edge hyphens.

This means registered aliases that resolve to the same canonical answer share a count. Do not send the player's raw typed spelling as the answer key. If the canonical naming or alias resolution changes materially, review the resulting key before deploying.

## Moderation workflow

Suggestions stay in `pending` status and are not automatically accepted into the game's answer bank. Review them in the Supabase Dashboard before updating the official game data. When a suggestion is accepted as an alias for an existing canonical answer, keep the canonical answer key unchanged.

## Verification checklist after future schema or client changes

1. Confirm RLS remains enabled on every exposed public table.
2. Confirm public clients can read aggregate counts but cannot write to `community_answer_stats` or read raw submissions.
3. Test the RPC as `anon`: two player IDs on one answer should count as two; repeating the same player's answer should not increase the count; changing their answer should move their count.
4. Test that suggestions insert as `pending` and cannot be promoted by a public client.
5. Run Supabase security/performance/health checks.
6. Parse-check the inline JavaScript and verify the actual GitHub Pages deployment before announcing the feature as live.

No login system is currently implemented or required for this feature. It can be added later only if the game develops a genuine need for cross-device player identity or account-owned settings.
