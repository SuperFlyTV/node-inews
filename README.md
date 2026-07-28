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

Whitespace-only text nodes are omitted. Text and attribute values are unescaped.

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
