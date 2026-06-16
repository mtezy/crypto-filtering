# Smart Follow Alert Filtering System

## Problem

1950 akun di-track, terlalu banyak noise di channel. Yang masuk ke under100/under1k banyak founder, regular people, dan non-crypto projects yang irrelevant.

## Goals

1. **Project-only untuk small accounts** — founder/orang biasa di-skip di channel under100/under1k
2. **Crypto/Non-crypto visual distinction** — dibedakan lewat embed prefix + warna, bukan channel terpisah
3. **Founder→Project resolution** — kalau VC follow founder, resolve ke project yang dia bangun
4. **Stay fast** — semua checks harus lightweight, gak boleh tambah API calls per follow
5. **Zero new channels** — pakai 3 channel existing aja

---

## Architecture Decision Record (ADR)

```yaml
adr:
  - decision: Hybrid — project-only routing + visual crypto/non-crypto distinction
    rationale: User wants to keep existing channels, separate visually not physically
    consequence: Need strong visual signals (prefix, color) to distinguish at a glance

  - decision: Project-only for under100 + under1k
    rationale: Small personal accounts are noise, projects are signal
    consequence: May miss some solo devs; recoverable via whitelist

  - decision: Over1k stays unfiltered (all accounts pass through)
    rationale: Big accounts are notable regardless of being project or person
    consequence: Some VC/investor noise at over1k level

  - decision: Conservative default for ambiguous crypto detection
    rationale: Better to show non-crypto icon than accidentally flag non-crypto as crypto
    consequence: Slightly more false negatives for crypto; user can correct via keyword tuning

  - decision: Embed prefix + color for crypto/non-crypto instead of separate channels
    rationale: Client doesn't want 6 new channels; visual distinction suffices
    consequence: Single feed; no per-category mute; rely on embed design for scanning
```

---

## Channel Architecture

```
                         ┌─────────────────────┐
                         │   New Follow Alert   │
                         └──────────┬──────────┘
                                    │
                          ┌─────────▼─────────┐
                          │  isCryptoRelated?  │
                          └────┬───────────┬───┘
                               │           │
                           YES │           │ NO
                               │           │
                    ┌──────────▼───┐  ┌────▼──────────┐
                    │ EMBED: ⛓ emas│  │ EMBED: 🌐 biru │
                    │ COLOR: gold  │  │ COLOR: blurple│
                    └──────┬───────┘  └────┬──────────┘
                           │               │
                           │  All go to     │
                           │  same channel  │
                           │  (by follower  │
                           │   count)       │
                           │               │
              ┌────────────┼──────┐  ┌─────┼──────┐
              │            │      │  │     │      │
          ┌───▼──┐   ┌────▼──┐ ┌▼──▼─┐ ...  ...   ...
          │<100  │   │100-1k │ │>1k  │
          │channel│  │channel│ │chanl │
          └──┬───┘   └───┬───┘ └─────┘
             │            │
        ┌────▼────┐  ┌───▼─────┐
        │project? │  │project?  │
        └─┬───┬───┘  └─┬───┬───┘
      YES │   │ NO  YES │   │ NO
          │   │        │   │
    ┌─────▼┐ ┌▼────┐ ┌▼───▼─┐┌▼──────────┐
    │send  │ │skip │ │send  ││resolve     │
    │embed │ │     │ │embed ││founder→    │
    └──────┘ └─────┘ └──────┘│project     │
                             │found? ┌────┤
                             │   YES │ NO │
                             │       │    │
                             │   ┌───▼┐ ┌─▼──┐
                             │   │send│ │skip│
                             │   └────┘ └────┘

OVER1K: ALL accounts pass through (no project filter).
        Embed still gets ⛓/🌐 prefix + color distinction.
```

---

## Channels (existing, no new ones)

| Channel | ID | Criteria After Filter |
|---------|-----|----------------------|
| `under100` | `1503996849093083227` | **Project only**, 1–100 followers. Embed prefix + color |
| `under1k` | `1207812041012674677` | **Project only**, 101–1000 followers. Embed prefix + color |
| `over1k` | `1432987111317045281` | **All accounts**, >1000 followers. Embed prefix + color |
| `multipleFollows` | `1224698538810802196` | Unchanged |
| `trendingFollows` | `1207646894130728960` | Unchanged |
| `affiliates` | `1436915412339261602` | Unchanged |

---

## Embed Visual Distinction

Crypto vs Non-crypto dibedakan di **dalam embed** — bukan di channel terpisah:

| Signal | Crypto | Non-Crypto |
|--------|--------|------------|
| **Embed Color** | `#FFD700` (gold) | `#5865F2` (blurple) |
| **Title Prefix** | `⛓️` | `🌐` |
| **Author Line** | Tetap (handle + tag) | Tetap (handle + tag) |

Contoh visual:
```
⛓️ Uniswap (@uniswap) — 847 followers    ← crypto, gold embed
🌐 Notion (@notion) — 234 followers       ← non-crypto, blurple embed
```

---

## Filter Functions

### isCryptoRelated(userData)

Lihat `crypto-keywords.md` untuk keyword list lengkap.

```
Input: userData object (name, bio, website, location, businessLabel, username)
Output: boolean

Algorithm:
  1. Normalize semua text fields → lowercase, strip punctuation
  2. PHASE 1: Non-crypto exclusion check
     - Scan untuk dominated non-crypto keywords (AI/SaaS/E-commerce/TradFi)
     - Jika text DIDOMINASI non-crypto terms DAN 0 crypto signals → return FALSE
  3. PHASE 2: Strong crypto signals
     - Count strong keyword matches
     - Check domain (.fi, .xyz, .io, .gg, .eth, .solana, etc)
     - Check bio for @crypto_project mentions
     - If ≥1 match → return TRUE
  4. PHASE 3: Medium signals
     - Count medium keyword matches
     - If ≥2 matches → return TRUE
  5. PHASE 4: Context signals
     - If medium ≥1 AND (smartFoll tag is crypto-category OR VC account is crypto-focused) → return TRUE
  6. PHASE 5: Default conservative
     - return FALSE (flag as non-crypto)
```

Performance: No API calls, pure string matching. <1ms per check.

### isProjectAccount(userData)

Already exists in codebase. Enhanced version:

```
Input: userData object
Output: boolean

Project signals (≥1 match → project):
  - "protocol", "dao", "defi", "labs", "chain", "network" in name
  - "token", "nft", "swap", "exchange", "bridge", "wallet" in bio
  - "staking", "lending", "market" in bio
  - Business label from Twitter API (affiliates_highlighted_label)
  - Website domain matches project patterns
  - Professional type = "Business" or "Organization"

Person signals (exclude from project):
  - "founder", "co-founder", "ceo", "cto", "dev" as primary identity
  - "building", "working on", "ex-" in bio
  - Bio format: "Name | Role @ Company"
  - "husband", "wife", "dad", "mom" (personal)
  - "opinions are my own" (personal disclaimer)
```

### resolveFounderToProject(userData)

```
Input: userData (the followed founder account)
Output: projectUserData || null

Resolution steps (ordered by confidence):
  1. BIO MENTIONS: extract @handles from bio
     - For each handle, check UserByScreenName cache
     - If cached profile passes isProjectAccount() → return
     - Limit: 5 mentions max
  
  2. WEBSITE RESOLUTION: HTTP GET website URL
     - Scrape <meta> tags: twitter:site, og:site_name
     - Resolve to Twitter handle
     - Check cache → if project → return
     - Limit: 3 second timeout, 1 attempt
  
  3. NAME PATTERN: parse "Founder/CEO @ ProjectName" from bio
     - Regex: /(founder|ceo|cto|co-founder|building)\s+(of|at|@)\s+(@?[a-zA-Z0-9_]+)/i
  
  4. CACHE LOOKUP: check founderProjectCache[founderUserId]
     - Return cached result if exists and <14 days old
  
  5. Return null if unresolvable
```

Cache: `./v2/founder-project-cache.json`
```json
{
  "1234567890": {
    "projectUserId": "9876543210",
    "projectUsername": "projectname",
    "resolvedAt": 1700000000000,
    "method": "bio_mention"
  }
}
```

Rate limit: max 5 resolution attempts per batch cycle.

---

## Modified Flow in `main()`

Current location: loop `newDataCheck` di `main()` function.

### Before (current):
```js
const embed = buildFollowAlertEmbed(userData, user, ...);
const routedChannelId = (follower count logic);
sendMessage(embed, routedChannelId);
```

### After (new):
```js
// 1. Crypto detection
const isCrypto = isCryptoRelated(userData);

// 2. Project detection
const isProject = isProjectAccount(userData);
const followerCount = userData.follower || 0;
const isSmall = followerCount <= 1000;

// 3. Decision tree
let effectiveUserData = userData;
let routedChannelId;
let shouldSend = true;
let embedViaFounder = null;

if (isSmall) {
  if (isProject) {
    // Small project — send to size-based channel
    routedChannelId = (followerCount <= 100) ? channelIds.under100 : channelIds.under1k;
  } else {
    // Small person — try founder→project resolution
    const resolvedProject = await resolveFounderToProject(userData);
    if (resolvedProject) {
      effectiveUserData = resolvedProject;
      const resolvedFollowers = resolvedProject.follower || 0;
      routedChannelId = (resolvedFollowers <= 100) ? channelIds.under100 : 
                        (resolvedFollowers <= 1000) ? channelIds.under1k : channelIds.over1k;
      embedViaFounder = userData.username;
    } else {
      shouldSend = false; // Skip small personal accounts
    }
  }
} else {
  // Large account (>1000) — always send
  routedChannelId = channelIds.over1k;
}

// 4. Build & send embed
if (shouldSend) {
  const embedColor = isCrypto ? 0xFFD700 : 0x5865F2;
  const prefix = isCrypto ? '⛓️' : '🌐';
  
  const embed = buildFollowAlertEmbed(effectiveUserData, user, ...);
  embed.setColor(embedColor);
  embed.setTitle(`${prefix} ${embed.data.title}`);  // prepend prefix
  
  if (embedViaFounder) {
    embed.setFooter({ text: `via founder @${embedViaFounder} · Tracking ${smartFoll.data.length} accounts` });
  }
  
  sendMessage(embed, routedChannelId);
}
```

---

## Discord Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `>filter on` | Enable filtering system | `>filter on` |
| `>filter off` | Disable (all goes to legacy routing, no skip) | `>filter off` |
| `>filter stats` | Show cycle stats (crypto/non-crypto/skipped/resolved) | `>filter stats` |
| `>filter keywords` | Show crypto keyword list | `>filter keywords` |
| `>filter addkw <keyword>` | Add crypto keyword | `>filter addkw solana` |
| `>filter remkw <keyword>` | Remove crypto keyword | `>filter remkw forex` |
| `>filter whitelist <username>` | Force user as project (bypass filter) | `>filter whitelist solodev` |
| `>filter resolve <founder> <project>` | Force resolve founder→project | `>filter resolve dev123 projectxyz` |
| `>filter shadow` | Toggle shadow mode (log only, no skip) | `>filter shadow` |

---

## Stats Tracking

Per-cycle counters (reset each `processAllUsers()` cycle):

```js
filterStats = {
  cycle: 0,
  enabled: true,
  shadowMode: false,
  
  // Detection
  cryptoDetected: 0,
  nonCryptoDetected: 0,
  ambiguousDefaulted: 0,
  
  // Routing
  sentUnder100: 0,
  sentUnder1k: 0,
  sentOver1k: 0,
  
  // Skipping
  personSkipped: 0,          // small personal account, no project found
  nonProjectSkipped: 0,      // <1000 followers, not a project
  
  // Resolution
  founderResolved: 0,         // successfully resolved to project
  founderUnresolvable: 0,     // couldn't resolve, skipped
  
  // Cache
  cacheHits: 0,
  cacheMisses: 0,
  
  // Performance
  totalChecks: 0,
  totalTimeMs: 0,
}
```

Reported via `>filter stats`.

---

## Edge Cases

| Scenario | Handling |
|----------|----------|
| Solo dev (founder = project) | Detected if bio doesn't mention company → treat as project |
| VC follow VC | Usually >1k followers → bypass project filter → over1k |
| Project rebrand/rename | Cache invalidated at 14 days; re-resolution triggered |
| Private founder account | Skip resolution (can't read bio); treat as skip |
| Rate limited during resolution | Skip resolution, cache miss, treat as skip |
| Non-English bio | Keyword matching still works (case-insensitive, term-based) |
| Empty bio | Default: non-crypto, non-project → skip if <1000 followers |
| VC followed by smart follower | Tag dari smartFoll.data digunakan sebagai context signal |
| False positive (project skipped) | User can check logs, add via `>filter whitelist` |
| False negative (non-crypto flagged as crypto) | User can check logs, adjust keywords via `>filter remkw` |
| All tokens rate limited during resolution | Resolution skipped silently; alert goes out for founder (fallback) |

---

## Migration Plan

```
Phase 1: Add filter functions to twitterv2.js (no routing change yet)
         → isCryptoRelated(), enhanced isProjectAccount(), resolveFounderToProject()

Phase 2: Shadow mode for 24-48h
         → Log semua decisions ke file, tapi gak ada skip
         → Embed tetap dikirim ke channel existing
         → `>filter shadow` to toggle

Phase 3: Review shadow logs
         → Tune keywords di crypto-keywords.md
         → Adjust thresholds

Phase 4: Enable routing
         → `>filter on`
         → under100 + under1k: project only, embed prefix
         → over1k: all, embed prefix

Phase 5: Add `>filter` commands
         → stats, keywords, whitelist, resolve
         → on/off/shadow toggle

Phase 6: Monitor & iterate
         → Watch false positives/negatives
         → Adjust keywords as ecosystem evolves
```

---

## Notes

- No additional API calls for crypto detection (pure text matching on embed data)
- Founder→Project resolution uses existing cache + optional HTTP (limited to 5/cycle)
- All filter functions execute synchronously inside the `main()` queue worker
- `>filter off` instantly reverts to current behavior (no skip, legacy routing)
- Embed prefix (⛓/🌐) minimal, doesn't clutter the card design
- Crypto keywords stored in `./crypto-keywords.json` (runtime-editable via `>filter` commands)
- Full keyword reference: see `crypto-keywords.md`
