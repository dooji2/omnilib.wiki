# Usage Guides

> [!IMPORTANT]
> Omnilib is currently undergoing a somewhat big update (v0.1.2) that introduces several new components. Documentation is still being updated, so things might be incomplete for now. Please be patient!

### OmniToast
Create and display a fully customizable toast notification:
```java
OmnilibClient.showToast(
    Text.literal("A toast!"),
    Text.literal("A very amazing description."),
    5000, // Duration in milliseconds
    0xFFFFFF, // Title color (white)
    0xAAAAAA, // Description color (gray)
    null, // Custom background texture (optional)
    null, // Icon texture (optional)
    new ItemStack(Items.DIAMOND), // Icon item (optional)
    16, // Icon size
    160, // Toast width
    32  // Toast height
);
```

### OmniTooltip
Create and render a tooltip:
```java
OmnilibClient.showTooltip(
    context,
    this.textRenderer,
    "Omnilib Tooltip",
    List.of(new ItemStack(Items.GOLD_INGOT), new ItemStack(Items.EMERALD)), // Item stacks to display
    List.of(
        Text.literal("This is a customizable tooltip."),
        Text.literal("It supports multiple lines and icons.")
    ),
    0x800000FF, // Background color (ARGB)
    null, // Custom background texture (optional)
    0xFFFFFF, // Text color (white)
    null, // Custom icon texture (optional)
    mouseX + 10, // X position
    mouseY + 10  // Y position
);
```

### OmniText
Create styled text using Markdown:
```java
OmniText styledText = OmnilibClient.createOmniText("**Bold** and _Italic_ text with __Markdown__.");

OmniText styledTextWithIcon = OmnilibClient.createOmniText(
    "- Proceed with trade",
    Identifier.of("minecraft", "textures/item/emerald.png"), // Icon texture
    16, // Icon width in pixels
    16  // Icon height in pixels
);
```

### OmniPopup
OmniPopup is a dynamic UI component for displaying a scrollable list of selectable options.

> [!NOTE]
> OmniPopup is a more extensive feature and will be fully documented soon.

`OmnilibClient` includes **Javadoc-style documentation** for:

- `showToast()` for creating custom toast notifications.
- `showTooltip()` for rendering tooltips with custom text and icons.
- `createOmniText()` for creating styled text with Markdown support and optional icons.

For detailed method descriptions and parameter explanations, refer to the **source code** in the [`OmnilibClient`](https://github.com/dooji2/Omnilib/blob/main/src/client/java/com/dooji/omnilib/OmnilibClient.java) class.