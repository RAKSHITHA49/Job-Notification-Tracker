# KodNest Premium Build System

Design system for a serious B2C product. Calm, intentional, coherent, confident.

---

## Design Philosophy

- **Calm** — No gradients, glassmorphism, neon colors, or animation noise
- **Intentional** — Every element has purpose, no random sizes or spacing
- **Coherent** — One mind designed it; no visual drift
- **Confident** — Clear hierarchy, generous whitespace

---

## Color System (max 4)

| Token    | Hex       | Usage                    |
|----------|-----------|--------------------------|
| Background | `#F7F6F3` | Page, cards, inputs      |
| Primary text | `#111111` | All body, headings       |
| Accent   | `#8B0000` | Primary buttons, focus, status |
| Success  | `#5A6B4C` | Shipped status           |
| Warning  | `#9A7B4F` | Alerts                   |

---

## Typography

- **Headings**: Serif (Georgia), large, generous spacing
- **Body**: System sans-serif, 17px, line-height 1.65, max-width 720px for text blocks

---

## Spacing Scale (never deviate)

8px • 16px • 24px • 40px • 64px

---

## Layout Structure

```
[Top Bar] → [Context Header] → [Primary Workspace (70%) + Secondary Panel (30%)] → [Proof Footer]
```

---

## Components

| Component | Class | Notes |
|-----------|-------|-------|
| Primary button | `.kn-btn-primary` | Solid deep red |
| Secondary button | `.kn-btn-secondary` | Outlined |
| Input | `.kn-input` | Clean border, clear focus |
| Textarea | `.kn-textarea` | Same as input |
| Card | `.kn-card` | Subtle border, no drop shadow |
| Prompt box | `.kn-prompt-box` | Monospace, copyable |
| Error state | `.kn-error` | Explain + fix, never blame |
| Empty state | `.kn-empty` | Provide next action |

---

## Interaction

- Transitions: 150ms ease-in-out
- Border radius: 4px (consistent)
- Focus: 2px accent outline
