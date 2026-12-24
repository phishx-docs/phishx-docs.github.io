---
title: "Accessibility, high contrast, and keyboard shortcuts"
tags:
  - Accessibility
  - WCAG
  - Keyboard
  - High Contrast
---

# Accessibility, high contrast, and keyboard shortcuts

> Discover all WCAG 2.2 AA accessibility features in the new interface: skip links, keyboard shortcuts, high contrast, reduced motion, and inline hints.

## What this page does

The new shell is engineered for WCAG 2.2 AA: 3:1+ visible focus rings, full keyboard operability, centralized `aria-live` announcements, `forced-colors` support, OS text scaling, and per-user comfort toggles.

## Video: primary task step by step

::: tip Step-by-step walkthrough: Configure accessibility toggles and open shortcuts
The final step-by-step walkthrough video for this screen will be published in Phase 7 (by Jan 15, 2027).
:::

## Primary task: Configure accessibility toggles and open shortcuts

1. Click your **avatar** in the top-right corner to open preferences.
2. Toggle **High contrast**, **Reduce motion**, **Underline links**, or **Contextual help (inline hints)** as needed.
3. Press `?` anywhere (or click **Keyboard shortcuts** in the footer) to view every shortcut, including **`Alt+H`** for page contextual help.

## Secondary tasks

### Use skip links (Alt+1 through Alt+5)

Press `Tab` on load or use `Alt+1` (Content), `Alt+2` (Menu), `Alt+3` (Search), `Alt+4` (Footer), and `Alt+5` (Main container). Firefox uses `Alt+Shift`; macOS uses `Control+Option`.

### Inline field hints vs. Page Contextual Help (Alt+H)

The **Contextual help** switch in preferences hides or shows short field hints on forms. Turning it off never removes the top-bar **?** button or the `Alt+H` shortcut.

### Screen readers, modal focus, and video captions

All modals and side sheets use native `<dialog>` with automatic focus containment, `Esc` dismissal, and focus return. Help videos include synced WebVTT captions and written steps.

## Tips and best practices

::: tip Tip
High Contrast applies a dedicated black/white/yellow/cyan token set over any tenant palette for maximum legibility.
:::

## See also

- [The new PhishX console interface](/en/guide/console/ui/ui-new-interface)
- [Navigation, side menu, and quick search](/en/guide/console/ui/ui-navigation)
