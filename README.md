# username-rules

Machine-readable username rules for major social platforms: length limits, allowed characters (as tested regex patterns), casing behavior, platform quirks, and the policies that govern when taken usernames become available again. Every entry carries a `verifiedAt` date and links to official platform documentation.

Maintained by [NameSniper](https://namesniper.pro) - the dataset is exported from the same registries that power our live [username format validator](https://namesniper.pro/tools/username-format-validator) and [character limits table](https://namesniper.pro/tools/social-media-character-limits), so it stays current as platforms change their rules.

## What's in the data

### [`data/username-rules.json`](data/username-rules.json)

One entry per platform (Instagram, TikTok, X/Twitter, YouTube, GitHub, Twitch, Roblox, and more):

```jsonc
{
  "platform": "instagram",
  "displayName": "Instagram",
  "username": {
    "minLength": 1,
    "maxLength": 30,
    "pattern": "^(?!.*\\.\\.)(?!\\.)(?!.*\\.$)[a-zA-Z0-9._]+$",   // ready-to-use regex
    "allowedCharacters": "letters, numbers, periods (.), underscores (_) - ...",
    "caseSensitive": false,
    "extraRules": ["Cannot start or end with a period", "..."]
  },
  "displayNameMaxLength": 64,
  "bioMaxLength": 150,
  "source": "https://help.instagram.com/...",   // official documentation
  "verifiedAt": "2026-07-14"
}
```

Some platforms carry a `legacyMinLength`: the shortest username known to exist when grandfathered names are shorter than today's sign-up minimum (for example twitch.tv/xqc). Validate existing handles against `legacyMinLength`; quote `minLength` for new sign-ups.

### [`data/drop-policies.json`](data/drop-policies.json)

Per-platform answers to "when does a taken username become available again?" - whether renames free the old name, whether inactive accounts are recycled, what account deletion does, and the realistic drop outlook. Each policy lists its official sources and a verification date. Background reading: [how username sniping actually works](https://namesniper.pro/guides/username-sniping) across platforms.

## Usage

Fetch the raw JSON directly:

```js
const res = await fetch('https://raw.githubusercontent.com/NameSniperPro/username-rules/master/data/username-rules.json');
const { platforms } = await res.json();

const ig = platforms.find(p => p.platform === 'instagram');
const isValid = new RegExp(ig.username.pattern).test(candidate)
  && candidate.length >= ig.username.minLength
  && candidate.length <= ig.username.maxLength;
```

Note: a format-valid username can still be rejected by a platform's content filters or reserved-name lists, and format rules say nothing about whether a name is taken - for that you need a [live availability check](https://namesniper.pro/check).

## Freshness and corrections

Entries are re-verified against official documentation on a rolling basis; each entry's `verifiedAt` tells you when. Platforms change rules without notice - if you find an entry that no longer matches observed platform behavior, please open an issue with a link or reproduction and we will re-verify.

## License

[CC BY 4.0](LICENSE). Free to use in any project, commercial included - attribution to [NameSniper](https://namesniper.pro) with a link is all we ask.
