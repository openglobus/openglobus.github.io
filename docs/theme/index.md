---
title: Theme
kind: class
longname: Theme
description: "Switches the ui between the dark and the light theme. The icon is the theme it switches to: the sun in the dark one, the moon in the light one. A theme of your own is a class of its own, see setTheme, and needs no control. Fires themechange with the new and the previous class names when its button switches the theme."
---

# Theme

<SourceLink href="/source/control/theme-ts/#L31" label="Theme.ts:31" />

Switches the ui between the dark and the light theme. The icon is the theme it switches to: the sun in the dark one, the moon in the light one.

A theme of your own is a class of its own, see setTheme, and needs no control.

Fires `themechange` with the new and the previous class names when its button switches the theme.

**Example**

```js
const theme = new control.Theme();
theme.events.on("themechange", (themeName, previous) => console.log(themeName, previous));
planet.addControl(theme);
```

---

## Constructor

<Signature code="new Theme(options): Theme" />
