# Tavern Helper API Reference

Complete documentation of Tavern Helper interfaces for SillyTavern development.

## Priority: Use Tavern Helper API First

**Order of preference**:
1. ✅ Tavern Helper API (this document)
2. STScript Commands (fallback, see `stscript_commands.txt`)
3. SillyTavern Native API (last resort)

**Reasons**:
- Full TypeScript type safety
- Higher-level semantic operations
- Better error handling
- Better performance (no string parsing)

## Variable Operations

### getVariables()

Get variable table from specified scope.

```typescript
function getVariables(option: VariableOption): Record<string, any>

type VariableOption =
  | { type: 'global' }
  | { type: 'preset' }
  | { type: 'chat' }
  | { type: 'character' }  // Throws if no character loaded
  | { type: 'message', message_id?: number | 'latest' }
  | { type: 'script', script_id: string }
  | { type: 'extension', extension_id: string }
```

**Examples**:
```typescript
// Get chat variables
const chatVars = getVariables({ type: 'chat' });
console.log(chatVars.score); // undefined if not set

// Get latest message variables
const msgVars = getVariables({ type: 'message', message_id: 'latest' });

// Get specific message variables (negative = from end)
const prev = getVariables({ type: 'message', message_id: -2 });

// Get script variables
const scriptVars = getVariables({ type: 'script', script_id: getScriptId() });
```

### replaceVariables()

Replace entire variable table in specified scope.

```typescript
function replaceVariables(
  variables: Record<string, any>,
  option: VariableOption
): void
```

**Examples**:
```typescript
// Replace chat variables
replaceVariables({ score: 100, hp: 50 }, { type: 'chat' });

// Clear script variables
replaceVariables({}, { type: 'script', script_id: getScriptId() });

// Update message variables
replaceVariables(newData, { type: 'message', message_id: -1 });
```

### mergeVariables()

Merge new variables into existing table (shallow merge).

```typescript
function mergeVariables(
  variables: Record<string, any>,
  option: VariableOption
): void
```

**Example**:
```typescript
// Add/update specific keys without affecting others
mergeVariables({ score: 150 }, { type: 'chat' });
// Existing keys like 'hp' remain unchanged
```

## Chat Message Operations

### getChatMessages()

Get all messages in current chat.

```typescript
function getChatMessages(): ChatMessage[]

interface ChatMessage {
  mes: string;                  // Message content
  role: 'user' | 'assistant' | 'system';
  send_date: number;            // Timestamp
  name: string;                 // Character/user name
  // ... other fields
}
```

**Example**:
```typescript
const messages = getChatMessages();
const lastMessage = messages[messages.length - 1];
console.log(lastMessage.mes);
```

### createChatMessages()

Add new messages to chat history.

```typescript
function createChatMessages(
  messages: Array<{ role: 'user' | 'assistant' | 'system', content: string }>
): Promise<void>
```

**Example**:
```typescript
// Add user message
await createChatMessages([{
  role: 'user',
  content: 'Hello, how are you?'
}]);

// Add multiple messages
await createChatMessages([
  { role: 'user', content: 'Question 1?' },
  { role: 'assistant', content: 'Answer 1' },
  { role: 'user', content: 'Question 2?' },
]);
```

### getLastMessageId()

Get ID of the last message.

```typescript
function getLastMessageId(): number
```

**Example**:
```typescript
const lastId = getLastMessageId();
const lastVars = getVariables({ type: 'message', message_id: lastId });
```

## LLM Generation

### generate()

Generate AI response with chat history and character card.

```typescript
function generate(options: {
  prompt?: string;
  quietPrompt?: string;
  length?: number;          // Token limit override
  lock?: boolean;           // Lock UI during generation
}): Promise<string>
```

**Examples**:
```typescript
// Simple generation
const response = await generate({
  prompt: 'Continue the story'
});

// With hidden system prompt
const response = await generate({
  prompt: 'User visible part',
  quietPrompt: 'Hidden instruction: be concise'
});

// Lock UI during generation
const response = await generate({
  prompt: 'Analyze this...',
  lock: true
});
```

**Note**: For raw generation without chat history, use STScript `/genraw` command via `triggerSlash()`.

## World Info / Lorebook

### replaceWorldbook()

Replace entire worldbook data.

```typescript
function replaceWorldbook(data: WorldbookData): void

interface WorldbookData {
  entries: Record<string, LorebookEntry>;
  // ... other fields
}

interface LorebookEntry {
  key: string[];                  // Trigger keys
  content: string;                // Entry content
  enabled: boolean;
  position: 'before' | 'after';
  // ... other fields
}
```

**Example**:
```typescript
const worldbook = getWorldbook();
worldbook.entries['new-entry-id'] = {
  key: ['Excalibur', 'legendary sword'],
  content: 'A powerful artifact from ancient times',
  enabled: true,
  position: 'before',
  // ... other required fields
};
replaceWorldbook(worldbook);
```

### getWorldbook()

Get current worldbook data.

```typescript
function getWorldbook(): WorldbookData
```

## Script Management

### getScriptId()

Get current script's unique ID.

```typescript
function getScriptId(): string
```

**Usage**:
```typescript
// Access script variables
const scriptVars = getVariables({
  type: 'script',
  script_id: getScriptId()
});
```

### getButtonEvent()

Get event name for script button clicks.

```typescript
function getButtonEvent(buttonName: string): string
```

**Usage**:
```typescript
// Register button click handler
eventOn(getButtonEvent('Reload'), () => {
  window.location.reload();
});

eventOn(getButtonEvent('Settings'), () => {
  // Show settings dialog
});
```

## Event System

### eventOn()

Subscribe to tavern events.

```typescript
function eventOn(
  event: string,
  handler: (...args: any[]) => void
): void
```

**Common events** (`tavern_events` enum):
```typescript
import { tavern_events } from '@types/iframe/event';

// Message received from AI
eventOn(tavern_events.MESSAGE_RECEIVED, (message_id: number) => {
  console.log('New AI message:', message_id);
});

// Message content updated
eventOn(tavern_events.MESSAGE_UPDATED, (message_id: number) => {
  console.log('Message edited:', message_id);
});

// Chat file switched
eventOn(tavern_events.CHAT_CHANGED, (chat_id: string) => {
  console.log('Switched to chat:', chat_id);
});

// Character switched
eventOn(tavern_events.CHARACTER_MESSAGE_RENDERED, (message_id: number) => {
  console.log('Character message rendered:', message_id);
});

// User message sent
eventOn(tavern_events.USER_MESSAGE_RENDERED, (message_id: number) => {
  console.log('User message rendered:', message_id);
});
```

### eventOff()

Unsubscribe from events.

```typescript
function eventOff(
  event: string,
  handler: (...args: any[]) => void
): void
```

**Example**:
```typescript
const handler = (msg_id: number) => console.log(msg_id);

eventOn(tavern_events.MESSAGE_RECEIVED, handler);

// Later: unsubscribe
eventOff(tavern_events.MESSAGE_RECEIVED, handler);
```

## STScript Commands

For operations not covered by Tavern Helper API, use STScript commands via `triggerSlash()`.

### triggerSlash()

Execute STScript command.

```typescript
function triggerSlash(command: string): Promise<string | undefined>
```

**Returns**: Command pipe result, or `undefined` if error/aborted.

**Common uses**:
```typescript
// Trigger AI reply
await triggerSlash('/trigger');

// Continue last message
await triggerSlash('/continue');

// Delete last N messages
await triggerSlash('/del 5');

// Raw generation (no chat history)
const result = await triggerSlash(`
  /genraw instruct=off Why is the sky blue?
`);

// Show buttons dialog
const choice = await triggerSlash(`
  /buttons labels=["Yes","No"] Continue?
`);

// Echo message
await triggerSlash('/echo Hello World');
```

**Full command list**: See `stscript_commands.txt` (264 commands)

## Utility Functions

### waitGlobalInitialized()

Wait for global variable to be initialized (e.g., MVU framework).

```typescript
function waitGlobalInitialized(globalName: string): Promise<void>
```

**Example**:
```typescript
// Wait for MVU framework
await waitGlobalInitialized('Mvu');

// Now safe to use Mvu
const data = Mvu.getMvuData({ type: 'message', message_id: -1 });
```

### getIframeName()

Get current iframe's ID.

```typescript
function getIframeName(): string
```

**Example**:
```typescript
const iframeId = getIframeName();
console.log('Running in iframe:', iframeId);
```

## Audio Control

### Audio Player Functions

Control BGM and ambient sound players.

```typescript
// Enable/disable player
function audioEnable(type: 'bgm' | 'ambient', state: boolean): void

// Import audio URLs
function audioImport(
  type: 'bgm' | 'ambient',
  urls: string[],
  play?: boolean
): void

// Set playback mode
function audioMode(
  type: 'bgm' | 'ambient',
  mode: 'repeat' | 'random' | 'single' | 'stop'
): void

// Play/pause
function audioPlay(type: 'bgm' | 'ambient', play: boolean): void

// Select and play specific URL
function audioSelect(type: 'bgm' | 'ambient', url: string): void
```

**Examples**:
```typescript
// Import and play BGM
audioImport('bgm', [
  'https://example.com/track1.mp3',
  'https://example.com/track2.mp3'
], true);

// Set random playback
audioMode('bgm', 'random');

// Import ambient sounds (don't auto-play)
audioImport('ambient', [
  'https://example.com/rain.mp3',
  'https://example.com/wind.mp3'
], false);

// Later: play specific ambient sound
audioSelect('ambient', 'https://example.com/rain.mp3');
```

## SillyTavern Native API

These are SillyTavern's built-in variables. Use Tavern Helper API when possible.

### SillyTavern Global Object

```typescript
declare const SillyTavern: {
  chat: ChatMessage[];              // Use getChatMessages() instead
  getCurrentChatId(): string;
  // ... other methods
}
```

**Example**:
```typescript
// Check if chat switched (for reload logic)
let chat_id = SillyTavern.getCurrentChatId();

eventOn(tavern_events.CHAT_CHANGED, new_chat_id => {
  if (chat_id !== new_chat_id) {
    chat_id = new_chat_id;
    window.location.reload();
  }
});
```

## Type Definitions

Full TypeScript definitions are available in `@types/` folder:

- `@types/function/variables.d.ts` - Variable operations
- `@types/function/slash.d.ts` - STScript commands
- `@types/function/script.d.ts` - Script management
- `@types/function/worldbook.d.ts` - World info operations
- `@types/function/audio.d.ts` - Audio control
- `@types/iframe/event.d.ts` - Event system
- `@types/iframe/exported.sillytavern.d.ts` - SillyTavern globals
- `@types/iframe/exported.mvu.d.ts` - MVU framework (see `mvu_framework.md`)

See `type_definitions.md` for overview of type system.
