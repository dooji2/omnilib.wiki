# Usage Guides

> [!IMPORTANT]
> Omnilib is currently undergoing a few major changes that introduce several new components or change old behavior. As of version 0.1.2, not all changes are implemented yet. Documentation is still being updated, so things might be incomplete for now. Please be patient!

> [!NOTE]
> This documentation is for Minecraft 1.21 / 1.21.1. It might be a bit different in other versions, but it should be pretty similar.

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

By default, OmniTooltips will not exceed 140 pixels and if it does the contents will scroll at a speed of 25.0 (pixels per second). The previous constructor is kept for backwards compatibility and it is recommended you use the one below:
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
    140, // Max height before scrolling
    25.0, // Scroll speed
    mouseX + 10, // X position
    mouseY + 10  // Y position
);
```

### OmniText (*)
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

### OmniButton
Create a customizable OmniButton:

**Text-Only OmniButton**
```java
OmniButton button = OmnilibClient.createOmniButton(
    buttonX,
    buttonY,
    buttonWidth,
    buttonHeight,
    Text.of("Save"), // button label
    0x80000000, // background color
    0x80999999, // hover background color
    0xFFFFFFFF, // text color
    0xFFFFFF88, // hover text color
    this::doSomething // action on button press
);
```
Then just add the OmniButton to your screen with `addDrawableChild`.

**Image-Only OmniButton**
```java
OmniButton button = OmnilibClient.createOmniButton(
    buttonX,
    buttonY,
    buttonWidth,
    buttonHeight,
    Identifier.of("whatever", "a/cool/texture.png"), // texture
    0x80000000, // background color
    0x80999999, // hover background color
    this::doSomething // action on button press
);
```
Then just add the OmniButton to your screen with `addDrawableChild`.

**Image-Only OmniButton w Hover Texture**
```java
OmniButton button = OmnilibClient.createOmniButton(
    buttonX,
    buttonY,
    buttonWidth,
    buttonHeight,
    Identifier.of("whatever", "a/cool/texture.png"), // default state texture
    Identifier.of("whatever", "a/cool/texture_hover.png"), // hover texture
    0x80000000, // background color
    0x80999999, // hover background color
    this::doSomething // action on button press
);
```
Then just add the OmniButton to your screen with `addDrawableChild`.

### OmniField
Create an OmniField:
```java
OmniField searchField = OmnilibClient.createOmniField(
    this.textRenderer,
    10, // X position
    10, // Y position
    200, // Width
    20, // Height
    Text.of("Search..."), // Placeholder text
    "", // Initial value
    this::onSearchChanged // Listener for changes
);
```
By default, OmniFields have a default max length of 100 characters, the cursor color is `0xFFFFFFFF`, the background color is `0x88000000` and the color on hover is `0x99000000`. A new constructor was introduced that allows you to do whatever!
```java
OmniField searchField = OmnilibClient.createOmniField(
    this.textRenderer,
    10, // X position
    10, // Y position
    200, // Width
    20, // Height
    Text.of("Search..."), // Placeholder text
    "", // Initial value
    this::onSearchChanged, // Listener for changes
    100, // Max length
    0xFFFFFFFF, // Cursor color
    0x88000000, // Background color
    0x99000000, // Hovered background color
    null, // Cursor texture (prioritized over color if specified)
    null, // Background texture (prioritized oveer color if specified)
    null // Hover texture (prioritized over color if specified)
);
```
Then just add the OmniField to your screen with `addDrawableChild`.

### OmniPopup (*)
OmniPopup is a dynamic UI component for displaying a scrollable list of selectable options.

> [!NOTE]
> (*) - Omnilib's Markdown implementation is not quite "dynamic" as it is not a priority. OmniPopup has support for Markdown if OmniText is used, and only in that case.

`OmnilibClient` includes **Javadoc-style documentation** for:

- `showToast()` for creating custom toast notifications.
- `showTooltip()` for rendering tooltips with custom text and icons.
- `createOmniField()` for creating text fields.
- etc.

For detailed method descriptions and parameter explanations, refer to the **source code** in the [`OmnilibClient`](https://github.com/dooji2/Omnilib/blob/main/src/client/java/com/dooji/omnilib/OmnilibClient.java) class.