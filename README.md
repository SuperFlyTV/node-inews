# node-inews

Connects to an Avid iNews server and allows operations over FTP.

Package name: `@tv2media/inews`

## Examples

### Connect

Will not connect unless a function that requires the connection (e.g. `list`, `story`) is called.

```js
const { INewsClient } = require('@tv2media/inews')

const conn = new INewsClient({
	host: 'inews-hostname',
	user: 'inews-username',
	password: 'inews-password',
})
```

Connect with backup servers:

```js
const conn = new INewsClient({
	hosts: ['inews-hostname-a', 'inews-hostname-b', 'inews-hostname-c'],
	user: 'inews-username',
	password: 'inews-password',
})
```

### List files in a directory/queue

```js
const dirList = await conn.list('YOUR.QUEUE.HERE')
for (const story of dirList) {
	console.log(story.file)
}
```

### Retrieve parsed stories in a queue

`story()` fetches NSML and parses it into an `INewsStory`:

```js
const inewsQueue = 'YOUR.QUEUE.HERE'
const dirList = await conn.list(inewsQueue)
for (const storyFile of dirList) {
	const story = await conn.story(inewsQueue, storyFile.file)
	console.log(story)
}
```

### Retrieve raw NSML for stories in a queue

```js
const inewsQueue = 'YOUR.QUEUE.HERE'
const dirList = await conn.list(inewsQueue)
for (const storyFile of dirList) {
	const storyNsml = await conn.storyNsml(inewsQueue, storyFile.file)
	console.log(storyNsml)
}
```

## Parsed story shape (`INewsStory`)

`story()` returns a structured object. Notable fields:

| Field | Type | Description |
| --- | --- | --- |
| `fields` | object | Story form fields (`title`, `pageNumber`, …) |
| `meta` | object | Attributes from `<meta>` |
| `cues` | `(string[] \| null)[]` | Production cues from `<ae>` / `<ap>` |
| `body` | `string?` | Re-serialized HTML of `<body>` children (legacy) |
| `bodyNodes` | `NsmlNode[]?` | Parsed children of `<body>` as a JSON tree |
| `attachments` | object | Contents of `<attachment>` elements |

Prefer `bodyNodes` over parsing `body` yourself. `body` is kept for backwards compatibility.

### `bodyNodes` (`NsmlNode`)

A minimal JSON-serializable tree — not a browser DOM (no selectors or mutation API):

```ts
type NsmlNode = NsmlElement | NsmlText

interface NsmlElement {
	tag: string // e.g. "p", "pi", "a", "cc"
	attrs: Record<string, string>
	children: NsmlNode[]
}

interface NsmlText {
	text: string
}
```

Whitespace-only text nodes are omitted. Text and attribute values are unescaped (leaf nodes only — see below).

Example body:

```html
<p><pi>START ITEM</pi></p>
<p><a idref="0"></a></p>
```

becomes:

```js
[
	{
		tag: 'p',
		attrs: {},
		children: [{ tag: 'pi', attrs: {}, children: [{ text: 'START ITEM' }] }],
	},
	{
		tag: 'p',
		attrs: {},
		children: [{ tag: 'a', attrs: { idref: '0' }, children: [] }],
	},
]
```

## NSML parsing behaviour (caveats)

Parsing uses the legacy `htmlparser` package, not a full XML parser. A few deliberate (and imperfect) transforms exist so real iNews traffic — especially MOS attachments — keeps working in production.

### CDATA is stripped before parse

Before parsing, every `<![CDATA[` and `]]>` marker is removed from the raw NSML string:

```js
nsml.replace(/<!\[CDATA\[|]]>/g, '')
```

**Why:** iNews often splits large MOS payloads across multiple CDATA sections mid-content (`]]><![CDATA[`). `htmlparser` does not handle CDATA correctly; stripping the markers lets the chunks concatenate into tag soup that can be walked and re-stringified into `attachments`.

**Semantic cost:** In XML, `<foo><![CDATA[<p>]]></foo>` is equivalent to `<foo>&lt;p&gt;</foo>` — both mean a **text** node `"<p>"`. After this strip, the input becomes `<foo><p></foo>`, which parses as a real child **element** `<p>`. That is a different tree.

In practice CDATA appears in `<attachment>` payloads whose contents are meant to be treated as markup (MOS XML), not as opaque text containing angle brackets. Treat this as a production hack for that case, not a correct CDATA implementation.

### Entity unescaping

`htmlparser` leaves entities undecoded in text (`&amp;`, `&lt;` stay as written).

| Field | How unescape is applied |
| --- | --- |
| `fields.*.value`, cue lines | Unescape plain text — correct and desirable |
| `body` (string) | `unescape(stringifyNodes(...))` on the **whole** re-serialized HTML string |
| `bodyNodes` | Unescape only **text** and **attribute** leaves |

Unescaping the entire `body` string can turn text that was entity-encoded into tag-shaped substrings. For example, text `&lt;pi&gt;fake&lt;/pi&gt;` becomes `<pi>fake</pi>` inside the string, so regex consumers may see a fake `<pi>` that was never an element.

`bodyNodes` avoids inventing structure: the same input becomes `{ text: '<pi>fake</pi>' }` under the parent element.

### Practical guidance

- Prefer **`bodyNodes`** for new blueprint/gateway logic.
- Do not assume `body` is round-trippable or safe to re-parse as HTML.
- Expect attachment parsing to depend on the CDATA strip; changing that without a CDATA-capable parser will break MOS payloads.
