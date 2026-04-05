# DESIGN.md — QueryOpt Design System

## Theme
- Dark theme (default) + light theme toggle
- shadcn/ui component library with custom CSS variables

## Color Tokens (Dark Theme)
```css
--background: #0d1117;
--surface: #161b22;
--surface-hover: #1c2129;
--border: #30363d;
--border-hover: #484f58;
--text-primary: #e1e4e8;
--text-secondary: #8b949e;
--text-muted: #484f58;
--accent: #58a6ff;
--accent-bg: #1f6feb33;
--success: #3fb950;
--success-bg: #23863633;
--error: #f85149;
--error-bg: #f8514922;
--warning: #d29922;
--warning-bg: #9e6a0333;
--cta: #238636;
--user-message: #1f6feb;
```

## Color Tokens (Light Theme)
```css
--background: #ffffff;
--surface: #f6f8fa;
--surface-hover: #eef1f5;
--border: #d0d7de;
--border-hover: #afb8c1;
--text-primary: #1f2328;
--text-secondary: #656d76;
--text-muted: #8b949e;
--accent: #0969da;
--accent-bg: #0969da1a;
--success: #1a7f37;
--success-bg: #1a7f3722;
--error: #cf222e;
--error-bg: #cf222e22;
--warning: #9a6700;
--warning-bg: #9a670022;
--cta: #1a7f37;
--user-message: #0969da;
```

## Typography
- **Font family:** `"Inter", -apple-system, BlinkMacSystemFont, sans-serif` (body)
- **Code font:** `"JetBrains Mono", "SF Mono", "Fira Code", monospace`
- **Scale:** 11px (micro), 12px (small/code), 13px (body), 14px (input), 18px (heading), 20px (title)
- **Weight:** 400 (regular), 600 (semibold), 700 (bold)

## Spacing
- Base unit: 4px
- Common: 4, 8, 10, 12, 16, 20, 24, 32, 40px

## Border Radius
- Default: 6px
- Buttons/badges: 4-8px
- Chat bubbles: 12px (with 4px on sender corner)
- Full round: 50% (avatars)

## Shadows
- None by default (dark theme). Light theme uses subtle `0 1px 2px rgba(0,0,0,0.06)` on cards.

## Component Mapping (shadcn/ui)
| UI Element | shadcn Component |
|-----------|-----------------|
| Session list items | Custom (not Card, just hover rows) |
| Metric cards | Card with custom styling |
| Confidence badges | Badge (variant: success/warning/destructive) |
| Chat input | Textarea + Button |
| Version tabs | Tabs |
| Diff/Report tabs | Tabs |
| Search | Input with search icon |
| Loading skeletons | Skeleton |
| Toast notifications | Toast (sonner) |
| Tooltips | Tooltip |
| Theme toggle | Button with sun/moon icon |
| Collapsible panels | Sheet (mobile) / resize handles (desktop) |

## Layout Breakpoints
- **≥1440px:** Full 3-panel (280px + flex + 480px)
- **1024-1439px:** Left panel collapses to icon strip (48px). Click expands as overlay.
- **768-1023px:** Left panel hidden (hamburger menu). Right panel as bottom drawer.
- **<768px:** Not supported (desktop-only tool)
