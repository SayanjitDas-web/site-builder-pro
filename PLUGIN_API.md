# SiteBuilder Pro Plugin API

The **Plugin API** allows you to extend the builder with new components, properties, styles, and behaviors. Plugins run in a secure sandbox and communicate with the core builder via the global `builderAPI` object.

## Core Concepts

- **Sandboxing:** Plugins execute within a sandboxed `iframe`. You cannot access the parent window's DOM directly.
- **Communication:** Use the `builderAPI` to register components, properties, and trigger actions.
- **Reactivity:** The `element` object passed to callbacks is a **proxy**. Any changes you make to it (e.g., `element.styles.color = 'red'`) are automatically synced to the builder canvas.

---

## Global Object: `builderAPI`

The `builderAPI` object is globally available in your plugin code.

### 1. `registerComponent(id, config)`

Registers a new drag-and-drop component.

**Parameters:**
- `id` (string): Unique identifier for the component type (e.g., `'my-hero'`).
- `config` (object):
  - `label` (string): Display name in the sidebar.
  - `icon` (string): FontAwesome class (e.g., `'fa-star'`) plus Tailwind colors (e.g., `'text-red-500 bg-red-100'`).
  - `tagName` (string): HTML tag to render (e.g., `'div'`, `'h1'`, `'button'`, `'img'`, `'input'`, `'form'`).
  - `canDrop` (boolean): If `true`, other elements can be dropped inside this component.
  - `defaultContent` (string): Initial text content.
  - `defaultStyles` (object): Initial CSS styles (camelCase).

**Example:**
```javascript
builderAPI.registerComponent('custom-card', {
    label: 'Custom Card',
    icon: 'fa-id-card text-purple-500 bg-purple-100',
    tagName: 'div',
    canDrop: true,
    defaultStyles: {
        padding: '20px',
        border: '2px solid #ddd',
        borderRadius: '8px',
        backgroundColor: '#fff',
        display: 'flex',
        flexDirection: 'column',
        gap: '10px'
    }
});
```

### 2. `registerProperty(config)`

Adds a control to the Properties Panel when a specific component type is selected.

**Parameters:**
- `config` (object):
  - `targetType` (string): The component `id` this property applies to.
  - `type` (string): Control type (`'text'`, `'select'`, `'button'`).
  - `label` (string): Label text (for inputs/selects).
  - `text` (string): Button text (only for type `'button'`).
  - `key` (string): The property key to bind to (e.g., `'src'`, `'action'`).
  - `options` (array): Options for `'select'` type.
  - `onChange` (function(element, value)): Callback when value changes.
  - `onClick` (function(element)): Callback when button is clicked.

**Example (Text Input):**
```javascript
builderAPI.registerProperty({
    targetType: 'custom-card',
    label: 'Card Title',
    type: 'text',
    key: 'title', // Custom property stored on element
    onChange: (element, value) => {
        element.title = value; // Auto-syncs to builder
    }
});
```

**Example (Button Action):**
```javascript
builderAPI.registerProperty({
    targetType: 'custom-card',
    type: 'button',
    text: 'Add Header',
    onClick: (element) => {
        // IMPORTANT: You must generate unique IDs for new children
        element.children.push({
            id: 'h_' + Math.random().toString(36).substr(2, 9),
            type: 'header',
            tagName: 'h3',
            content: 'New Header',
            styles: { fontSize: '20px' }
        });
        builderAPI.refreshCanvas(); // Refresh to show changes
    }
});
```

### 3. `addGlobalStyle(css)`

Injects global CSS into the builder and preview. Useful for keyframes, utility classes, or font imports.

**Example:**
```javascript
builderAPI.addGlobalStyle(`
    @keyframes spin { 
        0% { transform: rotate(0deg); } 
        100% { transform: rotate(360deg); } 
    }
    .my-custom-class { 
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1); 
    }
`);
```

### 4. `refreshCanvas()`

Forces a re-render of the canvas. Call this after modifying `element.children` or properties in a way that might not trigger an auto-update (e.g., complex array manipulations).

### 5. `save()`

Triggers a local history save (undo/redo checkpoint) and updates local storage.

### 6. `alert(message)`

Displays a browser alert to the user. Since standard `alert()` is blocked in some sandboxes, use this to communicate errors or information.

---

## Element Structure

When working with `element` in callbacks, you are interacting with a JSON object.

**Standard Properties:**
- `id` (string): **Required.** Unique identifier.
- `type` (string): Component ID (e.g., `'header'`, `'custom-card'`).
- `tagName` (string): HTML tag (e.g., `'div'`, `'a'`, `'img'`).
- `children` (array): Array of child elements.
- `styles` (object): CSS styles in camelCase (e.g., `backgroundColor`).
- `content` (string): Inner text content.

**Specific Properties:**
- `src` (string): For `img` tags.
- `href` (string): For `a` tags.
- `placeholder` (string): For `input` tags.
- `action` (string): For `form` tags.
- `method` (string): For `form` tags (`'GET'`, `'POST'`).

**Example Element:**
```json
{
  "id": "abc123456",
  "type": "custom-card",
  "tagName": "div",
  "styles": {
    "backgroundColor": "#fff",
    "padding": "20px"
  },
  "children": [
    {
      "id": "img_987654321",
      "type": "image",
      "tagName": "img",
      "src": "https://example.com/image.jpg",
      "styles": { "width": "100%" }
    }
  ]
}
```

## External APIs

You can use `fetch` to make network requests to external APIs (e.g., AI services, weather data), provided the external server supports CORS.

**Example:**
```javascript
builderAPI.registerProperty({
    type: 'button',
    text: 'Fetch Data',
    targetType: 'my-widget',
    onClick: async (element) => {
        try {
            const res = await fetch('https://api.example.com/data');
            const data = await res.json();
            element.content = data.message;
            builderAPI.refreshCanvas();
        } catch (err) {
            alert('Failed to fetch data');
        }
    }
});
```

## Best Practices

1. **Unique IDs:** Always generate unique IDs (e.g., using `Math.random()`) when creating new elements programmatically. Duplicate IDs will cause rendering issues.
2. **Proxies:** Direct property assignment (`el.prop = val`) works because of the sandbox proxy. You don't need to manually send update messages.
3. **Styles:** Use camelCase for CSS properties (`backgroundColor`, not `background-color`). Unitless numbers (like `opacity: 0.5`) are fine, but dimensions usually need units (`width: '100px'`).
4. **Security:** Do not try to inject `<script>` tags into `element.content`; they will not execute. All logic must reside within your plugin definition.
