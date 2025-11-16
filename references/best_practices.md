# Development Best Practices

Essential do's and don'ts for SillyTavern development.

## ✅ DO

### Use TypeScript
```typescript
// ✅ Clear types
const settings: Settings = { volume: 0.5 };

// ❌ No types
const settings = { volume: 0.5 };
```

### Use Zod for Validation
```typescript
// ✅ Schema with defaults
const Settings = z.object({
  volume: z.number().min(0).max(1).default(0.5)
}).prefault({});

// ❌ Manual validation
if (typeof data.volume !== 'number' || data.volume < 0 || data.volume > 1) {
  data.volume = 0.5;
}
```

### Use jQuery Ready Handler
```typescript
// ✅ Correct timing
$(() => {
  toastr.success('Loaded');
});

// ❌ Wrong: doesn't fire on network load
document.addEventListener('DOMContentLoaded', () => {});
```

### Use Tavern Helper API First
```typescript
// ✅ Type-safe API
const vars = getVariables({ type: 'chat' });

// ❌ String-based command
await triggerSlash('/getvar score');
```

### Remove Vue Proxy Before Saving
```typescript
// ✅ Remove Proxy
watchEffect(() => {
  replaceVariables(klona(state.value), { type: 'chat' });
});

// ❌ Saves Proxy object
watchEffect(() => {
  replaceVariables(state.value, { type: 'chat' });
});
```

### Use aspect-ratio for Height
```scss
// ✅ Adapts to iframe width
.container {
  width: 100%;
  aspect-ratio: 16 / 9;
}

// ❌ Uses vh (affected by parent height)
.container {
  height: 50vh;
}
```

### Reload on Chat Change
```typescript
// ✅ Prevents stale data
let chat_id = SillyTavern.getCurrentChatId();
eventOn(tavern_events.CHAT_CHANGED, new_chat_id => {
  if (chat_id !== new_chat_id) {
    window.location.reload();
  }
});
```

## ❌ DON'T

### Don't Use Node.js APIs
```typescript
// ❌ Node.js modules don't work in browser
import fs from 'fs';
import path from 'path';
```

### Don't Reference Local Files in HTML
```html
<!-- ❌ Don't do this in index.html -->
<link rel="stylesheet" href="./index.css">
<script src="./index.ts"></script>

<!-- ✅ Let webpack handle it -->
<head></head>
```

### Don't Use Empty img src
```html
<!-- ❌ Causes webpack error -->
<img src="">

<!-- ✅ Either use real image or omit attribute -->
<img src="/images/placeholder.png">
<img>
```

### Don't Execute in Global Scope
```typescript
// ❌ Runs before DOM ready
toastr.success('Loaded');

// ✅ Runs after DOM ready
$(() => {
  toastr.success('Loaded');
});
```

### Don't Use DOMContentLoaded
```typescript
// ❌ Doesn't fire on $('body').load(url)
document.addEventListener('DOMContentLoaded', handler);

// ✅ Use jQuery
$(handler);
```

### Don't Forget Cleanup
```typescript
// ❌ No cleanup
$(() => {
  const timer = setInterval(update, 1000);
});

// ✅ Cleanup on unload
$(() => {
  const timer = setInterval(update, 1000);

  $(window).on('pagehide', () => {
    clearInterval(timer);
  });
});
```

## Patterns

### Reactive State + Persistence
```typescript
const state = ref({ score: 0 });

// Load initial
state.value = getVariables({ type: 'chat' });

// Auto-save
watchEffect(() => {
  replaceVariables(klona(state.value), { type: 'chat' });
});
```

### Event Handling
```typescript
// Subscribe
const handler = (id: number) => console.log(id);
eventOn(tavern_events.MESSAGE_RECEIVED, handler);

// Unsubscribe
eventOff(tavern_events.MESSAGE_RECEIVED, handler);
```

### Error Handling
```typescript
const result = Schema.safeParse(data);
if (!result.success) {
  console.error(z.prettifyError(result.error));
  toastr.error('Invalid data');
  return;
}

// Use validated data
const { field1, field2 } = result.data;
```

### Script Style Teleportation
```typescript
function teleport_style() {
  $('<div>')
    .attr('script_id', getScriptId())
    .append($('head > style', document).clone())
    .appendTo('head');
}

$(() => teleport_style());
$(window).on('pagehide', () => {
  $(`head > div[script_id="${getScriptId()}"]`).remove();
});
```

### Vue in Scripts
```typescript
const $app = $('<div>').attr('id', 'app').appendTo('body');
const app = createApp(App).use(createPinia());
app.mount($app[0]);

$(window).on('pagehide', () => {
  app.unmount();
  $app.remove();
});
```

## Performance

- Use `watchEffect` instead of deep watchers when possible
- Debounce frequent updates: `_.debounce(fn, 300)`
- Throttle scroll/resize: `_.throttle(fn, 100)`
- Lazy load heavy components
- Preload assets with PixiJS Assets API
- Use `klona` only when saving (not on every access)

## Security

- Validate all user input with Zod
- Sanitize HTML when using `innerHTML`
- Use parameterized queries if accessing databases
- Don't expose sensitive data in variables
- Check permissions before destructive operations
