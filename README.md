# PI Agent routines

[PI Agent for Android](https://play.google.com/store/apps/details?id=com.piagent.app) includes a complete routine package with each build. This repository distributes compatible updates. The public files contain defaults only. Personal settings and conversations stay outside this repository.

| Package | Compatible app | Scope |
| --- | --- | --- |
| [routines-v2.json](./routines-v2.json) | Revision 2 requires 1.8.1 (build 246) or a compatible later build | Writing guidance, web rules and six site readers |
| [routines-v1.json](./routines-v1.json) | 1.6.5 (build 243) | Writing guidance for existing routines |

## How v2 handles a share

Android handles dedicated routes first. These include image attachments, X, recognized social posts, Quora questions, TradingView, CoinMarketCap and supported markets. V2 checks the remaining shared web links before the generic article writer. Manual typing and pasting keep their own behavior. Disabling article automation, matching a custom routine or customizing its writing instructions takes priority over web rules.

Medium and Substack keep their Write action and article recovery. Selecting a follow-up puts a question and the URL in the composer for review. Older builds retain their compatible bundled or cached package.

### Site readers in revision 2

| Share | Opens | What the reader checks |
| --- | --- | --- |
| Reddit | AI for discussions, Answer for direct comment links | Visible post and comments, exact target and its parent when available. Short links resolve during the read in AI. |
| YouTube | AI | Videos and Shorts. Timestamps require readable timed captions. Without them the answer is limited to metadata. |
| Google Maps | Research | Place or route, directions link and possible published hours. No live traffic or automatic location lookup. |
| Google News | Research | Headline from the page or share, then two relevant reports on distinct hosts. Similar excerpts are filtered. A missing headline requires the publisher link or headline text. |
| GitHub | Research | Public repository metadata, README excerpt and license, or the selected issue or pull request and up to five discussion comments. |
| Wikipedia | AI | Article or a linked section. Listed references are labeled as unchecked. |

Use the corresponding built-in reader (`read_reddit`, `read_youtube`, `read_maps`, `read_news`, `read_github`, `read_wiki`) followed by `generate`. The app limits each to approved hosts. Only Wikipedia allows subdomain matching. The Maps rule on google.com, www.google.com and goo.gl requires the /maps prefix. News requires two source pages. The other site readers use one primary source and may fetch additional details. These tools perform their own checks. The generic reader sequence below applies to other web rules.

## Example additional rule

To try this example, append the object to the `webRules` array, increment the revision and test on a compatible build.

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
