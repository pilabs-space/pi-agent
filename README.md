# PI Agent routines

[PI Agent for Android](https://play.google.com/store/apps/details?id=com.piagent.app) includes a complete routine package with each build. This repository distributes compatible updates. The public files contain defaults only. Personal settings and conversations stay outside this repository.

| Package | Compatible app | Scope |
| --- | --- | --- |
| [routines-v2.json](./routines-v2.json) | 1.7.0 (build 244) and compatible later builds | Writing guidance and rules for shared web links |
| [routines-v1.json](./routines-v1.json) | 1.6.5 (build 243) | Writing guidance for existing routines |

## How v2 handles a share

Android handles dedicated routes first. These include image attachments, X, recognized social posts, Quora questions, TradingView, CoinMarketCap and supported markets. V2 checks the remaining shared web links before the generic article writer. Manual typing and pasting keep their own behavior. Disabling article automation, matching a custom routine or customizing its writing instructions takes priority over web rules.

The first package keeps Medium and Substack on Write, uses the existing article reader and recovery process, and offers three follow-ups. Selecting a follow-up puts a question and the URL in the composer for review. Other destinations retain the previous behavior until a matching rule is added.

## Example additional rule

The following example is illustrative. It is not active in revision 1. To try it, append this object to the `webRules` array, increment the revision and test on a compatible build.

```json
{
  "id": "public_reports",
  "hosts": ["example.org"],
  "includeSubdomains": false,
  "pathPrefix": "/reports",
  "action": "summarize",
  "tools": ["read_article", "read_page", "generate"],
  "instructions": "Explain the finding and its biggest limitation in two short paragraphs.",
  "evidence": { "minChars": 300, "requireTitle": true, "minSources": 1 },
  "fallback": "ask_text",
  "followUps": ["check_claim", "explain"]
}
```

### Link matching

* Each unique rule ID uses lowercase letters, digits and underscores, beginning with a letter. Use at most 48 characters, 60 rules and 12 distinct lowercase DNS hostnames per rule.
* Only HTTPS links with no user credentials and the default port qualify. A subdomain match requires a full DNS label. A prefix of `/reports` matches that path and its children. Queries and fragments do not select a rule. Use `/` for the whole site.
* The longest matching hostname wins, then the longest matching path, then exact host scope. Duplicate selectors invalidate the package.

### Actions and evidence

* Choose `ask`, `summarize`, `research`, `reply`, `post` or `manual`. A post uses Write. A reply uses Answer. Other automatic actions use a separate conversation. Manual leaves the link for the user and performs no automatic read. For manual, use empty tools, instructions and follow-ups, with one source.
* Give automated actions clear instructions up to 2,000 characters. Local models use up to 1,200. A post may leave instructions empty to inherit the article prompt.
* Use `read_article` and/or `read_page` in the desired order. The first adequate read wins. Alternatively, `recover_article` is a standalone reader for posts and includes the app’s existing public article recovery.
* Finish with `generate`. Research must insert `compare_sources` immediately before generation and require two or three sources. It searches by page title and tries up to four result URLs. Only readable pages from distinct hostnames count. Check that the coverage is relevant and independent before drawing conclusions. All other actions take one source.
* Set `minChars` between 1 and 8,000 and `requireTitle` to true or false. A comparison also needs a title for its query. If the evidence is inadequate, the routine requests input using `ask_text`, `ask_image` or `ask_link`.
* Choose up to three unique follow-ups from `summary`, `check_claim`, `another_angle`, `reply` and `explain`. Labels and questions come from the app. Follow-ups never auto-send.

### Publishing

1. Edit the appropriate package. Keep the existing 14 routine definitions and their metadata intact. Within those definitions only `instructions` may change. In v2 you can also add, change or remove web rules.
2. Increase the integer `revision`. Keep `schema` and `minBuild` compatible, validate the file and test sample links before merging to `main`. Keep the UTF-8 file within 64 KiB. Never include private information.
3. The app checks in the background on startup, resume or opening Routines, normally at most every six hours. Failed checks can retry after 15 minutes. A valid update takes effect when idle. Check the revision under Routines.

To reverse a change, publish the earlier configuration with a higher revision. An invalid or older update leaves the last valid package in place. Offline defaults do not provide offline access to web pages or hosted AI models.

New readers, Android permissions and native actions require an app update. Remote rules cannot run arbitrary code, specify a model or API endpoint, publish a post, or grant access to private files.
