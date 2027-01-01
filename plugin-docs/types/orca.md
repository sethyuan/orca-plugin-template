[**Orca API Documentation**](../README.md)

***

[Orca API Documentation](../modules.md) / types/orca

# types/orca

## Interfaces

### Block

Core block data structure that represents a single note, section, or other content unit.
Blocks are the primary building blocks of content in Orca.

#### Properties

##### aliases

> **aliases**: `string`[]

Array of aliases (alternative names) for the block

##### backRefs

> **backRefs**: [`BlockRef`](#blockref)[]

Array of incoming references from other blocks to this block

##### children

> **children**: `number`[]

Array of child block IDs

##### content?

> `optional` **content**: [`ContentFragment`](#contentfragment)[]

Optional array of content fragments for rich text content

##### created

> **created**: `Date`

Timestamp when the block was created

##### hidden?

> `optional` **hidden**: `boolean`

`true` for a hidden child block: it has a `parent` but is not listed in the parent's
`children` (and is excluded from the block tree, headings outline, etc.). Notes store
their content in a hidden child block of the annotated block.

##### id

> **id**: `number`

Unique identifier for the block

##### left?

> `optional` **left**: `number`

ID of the block to the left in the content flow, used for ordering siblings

##### modified

> **modified**: `Date`

Timestamp when the block was last modified

##### parent?

> `optional` **parent**: `number`

ID of the parent block, if any

##### properties

> **properties**: [`BlockProperty`](#blockproperty)[]

Array of named properties attached to the block

##### refs

> **refs**: [`BlockRef`](#blockref)[]

Array of outgoing references from this block to other blocks

##### text?

> `optional` **text**: `string`

Optional plain text content, used along with the content array

***

### BlockCustomQuery

Configuration for custom queries (used in block previews primarily).

#### Properties

##### extraSql?

> `optional` **extraSql**: `string`

Optional extra SQL to append to the query defined in `q`

##### q

> **q**: [`QueryDescription2`](#querydescription2)

The query description

***

### BlockMoveOptions

Options passed to `core.editor.moveBlocks` for fine-grained control over the move operation.

#### Properties

##### autoMatchType?

> `optional` **autoMatchType**: `boolean`

If `true`, the moved blocks' type (repr) is automatically adjusted to match
the target parent or sibling (e.g., converting a text block to a list item
when moving into a list).

##### extraMoves?

> `optional` **extraMoves**: \[`number`[], `number`, `"before"` \| `"after"` \| `"firstChild"` \| `"lastChild"`\][]

Additional move operations that are performed atomically alongside the
primary move. Each entry is a tuple of:
`[blockIds, refBlockId, position]`.

- `blockIds`: The blocks to move.
- `refBlockId`: The reference block (or `null` for root-level).
- `position`: Where to place the blocks relative to `refBlockId`.

***

### BlockProperty

Represents a named property attached to a block.
Properties can store metadata and structured data associated with blocks.

#### Properties

##### name

> **name**: `string`

Name of the property

##### pos?

> `optional` **pos**: `number`

Optional position for visual ordering of properties

##### type

> **type**: `number`

Type code for the property (determines how the value is interpreted)

##### typeArgs?

> `optional` **typeArgs**: `any`

Optional arguments specific to the property type

##### value?

> `optional` **value**: `any`

The property value

***

### BlockRef

Represents a reference from one block to another.
References create connections between different blocks in the knowledge graph.

#### Properties

##### alias?

> `optional` **alias**: `string`

Optional alias name used for the reference

##### data?

> `optional` **data**: [`BlockProperty`](#blockproperty)[]

Optional additional properties for the reference

##### from

> **from**: `number`

ID of the block containing the reference

##### id

> **id**: `number`

Unique identifier for the reference

##### to

> **to**: `number`

ID of the block being referenced

##### type

> **type**: `number`

Type code for the reference (`RefType`): 1 inline, 2 property, 3 ref data,
4 media, 5 mirror, 999 custom.

***

### ColumnPanel

Represents a panel container that arranges its children in a column.
Used for vertical panel layouts.

#### Properties

##### children

> **children**: ([`RowPanel`](#rowpanel) \| [`ViewPanel`](#viewpanel))[]

Child panels contained within this column

##### direction

> **direction**: `"column"`

Specifies that children are arranged vertically

##### id

> **id**: `string`

Unique identifier for the column panel

##### width

> **width**: `number`

Width of the column panel in pixels

***

### Command

Defines a command's properties including its label, function, and behavioral flags.

#### Extended by

- [`CommandWithPinyin`](#commandwithpinyin)

#### Properties

##### fn

> **fn**: [`CommandFn`](#commandfn-1) \| \[[`EditorCommandFn`](#editorcommandfn), [`CommandFn`](#commandfn-1)\]

The function to execute when the command is invoked, or a pair of do/undo functions

##### hasArgs?

> `optional` **hasArgs**: `boolean`

Whether the command accepts arguments

##### label

> **label**: `string`

Human-readable name for the command

##### noFocusNeeded?

> `optional` **noFocusNeeded**: `boolean`

Whether the command can be executed when no panel has focus

***

### CommandWithPinyin

Command with additional pinyin data for search functionality in non-Latin languages.

#### Extends

- [`Command`](#command)

#### Properties

##### fn

> **fn**: [`CommandFn`](#commandfn-1) \| \[[`EditorCommandFn`](#editorcommandfn), [`CommandFn`](#commandfn-1)\]

The function to execute when the command is invoked, or a pair of do/undo functions

###### Inherited from

[`Command`](#command).[`fn`](#fn)

##### hasArgs?

> `optional` **hasArgs**: `boolean`

Whether the command accepts arguments

###### Inherited from

[`Command`](#command).[`hasArgs`](#hasargs)

##### label

> **label**: `string`

Human-readable name for the command

###### Inherited from

[`Command`](#command).[`label`](#label)

##### noFocusNeeded?

> `optional` **noFocusNeeded**: `boolean`

Whether the command can be executed when no panel has focus

###### Inherited from

[`Command`](#command).[`noFocusNeeded`](#nofocusneeded)

##### pinyin

> **pinyin**: `string`

Pinyin phonetic representation for improved search in Chinese

***

### ContextMenuProps

Props for the ContextMenu component

***

### CursorData

Represents the current cursor position in the editor.
Contains both anchor (start) and focus (end) positions.

#### Properties

##### anchor

> **anchor**: [`CursorNodeData`](#cursornodedata)

Start position of the selection

##### focus

> **focus**: [`CursorNodeData`](#cursornodedata)

End position of the selection

##### isForward

> **isForward**: `boolean`

Whether the selection direction is forward (anchor comes before focus)

##### mirror?

> `optional` **mirror**: [`CursorMirror`](#cursormirror)

The mirror the cursor is under

##### panelId

> **panelId**: `string`

ID of the panel containing the cursor

##### rootBlockId

> **rootBlockId**: `number`

ID of the root block in the editor

***

### CursorMirror

Mirror IDs for the cursor.

***

### CursorNodeData

Detailed cursor position within a specific block.

#### Properties

##### blockId

> **blockId**: `number`

ID of the block where the cursor is located

##### index

> **index**: `number`

Index within the block's content array

##### isInline

> **isInline**: `boolean`

Whether the cursor is in inline content

##### offset

> **offset**: `number`

Character offset within the content item

***

### IdContent

Simple structure containing a block ID and its content.
Used when only ID and content are needed without full block metadata.

#### Properties

##### content

> **content**: [`ContentFragment`](#contentfragment)[]

The block's content fragments, or null if no content

##### id

> **id**: `number`

The block ID

***

### InstalledPluginManifest

Metadata read from an installed plugin folder's package.json.

***

### Notification

Represents a notification displayed to the user.
Notifications provide feedback about operations or important information.

#### Properties

##### action()?

> `optional` **action**: () => `void` \| `Promise`\<`void`\>

Optional action callback that can be triggered from the notification

###### Returns

`void` \| `Promise`\<`void`\>

##### id

> **id**: `number`

Unique identifier for the notification

##### message

> **message**: `string`

Main message content of the notification

##### title?

> `optional` **title**: `string`

Optional title text for the notification

##### type

> **type**: `"info"` \| `"success"` \| `"warn"` \| `"error"`

Type of notification that determines its visual appearance and severity

***

### Orca

The main Orca API entry, access it with the global `orca` object.

#### Example

```ts
console.log(orca.state.locale)
```

#### Properties

##### ai

> **ai**: `object`

AI/LLM API, used to send messages to and receive responses from AI models configured in Orca.
Supports both standard (single response) and streaming message exchanges,
with optional custom tools for function calling.

###### sendMessage()

> **sendMessage**: (`messages`, `options?`) => `Promise`\<`any`\>

Sends a list of chat messages to the AI model and returns a complete response.
This is a non-streaming API — the Promise resolves once the full reply is ready.

###### Parameters

###### messages

`ChatCompletionMessageParam`[]

An array of chat completion messages representing the conversation history.
                  Each message includes a `role` ("system", "user", or "assistant") and `content`.

###### options?

Optional configuration for the request.

###### extraTools?

`ChatCompletionFunctionTool`[]

Additional function tools to register for the AI model's use during
                            this conversation turn. Each tool follows the OpenAI function tool schema.

###### sessionId?

`string`

Conversation identity sent to providers that need one to route requests
                           (OpenCode Go). Keep it stable across the turns of one conversation.

###### Returns

`Promise`\<`any`\>

A Promise resolving to the full chat completion response object, augmented with an
         optional `_request_id` field for tracing purposes.

###### Example

```ts
const res = await orca.ai.sendMessage([
  { role: "system", content: "You are a helpful assistant." },
  { role: "user", content: "Explain what a Promise is in JavaScript." }
])
console.log(res.choices[0].message.content)
```

###### sendStreamMessage()

> **sendStreamMessage**: (`messages`, `controller`, `options?`) => `AsyncGenerator`\<`any`, `void`, `unknown`\>

Sends a list of chat messages to the AI model and returns an async generator
that yields each content delta (streaming chunk) as it arrives.

This is ideal for real-time display of AI responses character-by-character.
The generator yields `Choice.Delta` objects (with `content`, `role`, or tool-call deltas)
augmented with a `reasoning_content` field for models that support reasoning tokens.

###### Parameters

###### messages

`ChatCompletionMessageParam`[]

An array of chat completion messages representing the conversation history.

###### controller

`AbortController`

An `AbortController` that can be used to cancel the stream mid-flight.

###### options?

Optional configuration for the request.

###### extraTools?

`ChatCompletionFunctionTool`[]

Additional function tools to register for the AI model's use during
                            this conversation turn.

###### sessionId?

`string`

Conversation identity sent to providers that need one to route requests
                           (OpenCode Go). Keep it stable across the turns of one conversation.

###### Returns

`AsyncGenerator`\<`any`, `void`, `unknown`\>

An AsyncGenerator yielding streamed deltas. Each yielded object contains either
         `content`, `role`, `function_call`, or `tool_calls` fields as produced by the model,
         plus a `reasoning_content` string for models that expose chain-of-thought tokens.

###### Example

```ts
const controller = new AbortController()
const stream = orca.ai.sendStreamMessage(
  [{ role: "user", content: "Count from 1 to 5" }],
  controller
)

for await (const delta of stream) {
  if (delta.content) {
    // Append the incoming content to the UI in real time
    outputElement.textContent += delta.content
  }
}
```

###### Example

```ts
// Send a standard message
const response = await orca.ai.sendMessage([
  { role: "user", content: "Summarize this note" }
])
const reply = response.choices[0].message.content

// Stream a message with an abort controller
const controller = new AbortController()
const stream = orca.ai.sendStreamMessage(
  [{ role: "user", content: "Write a poem" }],
  controller
)
for await (const chunk of stream) {
  if (chunk.content) {
    console.log(chunk.content)
  }
}
```

##### blockMenuCommands

> **blockMenuCommands**: `object`

Block menu commands API for adding custom commands to block context menus.
This allows plugins to add custom actions that appear when users right-click on blocks' handle.

###### registerBlockMenuCommand()

> **registerBlockMenuCommand**(`id`, `command`): `void`

Registers a custom command in the block context menu.

###### Parameters

###### id

`string`

A unique identifier for the command

###### command

[`BlockMenuCommand`](#blockmenucommand)

The command configuration, including whether it works with multiple blocks
                 and a render function that returns a React element

###### Returns

`void`

###### Example

```tsx
// Command that works on a single block
orca.blockMenuCommands.registerBlockMenuCommand("myplugin.exportBlock", {
  worksOnMultipleBlocks: false,
  render: (blockId, rootBlockId, close) => (
    <orca.components.MenuText
      preIcon="ti ti-file-export"
      title="Export as JSON"
      onClick={() => {
        close()
        exportBlockAsJson(blockId)
      }}
    />
  )
})

// Command that works on multiple selected blocks
orca.blockMenuCommands.registerBlockMenuCommand("myplugin.mergeBlocks", {
  worksOnMultipleBlocks: true,
  render: (blockIds, rootBlockId, close) => (
    <orca.components.MenuText
      preIcon="ti ti-combine"
      title={`Merge ${blockIds.length} Blocks`}
      onClick={() => {
        close()
        mergeSelectedBlocks(blockIds)
      }}
    />
  )
})
```

###### unregisterBlockMenuCommand()

> **unregisterBlockMenuCommand**(`id`): `void`

Unregisters a previously registered block menu command.

###### Parameters

###### id

`string`

The identifier of the block menu command to unregister

###### Returns

`void`

###### Example

```ts
// When unloading a plugin
orca.blockMenuCommands.unregisterBlockMenuCommand("myplugin.exportBlock")
```

###### Example

```ts
// Register a command for single block selection
orca.blockMenuCommands.registerBlockMenuCommand("myplugin.analyzeBlock", {
  worksOnMultipleBlocks: false,
  render: (blockId, rootBlockId, close) => (
    <orca.components.MenuText
      title="Analyze Block"
      onClick={() => {
        close()
        analyzeBlockContent(blockId)
      }}
    />
  )
})
```

##### broadcasts

> **broadcasts**: `object`

Broadcasts API, used for application-wide event messaging between different windows of Orca.
This is useful for communication between different windows of the same plugin.

###### broadcast()

> **broadcast**(`type`, ...`args`): `void`

Broadcasts an event of a specific type with optional arguments to all registered handlers.

###### Parameters

###### type

`string`

The broadcast type to emit

###### args

...`any`[]

Any arguments to pass to the handlers

###### Returns

`void`

###### Example

```ts
// Simple notification
orca.broadcasts.broadcast("myplugin.processCompleted")

// With data
orca.broadcasts.broadcast("myplugin.dataFetched", {
  items: dataItems,
  timestamp: Date.now()
})
```

###### isHandlerRegistered()

> **isHandlerRegistered**(`type`): `boolean`

Checks if a handler is registered for a specific broadcast type.

###### Parameters

###### type

`string`

The broadcast type to check

###### Returns

`boolean`

True if a handler is registered, false otherwise

###### Example

```ts
if (!orca.broadcasts.isHandlerRegistered("myplugin.dataUpdated")) {
  orca.broadcasts.registerHandler("myplugin.dataUpdated", handleDataUpdate)
}
```

###### registerHandler()

> **registerHandler**(`type`, `handler`): `void`

Registers a handler function for a specific broadcast type.

###### Parameters

###### type

`string`

The broadcast type to listen for

###### handler

[`CommandFn`](#commandfn-1)

The function to execute when the broadcast is received

###### Returns

`void`

###### Example

```ts
orca.broadcasts.registerHandler("core.themeChanged", (theme) => {
  console.log("Theme changed to:", theme)
  updateUIForTheme(theme)
})
```

###### unregisterHandler()

> **unregisterHandler**(`type`, `handler`): `void`

Unregisters a previously registered handler for a specific broadcast type.

###### Parameters

###### type

`string`

The broadcast type of the handler to remove

###### handler

[`CommandFn`](#commandfn-1)

The handler function to unregister

###### Returns

`void`

###### Example

```ts
// When the component unmounts or plugin unloads
orca.broadcasts.unregisterHandler("core.themeChanged", handleThemeChange)
```

###### Example

```ts
// Register a handler for a specific broadcast type
orca.broadcasts.registerHandler("myplugin.dataUpdated", (data) => {
  console.log("Data was updated:", data)
  // Update UI or perform other actions
})

// Broadcast an event
orca.broadcasts.broadcast("myplugin.dataUpdated", { key: "value" })
```

##### commands

> **commands**: `object`

Commands API, used to register, invoke, and manage commands in Orca.
Commands are the primary way to add functionality to Orca, and can be bound to shortcuts,
toolbar buttons, slash commands, and more.

###### invokeCommand()

> **invokeCommand**(`id`, ...`args`): `Promise`\<`any`\>

Invokes a command by its ID with optional arguments.

###### Parameters

###### id

`string`

The identifier of the command to invoke

###### args

...`any`[]

Optional arguments to pass to the command

###### Returns

`Promise`\<`any`\>

A Promise that resolves to the result of the command execution

###### Example

```ts
// Invoke a command without arguments
await orca.commands.invokeCommand("myplugin.refreshData")

// Invoke a command with arguments
const result = await orca.commands.invokeCommand(
  "myplugin.searchDocuments",
  "search query",
)
```

###### invokeEditorCommand()

> **invokeEditorCommand**(`id`, `cursor`, ...`args`): `Promise`\<`any`\>

Invokes an editor command by its ID with cursor context and optional arguments.

###### Parameters

###### id

`string`

The identifier of the editor command to invoke

###### cursor

[`CursorData`](#cursordata)

The cursor data context for the command, or null

###### args

...`any`[]

Optional arguments to pass to the command

###### Returns

`Promise`\<`any`\>

A Promise that resolves to the result of the command execution

###### Example

```ts
// Invoke an editor command
await orca.commands.invokeEditorCommand(
  "core.editor.insertFragments",
  null,
  [{t: "t", v: "Text to insert"}]
)
```

###### invokeGroup()

> **invokeGroup**(`callback`, `options?`): `Promise`\<`void`\>

Executes a group of commands as a single undoable operation.
This is useful when multiple commands should be treated as a single step in the undo/redo history.

###### Parameters

###### callback

() => `Promise`\<`void`\>

An async function that will perform multiple command operations

###### options?

Optional configuration for the command group

###### topGroup?

`boolean`

Whether this is a top-level command group not nested in another group (defaults to false)

###### undoable?

`boolean`

Whether the command group should be undoable (defaults to true)

###### Returns

`Promise`\<`void`\>

###### Example

```ts
// Group multiple editor commands as one undoable operation
await orca.commands.invokeGroup(async () => {
  // Create a heading block
  const headingId = await orca.commands.invokeEditorCommand(
    "core.editor.insertBlock",
    null,
    null, // If there is no reference block, this is null
    null, // Since it's null, the position parameter here is also null
    null, // No content
    { type: "heading", level: 1 }, // repr parameter, defines this as a level 1 heading
  )

  // Add a content block under the heading block
  await orca.commands.invokeEditorCommand(
    "core.editor.insertBlock",
    null,
    orca.state.blocks[headingId], // Reference block (heading block)
    "lastChild", // Position: as the last child of the heading block
    [{ t: "t", v: "This is the first paragraph." }], // Content
    { type: "text" } // repr parameter
  )

  // Add another content block
  await orca.commands.invokeEditorCommand(
    "core.editor.insertBlock",
    null,
    orca.state.blocks[headingId], // Reference block (heading block)
    "lastChild", // Position: as the last child of the heading block
    [{ t: "t", v: "This is the second paragraph." }], // Content
    { type: "text" } // repr parameter
  )
})
```

###### invokeTopEditorCommand()

> **invokeTopEditorCommand**(`id`, `cursor`, ...`args`): `Promise`\<`any`\>

Invokes an editor command (as a top command) by its ID with cursor context and optional arguments.

###### Parameters

###### id

`string`

The identifier of the editor command to invoke

###### cursor

[`CursorData`](#cursordata)

The cursor data context for the command, or null

###### args

...`any`[]

Optional arguments to pass to the command

###### Returns

`Promise`\<`any`\>

A Promise that resolves to the result of the command execution

###### Example

```ts
// Invoke an editor command
await orca.commands.invokeEditorCommand(
  "core.editor.insertFragments",
  null,
  [{t: "t", v: "Text to insert"}]
)
```

###### registerAfterCommand()

> **registerAfterCommand**(`id`, `fn`): `void`

Registers an "after command" hook to execute code after a command completes.

###### Parameters

###### id

`string`

The identifier of the command to hook into

###### fn

[`AfterHook`](#afterhook)

The function to execute after the command completes. The first
parameter is the command ID, followed by the arguments of the command
being monitored (excluding the cursor argument).

###### Returns

`void`

###### Example

```ts
// Log when blocks are deleted
orca.commands.registerAfterCommand(
  "core.editor.deleteBlocks",
  (cmdId, blockIds) => {
    console.log(`Deleted blocks: ${blockIds.join(", ")}`)

    // Update UI or perform additional operations
    updateBlockCountDisplay()
  }
)
```

###### registerBeforeCommand()

> **registerBeforeCommand**(`id`, `pred`): `void`

Registers a "before command" hook to conditionally prevent a command from executing.

###### Parameters

###### id

`string`

The identifier of the command to hook into

###### pred

[`BeforeHookPred`](#beforehookpred)

A predicate function that returns true if the command should proceed, false to cancel.
The first parameter is the command ID, followed by the arguments of the command being monitored.

###### Returns

`void`

###### Example

```ts
// Prevent deletion of locked blocks
orca.commands.registerBeforeCommand(
  "core.editor.deleteBlocks",
  (cmdId, blockIds) => {
    // Check if any of the blocks are locked
    const hasLockedBlock = blockIds.some(id => isBlockLocked(id))

    if (hasLockedBlock) {
      orca.notify("error", "Cannot delete locked blocks")
      return false // Prevent the command from executing
    }

    return true // Allow the command to proceed
  }
)
```

###### registerCommand()

> **registerCommand**(`id`, `fn`, `label`): `void`

Registers a new command with Orca.

###### Parameters

###### id

`string`

A unique identifier for the command

###### fn

[`CommandFn`](#commandfn-1)

The function to execute when the command is invoked

###### label

`string`

A human-readable label for the command

###### Returns

`void`

###### Example

```ts
// Register a simple command
orca.commands.registerCommand(
  "myplugin.exportAsPDF",
  async () => {
    // Command implementation
    const result = await exportCurrentDocumentAsPDF()
    orca.notify("success", "Document exported as PDF successfully")
  },
  "Export as PDF"
)
```

###### registerEditorCommand()

> **registerEditorCommand**(`id`, `doFn`, `undoFn`, `opts`): `void`

Registers an editor command that can be undone/redone in the editor.
Editor commands are automatically added to the undo/redo stack.

###### Parameters

###### id

`string`

A unique identifier for the command

###### doFn

[`EditorCommandFn`](#editorcommandfn)

The function to execute when the command is invoked

###### undoFn

[`CommandFn`](#commandfn-1)

The function to execute when the command is undone

###### opts

Options for the command including label, whether it has arguments, and if focus is needed

###### hasArgs?

`boolean`

###### label

`string`

###### noFocusNeeded?

`boolean`

###### Returns

`void`

###### Example

```ts
// Register an editor command to format text
orca.commands.registerEditorCommand(
  "myplugin.formatSelectedText",
  // Do function
  ([panelId, rootBlockId, cursor]) => {
    // Get the selected text
    const selection = window.getSelection()
    if (!selection || selection.isCollapsed) return null

    // const formattedText = ...

    // Return undo arguments
    return {
      ret: formattedText,
      undoArgs: { text: formattedText }
    }
  },
  // Undo function
  (panelId, { text }) => {
    // ...
  },
  {
    label: "Format Selected Text",
    hasArgs: false
  }
)
```

###### unregisterAfterCommand()

> **unregisterAfterCommand**(`id`, `fn`): `void`

Unregisters a previously registered "after command" hook.

###### Parameters

###### id

`string`

The identifier of the command

###### fn

[`AfterHook`](#afterhook)

The function to unregister

###### Returns

`void`

###### Example

```ts
// When unloading a plugin
orca.commands.unregisterAfterCommand(
  "core.editor.deleteBlocks",
  myAfterDeleteHook
)
```

###### unregisterBeforeCommand()

> **unregisterBeforeCommand**(`id`, `pred`): `void`

Unregisters a previously registered "before command" hook.

###### Parameters

###### id

`string`

The identifier of the command

###### pred

[`BeforeHookPred`](#beforehookpred)

The predicate function to unregister

###### Returns

`void`

###### Example

```ts
// When unloading a plugin
orca.commands.unregisterBeforeCommand(
  "core.editor.deleteBlocks",
  myBeforeDeleteHook
)
```

###### unregisterCommand()

> **unregisterCommand**(`id`): `void`

Unregisters a previously registered command.

###### Parameters

###### id

`string`

The identifier of the command to unregister

###### Returns

`void`

###### Example

```ts
// When unloading a plugin
orca.commands.unregisterCommand("myplugin.exportAsPDF")
```

###### unregisterEditorCommand()

> **unregisterEditorCommand**(`id`): `void`

Unregisters a previously registered editor command.

###### Parameters

###### id

`string`

The identifier of the editor command to unregister

###### Returns

`void`

###### Example

```ts
// When unloading a plugin
orca.commands.unregisterEditorCommand("myplugin.formatSelectedText")
```

###### Example

```ts
// Register a simple command
orca.commands.registerCommand(
  "myplugin.sayHello",
  (name) => {
    orca.notify("info", `Hello, ${name || "world"}!`)
  },
  "Say Hello"
)

// Invoke a command
await orca.commands.invokeCommand("myplugin.sayHello", "User")
```

##### components

> **components**: `object`

Pre-built UI components from Orca that can be used in plugin development.
These components follow Orca's design system and provide consistent UI patterns.

###### AliasEditor()

> **AliasEditor**: (`props`) => `any`

Provides an editor interface for managing aliases/tags, including adding/removing aliases,
formatting options, template selection, and inclusion relationships.

###### Parameters

###### props

`object` & `Partial`\<\{ `alignment?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"` \| `"center"`; `allowBeyondContainer?`: `boolean`; `children`: (`openMenu`, `closeMenu`) => `ReactNode`; `className?`: `string`; `container?`: `RefObject`\<`HTMLElement`\>; `crossOffset?`: `number`; `defaultPlacement?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"`; `escapeToClose?`: `boolean`; `keyboardNav?`: `boolean`; `menu`: (`close`, `state?`) => `ReactNode`; `menuAttr?`: `Record`\<`string`, `any`\>; `navDirection?`: `"vertical"` \| `"both"`; `noPointerLogic?`: `boolean`; `offset?`: `number`; `onClosed?`: () => `void`; `onOpened?`: () => `void`; `placement?`: `"vertical"` \| `"horizontal"`; `style?`: `CSSProperties`; \}\>

###### Returns

`any`

###### Example

```tsx
// Edit aliases for a block
<orca.components.AliasEditor
  blockId={123}
>
  {(open) => (
    <orca.components.Button variant="outline" onClick={open}>
      Edit Alias
    </orca.components.Button>
  )}
</orca.components.AliasEditor>

// With custom container
<orca.components.AliasEditor
  blockId={456}
  container={containerRef}
>
  {(open) => (
    <span onClick={open}>Configure Tag Settings</span>
  )}
</orca.components.AliasEditor>
```

###### Block()

> **Block**: (`props`) => `any`

Renders a block with all its content and children

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Render a regular block
<orca.components.Block
  panelId="main-panel"
  blockId={123}
  blockLevel={0}
  indentLevel={0}
/>
```

###### BlockBreadcrumb()

> **BlockBreadcrumb**: (`props`) => `any`

Renders a breadcrumb trail for a block's ancestors

###### Parameters

###### props

###### blockId

`number`

###### className?

`string`

###### style?

`CSSProperties`

###### Returns

`any`

###### Example

```tsx
// Basic usage
<orca.components.BlockBreadcrumb blockId={123} />

// With custom styles
<orca.components.BlockBreadcrumb
  blockId={456}
  className="custom-breadcrumb"
  style={{ marginBottom: '10px' }}
/>
```

###### BlockCaption()

> **BlockCaption**: (`props`) => `any`

Displays an editable caption input for a block.
The caption is saved automatically when the input loses focus.
Only renders when a caption value is present.

###### Parameters

###### props

###### blockId

`number`

The ID of the block to display/edit the caption for

###### cap?

`string`

The caption text to display

###### panelId

`string`

The ID of the panel containing the block

###### Returns

`any`

###### Example

```tsx
const { BlockCaption } = orca.components;
// Basic usage in a custom block renderer
<BlockCaption
  panelId="main-panel"
  blockId={123}
  cap="My Caption"
/>
```

###### BlockChildren()

> **BlockChildren**: (`props`) => `any`

Renders a block's children

###### Parameters

###### props

###### blockId?

`number`

###### blockLevel

`number`

###### indentLevel

`number`

###### panelId

`string`

###### renderingMode?

[`BlockRenderingMode`](#blockrenderingmode)

###### Returns

`any`

###### Example

```tsx
// Standard usage
<orca.components.BlockChildren
  blockId={123}
  panelId="main-panel"
  blockLevel={1}
  indentLevel={1}
/>

// Using simplified rendering mode
<orca.components.BlockChildren
  blockId={456}
  panelId="panel-2"
  blockLevel={2}
  indentLevel={3}
  renderingMode="simple"
/>
```

###### BlockPreviewPopup()

> **BlockPreviewPopup**: (`props`) => `any`

Renders a block preview popup.

The popup is typically opened by hovering the child element, but it can also be
controlled with `visible`. `interactive` enables the editor-like preview mode,
`customQuery` / `expandQueryRoot` customize the preview content source.

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
<BlockPreviewPopup blockId={123}>
  <a href="#block-123">Block Reference</a>
</BlockPreviewPopup>

<BlockPreviewPopup
  blockId={456}
  delay={500}
  interactive
  className="custom-preview"
  onClose={() => console.log("Preview closing")}
>
  <span>Hover me for block preview</span>
</BlockPreviewPopup>

<BlockPreviewPopup
  blockId={789}
  visible={isPreviewOpen}
  onClosed={() => setPreviewOpen(false)}
>
  <button>Show Preview</button>
</BlockPreviewPopup>
```

###### BlockSelect()

> **BlockSelect**: (`props`) => `any`

Provides block selection functionality

###### Parameters

###### props

`object` & `Omit`\<[`SelectProps`](#selectprops), `"options"` \| `"selected"` \| `"filter"` \| `"filterPlaceholder"` \| `"filterFunction"` \| `"onChange"`\>

###### Returns

`any`

###### Example

```tsx
// Block selection
<orca.components.BlockSelect
  mode="block"
  selected={[123, 456]}
  onChange={async (selected) => {
    console.log("Selected blocks:", selected);
  }}
/>

// Reference selection with scope restriction
<orca.components.BlockSelect
  mode="ref"
  scope="project-blocks"
  selected={[789]}
  onChange={handleSelectionChange}
/>
```

###### BlockShell()

> **BlockShell**: (`props`) => `any`

Core component for block rendering with common UI elements.
It provides the standard block structure including the handle, folding caret, tags, and back-references.

###### Parameters

###### props

###### blockId

`number`

The unique database ID of the block

###### blockLevel

`number`

The depth level of the block in the tree (0 for root)

###### childrenJsx

`ReactNode`

The rendered children blocks

###### contentAttrs?

`Record`\<`string`, `any`\>

Additional HTML attributes for the content container

###### contentClassName?

`string`

CSS class name for the content container

###### contentJsx

`ReactNode`

The main content to render inside the block

###### contentStyle?

`CSSProperties`

Inline styles for the content container

###### contentTag?

`any`

The HTML tag to use for the content container (defaults to "div")

###### droppable?

`boolean`

Whether other blocks can be dropped onto this block (defaults to true)

###### editable?

`boolean`

Whether the block content is editable (defaults to true)

###### indentLevel

`number`

The visual indentation level

###### initiallyCollapsed?

`boolean`

Whether the block should be collapsed by default

###### mirrorId?

`number`

Optional ID if this block is a mirror of another block

###### panelId

`string`

The ID of the panel containing this block

###### renderingMode?

[`BlockRenderingMode`](#blockrenderingmode)

The mode to use for rendering ("normal", "simple", etc.)

###### reprAttrs?

`Record`\<`string`, `any`\>

Additional HTML attributes for the representation container

###### reprClassName?

`string`

CSS class name for the representation container

###### reprStyle?

`CSSProperties`

Inline styles for the representation container

###### rndId

`string`

A unique identifier for this specific rendering instance

###### selfFoldable?

`boolean`

Whether the block can be folded even if it has no children (defaults to false)

###### Returns

`any`

###### Example

```tsx
// Basic text block
<orca.components.BlockShell
  panelId="main-panel"
  blockId={123}
  rndId="unique-rand-id"
  blockLevel={0}
  indentLevel={0}
  reprClassName="orca-repr-text"
  contentJsx={<div>This is text content</div>}
  childrenJsx={<ChildrenComponent />}
/>

// Code block example
<orca.components.BlockShell
  panelId="code-panel"
  blockId={456}
  rndId="code-rand-id"
  blockLevel={1}
  indentLevel={2}
  reprClassName="orca-repr-code"
  contentClassName="orca-repr-code-content"
  contentAttrs={{ contentEditable: false }}
  contentJsx={<CodeEditor />}
  childrenJsx={childrenBlocks}
/>
```

###### Breadcrumb()

> **Breadcrumb**: (`props`) => `any`

Renders a generic breadcrumb navigation

###### Parameters

###### props

###### className?

`string`

###### items

`ReactNode`[]

###### style?

`CSSProperties`

###### Returns

`any`

###### Example

```tsx
// Simple breadcrumb
<orca.components.Breadcrumb
  items={["Home", "Projects", "Document"]}
/>

// Breadcrumb with links and icons
<orca.components.Breadcrumb
  items={[
    <a href="#home">Home <i className="ti ti-home" /></a>,
    <a href="#projects">Projects</a>,
    "Current Document"
  ]}
  className="custom-breadcrumb"
/>
```

###### Button()

> **Button**: (`props`) => `any`

Standard button component with multiple variants

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Basic button
<orca.components.Button variant="solid" onClick={handleClick}>
  Save
</orca.components.Button>

// Dangerous action button
<orca.components.Button variant="dangerous" onClick={handleDelete}>
  <i className="ti ti-trash" /> Delete
</orca.components.Button>

// Outline button with disabled state
<orca.components.Button variant="outline" disabled={true}>
  Edit
</orca.components.Button>

// Simple icon button
<orca.components.Button variant="plain" onClick={handleRefresh}>
  <i className="ti ti-refresh" />
</orca.components.Button>
```

###### Checkbox()

> **Checkbox**: (`props`) => `any`

Checkbox form element

###### Parameters

###### props

`object` & `Omit`\<`HTMLAttributes`\<`HTMLSpanElement`\>, `"onChange"`\>

###### Returns

`any`

###### Example

```tsx
// Basic checkbox
<orca.components.Checkbox
  checked={isChecked}
  onChange={({ checked }) => setIsChecked(checked)}
/>

// Disabled checkbox
<orca.components.Checkbox checked={true} disabled={true} />

// Indeterminate state checkbox
<orca.components.Checkbox
  indeterminate={true}
  onChange={handleSelectionChange}
/>
```

###### CompositionInput()

> **CompositionInput**: (`props`) => `any`

Input that handles IME composition events properly

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Basic input
<orca.components.CompositionInput
  placeholder="Enter text"
  value={inputValue}
  onChange={(e) => setInputValue(e.target.value)}
/>

// Input with prefix and suffix
<orca.components.CompositionInput
  pre={<i className="ti ti-search" />}
  post={<Button onClick={clearInput}>Clear</Button>}
  placeholder="Search..."
/>

// Input with validation error
<orca.components.CompositionInput
  value={email}
  onChange={handleEmailChange}
  error={emailError ? <span className="error">{emailError}</span> : null}
/>
```

###### CompositionTextArea()

> **CompositionTextArea**: (`props`) => `any`

Textarea that handles IME composition events properly

###### Parameters

###### props

`DetailedHTMLProps`\<`TextareaHTMLAttributes`\<`HTMLTextAreaElement`\>, `HTMLTextAreaElement`\>

###### Returns

`any`

###### Example

```tsx
// Basic multiline text input
<orca.components.CompositionTextArea
  placeholder="Enter multiline text"
  value={textValue}
  onChange={(e) => setTextValue(e.target.value)}
/>

// Set rows and auto-grow
<orca.components.CompositionTextArea
  rows={5}
  style={{ minHeight: '100px' }}
  placeholder="Enter notes..."
/>
```

###### ConfirmBox()

> **ConfirmBox**: (`props`) => `any`

Displays a confirmation dialog

###### Parameters

###### props

`object` & `Partial`\<\{ `alignment?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"` \| `"center"`; `allowBeyondContainer?`: `boolean`; `children`: (`openMenu`, `closeMenu`) => `ReactNode`; `className?`: `string`; `container?`: `RefObject`\<`HTMLElement`\>; `crossOffset?`: `number`; `defaultPlacement?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"`; `escapeToClose?`: `boolean`; `keyboardNav?`: `boolean`; `menu`: (`close`, `state?`) => `ReactNode`; `menuAttr?`: `Record`\<`string`, `any`\>; `navDirection?`: `"vertical"` \| `"both"`; `noPointerLogic?`: `boolean`; `offset?`: `number`; `onClosed?`: () => `void`; `onOpened?`: () => `void`; `placement?`: `"vertical"` \| `"horizontal"`; `style?`: `CSSProperties`; \}\>

###### Returns

`any`

###### Example

```tsx
// Basic confirmation dialog
<orca.components.ConfirmBox
  text="Are you sure you want to delete this item?"
  onConfirm={(e, close) => {
    deleteItem();
    close();
  }}
>
  {(open) => (
    <orca.components.Button variant="dangerous" onClick={open}>
      Delete
    </orca.components.Button>
  )}
</orca.components.ConfirmBox>

// Confirmation dialog with state
<orca.components.ConfirmBox
  text="Are you sure you want to move this block?"
  onConfirm={(e, close, state) => {
    moveBlock(state.blockId, state.destination);
    close();
  }}
>
  {(open) => (
    <orca.components.Button
      variant="soft"
      onClick={(e) => open(e, { blockId: 123, destination: 'section-1' })}
    >
      Move
    </orca.components.Button>
  )}
</orca.components.ConfirmBox>
```

###### ContextMenu()

> **ContextMenu**: (`props`) => `any`

Creates a context menu attached to an element

###### Parameters

###### props

[`ContextMenuProps`](#contextmenuprops)

###### Returns

`any`

###### Example

```tsx
// Basic context menu
<orca.components.ContextMenu
  menu={(close) => (
    <orca.components.Menu>
      <orca.components.MenuText
        title="Edit"
        onClick={() => { editItem(); close(); }}
      />
      <orca.components.MenuText
        title="Delete"
        dangerous={true}
        onClick={() => { deleteItem(); close(); }}
      />
    </orca.components.Menu>
  )}
>
  {(open) => (
    <div onContextMenu={open}>Right-click here to show the menu</div>
  )}
</orca.components.ContextMenu>

// Custom position and alignment menu
<orca.components.ContextMenu
  placement="horizontal"
  alignment="top"
  defaultPlacement="right"
  menu={(close) => (
    <orca.components.Menu>
      <orca.components.MenuText title="Option 1" onClick={close} />
      <orca.components.MenuText title="Option 2" onClick={close} />
    </orca.components.Menu>
  )}
>
  {(open) => (
    <orca.components.Button variant="soft" onClick={open}>
      Show Menu
    </orca.components.Button>
  )}
</orca.components.ContextMenu>
```

###### DatePicker()

> **DatePicker**: (`props`) => `any`

Calendar date picker

###### Parameters

###### props

###### alignment?

`"left"` \| `"right"` \| `"center"`

###### className?

`string`

###### menuContainer?

`RefObject`\<`HTMLElement`\>

###### mode?

`"date"` \| `"time"` \| `"datetime"`

###### onChange

(`v`) => `void` \| `Promise`\<`void`\>

###### onClose?

() => `void` \| `Promise`\<`void`\>

###### onClosed?

() => `void` \| `Promise`\<`void`\>

###### range?

`boolean`

###### rect?

`DOMRect`

###### refElement?

`RefObject`\<`HTMLElement`\>

###### style?

`CSSProperties`

###### value

`Date` \| \[`Date`, `Date`\]

###### visible?

`boolean`

###### Returns

`any`

###### Example

```tsx
// Basic date picker
const [date, setDate] = useState(new Date());
<orca.components.DatePicker
  value={date}
  onChange={(newDate) => setDate(newDate)}
/>

// Date-time picker
<orca.components.DatePicker
  mode="datetime"
  value={dateTime}
  onChange={handleDateTimeChange}
/>

// Date range picker
const [dateRange, setDateRange] = useState([new Date(), new Date(Date.now() + 86400000)]);
<orca.components.DatePicker
  range={true}
  value={dateRange}
  onChange={(newRange) => setDateRange(newRange)}
/>
```

###### HoverContextMenu()

> **HoverContextMenu**: (`props`) => `any`

Context menu that appears on hover

###### Parameters

###### props

`object` & `Omit`\<[`ContextMenuProps`](#contextmenuprops), `"children"`\>

###### Returns

`any`

###### Example

```tsx
// Basic hover menu
<orca.components.HoverContextMenu
  menu={(close) => (
    <orca.components.Menu>
      <orca.components.MenuText
        title="View"
        preIcon="ti ti-eye"
        onClick={close}
      />
      <orca.components.MenuText
        title="Edit"
        preIcon="ti ti-pencil"
        onClick={close}
      />
    </orca.components.Menu>
  )}
>
  <div className="hoverable-element">Hover to show menu</div>
</orca.components.HoverContextMenu>

// Custom positioned hover menu
<orca.components.HoverContextMenu
  placement="horizontal"
  defaultPlacement="right"
  menu={(close) => (
    <orca.components.Menu>
      <orca.components.MenuText
        title="View Details"
        preIcon="ti ti-info-circle"
        onClick={() => { viewDetails(); close(); }}
      />
    </orca.components.Menu>
  )}
>
  <i className="ti ti-info-circle" />
</orca.components.HoverContextMenu>
```

###### Image()

> **Image**: (`props`) => `any`

Image component with loading states

###### Parameters

###### props

`HTMLAttributes`\<`HTMLImageElement`\>

###### Returns

`any`

###### Example

```tsx
// Basic image
<orca.components.Image
  src="/path/to/image.jpg"
  alt="Description"
/>

// Styled image
<orca.components.Image
  src="/path/to/image.png"
  alt="Logo"
  className="profile-image"
  style={{ width: 100, height: 100, borderRadius: '50%' }}
/>

// Handle loading events
<orca.components.Image
  src="/path/to/large-image.jpg"
  alt="Large Image"
  onLoad={() => setImageLoaded(true)}
  onError={() => handleImageError()}
/>
```

###### Input()

> **Input**: (`props`) => `any`

Standard text input component

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Basic input field
<orca.components.Input
  placeholder="Enter text"
  value={inputValue}
  onChange={(e) => setInputValue(e.target.value)}
/>

// Input field with prefix and suffix
<orca.components.Input
  pre={<i className="ti ti-user" />}
  post={<orca.components.Button variant="plain">Clear</orca.components.Button>}
  placeholder="Username"
/>

// Input field with error message
<orca.components.Input
  value={email}
  onChange={handleEmailChange}
  error={emailError ? "Please enter a valid email address" : undefined}
/>
```

###### InputBox()

> **InputBox**: (`props`) => `any`

Input dialog with label and actions

###### Parameters

###### props

`object` & `Partial`\<\{ `alignment?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"` \| `"center"`; `allowBeyondContainer?`: `boolean`; `children`: (`openMenu`, `closeMenu`) => `ReactNode`; `className?`: `string`; `container?`: `RefObject`\<`HTMLElement`\>; `crossOffset?`: `number`; `defaultPlacement?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"`; `escapeToClose?`: `boolean`; `keyboardNav?`: `boolean`; `menu`: (`close`, `state?`) => `ReactNode`; `menuAttr?`: `Record`\<`string`, `any`\>; `navDirection?`: `"vertical"` \| `"both"`; `noPointerLogic?`: `boolean`; `offset?`: `number`; `onClosed?`: () => `void`; `onOpened?`: () => `void`; `placement?`: `"vertical"` \| `"horizontal"`; `style?`: `CSSProperties`; \}\>

###### Returns

`any`

###### Example

```tsx
// Basic input dialog
<orca.components.InputBox
  label="Enter name"
  defaultValue="Default value"
  onConfirm={(value, e, close) => {
    if (value) {
      saveName(value);
      close();
    }
  }}
>
  {(open) => (
    <orca.components.Button variant="soft" onClick={open}>
      Edit Name
    </orca.components.Button>
  )}
</orca.components.InputBox>

// Input dialog with validation
<orca.components.InputBox
  label="Enter URL"
  error={urlError}
  onConfirm={(url, e, close) => {
    if (isValidUrl(url)) {
      addUrl(url);
      close();
    } else {
      setUrlError("Please enter a valid URL");
    }
  }}
>
  {(open) => (
    <orca.components.Button variant="outline" onClick={open}>
      Add Link
    </orca.components.Button>
  )}
</orca.components.InputBox>
```

###### LoadMore()

> **LoadMore**: (`props`) => `any`

Component for loading more items in paginated lists

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Basic Load More component
<orca.components.LoadMore
  onLoadMore={async () => {
    await fetchMoreItems();
  }}
/>

// Custom message and debounce time
<orca.components.LoadMore
  message="Loading more results..."
  debounceTime={500}
  onLoadMore={loadMoreResults}
  className="custom-load-more"
/>
```

###### MemoizedViews()

> **MemoizedViews**: (`props`) => `any`

Efficient view container for switching between components

###### Parameters

###### props

###### active

`string`

###### className?

`string`

###### name

`string`

###### orientation?

`"vertical"` \| `"horizontal"`

###### style?

`CSSProperties`

###### views

\{\[`key`: `string`\]: `any`; \}

###### Returns

`any`

###### Example

```tsx
// Basic view switching container
<orca.components.MemoizedViews
  name="main-views"
  active="details"
  views={{
    "list": <ListView items={items} />,
    "details": <DetailsView itemId={123} />,
    "settings": <SettingsView />
  }}
/>

// Horizontally arranged views
<orca.components.MemoizedViews
  name="side-views"
  active={currentTab}
  orientation="horizontal"
  className="side-panel"
  views={{
    "info": <InfoPanel />,
    "history": <HistoryPanel />,
    "comments": <CommentsPanel />
  }}
/>
```

###### Menu()

> **Menu**: (`props`) => `any`

Standard menu container

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Basic menu
<orca.components.Menu>
  <orca.components.MenuText title="Option 1" onClick={() => handleOption(1)} />
  <orca.components.MenuText title="Option 2" onClick={() => handleOption(2)} />
  <orca.components.MenuSeparator />
  <orca.components.MenuText
    title="Exit"
    dangerous={true}
    onClick={() => handleExit(0)}
  />
</orca.components.Menu>

// Menu with keyboard navigation enabled
<orca.components.Menu
  keyboardNav={true}
  navDirection="both"
  onKeyboardNav={(el) => scrollToElement(el)}
  className="keyboard-nav-menu"
>
  <orca.components.MenuTitle title="Actions" />
  <orca.components.MenuText title="Edit" onClick={() => handleEdit(123)} />
  <orca.components.MenuText title="Copy" onClick={() => handleCopy(456)} />
  <orca.components.MenuText title="Delete" onClick={() => handleDelete(789)} />
</orca.components.Menu>
```

###### MenuItem()

> **MenuItem**: (`props`) => `any`

Menu item component

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Basic menu item
<orca.components.MenuItem
  jsx={<div>Option 1</div>}
  onClick={() => handleOption(1)}
/>

// Menu item with nested content
<orca.components.MenuItem
  jsx={<div className="menu-item-header">Display Settings</div>}
  onClick={() => handleSettingsClick(123)}
>
  <div className="submenu">
    <div>Theme: {currentTheme}</div>
    <div>Font Size: {fontSize}</div>
  </div>
</orca.components.MenuItem>

// Menu item with custom styles
<orca.components.MenuItem
  jsx={<div className="icon-item"><i className="ti ti-user"/> User</div>}
  className="highlighted-item"
  style={{ fontWeight: 'bold' }}
  onClick={() => handleUserClick(456)}
/>
```

###### MenuSeparator()

> **MenuSeparator**: (`props`) => `any`

Visual separator for menus

###### Parameters

###### props

###### Returns

`any`

###### Example

```tsx
// Add a separator between menu items
<orca.components.Menu>
  <orca.components.MenuText title="Edit" onClick={() => handleEdit(123)} />
  <orca.components.MenuText title="Copy" onClick={() => handleCopy(456)} />
  <orca.components.MenuSeparator />
  <orca.components.MenuText
    title="Delete"
    dangerous={true}
    onClick={() => handleDelete(789)}
  />
</orca.components.Menu>
```

###### MenuText()

> **MenuText**: (`props`) => `any`

Text-based menu item

###### Parameters

###### props

`object` & `Omit`\<`HTMLAttributes`\<`HTMLDivElement`\>, `"contextMenu"`\>

###### Returns

`any`

###### Example

```tsx
// Basic text menu item
<orca.components.MenuText
  title="Save Document"
  onClick={handleSave}
/>

// Menu item with icon and shortcut
<orca.components.MenuText
  title="Copy"
  preIcon="ti ti-copy"
  shortcut="⌘C"
  onClick={handleCopy}
/>

// Menu item with subtitle
<orca.components.MenuText
  title="Export as PDF"
  subtitle="Export the current document as a PDF file"
  preIcon="ti ti-file-export"
  onClick={handleExport}
/>

// Disabled menu item
<orca.components.MenuText
  title="Delete"
  preIcon="ti ti-trash"
  dangerous={true}
  disabled={!hasSelection}
  onClick={handleDelete}
/>

// Menu item with context menu
<orca.components.MenuText
  title="Share"
  preIcon="ti ti-share"
  contextMenu={(close) => (
    <orca.components.Menu>
      <orca.components.MenuText title="Copy Link" onClick={() => { copyLink(); close(); }} />
      <orca.components.MenuText title="Send Email" onClick={() => { sendEmail(); close(); }} />
    </orca.components.Menu>
  )}
/>
```

###### MenuTitle()

> **MenuTitle**: (`props`) => `any`

Menu section title

###### Parameters

###### props

###### className?

`string`

###### info?

`ReactNode`

###### style?

`CSSProperties`

###### title

`string`

###### Returns

`any`

###### Example

```tsx
// Basic menu title
<orca.components.Menu>
  <orca.components.MenuTitle title="File Operations" />
  <orca.components.MenuText title="New" onClick={handleNew} />
  <orca.components.MenuText title="Open" onClick={handleOpen} />
  <orca.components.MenuSeparator />
  <orca.components.MenuTitle title="Edit Operations" />
  <orca.components.MenuText title="Copy" onClick={handleCopy} />
  <orca.components.MenuText title="Paste" onClick={handlePaste} />
</orca.components.Menu>

// Menu title with additional info
<orca.components.Menu>
  <orca.components.MenuTitle
    title="Recent Documents"
    info={<span className="count">{recentDocs.length}</span>}
  />
  {recentDocs.map(doc => (
    <orca.components.MenuText
      key={doc.id}
      title={doc.name}
      onClick={() => openDoc(doc.id)}
    />
  ))}
</orca.components.Menu>
```

###### ModalOverlay()

> **ModalOverlay**: (`props`) => `any`

Full-screen modal overlay

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Basic modal
const [isVisible, setIsVisible] = useState(false);
<orca.components.Button onClick={() => setIsVisible(true)}>
  Open Modal
</orca.components.Button>

<orca.components.ModalOverlay
  visible={isVisible}
  canClose={true}
  onClose={() => setIsVisible(false)}
>
  <div className="modal-content">
    <h2>Modal Title</h2>
    <p>This is the content of the modal...</p>
    <orca.components.Button onClick={() => setIsVisible(false)}>
      Close
    </orca.components.Button>
  </div>
</orca.components.ModalOverlay>

// Modal with blur effect
<orca.components.ModalOverlay
  visible={isImportant}
  blurred={true}
  canClose={false}
  className="important-modal"
>
  <div className="confirmation-dialog">
    <h3>Important Action Confirmation</h3>
    <p>Are you sure you want to proceed? This action cannot be undone.</p>
    <div className="actions">
      <orca.components.Button variant="outline" onClick={handleCancel}>
        Cancel
      </orca.components.Button>
      <orca.components.Button variant="dangerous" onClick={handleConfirm}>
        Confirm
      </orca.components.Button>
    </div>
  </div>
</orca.components.ModalOverlay>
```

###### Popup()

> **Popup**: (`props`) => `any`

Popup panel attached to an element.

The popup is positioned automatically relative to a target `refElement` (or explicit
`rect`) and can be constrained by an optional `boundary` element. You can also provide
`relativePosition` to explicitly set `top/left/bottom/right` CSS strings. The popup
supports vertical and horizontal placement, alignment, offsets, and boundary
adjustments (via `boundary*Offset` props). When `replacement` is enabled (default),
the popup observes size changes and updates placement automatically.

Default values: `placement: "vertical"`, `defaultPlacement: "bottom"`,
`alignment: "center"`, `offset: 4`, `crossOffset: 0`, `replacement: true`.

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Basic popup panel
const [isVisible, setIsVisible] = useState(false);
const buttonRef = useRef(null);

<orca.components.Button
  ref={buttonRef}
  onClick={() => setIsVisible(true)}
>
  Show Popup
</orca.components.Button>

<orca.components.Popup
  refElement={buttonRef}
  visible={isVisible}
  onClose={() => setIsVisible(false)}
>
  <div className="popup-content">
    <p>This is the popup content</p>
  </div>
</orca.components.Popup>

// Custom positioned and aligned popup panel
<orca.components.Popup
  refElement={anchorRef}
  visible={showPopup}
  placement="horizontal"
  defaultPlacement="right"
  alignment="center"
  offset={10}
  onClose={closePopup}
  className="custom-popup"
>
  <div className="info-card">
    <h3>Details</h3>
    <p>Here is more detailed content...</p>
  </div>
</orca.components.Popup>
```

###### QueryConditionsBuilder()

> **QueryConditionsBuilder**: (`props`) => `any`

A visual builder for creating and editing complex query conditions.
It provides a user interface for constructing nested AND/OR logic, property filters,
and other query criteria.

###### Parameters

###### props

###### onChange

(`newQuery`) => `void`

Callback fired when the query conditions are modified.

###### value

[`QueryDescription2`](#querydescription2)

The current query description object representing the conditions.

###### Returns

`any`

###### Example

```tsx
const [query, setQuery] = useState<QueryDescription2>({
  type: "and",
  conditions: []
});

<orca.components.QueryConditionsBuilder
  value={query}
  onChange={(newQuery) => setQuery(newQuery)}
/>
```

###### Segmented()

> **Segmented**: (`props`) => `any`

Segmented control for selecting from options

###### Parameters

###### props

`object` & `Omit`\<`HTMLAttributes`\<`HTMLDivElement`\>, `"onChange"`\>

###### Returns

`any`

###### Example

```tsx
// Basic segmented control
const [selected, setSelected] = useState("list");
<orca.components.Segmented
  selected={selected}
  options={[
    { value: "list", label: "List" },
    { value: "grid", label: "Grid" },
    { value: "table", label: "Table" }
  ]}
  onChange={(value) => setSelected(value)}
/>

// Segmented control with custom JSX
<orca.components.Segmented
  selected={viewMode}
  options={[
    { value: "day", jsx: <i className="ti ti-calendar-day" /> },
    { value: "week", jsx: <i className="ti ti-calendar-week" /> },
    { value: "month", jsx: <i className="ti ti-calendar-month" /> }
  ]}
  onChange={setViewMode}
  className="calendar-mode-selector"
/>
```

###### Select()

> **Select**: (`props`) => `any`

Dropdown select component

###### Parameters

###### props

[`SelectProps`](#selectprops)

###### Returns

`any`

###### Example

```tsx
// Basic dropdown selector
const [selected, setSelected] = useState(["option1"]);
<orca.components.Select
  selected={selected}
  options={[
    { value: "option1", label: "Option 1" },
    { value: "option2", label: "Option 2" },
    { value: "option3", label: "Option 3" }
  ]}
  onChange={(newSelected) => setSelected(newSelected)}
/>

// Multi-select dropdown with filtering
<orca.components.Select
  selected={selectedTags}
  options={availableTags}
  multiSelection={true}
  filter={true}
  filterPlaceholder="Search tags..."
  placeholder="Select tags"
  onChange={handleTagsChange}
/>

// Grouped dropdown selector
<orca.components.Select
  selected={[selectedLanguage]}
  options={[
    { value: "js", label: "JavaScript", group: "Frontend" },
    { value: "ts", label: "TypeScript", group: "Frontend" },
    { value: "py", label: "Python", group: "Backend" },
    { value: "go", label: "Golang", group: "Backend" }
  ]}
  pre={<i className="ti ti-code" />}
  alignment="left"
  width="200px"
  onChange={(selected) => setSelectedLanguage(selected[0])}
/>
```

###### Skeleton()

> **Skeleton**: (`props`) => `any`

Loading placeholder

###### Parameters

###### props

###### Returns

`any`

###### Example

```tsx
// Basic loading placeholder
<div className="loading-container">
  <orca.components.Skeleton />
</div>

// Layout during content loading
<div className="content-card">
  <div className="header">
    {isLoading ? <orca.components.Skeleton /> : <h2>{title}</h2>}
  </div>
  <div className="body">
    {isLoading ? (
      <>
        <orca.components.Skeleton />
        <orca.components.Skeleton />
        <orca.components.Skeleton />
      </>
    ) : (
      <p>{content}</p>
    )}
  </div>
</div>
```

###### Switch()

> **Switch**: (`props`) => `any`

Toggle switch component

###### Parameters

###### props

`object` & `Omit`\<`HTMLAttributes`\<`HTMLButtonElement`\>, `"onChange"`\>

###### Returns

`any`

###### Example

```tsx
// Basic switch
const [isOn, setIsOn] = useState(false);
<orca.components.Switch
  on={isOn}
  onChange={(newValue) => setIsOn(newValue)}
/>

// Read-only switch
<orca.components.Switch
  on={featureEnabled}
  readonly={true}
/>

// Unset state switch
<orca.components.Switch
  unset={true}
  onChange={handleInheritedSetting}
/>

// Switch with label
<div className="setting-row">
  <label>Enable Notifications</label>
  <orca.components.Switch
    on={notificationsEnabled}
    onChange={toggleNotifications}
  />
</div>
```

###### Table()

> **Table**: (`props`) => `any`

Data table component

###### Parameters

###### props

`any`

###### Returns

`any`

###### Example

```tsx
// Basic data table
<orca.components.Table
  columns={[
    { name: "Name", icon: "ti ti-file" },
    { name: "Size", icon: "ti ti-ruler" },
    { name: "Modified Date", icon: "ti ti-calendar" }
  ]}
  items={files}
  initialColumnSizes="2fr 1fr 1fr"
  rowRenderer={(item, className, index) => (
    <tr key={item.id} className={className}>
      <td>{item.name}</td>
      <td>{item.size}</td>
      <td>{item.modifiedDate}</td>
    </tr>
  )}
/>

// Table with pinned column and resizable columns
<orca.components.Table
  columns={[
    { name: "ID" },
    { name: "Product Name" },
    { name: "Price" },
    { name: "Stock" }
  ]}
  items={products}
  initialColumnSizes="80px 2fr 1fr 1fr"
  pinColumn={true}
  onColumnResize={handleColumnResize}
  className="products-table"
  rowRenderer={(product, className, index) => (
    <tr key={product.id} className={className} onClick={() => selectProduct(product.id)}>
      <td>{product.id}</td>
      <td>{product.name}</td>
      <td>{formatCurrency(product.price)}</td>
      <td>{product.stock}</td>
    </tr>
  )}
/>
```

###### TagPopup()

> **TagPopup**: (`props`) => `any`

Provides a popup menu for tag selection and creation.
Allows users to search, select existing tags, or create new ones.

###### Parameters

###### props

`object` & `Partial`\<\{ `alignment?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"` \| `"center"`; `allowBeyondContainer?`: `boolean`; `children`: (`openMenu`, `closeMenu`) => `ReactNode`; `className?`: `string`; `container?`: `RefObject`\<`HTMLElement`\>; `crossOffset?`: `number`; `defaultPlacement?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"`; `escapeToClose?`: `boolean`; `keyboardNav?`: `boolean`; `menu`: (`close`, `state?`) => `ReactNode`; `menuAttr?`: `Record`\<`string`, `any`\>; `navDirection?`: `"vertical"` \| `"both"`; `noPointerLogic?`: `boolean`; `offset?`: `number`; `onClosed?`: () => `void`; `onOpened?`: () => `void`; `placement?`: `"vertical"` \| `"horizontal"`; `style?`: `CSSProperties`; \}\>

###### Returns

`any`

###### Example

```tsx
// Basic usage
<orca.components.TagPopup
  blockId={123}
  closeMenu={() => setMenuVisible(false)}
  onTagClick={(tag) => console.log(`Selected tag: ${tag}`)}
>
  {(open) => (
    <orca.components.Button variant="outline" onClick={open}>
      Add Tag
    </orca.components.Button>
  )}
</orca.components.TagPopup>

// Custom placeholder text
<orca.components.TagPopup
  blockId={456}
  closeMenu={handleClose}
  onTagClick={handleTagSelect}
  placeholder="Search or create a new tag..."
  container={containerRef}
>
  {(open) => (
    <span onClick={open}>Manage Tags</span>
  )}
</orca.components.TagPopup>
```

###### TagPropsEditor()

> **TagPropsEditor**: (`props`) => `any`

Provides an editor interface for managing and configuring tag properties.
Allows users to add, edit, and delete tag properties, set property types and values.

###### Parameters

###### props

`object` & `Partial`\<\{ `alignment?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"` \| `"center"`; `allowBeyondContainer?`: `boolean`; `children`: (`openMenu`, `closeMenu`) => `ReactNode`; `className?`: `string`; `container?`: `RefObject`\<`HTMLElement`\>; `crossOffset?`: `number`; `defaultPlacement?`: `"top"` \| `"bottom"` \| `"left"` \| `"right"`; `escapeToClose?`: `boolean`; `keyboardNav?`: `boolean`; `menu`: (`close`, `state?`) => `ReactNode`; `menuAttr?`: `Record`\<`string`, `any`\>; `navDirection?`: `"vertical"` \| `"both"`; `noPointerLogic?`: `boolean`; `offset?`: `number`; `onClosed?`: () => `void`; `onOpened?`: () => `void`; `placement?`: `"vertical"` \| `"horizontal"`; `style?`: `CSSProperties`; \}\>

###### Returns

`any`

###### Example

```tsx
// Basic usage
<orca.components.TagPropsEditor
  blockId={123}
>
  {(open) => (
    <orca.components.Button variant="outline" onClick={open}>
      Edit Tag Properties
    </orca.components.Button>
  )}
</orca.components.TagPropsEditor>

// With custom container
<orca.components.TagPropsEditor
  blockId={456}
  container={containerRef}
>
  {(open) => (
    <span onClick={open}>Configure Properties</span>
  )}
</orca.components.TagPropsEditor>

// Combined with other components
<div className="tag-controls">
  <orca.components.TagPropsEditor blockId={789}>
    {(open) => (
      <orca.components.Button
        variant="plain"
        onClick={open}
        className="property-button"
      >
        <i className="ti ti-settings" />
      </orca.components.Button>
    )}
  </orca.components.TagPropsEditor>
</div>
```

###### Tooltip()

> **Tooltip**: (`props`) => `any`

Tooltip component

###### Parameters

###### props

###### alignment?

`"top"` \| `"bottom"` \| `"left"` \| `"right"` \| `"center"`

###### allowBeyondContainer?

`boolean`

###### children

`ReactElement`

###### defaultPlacement?

`"top"` \| `"bottom"` \| `"left"` \| `"right"`

###### delay?

`number`

###### image?

`string`

###### modifier?

`"shift"` \| `"ctrl"` \| `"alt"` \| `"meta"`

###### placement?

`"vertical"` \| `"horizontal"`

###### shortcut?

`string`

###### text

`ReactNode`

###### Returns

`any`

###### Example

```tsx
// Basic text tooltip
<orca.components.Tooltip text="Delete this item">
  <button><i className="ti ti-trash" /></button>
</orca.components.Tooltip>

// Tooltip with shortcut
<orca.components.Tooltip
  text="Save document"
  shortcut="⌘S"
  defaultPlacement="bottom"
>
  <orca.components.Button variant="solid">
    <i className="ti ti-device-floppy" />
  </orca.components.Button>
</orca.components.Tooltip>

// Tooltip with image preview
<orca.components.Tooltip
  text="View original image"
  image="/path/to/preview.jpg"
  placement="horizontal"
  alignment="top"
  delay={500}
>
  <div className="thumbnail">
    <img src="/path/to/thumbnail.jpg" alt="Thumbnail" />
  </div>
</orca.components.Tooltip>
```

###### Example

```tsx
import * as React from "react"

function MyPluginUI() {
  const Button = orca.components.Button
  return (
    <Button
      variant="solid"
      onClick={() => console.log("Clicked!")}>
      Click Me
    </Button>
  )
}
```

##### contexts

> **contexts**: `object`

React contexts exposed for use in plugins.

###### BlockEditorContext

> **BlockEditorContext**: `Context`\<\{ `active`: `boolean`; `editor`: `RefObject`\<`HTMLDivElement`\>; `panelId`: `string`; `rootBlockId`: `any`; \}\>

Block editor context for accessing the current block editor instance.

This React context provides access to the currently focused block editor's
DOM references, panel identity and active state. It is
useful for plugins that need to interact with the editor directly, such as
custom UI overlays, toolbars, or editor extensions.

###### Example

```tsx
const { useContext } = window.React
const { useSnapshot } = window.Valtio

const BlockEditorContext = orca.contexts.BlockEditorContext

function MyEditorPlugin() {
  const editorCtx = useContext(BlockEditorContext)

  const { editor, panelId, rootBlockId } = editorCtx
  const { active } = useSnapshot(editorCtx)

  // Use editor ref to position overlays relative to the editor

  return active ? (
    <div>Editing block {rootBlockId} in panel {panelId}</div>
  ) : null
}
```

###### ImageViewerContext

> **ImageViewerContext**: `object`

Image viewer context for displaying images in a modal viewer.

###### Example

```tsx
const ImageViewerContext = orca.contexts.ImageViewerContext
const { viewImages } = React.useContext(ImageViewerContext)

const onImageClick = (e) => {
  viewImages(["https://example.com/image.png"], e.currentTarget)
}
```

###### ImageViewerContext.viewImages()

> **viewImages**(`images`, `thumbnail`, `options?`): `void`

Opens the image viewer to display a list of images.

###### Parameters

###### images

`string`[]

An array of image URLs to display in the viewer.

###### thumbnail

`HTMLImageElement`

The source image element used for transition animation.

###### options?

Optional viewer configuration such as initial rotation.

###### initialRotation?

`number`

###### Returns

`void`

###### QueryContext

> **QueryContext**: `Context`\<\{ `getAllIds`: (`group?`) => `Promise`\<`number`[]\>; `isRootCollapsed`: `boolean`; `loadPage`: (`page`, `pageSize?`, `group?`) => `Promise`\<`any`[]\>; `setRootCollapsed`: (`collapsed`) => `void`; \}\>

Query context for interacting with the query editor's result loading.

This React context provides pagination and full-id loading helpers for
custom query views. Custom views should consume this context to manage
their own pagination (loading more pages of blocks) using the loaded
results provided in their props.

###### Example

```tsx
const { useContext } = window.React

const QueryContext = orca.contexts.QueryContext

function TimelineView({ data, options }) {
  const { loadPage, getAllIds } = useContext(QueryContext)

  async function loadMore() {
    const nextPage = (options.page ?? 1) + 1
    const moreIds = await loadPage(nextPage, undefined, undefined)
    options.page = nextPage
    // ... append moreIds to the view's state
  }

  return <div>Timeline of {data.length} group(s)</div>
}
```

###### ZContext

> **ZContext**: `Context`\<`number`\>

Z-index context for managing hierarchical stacking order of UI elements.

This React context provides the current z-index value for components that
need to establish their own stacking contexts (e.g., popups, tooltips,
maximized overlays). Components that render into portals or elevated
layers should consume this context and offset their z-index from the
provided value to ensure proper stacking order.

###### Example

```tsx
import { useContext } from "react"

const ZContext = orca.contexts.ZContext

function MyPopup() {
  const zIndex = useContext(ZContext)

  return (
    <div style={{ zIndex: zIndex + 10 }}>
      Popup content
    </div>
  )
}
```

##### converters

> **converters**: `object`

Content converter API, used to register converters for transforming blocks and inline content
between different formats (e.g., html, plain text, markdown).

###### blockConvert()

> **blockConvert**(`format`, `blockContent`, `repr`, `block?`, `forExport?`, `context?`): `Promise`\<`string`\>

Converts a block to a specific format.
This is typically used internally by the system when exporting content.

###### Parameters

###### format

`string`

The target format to convert to

###### blockContent

[`BlockForConversion`](#blockforconversion)

The block content to convert

###### repr

[`Repr`](#repr)

The block representation object

###### block?

[`Block`](#block)

Optional full block data

###### forExport?

`boolean`

Whether the conversion is for export purposes

###### context?

[`ConvertContext`](#convertcontext)

Optional conversion context with export scope information

###### Returns

`Promise`\<`string`\>

A Promise that resolves to the converted string

###### Example

```ts
const htmlContent = await orca.converters.blockConvert(
  "html",
  blockContent,
  { type: "myplugin.customBlock", data: { key: "value" } },
  block,
  true,
  { exportRootIds: [block.id] }
)
```

###### inlineConvert()

> **inlineConvert**(`format`, `type`, `content`, `forExport?`, `context?`): `Promise`\<`string`\>

Converts an inline content fragment to a specific format.
This is typically used internally by the system when exporting content.

###### Parameters

###### format

`string`

The target format to convert to

###### type

`string`

The type of the inline content

###### content

[`ContentFragment`](#contentfragment)

The inline content fragment to convert

###### forExport?

`boolean`

###### context?

[`ConvertContext`](#convertcontext)

###### Returns

`Promise`\<`string`\>

A Promise that resolves to the converted string

###### Example

```ts
const markdownText = await orca.converters.inlineConvert(
  "markdown",
  "myplugin.highlight",
  { t: "myplugin.highlight", v: "Important note" }
)
```

###### registerBlock()

> **registerBlock**(`format`, `type`, `fn`): `void`

Registers a block converter for transforming a block type to a specific format.

###### Parameters

###### format

`string`

The target format (e.g., "plain", "html", "markdown")

###### type

`string`

The block type to convert from

###### fn

(`blockContent`, `repr`, `block?`, `forExport?`, `context?`) => `string` \| `Promise`\<`string`\>

Conversion function that transforms block content to the target format

###### Returns

`void`

###### Example

```ts
// Convert a countdown block to HTML
orca.converters.registerBlock(
  "html",
  "myplugin.countdown",
  (blockContent, repr, block, forExport, context) => {
    const date = new Date(repr.date)
    return `<div class="countdown" data-date="${date.toISOString()}">
      <span class="label">${repr.label}</span>
      <span class="date">${date.toLocaleDateString()}</span>
    </div>`
  }
)
```

###### registerInline()

> **registerInline**(`format`, `type`, `fn`): `void`

Registers an inline content converter for transforming inline content to a specific format.

###### Parameters

###### format

`string`

The target format (e.g., "plain", "html", "markdown")

###### type

`string`

The inline content type to convert from

###### fn

(`content`, `forExport?`, `context?`) => `string` \| `Promise`\<`string`\>

Conversion function that transforms inline content to the target format

###### Returns

`void`

###### Example

```ts
// Convert a custom highlight inline content to Markdown
orca.converters.registerInline(
  "markdown",
  "myplugin.highlight",
  (content) => {
    return `==${content.v}==`
  }
)

// Convert a user mention to HTML
orca.converters.registerInline(
  "html",
  "myplugin.userMention",
  (content) => {
    return `<span class="user-mention" data-user-id="${content.id}">@${content.v}</span>`
  }
)
```

###### unregisterBlock()

> **unregisterBlock**(`format`, `type`): `void`

Unregisters a block converter.

###### Parameters

###### format

`string`

The target format the converter was registered for

###### type

`string`

The block type the converter was registered for

###### Returns

`void`

###### Example

```ts
orca.converters.unregisterBlock("html", "myplugin.countdown")
```

###### unregisterInline()

> **unregisterInline**(`format`, `type`): `void`

Unregisters an inline content converter.

###### Parameters

###### format

`string`

The target format the converter was registered for

###### type

`string`

The inline content type the converter was registered for

###### Returns

`void`

###### Example

```ts
orca.converters.unregisterInline("markdown", "myplugin.highlight")
```

###### Example

```ts
// Register a block converter
orca.converters.registerBlock(
  "html",
  "myplugin.customBlock",
  (blockContent, repr) => {
    return `<div class="custom-block">${blockContent.text}</div>`
  }
)
```

##### editorSidetools

> **editorSidetools**: `object`

Editor sidetools API for adding custom tools to the block editor's sidebar.
This allows plugins to add custom utilities and functionality in the editor sidebar.

###### registerEditorSidetool()

> **registerEditorSidetool**(`id`, `tool`): `void`

Registers a custom tool in the editor sidebar.

###### Parameters

###### id

`string`

A unique identifier for the sidetool

###### tool

[`EditorSidetool`](#editorsidetool)

The sidetool configuration with a render function

###### Returns

`void`

###### Example

```tsx
// Register a custom sidetool
orca.editorSidetools.registerEditorSidetool("myplugin.outlineViewer", {
  render: (rootBlockId, panelId) => (
    <Tooltip
      text={t("Outline Viewer")}
      shortcut={orca.state.shortcuts["toggleOutlineViewer"]}
      placement="horizontal"
    >
      <Button
        className={`orca-block-editor-sidetools-btn ${isViewerOpened ? "orca-opened" : ""}`}
        variant="plain"
        onClick={toggleOutlineViewer}
      >
        <i className="ti ti-align-justified" />
      </Button>
    </Tooltip>
  )
})
```

###### unregisterEditorSidetool()

> **unregisterEditorSidetool**(`id`): `void`

Unregisters a previously registered editor sidetool.

###### Parameters

###### id

`string`

The identifier of the editor sidetool to unregister

###### Returns

`void`

###### Example

```ts
// When unloading a plugin
orca.editorSidetools.unregisterEditorSidetool("myplugin.outlineViewer")
```

###### Example

```ts
// Register a custom sidetool
orca.editorSidetools.registerEditorSidetool("myplugin.outlineViewer", {
  render: (rootBlockId, panelId) => (
    <Tooltip
      text={t("Outline Viewer")}
      shortcut={orca.state.shortcuts["toggleOutlineViewer"]}
      placement="horizontal"
    >
      <Button
        className={`orca-block-editor-sidetools-btn ${isViewerOpened ? "orca-opened" : ""}`}
        variant="plain"
        onClick={toggleOutlineViewer}
      >
        <i className="ti ti-align-justified" />
      </Button>
    </Tooltip>
  )
})
```

##### headbar

> **headbar**: `object`

Headbar API for registering custom buttons in the application's header bar.

###### registerHeadbarButton()

> **registerHeadbarButton**(`id`, `render`): `void`

Registers a custom button in the Orca headbar.

###### Parameters

###### id

`string`

A unique identifier for the button

###### render

() => `ReactElement`

A function that returns a React element to render

###### Returns

`void`

###### Example

```tsx
orca.headbar.registerHeadbarButton("myplugin.settingsButton", () => (
  <orca.components.Button
    variant="plain"
    onClick={() => orca.commands.invokeCommand("myplugin.openSettings")}
  >
    <i className="ti ti-settings-filled" />
  </orca.components.Button>
))
```

###### unregisterHeadbarButton()

> **unregisterHeadbarButton**(`id`): `void`

Unregisters a previously registered headbar button.

###### Parameters

###### id

`string`

The identifier of the button to unregister

###### Returns

`void`

###### Example

```ts
// When unloading the plugin
orca.headbar.unregisterHeadbarButton("myplugin.settingsButton")
```

###### Example

```ts
// Register a custom button in the headbar
orca.headbar.registerHeadbarButton("myplugin.syncButton", () => (
  <orca.components.Button
    variant="plain"
    onClick={() => syncData()}
  >
    <i className="ti ti-refresh" />
  </orca.components.Button>
))
```

##### nav

> **nav**: `object`

Navigation API, used to control Orca's panel navigation and layout.
Provides methods for managing panels, navigating between views, and handling navigation history.

###### addTo()

> **addTo**(`id`, `dir`, `src?`): `string`

Adds a new panel next to an existing panel in the specified direction.

###### Parameters

###### id

`string`

The ID of the existing panel to add the new panel next to

###### dir

The direction to add the panel ("top", "bottom", "left", or "right")

`"top"` | `"bottom"` | `"left"` | `"right"`

###### src?

`Pick`\<[`ViewPanel`](#viewpanel), `"view"` \| `"viewArgs"` \| `"viewState"`\>

Optional parameters for the new panel's view, view arguments, and state

###### Returns

`string`

The ID of the newly created panel, or null if the panel couldn't be created

###### Example

```ts
// Add a new panel to the right of the current panel
const newPanelId = orca.nav.addTo(orca.state.activePanel, "right")
```

###### changeSizes()

> **changeSizes**(`startPanelId`, `values`): `void`

Changes the sizes of panels starting from the specified panel.

###### Parameters

###### startPanelId

`string`

The ID of the starting panel

###### values

`number`[]

Array of new size values

###### Returns

`void`

###### Example

```ts
// Resize panels starting from the current panel
orca.nav.changeSizes(orca.state.activePanel, [300, 700])
```

###### close()

> **close**(`id`): `void`

Closes a panel by its ID.

###### Parameters

###### id

`string`

The ID of the panel to close

###### Returns

`void`

###### Example

```ts
// Close the current panel
orca.nav.close(orca.state.activePanel)
```

###### closeAllBut()

> **closeAllBut**(`id`): `void`

Closes all panels except the specified one.

###### Parameters

###### id

`string`

The ID of the panel to keep open

###### Returns

`void`

###### Example

```ts
// Close all panels except the current one
orca.nav.closeAllBut(orca.state.activePanel)
```

###### findViewPanel()

> **findViewPanel**(`id`, `panels`): [`ViewPanel`](#viewpanel)

Finds a view panel by its ID within the panel structure.

###### Parameters

###### id

`string`

The ID of the panel to find

###### panels

[`RowPanel`](#rowpanel)

The root panel structure to search in

###### Returns

[`ViewPanel`](#viewpanel)

The found ViewPanel or null if not found

###### Example

```ts
const panel = orca.nav.findViewPanel("panel1", orca.state.panels)
if (panel) {
  console.log("Panel view:", panel.view)
}
```

###### focusNext()

> **focusNext**(): `void`

Focuses the next panel in the tab order.

###### Returns

`void`

###### Example

```ts
orca.nav.focusNext()
```

###### focusPrev()

> **focusPrev**(): `void`

Focuses the previous panel in the tab order.

###### Returns

`void`

###### Example

```ts
orca.nav.focusPrev()
```

###### goBack()

> **goBack**(`options?`): `void`

Navigates back to a previous panel state in history.

###### Parameters

###### options?

Optional navigation settings

###### steps?

`number`

Number of valid history steps to go back

###### withRedo?

`boolean`

Whether to allow redo (forward navigation) after going back

###### Returns

`void`

###### Example

```ts
// Go back one step with redo support
orca.nav.goBack({ withRedo: true })

// Go back three valid history steps
orca.nav.goBack({ withRedo: true, steps: 3 })
```

###### goForward()

> **goForward**(`options?`): `void`

Navigates forward to a later panel state in history.

###### Parameters

###### options?

Optional navigation settings

###### steps?

`number`

Number of valid history steps to go forward

###### Returns

`void`

###### Example

```ts
orca.nav.goForward()
orca.nav.goForward({ steps: 2 })
```

###### goTo()

> **goTo**(`view`, `viewArgs?`, `panelId?`): `void`

Navigates to a specific view in the specified panel or current active panel.

###### Parameters

###### view

`string`

The type of view to navigate to ("journal" or "block")

###### viewArgs?

`Record`\<`string`, `any`\>

Arguments for the view, such as blockId or date

###### panelId?

`string`

Optional panel ID to navigate in, defaults to active panel

###### Returns

`void`

###### Example

```ts
// Open a specific block in the current panel
orca.nav.goTo("block", { blockId: 123 })

// Open today's journal in a specific panel
orca.nav.goTo("journal", { date: new Date() }, "panel1")
```

###### isThereMoreThanOneViewPanel()

> **isThereMoreThanOneViewPanel**(): `boolean`

Checks if there is more than one view panel open.

###### Returns

`boolean`

True if there is more than one view panel, false otherwise

###### Example

```ts
if (orca.nav.isThereMoreThanOneViewPanel()) {
  console.log("Multiple panels are open")
}
```

###### move()

> **move**(`from`, `to`, `dir`): `void`

Moves a panel from one location to another in the specified direction.

###### Parameters

###### from

`string`

The ID of the panel to move

###### to

`string`

The ID of the destination panel

###### dir

The direction to move the panel relative to the destination panel

`"top"` | `"bottom"` | `"left"` | `"right"`

###### Returns

`void`

###### Example

```ts
// Move panel1 to the bottom of panel2
orca.nav.move("panel1", "panel2", "bottom")
```

###### openInLastPanel()

> **openInLastPanel**(`view`, `viewArgs?`): `void`

Opens a view in the last used panel or creates a new one if needed.
Useful for opening content in a separate panel.

###### Parameters

###### view

`string`

The type of view to open ("journal" or "block")

###### viewArgs?

`Record`\<`string`, `any`\>

Arguments for the view, such as blockId or date

###### Returns

`void`

###### Example

```ts
// Open a block in a new or last used panel
orca.nav.openInLastPanel("block", { blockId: 123 })
```

###### replace()

> **replace**(`view`, `viewArgs?`, `panelId?`): `void`

Replace the view of a panel without recording history.

This updates the specified panel's view and its view arguments in-place.
If `panelId` is omitted, the currently active panel is used. This method
does not push an entry into the panel back/forward history stacks (unlike
`nav.goTo`).

###### Parameters

###### view

`string`

The view type to display in the panel (e.g. "journal" | "block").

###### viewArgs?

`Record`\<`string`, `any`\>

Optional arguments passed to the view. Usually an object
  containing identifiers such as `{ blockId }` or `{ date }`.

###### panelId?

`string`

Optional panel id to target. Defaults to the active panel.

###### Returns

`void`

void

###### Example

```ts
// Replace the active panel with a block view
orca.nav.replace("block", { blockId: 123 })

// Replace a specific panel by id
orca.nav.replace("journal", { date: new Date() }, panelId)
```

###### switchFocusTo()

> **switchFocusTo**(`id`): `void`

Switches focus to the specified panel.

###### Parameters

###### id

`string`

The ID of the panel to focus

###### Returns

`void`

###### Example

```ts
orca.nav.switchFocusTo("panel1")
```

###### Example

```ts
// Open a block in the current panel
orca.nav.goTo("block", { blockId: 123 })

// Open a block in a new panel
orca.nav.openInLastPanel("block", { blockId: 123 })
```

##### notify()

> **notify**: (`type`, `message`, `options?`) => `void`

Display a notification to the user. Notifications appear in the bottom right corner of the application
and can be used to inform users about events, actions, or state changes.

###### Parameters

###### type

The type of notification, which determines its appearance and icon

`"info"` | `"success"` | `"warn"` | `"error"`

###### message

`string`

The main notification message to display

###### options?

Optional configuration including title and action callback

###### action?

() => `void` \| `Promise`\<`void`\>

###### title?

`string`

###### Returns

`void`

###### Example

```ts
// Simple info notification
orca.notify("info", "Processing complete")

// Error notification with title
orca.notify("error", "Failed to connect to API", {
  title: "Connection Error"
})

// Success notification with action button
orca.notify("success", "File exported successfully", {
  title: "Export Complete",
  action: () => {
    orca.commands.invokeCommand("myplugin.openExportedFile")
  }
})
```

##### panels

> **panels**: `object`

Panel renderer API, used to register custom panel types.
Panels are the main views in the application (e.g., journal panel, block panel).

###### registerPanel()

> **registerPanel**(`type`, `renderer`): `void`

Registers a custom panel renderer.

###### Parameters

###### type

`string`

The type identifier for the panel (e.g., "myplugin.customPanel")

###### renderer

`any`

The React component that renders the panel

###### Returns

`void`

###### Example

```ts
import TimelinePanel from "./TimelinePanel"

orca.panels.registerPanel(
  "myplugin.timeline",
  TimelinePanel
)
```

###### unregisterPanel()

> **unregisterPanel**(`type`): `void`

Unregisters a previously registered panel renderer.

###### Parameters

###### type

`string`

The type identifier of the panel renderer to remove

###### Returns

`void`

###### Example

```ts
orca.panels.unregisterPanel("myplugin.timeline")
```

###### Example

```ts
import CustomPanel from "./CustomPanel"

orca.panels.registerPanel(
  "myplugin.customPanel",
  CustomPanel
)
```

##### plugins

> **plugins**: `object`

Plugin management API, used to register, enable, disable, and manage plugin data and settings.

###### clearData()

> **clearData**(`name`): `Promise`\<`void`\>

Removes all data stored by a plugin.

###### Parameters

###### name

`string`

The name of the plugin

###### Returns

`Promise`\<`void`\>

A Promise that resolves when all data is cleared

###### Example

```ts
await orca.plugins.clearData("my-plugin")
```

###### deployMarketplacePlugin()

> **deployMarketplacePlugin**(`id`, `zipUrl`): `Promise`\<`void`\>

Downloads and deploys a marketplace plugin zip package into the local plugins directory.

###### Parameters

###### id

`string`

###### zipUrl

`string`

###### Returns

`Promise`\<`void`\>

###### disable()

> **disable**(`name`): `Promise`\<`void`\>

Disables a plugin without unregistering it.
The plugin will remain installed but won't be loaded until enabled again.

###### Parameters

###### name

`string`

The name of the plugin to disable

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the plugin is disabled

###### Example

```ts
await orca.plugins.disable("my-plugin")
```

###### enable()

> **enable**(`name`): `Promise`\<`void`\>

Enables a previously disabled plugin.

###### Parameters

###### name

`string`

The name of the plugin to enable

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the plugin is enabled

###### Example

```ts
await orca.plugins.enable("my-plugin")
```

###### existsFile()

> **existsFile**(`name`, `filePath`, `pluginAsRoot?`): `Promise`\<`boolean`\>

Checks if a file exists in the plugin's data directory.

###### Parameters

###### name

`string`

The name of the plugin

###### filePath

`string`

The path to the file relative to the plugin's data directory

###### pluginAsRoot?

`boolean`

Whether to use the plugin's directory as the root (defaults to false, which uses the repo's plugin data directory)

###### Returns

`Promise`\<`boolean`\>

A Promise that resolves to true if the file exists, false otherwise

###### Example

```ts
const exists = await orca.plugins.existsFile("my-plugin", "data.json")
```

###### getData()

> **getData**(`name`, `key`): `Promise`\<`any`\>

Retrieves data stored by a plugin.

###### Parameters

###### name

`string`

The name of the plugin

###### key

`string`

The key of the data to retrieve

###### Returns

`Promise`\<`any`\>

A Promise that resolves to the stored data

###### Example

```ts
const userData = await orca.plugins.getData("my-plugin", "user-preferences")
console.log("User preferences:", userData)
```

###### getDataKeys()

> **getDataKeys**(`name`): `Promise`\<`string`[]\>

Gets all data keys stored by a plugin.

###### Parameters

###### name

`string`

The name of the plugin

###### Returns

`Promise`\<`string`[]\>

A Promise that resolves to an array of key strings

###### Example

```ts
const keys = await orca.plugins.getDataKeys("my-plugin")
console.log("Stored data keys:", keys)
```

###### getInstalledPluginManifests()

> **getInstalledPluginManifests**(`ids`): `Promise`\<`Record`\<`string`, [`InstalledPluginManifest`](#installedpluginmanifest)\>\>

Reads manifests of installed plugins from their local plugin folders.

###### Parameters

###### ids

`string`[]

###### Returns

`Promise`\<`Record`\<`string`, [`InstalledPluginManifest`](#installedpluginmanifest)\>\>

###### getInstalledVersions()

> **getInstalledVersions**(`ids`): `Promise`\<`Record`\<`string`, `string`\>\>

Reads installed plugin versions from local plugin folders.

###### Parameters

###### ids

`string`[]

###### Returns

`Promise`\<`Record`\<`string`, `string`\>\>

###### listFiles()

> **listFiles**(`name`, `folderOrRoot?`, `pluginAsRoot?`): `Promise`\<`string`[]\>

Lists files in the plugin's data directory recursively.

###### Parameters

###### name

`string`

The name of the plugin

###### folderOrRoot?

Either a folder path relative to the plugin's data directory to scope the listing to (e.g. `"a/b"`), or a boolean treated as the legacy `pluginAsRoot` flag. When omitted, all files in the plugin's data directory are listed.

`string` | `boolean`

###### pluginAsRoot?

`boolean`

Whether to use the plugin's directory as the root (defaults to false, which uses the repo's plugin data directory). Ignored when `folderOrRoot` is a boolean.

###### Returns

`Promise`\<`string`[]\>

A Promise that resolves to an array of file paths relative to the plugin's data directory. Returns an empty array when the folder does not exist or is not a directory.

###### Example

```ts
const files = await orca.plugins.listFiles("my-plugin")
console.log("Plugin files:", files)

// Only files under the "a/b" folder (paths are relative to the plugin root)
const folderFiles = await orca.plugins.listFiles("my-plugin", "a/b")
console.log("Files under a/b:", folderFiles)
```

###### load()

> **load**(`name`, `schema`, `settings`): `Promise`\<`void`\>

Loads a plugin with the given schema and settings.
This is typically called internally by the plugin system.

###### Parameters

###### name

`string`

The name of the plugin to load

###### schema

[`PluginSettingsSchema`](#pluginsettingsschema)

The settings schema for the plugin

###### settings

`Record`\<`string`, `any`\>

The current settings for the plugin

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the plugin is loaded

###### readFile()

> **readFile**(`name`, `filePath`, `type?`, `pluginAsRoot?`): `Promise`\<`string` \| `ArrayBuffer`\>

Reads a file from the plugin's data directory in the current repository.

###### Parameters

###### name

`string`

The name of the plugin

###### filePath

`string`

The path to the file relative to the plugin's data directory

###### type?

The expected return type, either "string" or "buffer" (defaults to "string")

`"string"` | `"buffer"`

###### pluginAsRoot?

`boolean`

Whether to use the plugin's directory as the root (defaults to false, which uses the repo's plugin data directory)

###### Returns

`Promise`\<`string` \| `ArrayBuffer`\>

A Promise that resolves to the file content as a string or ArrayBuffer, or null if not found

###### Example

```ts
// Read as string
const config = await orca.plugins.readFile("my-plugin", "config.json")

// Read as binary
const imgData = await orca.plugins.readFile("my-plugin", "icon.png", "buffer")
```

###### register()

> **register**(`name`): `Promise`\<`void`\>

Registers a plugin with Orca.
This is typically called automatically when a plugin is installed.

###### Parameters

###### name

`string`

The name of the plugin to register

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the plugin is registered

###### Example

```ts
await orca.plugins.register("my-plugin")
```

###### removeData()

> **removeData**(`name`, `key`): `Promise`\<`void`\>

Removes a specific piece of data stored by a plugin.

###### Parameters

###### name

`string`

The name of the plugin

###### key

`string`

The key of the data to remove

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the data is removed

###### Example

```ts
await orca.plugins.removeData("my-plugin", "cached-results")
```

###### removeFile()

> **removeFile**(`name`, `filePath`, `pluginAsRoot?`): `Promise`\<`void`\>

Removes a file from the plugin's data directory.

###### Parameters

###### name

`string`

The name of the plugin

###### filePath

`string`

The path to the file relative to the plugin's data directory

###### pluginAsRoot?

`boolean`

Whether to use the plugin's directory as the root (defaults to false, which uses the repo's plugin data directory)

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the file is removed

###### Example

```ts
await orca.plugins.removeFile("my-plugin", "temp-log.txt")
```

###### removeFolder()

> **removeFolder**(`name`, `folderPath`, `pluginAsRoot?`): `Promise`\<`void`\>

Removes a folder from the plugin's data directory.

###### Parameters

###### name

`string`

The name of the plugin

###### folderPath

`string`

The path to the folder relative to the plugin's data directory

###### pluginAsRoot?

`boolean`

Whether to use the plugin's directory as the root (defaults to false, which uses the repo's plugin data directory)

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the folder is removed

###### Example

```ts
await orca.plugins.removeFolder("my-plugin", "temp-folder")
```

###### setData()

> **setData**(`name`, `key`, `value`): `Promise`\<`void`\>

Stores data for a plugin.

###### Parameters

###### name

`string`

The name of the plugin

###### key

`string`

The key to store the data under

###### value

The data to store (string, number, ArrayBuffer, or null)

`string` | `number` | `ArrayBuffer`

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the data is stored

###### Example

```ts
await orca.plugins.setData(
  "my-plugin",
  "user-preferences",
  JSON.stringify({ theme: "dark", fontSize: 14 })
)
```

###### setSettings()

> **setSettings**(`to`, `name`, `settings`): `Promise`\<`void`\>

Sets settings for a plugin at either the application or repository level.

###### Parameters

###### to

The scope of the settings ("app" for application-wide or "repo" for repository-specific)

`"app"` | `"repo"`

###### name

`string`

The name of the plugin

###### settings

`Record`\<`string`, `any`\>

The settings to set

###### Returns

`Promise`\<`void`\>

A Promise that resolves when settings are saved

###### Example

```ts
// Save app-level settings
await orca.plugins.setSettings("app", "my-plugin", {
  apiKey: "sk-123456789",
  theme: "dark"
})

// Save repo-specific settings
await orca.plugins.setSettings("repo", "my-plugin", {
  customTemplates: ["template1", "template2"]
})
```

###### setSettingsSchema()

> **setSettingsSchema**(`name`, `schema`): `Promise`\<`void`\>

Sets the settings schema for a plugin, defining what settings are available
and how they should be presented in the UI.

###### Parameters

###### name

`string`

The name of the plugin

###### schema

[`PluginSettingsSchema`](#pluginsettingsschema)

The settings schema defining available settings

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the schema is set

###### Example

```ts
await orca.plugins.setSettingsSchema("my-plugin", {
  apiKey: {
    label: "API Key",
    description: "Your API key for the service",
    type: "string"
  },
  enableFeature: {
    label: "Enable Feature",
    description: "Turn on advanced features",
    type: "boolean",
    defaultValue: false
  }
})
```

###### unload()

> **unload**(`name`): `Promise`\<`void`\>

Unloads a plugin. This is called when disabling or unregistering a plugin.
This is typically called internally by the plugin system.

###### Parameters

###### name

`string`

The name of the plugin to unload

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the plugin is unloaded

###### unregister()

> **unregister**(`name`): `Promise`\<`void`\>

Unregisters a plugin from Orca.
This is typically called automatically when a plugin is uninstalled.

###### Parameters

###### name

`string`

The name of the plugin to unregister

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the plugin is unregistered

###### Example

```ts
await orca.plugins.unregister("my-plugin")
```

###### writeFile()

> **writeFile**(`name`, `filePath`, `data`, `pluginAsRoot?`): `Promise`\<`void`\>

Writes a file to the plugin's data directory in the current repository.
Automatically creates parent directories if they don't exist.

###### Parameters

###### name

`string`

The name of the plugin

###### filePath

`string`

The path to the file relative to the plugin's data directory

###### data

The data to write, either a string or an ArrayBuffer

`string` | `ArrayBuffer`

###### pluginAsRoot?

`boolean`

Whether to use the plugin's directory as the root (defaults to false, which uses the repo's plugin data directory)

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the file is written

###### Example

```ts
await orca.plugins.writeFile("my-plugin", "notes.txt", "Hello Orca!")
```

###### Example

```ts
// Register a plugin
await orca.plugins.register("my-plugin")

// Set plugin settings schema
await orca.plugins.setSettingsSchema("my-plugin", {
  apiKey: {
    label: "API Key",
    description: "Your API key for the service",
    type: "string"
  }
})
```

##### queryViews

> **queryViews**: `object`

Query views API for registering custom result views that appear in the
query editor's result view switcher. Custom views render the matched blocks
of a query and can manage their own pagination via
`orca.contexts.QueryContext`.

###### registerQueryView()

> **registerQueryView**(`id`, `view`): `void`

Registers a custom query view in the query editor's result view switcher.

###### Parameters

###### id

`string`

A unique identifier for the view

###### view

[`QueryView`](#queryview)

The query view configuration

###### Returns

`void`

###### Example

```ts
orca.queryViews.registerQueryView("myplugin.timeline", {
  icon: "ti ti-calendar-stats",
  title: "Timeline",
  render: TimelineView,
})
```

###### unregisterQueryView()

> **unregisterQueryView**(`id`): `void`

Unregisters a previously registered custom query view.

###### Parameters

###### id

`string`

The identifier of the query view to unregister

###### Returns

`void`

###### Example

```ts
orca.queryViews.unregisterQueryView("myplugin.timeline")
```

###### Example

```tsx
// Register a custom query view (component uses window.React / window.Valtio)
orca.queryViews.registerQueryView("myplugin.timeline", {
  icon: "ti ti-calendar-stats",
  title: "Timeline",
  defaultOptions: { zoom: "day" },
  render: TimelineView,
})
```

##### renderers

> **renderers**: `object`

Renderer management API, used to register custom block and inline content renderers.

###### registerBlock()

> **registerBlock**(`type`, `isEditable`, `renderer`, `opts?`): `void`

Registers a custom block renderer.

###### Parameters

###### type

`string`

The type identifier for the block (e.g., "myplugin.diagram")

###### isEditable

`boolean`

Whether this block type should be editable

###### renderer

`any`

The React component that renders the block

###### opts?

Optional settings for block rendering.
              - `assetFields`: property names that may contain asset references
                (used for proper asset handling during import/export)
              - `useChildren`: whether this block type renders its children itself
              - `foldInQuery`: whether this block type should be folded in query contexts

###### assetFields?

`string`[]

###### foldInQuery?

`boolean`

###### useChildren?

`boolean`

###### Returns

`void`

###### Example

```ts
import DiagramBlock from "./DiagramBlock"

// Register a block renderer without asset fields
orca.renderers.registerBlock(
  "myplugin.diagram",
  true,
  DiagramBlock
)

// Register a block renderer with asset fields
orca.renderers.registerBlock(
  "myplugin.attachment",
  true,
  AttachmentBlock,
  { assetFields: ["url", "thumbnailUrl"] }
)

// Register a block renderer that uses children for custom layout
orca.renderers.registerBlock(
  "myplugin.tabs",
  false,
  TabsBlock,
  { useChildren: true }
)

// Register a block renderer with query folding metadata
orca.renderers.registerBlock(
  "myplugin.queryCard",
  false,
  QueryCardBlock,
  { foldInQuery: true }
)
```

###### registerInline()

> **registerInline**(`type`, `isEditable`, `renderer`): `void`

Registers a custom inline content renderer.

###### Parameters

###### type

`string`

The type identifier for the inline content (e.g., "myplugin.special")

###### isEditable

`boolean`

Whether this inline content should be editable

###### renderer

`any`

The React component that renders the inline content

###### Returns

`void`

###### Example

```ts
import SpecialInline from "./SpecialInline"

orca.renderers.registerInline(
  "myplugin.special",
  true,
  SpecialInline
)
```

###### unregisterBlock()

> **unregisterBlock**(`type`): `void`

Unregisters a previously registered block renderer.

###### Parameters

###### type

`string`

The type identifier of the block renderer to remove

###### Returns

`void`

###### Example

```ts
orca.renderers.unregisterBlock("myplugin.diagram")
```

###### unregisterInline()

> **unregisterInline**(`type`): `void`

Unregisters a previously registered inline content renderer.

###### Parameters

###### type

`string`

The type identifier of the inline content renderer to remove

###### Returns

`void`

###### Example

```ts
orca.renderers.unregisterInline("myplugin.special")
```

###### Example

```ts
// Register a custom block renderer
orca.renderers.registerBlock(
  "myplugin.customBlock",
  true,
  CustomBlockRenderer,
  { assetFields: ["image", "attachmentUrl"] }
)
```

##### shortcuts

> **shortcuts**: `object`

Keyboard shortcuts management API, used to assign, reset and reload keyboard shortcuts.

###### assign()

> **assign**(`shortcut`, `command`): `Promise`\<`void`\>

Assigns a keyboard shortcut to a command.
If the shortcut is empty, it will remove the shortcut from the command.

###### Parameters

###### shortcut

`string`

The keyboard shortcut string (e.g., "ctrl+shift+k" or "meta+p")

###### command

`string`

The command ID to bind the shortcut to

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the shortcut is assigned

###### Example

```ts
// Assign a shortcut
await orca.shortcuts.assign("ctrl+shift+k", "myplugin.myCommand")

// Remove a shortcut
await orca.shortcuts.assign("", "myplugin.myCommand")
```

###### reload()

> **reload**(): `Promise`\<`void`\>

Reloads all keyboard shortcuts from the database.
Usually not needed to be called directly as the system handles this automatically.

###### Returns

`Promise`\<`void`\>

A Promise that resolves when shortcuts are reloaded

###### reset()

> **reset**(`command`): `Promise`\<`void`\>

Resets a command to its default keyboard shortcut.

###### Parameters

###### command

`string`

The command ID to reset

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the shortcut is reset

###### Example

```ts
await orca.shortcuts.reset("core.toggleThemeMode")
```

###### Example

```ts
// Assign a new keyboard shortcut
await orca.shortcuts.assign("ctrl+shift+k", "myplugin.myCommand")

// Reset a command to its default shortcut
await orca.shortcuts.reset("myplugin.myCommand")
```

##### slashCommands

> **slashCommands**: `object`

Slash commands API for registering custom commands that appear when a user types '/' in the editor.
Slash commands provide quick access to actions directly from the editor.

###### registerSlashCommand()

> **registerSlashCommand**(`id`, `command`): `void`

Registers a slash command that appears in the slash command menu.

###### Parameters

###### id

`string`

A unique identifier for the command

###### command

[`SlashCommand`](#slashcommand)

The slash command configuration

###### Returns

`void`

###### Example

```ts
orca.slashCommands.registerSlashCommand("myplugin.insertChart", {
  icon: "ti ti-chart-bar",
  group: "Insert",        // Group name for organization in the menu
  title: "Insert Chart",  // Display name in the menu
  command: "myplugin.insertChartCommand" // Command ID to execute
})
```

###### unregisterSlashCommand()

> **unregisterSlashCommand**(`id`): `void`

Unregisters a previously registered slash command.

###### Parameters

###### id

`string`

The identifier of the slash command to unregister

###### Returns

`void`

###### Example

```ts
// When unloading a plugin
orca.slashCommands.unregisterSlashCommand("myplugin.insertChart")
```

###### Example

```ts
// Register a slash command
orca.slashCommands.registerSlashCommand("myplugin.insertTemplate", {
  icon: "ti ti-template",
  group: "Templates",
  title: "Insert Project Template",
  command: "myplugin.insertProjectTemplate"
})
```

##### state

> **state**: `object`

The current state of the Orca Note application.
This object contains the reactive state that updates as the application changes.
Plugins can read from this state to understand the current context and subscribe to changes.

###### activePanel

> **activePanel**: `string`

The ID of the currently active (focused) panel.
This can be used to target operations to the user's current working context.

###### Example

```ts
// Get the currently active panel
const activePanelId = orca.state.activePanel

// Open a block in the currently active panel
orca.nav.goTo("block", { blockId: 123 }, activePanelId)
```

###### blockConverters

> **blockConverters**: `Record`\<`string`, `Record`\<`string`, (`blockContent`, `repr`, `block?`, `forExport?`) => `string` \| `Promise`\<`string`\> \| `undefined`\> \| `undefined`\>

Registry of block converters that transform block content to different formats.
Organized as a nested record with format as the first key and block type as the second.

###### Example

```ts
// Check if a converter exists for HTML format and custom block type
const hasConverter = !!orca.state.blockConverters?.["html"]?.["myplugin.customBlock"]
```

###### blockHighlight

> **blockHighlight**: `object`

Block highlighting data. DOM nodes are stored via valtio `ref()`.
Geometry is NOT stored: it is derived at render time from
`startEl`/`endEl` relative to `origin` (see
`computeBlockHighlightGeometry`), so it stays correct when the layout
shifts while a highlight is active.

###### blockHighlight.container

> **container**: `HTMLElement`

###### blockHighlight.endEl

> **endEl**: `HTMLElement`

###### blockHighlight.origin

> **origin**: `HTMLElement`

###### blockHighlight.startEl

> **startEl**: `HTMLElement`

###### blockHighlight.type

> **type**: `"selection"` \| `"drag"`

###### blockMenuCommands

> **blockMenuCommands**: `Record`\<`string`, [`BlockMenuCommand`](#blockmenucommand) \| `undefined`\>

Registry of block menu commands that appear in block context menus.
These commands provide custom actions for blocks.

###### Example

```ts
// Check if a specific block menu command is registered
const hasExportCommand = !!orca.state.blockMenuCommands["myplugin.exportBlock"]
```

###### blockRenderers

> **blockRenderers**: `Record`\<`string`, `any`\>

Registry of block renderer components used to render different block types.
Each key is a block type, and the value is the React component used to render it.

###### Example

```ts
// Get the renderer for a specific block type
const codeBlockRenderer = orca.state.blockRenderers["code"]
```

###### blocks

> **blocks**: `Record`\<`string` \| [`DbId`](#dbid), [`Block`](#block) \| `undefined`\>

Map of all blocks currently loaded in memory, indexed by their database IDs.
This provides quick access to block data without needing backend queries.

###### Example

```ts
// Get a block by its ID
const block = orca.state.blocks[123]
if (block) {
  console.log(`Block content: ${block.text}`)
}
```

###### commandPaletteOpened

> **commandPaletteOpened**: `boolean`

Indicates whether the command palette is currently opened.
This can be used to conditionally change behavior when the command palette is active.

###### Example

```ts
if (orca.state.commandPaletteOpened) {
  console.log("Command palette is currently open")
}
```

###### commands

> **commands**: `Record`\<`string`, [`CommandWithPinyin`](#commandwithpinyin) \| `undefined`\>

Registry of all registered commands in the application, indexed by their IDs.
Each command includes pinyin data for search functionality.

###### Example

```ts
// Check if a command exists
if (orca.state.commands["core.createBlock"]) {
  console.log("Create block command is available")
}
```

###### dataDir

> **dataDir**: `string`

The absolute path to the application data directory.
This is where Orca stores configuration and other application-level data.

###### Example

```ts
console.log(`Application data directory: ${orca.state.dataDir}`)
```

###### editorSidetools

> **editorSidetools**: `Record`\<`string`, [`EditorSidetool`](#editorsidetool) \| `undefined`\>

Registry of editor sidetools that appear in the block editor's sidebar.
These tools provide additional functionality in the editor sidebar.

###### Example

```ts
// Check if a specific editor sidetool is registered
const hasTocTool = !!orca.state.editorSidetools["myplugin.toc"]
```

###### filterInPages?

> `optional` **filterInPages**: `string`

Optional filter for pages shown in the pages panel.
When set, only pages that match this filter will be displayed.

###### Example

```ts
if (orca.state.filterInPages === "my-page") {
  console.log("Pages panel is filtering to show only matching pages")
}
```

###### filterInTags?

> `optional` **filterInTags**: `string`

Optional filter for tags shown in the tags panel.
When set, only tags that match this filter will be displayed.

###### Example

```ts
if (orca.state.filterInTags === "project") {
  console.log("Tag panel is filtering to show only project tags")
}
```

###### globalSearchOpened

> **globalSearchOpened**: `boolean`

Indicates whether the global search panel is currently opened.
This can be used to conditionally change behavior when search is active.

###### Example

```ts
if (orca.state.globalSearchOpened) {
  console.log("Global search is currently open")
}
```

###### headbarButtons

> **headbarButtons**: `Record`\<`string`, () => `React.ReactElement` \| `undefined`\>

Registry of custom buttons registered for the header bar.
Each entry contains a render function that returns a React element.

###### Example

```ts
// Check if a specific headbar button is registered
const hasMyButton = !!orca.state.headbarButtons["myplugin.syncButton"]
```

###### inlineConverters

> **inlineConverters**: `Record`\<`string`, `Record`\<`string`, (`content`, `forExport?`, `context?`) => `string` \| `Promise`\<`string`\>\> \| `undefined`\>

Registry of inline content converters that transform inline content to different formats.
Organized as a nested record with format as the first key and content type as the second.

###### Example

```ts
// Check if a converter exists for Markdown format and highlight content
const hasConverter = !!orca.state.inlineConverters?.["markdown"]?.["highlight"]
```

###### inlineRenderers

> **inlineRenderers**: `Record`\<`string`, `any`\>

Registry of inline renderer components used to render different inline content types.
Each key is a content type, and the value is the React component used to render it.

###### Example

```ts
// Get the renderer for a specific inline content type
const codeInlineRenderer = orca.state.inlineRenderers["code"]
```

###### locale

> **locale**: `string`

The current locale of the application (e.g., "en" for English, "zh-CN" for Chinese).
This determines the language used for the UI and can be used for localization.

###### Example

```ts
if (orca.state.locale === "zh-CN") {
  console.log("Chinese language is active")
}
```

###### notifications

> **notifications**: [`Notification`](#notification)[]

Array of active notifications currently displayed to the user.
Each notification includes a type, message, and optional title and action.

###### Example

```ts
// Check if there are any error notifications active
const hasErrors = orca.state.notifications.some(n => n.type === "error")
```

###### panelBackHistory

> **panelBackHistory**: [`PanelHistory`](#panelhistory)[]

History of past panel states for backward navigation.
This is used to implement the back button functionality in the UI.

###### Example

```ts
// Check if there are states to navigate back to
const canGoBack = orca.state.panelBackHistory.length > 0
```

###### panelForwardHistory

> **panelForwardHistory**: [`PanelHistory`](#panelhistory)[]

History of forward panel states for forward navigation after going back.
This is used to implement the forward button functionality in the UI.

###### Example

```ts
// Check if there are states to navigate forward to
const canGoForward = orca.state.panelForwardHistory.length > 0
```

###### panelRenderers

> **panelRenderers**: `Record`\<`string`, `any`\>

Registry of panel renderer components used to render different panel types.
Each key is a panel type (e.g., "journal", "block"), and the value is the React component used to render it.

###### Example

```ts
// Get the renderer for a specific panel type
const journalPanelRenderer = orca.state.panelRenderers["journal"]
```

###### panels

> **panels**: [`RowPanel`](#rowpanel)

The root panel structure that defines the current layout of the application.
This contains all panels and their arrangement in rows and columns.

###### Example

```ts
// Access the structure of all panels
const rootPanel = orca.state.panels
console.log(`Root panel ID: ${rootPanel.id}`)
console.log(`Number of child panels: ${rootPanel.children.length}`)
```

###### pluginMarketplaceOpened

> **pluginMarketplaceOpened**: `boolean`

Indicates whether the plugin marketplace modal is currently opened.

###### plugins

> **plugins**: `Record`\<`string`, [`Plugin`](#plugin) \| `undefined`\>

Registry of all installed plugins, indexed by their names.
Each entry contains the plugin metadata and its loaded module if active.

###### Example

```ts
// Check if a plugin is installed and enabled
const myPlugin = orca.state.plugins["my-plugin"]
if (myPlugin && myPlugin.enabled) {
  console.log("My plugin is installed and enabled")
}
```

###### queryViews

> **queryViews**: `Record`\<`string`, [`QueryView`](#queryview) \| `undefined`\>

Registry of custom query views that appear in the query editor's
result view switcher.

###### Example

```ts
// Check if a specific custom query view is registered
const hasTimelineView = !!orca.state.queryViews["myplugin.timeline"]
```

###### recentlyVisited

> **recentlyVisited**: `Pick`\<[`PanelHistory`](#panelhistory), `"view"` \| `"viewArgs"`\>[]

Views visited in previous sessions, read from local storage the first time
the global search opens. Only the search modal's "Recently visited" list
uses it, merged with `panelBackHistory`; it never takes part in back or
forward navigation.

###### Example

```ts
// Everything the search modal lists as recently visited
const recent = [...orca.state.recentlyVisited, ...orca.state.panelBackHistory]
```

###### repo

> **repo**: `string`

The name of the current repository.
This is the identifier for the currently open note repository.

###### Example

```ts
console.log(`Current repository: ${orca.state.repo}`)
```

###### repoDir?

> `optional` **repoDir**: `string`

The absolute path to the current repository directory, if a repository is added from non-standard location.
This is where the current note repository is stored on the file system.

###### Example

```ts
if (orca.state.repoDir) {
  console.log(`Current repository directory: ${orca.state.repoDir}`)
}
```

###### repoSwitcherOpened

> **repoSwitcherOpened**: `boolean`

Indicates whether the repo switcher modal is currently opened.
This modal allows switching repos with keyboard navigation and filtering.
Set to `true` to open the modal, `false` to close it.

###### Example

```ts
// Open the repo switcher
orca.state.repoSwitcherOpened = true

// Close the repo switcher
orca.state.repoSwitcherOpened = false
```

###### settings

> **settings**: `Record`\<`number`, `any`\>

Application and repository settings, indexed by their numeric IDs.
Contains configuration values for both the application and the current repository.

###### Example

```ts
// Access a specific setting by its ID
const editorFontSize = orca.state.settings[12345]
```

###### settingsOpened

> **settingsOpened**: `boolean`

Indicates whether the settings panel is currently opened.
This can be used to conditionally change behavior when settings are being edited.

###### Example

```ts
if (orca.state.settingsOpened) {
  console.log("Settings panel is currently open")
}
```

###### settingsSection?

> `optional` **settingsSection**: `string`

Settings section to select the next time the settings panel opens (e.g. `"ai"`).
Cleared by the settings panel once applied.

###### shortcuts

> **shortcuts**: `Record`\<`string`, `string` \| `undefined`\>

Registry of keyboard shortcuts, mapping shortcut strings to command IDs.
This defines the current keyboard bindings in the application.

###### Example

```ts
// Find the command bound to a specific shortcut
const boundCommand = orca.state.shortcuts["ctrl+shift+p"]
if (boundCommand) {
  console.log(`Command ${boundCommand} is bound to Ctrl+Shift+P`)
}
```

###### sidebarTab

> **sidebarTab**: `string`

The currently active tab in the sidebar.
This indicates which sidebar section is currently displayed.

###### Example

```ts
if (orca.state.sidebarTab === "tags") {
  console.log("Tags tab is currently active in sidebar")
}
```

###### slashCommands

> **slashCommands**: `Record`\<`string`, [`SlashCommandWithPinyin`](#slashcommandwithpinyin) \| `undefined`\>

Registry of slash commands available in the editor, indexed by their IDs.
Each command includes pinyin data for search functionality.

###### Example

```ts
// Check if a specific slash command is registered
const hasInsertChartCommand = !!orca.state.slashCommands["myplugin.insertChart"]
```

###### tagMenuCommands

> **tagMenuCommands**: `Record`\<`string`, [`TagMenuCommand`](#tagmenucommand) \| `undefined`\>

Registry of tag menu commands that appear in tag context menus.
These commands provide custom actions for tags.

###### Example

```ts
// Check if a specific tag menu command is registered
const hasTagStatsCommand = !!orca.state.tagMenuCommands["myplugin.tagStats"]
```

###### themeMode

> **themeMode**: `"light"` \| `"dark"`

The current theme mode of the application ("light" or "dark").
This determines whether the light or dark theme variant is active.

###### Example

```ts
if (orca.state.themeMode === "dark") {
  console.log("Dark theme is active")
}
```

###### themes

> **themes**: `Record`\<`string`, `string` \| `undefined`\>

Registry of installed themes, mapping theme names to CSS file paths.
This defines all available themes that can be selected.

###### Example

```ts
// Get the CSS file path for a specific theme
const oceanThemePath = orca.state.themes["Ocean Blue"]
```

###### toolbarButtons

> **toolbarButtons**: `Record`\<`string`, [`ToolbarButton`](#toolbarbutton) \| [`ToolbarButton`](#toolbarbutton)[] \| `undefined`\>

Registry of toolbar buttons or button groups registered for the editor toolbar.
Each entry can be a single button configuration or an array of related buttons.

###### Example

```ts
// Check if a specific toolbar button is registered
const hasFormatButton = !!orca.state.toolbarButtons["myplugin.formatButton"]
```

##### tagMenuCommands

> **tagMenuCommands**: `object`

Tag menu commands API for adding custom commands to tag context menus.
This allows plugins to add custom actions that appear when users open the tag's context menu.

###### registerTagMenuCommand()

> **registerTagMenuCommand**(`id`, `command`): `void`

Registers a custom command in the tag context menu.

###### Parameters

###### id

`string`

A unique identifier for the command

###### command

[`TagMenuCommand`](#tagmenucommand)

The command configuration, including a render function
                 that returns a React element

###### Returns

`void`

###### Example

```tsx
orca.tagMenuCommands.registerTagMenuCommand("myplugin.exportTaggedBlocks", {
  render: (tagBlock, close) => (
    <orca.components.MenuText
      preIcon="ti ti-file-export"
      title="Export Tagged Blocks"
      onClick={() => {
        close()
        exportTaggedBlocks(tagBlock)
      }}
    />
  )
})
```

###### unregisterTagMenuCommand()

> **unregisterTagMenuCommand**(`id`): `void`

Unregisters a previously registered tag menu command.

###### Parameters

###### id

`string`

The identifier of the tag menu command to unregister

###### Returns

`void`

###### Example

```ts
// When unloading a plugin
orca.tagMenuCommands.unregisterTagMenuCommand("myplugin.exportTaggedBlocks")
```

###### Example

```ts
// Register a command for the tag context menu
const MenuText = orca.components.MenuText
orca.tagMenuCommands.registerTagMenuCommand("myplugin.tagStats", {
  render: (tagBlock, close) => (
    <MenuText
      title="Show Tag Statistics"
      onClick={() => {
        close()
        showTagStatistics(tagBlock)
      }}
    />
  )
})
```

##### themes

> **themes**: `object`

Theme management API, used to register, unregister, and manage visual themes.

###### injectCSS()

> **injectCSS**(`css`, `role`): `void`

将 CSS 字符串注入到文档头部，并指定一个角色标识。

###### Parameters

###### css

`string`

要注入的 CSS 字符串。

###### role

`string`

样式元素的角色标识，用于后续删除。

###### Returns

`void`

###### injectCSSResource()

> **injectCSSResource**(`url`, `role`): `void`

Injects a CSS resource into the application.
Useful for adding styles that are not part of a theme but are needed by a plugin.

###### Parameters

###### url

`string`

The URL or path to the CSS resource

###### role

`string`

A unique identifier for the resource to allow for later removal

###### Returns

`void`

###### Example

```ts
orca.themes.injectCSSResource("styles/my-plugin-styles.css", "my-plugin-ui")
```

###### register()

> **register**(`pluginName`, `themeName`, `themeFileName`): `void`

Registers a theme with Orca.

###### Parameters

###### pluginName

`string`

The name of the plugin registering the theme

###### themeName

`string`

The display name of the theme

###### themeFileName

`string`

The file path to the theme CSS file (relative to plugin directory)

###### Returns

`void`

###### Example

```ts
orca.themes.register("my-plugin", "Dark Ocean", "themes/dark-ocean.css")
```

###### removeCSS()

> **removeCSS**(`role`): `void`

从文档中删除所有具有指定角色标识的样式元素。

###### Parameters

###### role

`string`

要删除的样式元素的角色标识。

###### Returns

`void`

###### removeCSSResources()

> **removeCSSResources**(`role`): `void`

Removes previously injected CSS resources with the specified role.

###### Parameters

###### role

`string`

The role identifier of the CSS resources to remove

###### Returns

`void`

###### Example

```ts
orca.themes.removeCSSResources("my-plugin-ui")
```

###### unregister()

> **unregister**(`themeName`): `void`

Unregisters a theme.

###### Parameters

###### themeName

`string`

The name of the theme to unregister

###### Returns

`void`

###### Example

```ts
orca.themes.unregister("Dark Ocean")
```

###### Example

```ts
// Register a theme from a plugin
orca.themes.register("my-plugin", "Dark Ocean", "themes/dark-ocean.css")
```

##### toolbar

> **toolbar**: `object`

Toolbar API for registering custom buttons in the block editor toolbar.

###### registerToolbarButton()

> **registerToolbarButton**(`id`, `button`): `void`

Registers a toolbar button or group of buttons.

###### Parameters

###### id

`string`

A unique identifier for the button

###### button

Button configuration or array of button configurations

[`ToolbarButton`](#toolbarbutton) | [`ToolbarButton`](#toolbarbutton)[]

###### Returns

`void`

###### Example

```ts
// Register a single button with a command
orca.toolbar.registerToolbarButton("myplugin.formatButton", {
  icon: "ti ti-wand",
  tooltip: "Format text",
  command: "myplugin.formatText"
})

// Register a button with a dropdown menu
const MenuText = orca.components.MenuText
orca.toolbar.registerToolbarButton("myplugin.insertButton", {
  icon: "ti ti-plus",
  tooltip: "Insert special content",
  menu: (close) => (
    <>
      <MenuText
        title="Insert Table"
        onClick={() => {
          close()
          orca.commands.invokeCommand("myplugin.insertTable")
        }}
      />
      <MenuText
        title="Insert Chart"
        onClick={() => {
          close()
          orca.commands.invokeCommand("myplugin.insertChart")
        }}
      />
    </>
  )
})

// Register a group of related buttons
orca.toolbar.registerToolbarButton("myplugin.formattingTools", [
  {
    icon: "ti ti-bold",
    tooltip: "Bold",
    command: "myplugin.makeBold"
  },
  {
    icon: "ti ti-italic",
    tooltip: "Italic",
    command: "myplugin.makeItalic"
  }
])
```

###### unregisterToolbarButton()

> **unregisterToolbarButton**(`id`): `void`

Unregisters a previously registered toolbar button or button group.

###### Parameters

###### id

`string`

The identifier of the button or button group to unregister

###### Returns

`void`

###### Example

```ts
// When unloading the plugin
orca.toolbar.unregisterToolbarButton("myplugin.formatButton")
```

###### Example

```ts
// Register a simple toolbar button
orca.toolbar.registerToolbarButton("myplugin.formatButton", {
  icon: "ti ti-wand",
  tooltip: "Format selection",
  command: "myplugin.formatText"
})
```

##### utils

> **utils**: `object`

Utility functions.

These methods help plugins and extensions interact with the editor's selection and cursor state,
enabling advanced text manipulation and integration with Orca's block-based editing model.

###### getAssetPath()

> **getAssetPath**: (`assetPath`) => `string`

Resolves the absolute URL or file path for an asset used by a plugin or the application.
You can override it to provide a mapping.

###### Parameters

###### assetPath

`string`

The absolute path to the asset.

###### Returns

`string`

The absolute URL or file path to the asset, suitable for use in image, video or other resources.

###### Example

```ts
// Get the full path to a plugin image asset
const iconUrl = orca.utils.getAssetPath(iconSrc)

// Use in a React component
<img src={orca.utils.getAssetPath(iconSrc)} alt="Logo" />
```

###### getCursorDataFromRange()

> **getCursorDataFromRange**: (`range`) => [`CursorData`](#cursordata)

Converts a DOM Range object into Orca's internal CursorData format.

###### Parameters

###### range

`Range`

The DOM Range object (e.g., from selection.getRangeAt(0))

###### Returns

[`CursorData`](#cursordata)

The corresponding CursorData object, or null if the range is invalid or outside the editor.

###### Example

```ts
const selection = window.getSelection();
if (selection && selection.rangeCount > 0) {
  const range = selection.getRangeAt(0);
  const cursorData = orca.utils.getCursorDataFromRange(range);
}
```

###### getCursorDataFromSelection()

> **getCursorDataFromSelection**: (`selection`) => [`CursorData`](#cursordata)

Converts a DOM Selection object into Orca's internal CursorData format.

###### Parameters

###### selection

`Selection`

The DOM Selection object (e.g., from window.getSelection())

###### Returns

[`CursorData`](#cursordata)

The corresponding CursorData object, or null if the selection is invalid or outside the editor.

###### Example

```ts
const selection = window.getSelection();
const cursorData = orca.utils.getCursorDataFromSelection(selection);
if (cursorData) {
  // Use cursorData for editor commands
}
```

###### hashArray()

> **hashArray**: (`arr?`) => `number`

Computes a numeric hash from an array of numbers (e.g., block IDs).

This is commonly used in React components as a dependency for memoization
or as a key to detect changes in a block's children structure.

###### Parameters

###### arr?

`number`[]

An array of numbers (e.g., block IDs) to hash, or undefined.
             `undefined` values in the array are treated as 0.

###### Returns

`number`

A signed 32-bit integer hash value. Returns 0 if the array is
         empty, undefined, or falsy.

###### Example

```ts
// Hash an array of block IDs to use as a React dependency
const childrenHash = orca.utils.hashArray(block?.children as any)

// Use in a React hook to detect changes
React.useEffect(() => {
  // Re-run when children structure changes
}, [childrenHash])
```

###### setSelectionFromCursorData()

> **setSelectionFromCursorData**: (`cursorData`) => `Promise`\<`void`\>

Sets the editor's selection and caret position based on Orca's CursorData.

###### Parameters

###### cursorData

[`CursorData`](#cursordata)

The CursorData object specifying the desired selection/cursor position.

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the selection has been updated.

###### Example

```ts
// Move the caret to a specific block and offset
await orca.utils.setSelectionFromCursorData(cursorData);
```

###### showBlockPreview()

> **showBlockPreview**: (`blockId`, `refElement?`, `rect?`, `interactive?`, `blockEditorActive?`, `options?`) => () => `void` & `object`

Shows a preview popup for a specific block.

###### Parameters

###### blockId

`number`

The ID of the block to preview.

###### refElement?

`HTMLElement`

Optional element to anchor the preview to.

###### rect?

`DOMRect`

Optional bounding rectangle to anchor the preview to if refElement is not provided.

###### interactive?

`boolean`

Whether the preview should be interactive (allow editing).

###### blockEditorActive?

`boolean`

Whether the preview should render with block editor context active (default: false).

###### options?

Optional preview options: `childrenOnly` (render only the block's children), `editingToolbar` (extra toolbar shown in interactive mode), `onClose` / `onClosed` callbacks.

###### childrenOnly?

`boolean`

###### editingToolbar?

`ReactNode`

###### onClose?

() => `void`

###### onClosed?

() => `void`

###### Returns

() => `void` & `object`

A close function; it also has `setInteractive(value)` to switch the shown preview between read-only and interactive mode.

###### Example

```ts
// Show a preview when hovering over a link
const close = orca.utils.showBlockPreview(12345, linkElement)

// Switch to interactive editing and close it later
close.setInteractive(true)
close()
```

#### Methods

##### invokeBackend()

> **invokeBackend**(`type`, ...`args`): `Promise`\<`any`\>

Invokes a backend API with the specified API type and arguments.
This is a core method for plugins to communicate with the Orca backend systems.

###### Parameters

###### type

`string`

The API message type to invoke, which specifies what backend functionality to call

###### args

...`any`[]

Any additional arguments needed by the specified backend API

###### Returns

`Promise`\<`any`\>

A Promise that resolves with the result from the backend call

###### Example

```ts
// Get a block by its ID
const block = await orca.invokeBackend("get-block", 12345)
console.log(`Block content: ${block.text}`)

// Get blocks with specific tags
const taggedBlocks = await orca.invokeBackend(
  "get-blocks-with-tags",
  ["project", "active"]
)
console.log(`Found ${taggedBlocks.length} active projects`)
```

***

### PanelHistory

Represents an entry in the panel navigation history.
Used to implement back/forward navigation between panel states.

#### Properties

##### activePanel

> **activePanel**: `string`

ID of the panel that was active at this history point

##### view

> **view**: `string`

The view type that was displayed

##### viewArgs?

> `optional` **viewArgs**: `Record`\<`string`, `any`\>

Arguments for the view at this history point

***

### PanelLayouts

Configuration for saved panel layouts.
Allows users to save and restore different workspace arrangements.

#### Properties

##### default

> **default**: `string`

The key of the default layout to use

##### layouts

> **layouts**: `Record`\<`string`, \{ `activePanel`: `string`; `panels`: [`RowPanel`](#rowpanel); \}\>

Map of named layouts with their panel configurations

***

### Plugin

Represents a plugin installed in Orca.
Plugins extend the functionality of Orca with additional features.

#### Properties

##### enabled

> **enabled**: `boolean`

Whether the plugin is currently enabled

##### icon

> **icon**: `string`

Icon identifier for the plugin

##### module?

> `optional` **module**: `any`

The loaded plugin module when enabled

##### schema?

> `optional` **schema**: [`PluginSettingsSchema`](#pluginsettingsschema)

Optional settings schema defining available configuration options

##### settings?

> `optional` **settings**: `Record`\<`string`, `any`\>

Current settings values for the plugin

***

### PluginSettingsSchema

Schema that defines the settings available for a plugin and how they should be presented in the UI.
Each key represents a setting name with its configuration.

***

### QueryBlock

Query condition that matches blocks according their properties.

#### Properties

##### created?

> `optional` **created**: `object`

Whether to match blocks with a specific creation date

###### op?

> `optional` **op**: `1` \| `2` \| `7` \| `8` \| `9` \| `10`

###### value?

> `optional` **value**: `Date` \| [`QueryJournalDate`](#queryjournaldate)

##### hasAliases?

> `optional` **hasAliases**: `boolean`

Whether to match blocks with aliases

##### hasBackRefs?

> `optional` **hasBackRefs**: `boolean`

Whether to match blocks with back references

##### hasChild?

> `optional` **hasChild**: `boolean`

Whether to match blocks with a child

##### hasParent?

> `optional` **hasParent**: `boolean`

Whether to match blocks with a parent

##### hasTags?

> `optional` **hasTags**: `boolean`

Whether to match blocks with tags

##### includeDescendants?

> `optional` **includeDescendants**: `boolean`

Whether to include descendant blocks in results

##### kind

> **kind**: `9`

Kind identifier for block queries (9)

##### modified?

> `optional` **modified**: `object`

Whether to match blocks with a specific modification date

###### op?

> `optional` **op**: `1` \| `2` \| `7` \| `8` \| `9` \| `10`

###### value?

> `optional` **value**: `Date` \| [`QueryJournalDate`](#queryjournaldate)

##### types?

> `optional` **types**: `object`

The block types to match or not match

###### op?

> `optional` **op**: `5` \| `6`

###### value?

> `optional` **value**: `string`[]

***

### QueryBlock2

Query condition that matches blocks according their properties.

#### Properties

##### backRefs?

> `optional` **backRefs**: `object`

Whether to match blocks with a specific number of back references

###### op?

> `optional` **op**: `1` \| `2` \| `7` \| `8` \| `9` \| `10`

###### value?

> `optional` **value**: `number`

##### created?

> `optional` **created**: `object`

Whether to match blocks with a specific creation date

###### op?

> `optional` **op**: `1` \| `2` \| `7` \| `8` \| `9` \| `10`

###### value?

> `optional` **value**: `Date` \| [`QueryJournalDate`](#queryjournaldate)

##### hasAliases?

> `optional` **hasAliases**: `boolean`

Whether to match blocks with aliases

##### hasChild?

> `optional` **hasChild**: `boolean`

Whether to match blocks with a child

##### hasContent?

> `optional` **hasContent**: `boolean`

Whether to match blocks with content

##### hasParent?

> `optional` **hasParent**: `boolean`

Whether to match blocks with a parent

##### hasRefs?

> `optional` **hasRefs**: `boolean`

Whether to match blocks with outgoing references

##### hasTags?

> `optional` **hasTags**: `boolean`

Whether to match blocks with tags

##### kind

> **kind**: `9`

Kind identifier for block queries (9)

##### modified?

> `optional` **modified**: `object`

Whether to match blocks with a specific modification date

###### op?

> `optional` **op**: `1` \| `2` \| `7` \| `8` \| `9` \| `10`

###### value?

> `optional` **value**: `Date` \| [`QueryJournalDate`](#queryjournaldate)

##### types?

> `optional` **types**: `object`

The block types to match or not match

###### op?

> `optional` **op**: `5` \| `6`

###### value?

> `optional` **value**: `string`[]

***

### QueryBlockMatch2

Query condition that matches specific blocks by their ID.

#### Properties

##### blockId?

> `optional` **blockId**: `number`

ID of the specific block to match

##### kind

> **kind**: `12`

Kind identifier for block match queries (12)

***

### QueryDescription

Describes a query for searching and filtering blocks.
Used to construct complex queries that can combine multiple conditions.

#### Properties

##### asCalendar?

> `optional` **asCalendar**: `object`

Calendar view configuration if results should be displayed in calendar format

###### end

> **end**: `Date`

End date for the calendar range

###### field

> **field**: `"created"` \| `"modified"` \| `"journal"`

Field to use for calendar date (created/modified/journal date)

###### start

> **start**: `Date`

Start date for the calendar range

##### asTable?

> `optional` **asTable**: `boolean`

Whether to format results as a table

##### excludeId?

> `optional` **excludeId**: `number`

Optional block ID to exclude from results

##### group?

> `optional` **group**: `string`

Specifies which group to return results for

##### groupBy?

> `optional` **groupBy**: `string`

Field to group results by

##### page?

> `optional` **page**: `number`

For paginated results, the page number (0-based)

##### pageSize?

> `optional` **pageSize**: `number`

For paginated results, the number of items per page

##### q?

> `optional` **q**: [`QueryGroup`](#querygroup)

The main query group with conditions

##### sort?

> `optional` **sort**: [`QuerySort`](#querysort)[]

Array of sort specifications for ordering results

##### stats?

> `optional` **stats**: [`QueryStat`](#querystat)[]

Statistical calculations to perform on results

##### tagName?

> `optional` **tagName**: `string`

Filters results to blocks with a specific tag

***

### QueryDescription2

Describes a query for searching and filtering blocks.
Used to construct complex queries that can combine multiple conditions.

#### Properties

##### asCalendar?

> `optional` **asCalendar**: `object`

Calendar view configuration if results should be displayed in calendar format

###### end

> **end**: `Date`

End date for the calendar range

###### endField?

> `optional` **endField**: `string`

Optional tag DateTime property (prefixed with `_`) used as the end date of a result. Does not filter; it widens the fetched range to overlapping results so month view can render them as time-spans.

###### field

> **field**: `"created"` \| `"modified"` \| `"journal"` \| `string` & `object`

Field to use for calendar date (created/modified/journal or a tag DateTime property prefixed with `_`)

###### start

> **start**: `Date`

Start date for the calendar range

##### asTable?

> `optional` **asTable**: `boolean`

Whether to format results as a table

##### excludeId?

> `optional` **excludeId**: `number`

Optional block ID to exclude from results

##### group?

> `optional` **group**: `string`

Specifies which group to return results for

##### groupBy?

> `optional` **groupBy**: `string`

Field to group results by

##### page?

> `optional` **page**: `number`

For paginated results, the page number (0-based)

##### pageSize?

> `optional` **pageSize**: `number`

For paginated results, the number of items per page

##### q?

> `optional` **q**: [`QueryGroup2`](#querygroup2)

The main query group with conditions

##### randomSeed?

> `optional` **randomSeed**: `number`

Random seed for stable random sorting across pagination

##### referenceDate?

> `optional` **referenceDate**: `number`

The reference date for relative dates (Unix timestamp)

##### sort?

> `optional` **sort**: [`QuerySort`](#querysort)[]

Array of sort specifications for ordering results

##### stats?

> `optional` **stats**: [`QueryStat`](#querystat)[]

Statistical calculations to perform on results

##### tagName?

> `optional` **tagName**: `string`

Filters results to blocks with a specific tag

##### useReferenceDate?

> `optional` **useReferenceDate**: `boolean`

Whether to use the current page's date as the reference for relative dates

***

### QueryFormat2

Query condition that matches content fragments with specific format.

#### Properties

##### f

> **f**: `string`

The format identifier (e.g., 'b', 'i', 'c')

##### fa?

> `optional` **fa**: `Record`\<`string`, `any`\>

The format attributes for precise matching

##### kind

> **kind**: `13`

Kind identifier for format queries (13)

***

### QueryGroup

A group of query conditions combined with a logical operator.
Used to create complex queries with multiple conditions.

#### Properties

##### conditions

> **conditions**: [`QueryItem`](#queryitem)[]

Array of conditions within this group

##### includeDescendants?

> `optional` **includeDescendants**: `boolean`

Whether to include descendant blocks in results

##### kind

> **kind**: `1` \| `2`

Kind of group: 1 for AND, 2 for OR

##### subConditions?

> `optional` **subConditions**: [`QueryGroup`](#querygroup)

Optional conditions that apply to descendant blocks

***

### QueryGroup2

A group of query conditions combined with a logical operator.
Used to create complex queries with multiple conditions.

#### Properties

##### conditions

> **conditions**: [`QueryItem2`](#queryitem2)[]

Array of conditions within this group

##### kind

> **kind**: `100` \| `101` \| `102` \| `103` \| `104` \| `105` \| `106`

Kind of group: self/ancestor/descendant/chain

##### negate?

> `optional` **negate**: `boolean`

Whether to negate the conditions in this group

***

### QueryJournal

Query condition that matches journal blocks in a date range.

#### Properties

##### end

> **end**: [`QueryJournalDate`](#queryjournaldate)

End date for the journal range

##### includeDescendants?

> `optional` **includeDescendants**: `boolean`

Whether to include descendant blocks in results

##### kind

> **kind**: `3`

Kind identifier for journal queries (3)

##### start

> **start**: [`QueryJournalDate`](#queryjournaldate)

Start date for the journal range

***

### QueryJournal2

Query condition that matches journal blocks in a date range.

#### Properties

##### end

> **end**: [`QueryJournalDate`](#queryjournaldate)

End date for the journal range

##### kind

> **kind**: `3`

Kind identifier for journal queries (3)

##### start

> **start**: [`QueryJournalDate`](#queryjournaldate)

Start date for the journal range

***

### QueryJournalDate

Represents a date specification for journal queries.
Can be relative (e.g., "2 days ago") or absolute.

#### Properties

##### t

> **t**: `1` \| `2`

Type of date: 1 for relative, 2 for full/absolute date

##### u?

> `optional` **u**: `"s"` \| `"m"` \| `"h"` \| `"d"` \| `"w"` \| `"M"` \| `"y"`

For relative dates, the unit (s=seconds, m=minutes, h=hours, d=days, w=weeks, M=months, y=years)

##### v?

> `optional` **v**: `number`

For relative dates, the numeric value (e.g., 2 in "2 days ago")

***

### QueryNoRef

Query condition that matches blocks not referencing a specific block.

#### Properties

##### blockId

> **blockId**: `number`

ID of the block that should not be referenced

##### kind

> **kind**: `7`

Kind identifier for no-reference queries (7)

***

### QueryNoTag

Query condition that matches blocks without a specific tag.

#### Properties

##### kind

> **kind**: `5`

Kind identifier for no-tag queries (5)

##### name

> **name**: `string`

The tag name that should not be present

***

### QueryRef

Query condition that matches blocks referencing a specific block.

#### Properties

##### blockId

> **blockId**: `number`

ID of the block that should be referenced

##### includeDescendants?

> `optional` **includeDescendants**: `boolean`

Whether to include descendant blocks in results

##### kind

> **kind**: `6`

Kind identifier for reference queries (6)

***

### QueryRef2

Query condition that matches blocks referencing a specific block.

#### Properties

##### blockId?

> `optional` **blockId**: `number`

ID of the block that should be referenced

##### kind

> **kind**: `6`

Kind identifier for reference queries (6)

##### negate?

> `optional` **negate**: `boolean`

Negate the condition: match blocks (or chains) that do **not** reference the block.
Inside a chain group it means no block of the chain references it.

##### selfOnly?

> `optional` **selfOnly**: `boolean`

Only show direct references, not references to included tags

***

### QueryTag

Query condition that matches blocks with a specific tag.
Can also match based on tag properties.

#### Properties

##### includeDescendants?

> `optional` **includeDescendants**: `boolean`

Whether to include descendant blocks in results

##### kind

> **kind**: `4`

Kind identifier for tag queries (4)

##### name

> **name**: `string`

The tag name to match

##### properties?

> `optional` **properties**: [`QueryTagProperty`](#querytagproperty)[]

Optional property conditions for the tag

***

### QueryTag2

Query condition that matches blocks with a specific tag.
Can also match based on tag properties.

#### Properties

##### kind

> **kind**: `4`

Kind identifier for tag queries (4)

##### name

> **name**: `string`

The tag name to match

##### properties?

> `optional` **properties**: [`QueryTagProperty`](#querytagproperty)[]

Optional property conditions for the tag

##### selfOnly?

> `optional` **selfOnly**: `boolean`

Only show direct tag references, not references to included tags

***

### QueryTagProperty

Condition for querying tag properties with specific values.

#### Properties

##### name

> **name**: `string`

Name of the tag property

##### op?

> `optional` **op**: `1` \| `2` \| `3` \| `4` \| `5` \| `6` \| `7` \| `8` \| `9` \| `10` \| `11` \| `12`

Operation to perform (equals, not equals, etc.)

##### type?

> `optional` **type**: `number`

Optional type code for the property

##### typeArgs?

> `optional` **typeArgs**: `any`

Optional type arguments

##### value?

> `optional` **value**: `any`

Value to compare against

***

### QueryTask

Query condition that matches task blocks

#### Properties

##### completed?

> `optional` **completed**: `boolean`

Whether the task is completed

##### kind

> **kind**: `11`

Kind identifier for task queries (11)

***

### QueryText

Query condition that matches blocks containing specific text.

#### Properties

##### includeDescendants?

> `optional` **includeDescendants**: `boolean`

Whether to include descendant blocks in results

##### kind

> **kind**: `8`

Kind identifier for text queries (8)

##### raw?

> `optional` **raw**: `boolean`

Whether to perform raw text search (no stemming/normalization)

##### text

> **text**: `string`

The text to search for

***

### QueryText2

Query condition that matches blocks containing specific text.

#### Properties

##### kind

> **kind**: `8`

Kind identifier for text queries (8)

##### raw?

> `optional` **raw**: `boolean`

Whether to perform raw text search (no stemming/normalization)

##### text

> **text**: `string`

The text to search for

***

### QueryView

Configuration for a custom query view that appears in the query editor's
result view switcher and renders the matched blocks.

#### Properties

##### defaultOptions?

> `optional` **defaultOptions**: `Record`\<`string`, `any`\>

Optional initial options merged into the view's options object on its
first selection.

##### icon

> **icon**: `string`

Tabler icon identifier for the result view dropdown.

##### render

> **render**: `ComponentType`\<[`QueryViewProps`](#queryviewprops)\>

React component that renders the query results.

##### title

> **title**: `string`

Display title shown in the result view dropdown.

***

### QueryViewProps

Props passed to a registered custom query view component.

#### Properties

##### data

> **data**: `number`[][]

The currently loaded query results, grouped by result group.
Each inner array is the block IDs of one result group. For an
ungrouped query this is a single group containing all loaded block IDs.

##### options

> **options**: `Record`\<`string`, `any`\>

Per-view options, backed by the query editor's reactive view options proxy.
The view owns this object and should mutate it directly (and use
`useSnapshot` for reactivity) to persist its configuration.

##### refresh()

> **refresh**: () => `Promise`\<`void`\>

Re-runs the query and refreshes the results.

###### Returns

`Promise`\<`void`\>

##### tagNames

> **tagNames**: `string`[]

Tag names derived from the query conditions.

***

### RowPanel

Represents a panel container that arranges its children in a row.
Used for horizontal panel layouts.

#### Properties

##### children

> **children**: ([`ViewPanel`](#viewpanel) \| [`ColumnPanel`](#columnpanel))[]

Child panels contained within this row

##### direction

> **direction**: `"row"`

Specifies that children are arranged horizontally

##### height

> **height**: `number`

Height of the row panel in pixels

##### id

> **id**: `string`

Unique identifier for the row panel

***

### SelectOption

A single option item for the Select component

#### Properties

##### color?

> `optional` **color**: `string`

Background color for the option label (e.g., "#ff6600")

##### icon?

> `optional` **icon**: `string`

Icon class (e.g., "ti ti-folder") or emoji string

##### label?

> `optional` **label**: `string`

Display label shown in the dropdown and button

##### onClick()?

> `optional` **onClick**: (`e`) => `void` \| `Promise`\<`void`\>

Click handler attached to the selected chip (multi-selection mode only)

###### Parameters

###### e

`MouseEvent`

###### Returns

`void` \| `Promise`\<`void`\>

##### pinyin?

> `optional` **pinyin**: `string`

Pinyin representation for Chinese text filtering

##### render()?

> `optional` **render**: (`closeMenu`, `icon?`, `color?`, `label?`, `value?`, `selected?`, `onClick?`) => `any`

Custom render function for the option item in the dropdown.
Return `null` to skip this option (useful for non-selectable separators/headings).

###### Parameters

###### closeMenu

() => `void`

###### icon?

`string`

###### color?

`string`

###### label?

`string`

###### value?

`string`

###### selected?

`boolean`

###### onClick?

(`e`) => `void` \| `Promise`\<`void`\>

###### Returns

`any`

##### renderSelected()?

> `optional` **renderSelected**: (`closeMenu`, `icon?`, `color?`, `label?`, `value?`, `onClick?`) => `ReactElement`

Custom render function for the selected value chip (multi-selection mode only).
When set, this replaces the default coloured-chip display for this option.

###### Parameters

###### closeMenu

() => `void`

###### icon?

`string`

###### color?

`string`

###### label?

`string`

###### value?

`string`

###### onClick?

(`e`) => `void` \| `Promise`\<`void`\>

###### Returns

`ReactElement`

##### value?

> `optional` **value**: `string`

Unique value identifying this option

***

### SelectProps

Props for the Select dropdown component

#### Properties

##### alignment?

> `optional` **alignment**: `"left"` \| `"right"` \| `"center"`

Popup alignment relative to the button

##### buttonClassName?

> `optional` **buttonClassName**: `string`

Class name for the trigger button

##### disabled?

> `optional` **disabled**: `boolean`

Disable the select

##### filter?

> `optional` **filter**: `boolean`

Show a search input to filter options

##### filterFunction()?

> `optional` **filterFunction**: (`keyword`, `options?`) => [`SelectOption`](#selectoption)[] \| `Promise`\<[`SelectOption`](#selectoption)[]\>

Custom filter function.
Receives the keyword and the full option list, returns filtered options.
When omitted, a default label/pinyin substring match is used.

###### Parameters

###### keyword

`string`

###### options?

[`SelectOption`](#selectoption)[]

###### Returns

[`SelectOption`](#selectoption)[] \| `Promise`\<[`SelectOption`](#selectoption)[]\>

##### filterPlaceholder?

> `optional` **filterPlaceholder**: `string`

Placeholder for the filter input

##### filterPost?

> `optional` **filterPost**: `ReactElement`

Element appended after the filter input

##### formatter()?

> `optional` **formatter**: (`value`) => `string`

Formats a selected value into a display string when the value has no matching option

###### Parameters

###### value

`string`

###### Returns

`string`

##### menuAttrs?

> `optional` **menuAttrs**: `Record`\<`string`, `any`\>

Additional attributes forwarded to the Menu component

##### menuClassName?

> `optional` **menuClassName**: `string`

Class name for the dropdown menu

##### menuContainer?

> `optional` **menuContainer**: `RefObject`\<`HTMLElement`\>

Scrolling container ref for the popup

##### multiSelection?

> `optional` **multiSelection**: `boolean`

Allow selecting multiple values

##### onChange()?

> `optional` **onChange**: (`selected`, `filterKeyword?`) => `void` \| `Promise`\<`void`\>

Called when selection changes; second argument is the current filter keyword if filtering is active

###### Parameters

###### selected

`string`[]

###### filterKeyword?

`string`

###### Returns

`void` \| `Promise`\<`void`\>

##### options

> **options**: [`SelectOption`](#selectoption)[]

Available options

##### placeholder?

> `optional` **placeholder**: `string`

Placeholder text when nothing is selected

##### pre?

> `optional` **pre**: `ReactElement`

Element prepended inside the select button

##### readOnly?

> `optional` **readOnly**: `boolean`

Show the select in read-only mode (button click does nothing)

##### selected

> **selected**: `string`[]

Currently selected values

##### width?

> `optional` **width**: `string` \| `number`

Minimum width of the select button and dropdown

##### withClear?

> `optional` **withClear**: `boolean`

Show a "Clear selection(s)" action at the bottom of the dropdown

***

### SlashCommand

Configuration for a slash command that appears in the editor's slash menu.
Slash commands provide quick access to actions from within the editor.

#### Extended by

- [`SlashCommandWithPinyin`](#slashcommandwithpinyin)

#### Properties

##### command

> **command**: `string`

Command ID to execute when selected

##### group

> **group**: `string`

Group name for organizing commands in the slash menu

##### icon

> **icon**: `string`

Icon identifier for the command

##### title

> **title**: `string`

Display title for the command

***

### SlashCommandWithPinyin

Slash command with additional pinyin data for search functionality in Chinese.

#### Extends

- [`SlashCommand`](#slashcommand)

#### Properties

##### command

> **command**: `string`

Command ID to execute when selected

###### Inherited from

[`SlashCommand`](#slashcommand).[`command`](#command-1)

##### group

> **group**: `string`

Group name for organizing commands in the slash menu

###### Inherited from

[`SlashCommand`](#slashcommand).[`group`](#group-2)

##### icon

> **icon**: `string`

Icon identifier for the command

###### Inherited from

[`SlashCommand`](#slashcommand).[`icon`](#icon-3)

##### pinyin

> **pinyin**: `string`

Pinyin phonetic representation for improved search in Chinese

##### title

> **title**: `string`

Display title for the command

###### Inherited from

[`SlashCommand`](#slashcommand).[`title`](#title-2)

***

### ToolbarButton

Configuration for a toolbar button in the editor toolbar.
Buttons can execute commands or display menus with additional options.

#### Properties

##### background?

> `optional` **background**: `string`

Optional background color for the button

##### color?

> `optional` **color**: `string`

Optional text color for the button

##### command?

> `optional` **command**: `string`

Optional command ID to execute when clicked

##### icon

> **icon**: `string`

Icon identifier (usually a Tabler Icons class)

##### menu()?

> `optional` **menu**: (`close`, `state?`) => `ReactNode`

Optional function to render a dropdown menu when clicked

###### Parameters

###### close

() => `void`

###### state?

`any`

###### Returns

`ReactNode`

##### tooltip

> **tooltip**: `string`

Tooltip text displayed on hover

***

### ViewPanel

Represents a view panel that displays content (journal or block).
These are the leaf panels in the panel hierarchy that actually render content.

#### Properties

##### height?

> `optional` **height**: `number`

Optional height of the panel in pixels

##### id

> **id**: `string`

Unique identifier for the view panel

##### locked?

> `optional` **locked**: `boolean`

Whether the panel is locked and cannot be closed or resized

##### view

> **view**: `string`

Type of view displayed in this panel (journal or block)

##### viewArgs

> **viewArgs**: `Record`\<`string`, `any`\>

Arguments for the view, such as blockId for block views or date for journal views

##### viewState

> **viewState**: `Record`\<`string`, `any`\>

State of the view, used to preserve UI state like scroll position or editor selections

##### wide?

> `optional` **wide**: `boolean`

Whether the panel should take up extra space when available

##### width?

> `optional` **width**: `number`

Optional width of the panel in pixels

## Type Aliases

### AfterHook()

> **AfterHook** = (`id`, ...`args`) => `void` \| `Promise`\<`void`\>

Function type used for "after command" hooks.
Called after a command has been executed.

#### Parameters

##### id

`string`

##### args

...`any`[]

#### Returns

`void` \| `Promise`\<`void`\>

***

### APIMsg

> **APIMsg** = `"change-tag-property-choice"` \| `"export-png"` \| `"get-aliased-blocks"` \| `"get-aliases"` \| `"get-aliases-ids"` \| `"get-block"` \| `"get-block-by-alias"` \| `"get-blockid-by-alias"` \| `"get-blocks"` \| `"get-blocks-with-tags"` \| `"get-block-tree"` \| `"get-children-tags"` \| `"get-journal-block"` \| `"get-remindings"` \| `"query"` \| `"search-aliases"` \| `"search-blocks-by-text"` \| `"set-app-config"` \| `"set-config"` \| `"shell-open"` \| `"show-in-folder"` \| `"upload-asset-binary"` \| `"upload-assets"` \| `"image-ocr"` \| `"import-markdown"` \| `string`

Supported backend API message types for communicating with the Orca backend.
These message types are used with the `invokeBackend` method to perform
various operations on blocks, tags, journals, and other repository data.

***

### BeforeHookPred()

> **BeforeHookPred** = (`id`, ...`args`) => `boolean`

Predicate function type used for "before command" hooks.
Returns true to allow the command to proceed, false to cancel it.

#### Parameters

##### id

`string`

##### args

...`any`[]

#### Returns

`boolean`

***

### BlockForConversion

> **BlockForConversion** = `object`

Simplified block structure used when converting blocks to other formats.

#### Properties

##### children?

> `optional` **children**: [`DbId`](#dbid)[]

IDs of child blocks

##### content?

> `optional` **content**: [`ContentFragment`](#contentfragment)[]

Content fragments in the block

***

### BlockMenuCommand

> **BlockMenuCommand** = \{ `render`: (`blockId`, `rootBlockId`, `close`) => `React.ReactNode`; `worksOnMultipleBlocks`: `false`; \} \| \{ `render`: (`blockIds`, `rootBlockId`, `close`) => `React.ReactNode`; `worksOnMultipleBlocks`: `true`; \}

Command configuration for the block context menu.
Can be configured to work with single blocks or multiple selected blocks.

#### Type Declaration

\{ `render`: (`blockId`, `rootBlockId`, `close`) => `React.ReactNode`; `worksOnMultipleBlocks`: `false`; \}

##### render()

> **render**: (`blockId`, `rootBlockId`, `close`) => `React.ReactNode`

Function to render the menu item, receiving the block ID and context

###### Parameters

###### blockId

[`DbId`](#dbid)

###### rootBlockId

[`DbId`](#dbid)

###### close

() => `void`

###### Returns

`React.ReactNode`

##### worksOnMultipleBlocks

> **worksOnMultipleBlocks**: `false`

Indicates this command works only on a single block

\{ `render`: (`blockIds`, `rootBlockId`, `close`) => `React.ReactNode`; `worksOnMultipleBlocks`: `true`; \}

##### render()

> **render**: (`blockIds`, `rootBlockId`, `close`) => `React.ReactNode`

Function to render the menu item, receiving an array of block IDs and context

###### Parameters

###### blockIds

[`DbId`](#dbid)[]

###### rootBlockId

[`DbId`](#dbid)

###### close

() => `void`

###### Returns

`React.ReactNode`

##### worksOnMultipleBlocks

> **worksOnMultipleBlocks**: `true`

Indicates this command works on multiple selected blocks

***

### BlockRefData

> **BlockRefData** = `Pick`\<[`BlockProperty`](#blockproperty), `"name"` \| `"type"` \| `"value"`\>

Simplified type for block reference data.

***

### BlockRenderingMode

> **BlockRenderingMode** = `"normal"` \| `"simple"` \| `"simple-children"`

Block rendering modes

***

### Choice

> **Choice** = \{ `c?`: `string`; `n`: `string`; \} \| `string`

Type representing a choice with an optional color.
Can be a string or an object with name and optional color.

***

### CommandFn()

> **CommandFn** = (...`args`) => `void` \| `Promise`\<`void`\>

Basic command function type that defines functions that can be executed as commands.
Can be synchronous or asynchronous.

#### Parameters

##### args

...`any`[]

#### Returns

`void` \| `Promise`\<`void`\>

***

### ContentFragment

> **ContentFragment** = `object`

Represents a fragment of rich text content within a block.
Different fragment types allow for various content formats like text, links, code, etc.

#### Indexable

\[`key`: `string`\]: `any`

Additional properties can be included based on content type

#### Properties

##### f?

> `optional` **f**: `string`

Optional formatting information

##### fa?

> `optional` **fa**: `Record`\<`string`, `any`\>

Optional formatting arguments

##### t

> **t**: `string`

The type of content fragment (e.g., "text", "code", "link")

##### v

> **v**: `any`

The value of the content fragment

***

### ConvertContext

> **ConvertContext** = `object`

Context for block conversion, used to track export scope.

#### Properties

##### exportRootIds?

> `optional` **exportRootIds**: [`DbId`](#dbid)[]

The root block IDs of the export scope

##### fromSelection?

> `optional` **fromSelection**: `boolean`

True when the converted content is only a selection/fragment of `block`
rather than the block itself (e.g. copying a text selection). Converters
must not append block-level decorations such as tags in that case.

##### getBlockById()?

> `optional` **getBlockById**: (`blockId`) => [`Block`](#block) \| `undefined`

Resolve a block from a temporary conversion context before falling back to global state.

###### Parameters

###### blockId

[`DbId`](#dbid)

###### Returns

[`Block`](#block) \| `undefined`

##### getRefById()?

> `optional` **getRefById**: (`refId`) => `Promise`\<\{ `alias?`: `string`; `to`: [`DbId`](#dbid); \} \| `undefined`\>

Resolve an inline reference from a temporary conversion context before hitting the backend.

###### Parameters

###### refId

[`DbId`](#dbid)

###### Returns

`Promise`\<\{ `alias?`: `string`; `to`: [`DbId`](#dbid); \} \| `undefined`\>

***

### DbId

> **DbId** = `number`

Database ID type used to uniquely identify blocks and other entities in the database.

***

### EditorArg

> **EditorArg** = \[`string`, [`DbId`](#dbid), [`CursorData`](#cursordata) \| `null`, `boolean`\]

Arguments passed to editor commands.

***

### EditorCommandFn()

> **EditorCommandFn** = (`editor`, ...`args`) => \{ `ret?`: `any`; `undoArgs`: `any`; \} \| `null` \| `Promise`\<\{ `ret?`: `any`; `undoArgs?`: `any`; \} \| `null`\>

Editor command function type that defines functions that can be executed in the editor context.
These commands support undo/redo functionality by returning undo arguments.

#### Parameters

##### editor

[`EditorArg`](#editorarg)

##### args

...`any`[]

#### Returns

\{ `ret?`: `any`; `undoArgs`: `any`; \} \| `null` \| `Promise`\<\{ `ret?`: `any`; `undoArgs?`: `any`; \} \| `null`\>

***

### EditorSidetool

> **EditorSidetool** = `object`

Configuration for an editor sidetool that appears in the block editor's sidebar.
Sidetools provide additional functionality and utilities in the editor sidebar.

#### Properties

##### render()

> **render**: (`rootBlockId`, `panelId`) => `React.ReactNode`

Function to render the sidetool, receiving the root block ID and panel ID.

###### Parameters

###### rootBlockId

[`DbId`](#dbid)

###### panelId

`string`

###### Returns

`React.ReactNode`

***

### PanelProps

> **PanelProps** = `object`

Properties for rendering a panel component.

***

### PanelView

> **PanelView** = `string`

Types of views that can be displayed in a panel.
Currently supports journal view (for displaying daily notes) and block view (for displaying block content).

***

### QueryEq

> **QueryEq** = `1`

Operation constant: equals.
Matches if a value is equal to the specified value.

***

### QueryGe

> **QueryGe** = `9`

Operation constant: greater than or equal to.
Matches if a value is greater than or equal to the specified value.

***

### QueryGt

> **QueryGt** = `7`

Operation constant: greater than.
Matches if a value is greater than the specified value.

***

### QueryHas

> **QueryHas** = `5`

Operation constant: has property.
Matches if an object has the specified property.

***

### QueryIncludes

> **QueryIncludes** = `3`

Operation constant: includes.
Matches if an array value includes the specified value.

***

### QueryItem

> **QueryItem** = [`QueryGroup`](#querygroup) \| [`QueryText`](#querytext) \| [`QueryTag`](#querytag) \| [`QueryRef`](#queryref) \| [`QueryJournal`](#queryjournal) \| [`QueryBlock`](#queryblock) \| `QueryNoText` \| [`QueryNoTag`](#querynotag) \| [`QueryNoRef`](#querynoref)

Union type representing all possible query condition items.
Each item represents a different type of condition that can be used in queries.

***

### QueryItem2

> **QueryItem2** = [`QueryGroup2`](#querygroup2) \| [`QueryText2`](#querytext2) \| [`QueryTag2`](#querytag2) \| [`QueryRef2`](#queryref2) \| [`QueryJournal2`](#queryjournal2) \| [`QueryBlock2`](#queryblock2) \| [`QueryBlockMatch2`](#queryblockmatch2) \| [`QueryTask`](#querytask) \| [`QueryFormat2`](#queryformat2)

Union type representing all possible query condition items.
Each item represents a different type of condition that can be used in queries.

***

### QueryJournalFull

> **QueryJournalFull** = `2`

Constant for absolute date specification in journal queries.
Used for specific dates.

***

### QueryJournalRelative

> **QueryJournalRelative** = `1`

Constant for relative date specification in journal queries.
Used for dates like "2 days ago" or "next week".

***

### QueryKindAncestorAnd

> **QueryKindAncestorAnd** = `102`

Constant for the ancestor AND group type.

***

### QueryKindAncestorOr

> **QueryKindAncestorOr** = `103`

Constant for the ancestor OR group type.

***

### QueryKindAnd

> **QueryKindAnd** = `1`

Constant for the AND query group type.
All conditions must match for the group to match.

***

### QueryKindBlock

> **QueryKindBlock** = `9`

Constant for the block query type.
Matches blocks according to their properties.

***

### QueryKindBlockMatch

> **QueryKindBlockMatch** = `12`

Constant for the block match query type.
Matches specific blocks by their ID.

***

### QueryKindChainAnd

> **QueryKindChainAnd** = `106`

Constant for the chain AND group type.

***

### QueryKindDescendantAnd

> **QueryKindDescendantAnd** = `104`

Constant for the descendant AND group type.

***

### QueryKindDescendantOr

> **QueryKindDescendantOr** = `105`

Constant for the descendant OR group type.

***

### QueryKindFormat

> **QueryKindFormat** = `13`

Constant for the content format query type.
Matches blocks containing specific formatting in content.

***

### QueryKindJournal

> **QueryKindJournal** = `3`

Constant for the journal query type.
Matches blocks in journal date range.

***

### QueryKindNoRef

> **QueryKindNoRef** = `7`

Constant for the no-reference query type.
Matches blocks not referencing other blocks.

***

### QueryKindNoTag

> **QueryKindNoTag** = `5`

Constant for the no-tag query type.
Matches blocks without specific tags.

***

### QueryKindNoText

> **QueryKindNoText** = `10`

Constant for the no-text query type.
Matches blocks without specific text.

***

### QueryKindOr

> **QueryKindOr** = `2`

Constant for the OR query group type.
At least one condition must match for the group to match.

***

### QueryKindRef

> **QueryKindRef** = `6`

Constant for the reference query type.
Matches blocks referencing other blocks.

***

### QueryKindSelfAnd

> **QueryKindSelfAnd** = `100`

Constant for the self AND group type.

***

### QueryKindSelfOr

> **QueryKindSelfOr** = `101`

Constant for the self OR group type.

***

### QueryKindTag

> **QueryKindTag** = `4`

Constant for the tag query type.
Matches blocks with specific tags.

***

### QueryKindTask

> **QueryKindTask** = `11`

Constant for the task query type.
Matches blocks that are tasks, optionally filtering by completion status.

***

### QueryKindText

> **QueryKindText** = `8`

Constant for the text query type.
Matches blocks containing specific text.

***

### QueryLe

> **QueryLe** = `10`

Operation constant: less than or equal to.
Matches if a value is less than or equal to the specified value.

***

### QueryLt

> **QueryLt** = `8`

Operation constant: less than.
Matches if a value is less than the specified value.

***

### QueryNotEq

> **QueryNotEq** = `2`

Operation constant: not equals.
Matches if a value is not equal to the specified value.

***

### QueryNotHas

> **QueryNotHas** = `6`

Operation constant: doesn't have property.
Matches if an object doesn't have the specified property.

***

### QueryNotIncludes

> **QueryNotIncludes** = `4`

Operation constant: not includes.
Matches if an array value doesn't include the specified value.

***

### QueryNotNull

> **QueryNotNull** = `12`

Operation constant: is not null.
Matches if a value is neither null nor undefined.

***

### QueryNull

> **QueryNull** = `11`

Operation constant: is null.
Matches if a value is null or undefined.

***

### QuerySort

> **QuerySort** = \[`string`, `"ASC"` \| `"DESC"`\]

Specifies sorting for query results.
A tuple of field name and direction.

***

### QueryStat

> **QueryStat** = `""` \| `"count"` \| `"count_e"` \| `"count_ne"` \| `"sum"` \| `"avg"` \| `"min"` \| `"max"` \| `"percent_e"` \| `"percent_ne"`

Types of statistical operations that can be performed on query results.

***

### Repr

> **Repr** = `object`

Represents a block's structure and type information.
Used by converters and renderers to determine how to handle a block.

#### Indexable

\[`key`: `string`\]: `any`

Additional properties specific to the block type

#### Properties

##### type

> **type**: `string`

The type of the block (e.g., "text", "code", "heading")

***

### TagMenuCommand

> **TagMenuCommand** = `object`

Command configuration for the tag context menu.
Adds custom actions to tag right-click menus.

#### Properties

##### render()

> **render**: (`tagBlock`, `close`, `tagRef?`) => `React.ReactElement`

Function to render the menu item, receiving the tag block, the close function
and the tag reference if called on a tag instance.

###### Parameters

###### tagBlock

[`Block`](#block)

###### close

() => `void`

###### tagRef?

[`BlockRef`](#blockref)

###### Returns

`React.ReactElement`
