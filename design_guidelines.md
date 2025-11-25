# ORBEE Design Guidelines

## Design Approach

**Reference-Based Approach** drawing inspiration from:
- **Arc Browser**: Floating UI elements, smooth animations, modern glass-morphism
- **Raycast**: AI-powered command palette, instant interactions
- **Linear**: Clean typography, subtle shadows, precision spacing
- **Superhuman**: Polished micro-interactions, keyboard-first design

**Core Design Principle**: Create a futuristic, floating interface that feels like a "digital assistant orb" - ethereal yet functional, with smooth physics-based animations and glass-morphic aesthetics.

## Typography

**Font Stack**:
- Primary: 'Inter' (Google Fonts) - UI text, buttons, labels
- Accent: 'Space Grotesk' (Google Fonts) - Headings, orb labels, AI responses

**Type Scale**:
- Hero/Orb State: text-4xl to text-6xl (font-bold)
- AI Response Headers: text-2xl (font-semibold)
- Body/Bookmarks: text-base (font-normal)
- Metadata/Timestamps: text-sm (font-medium, opacity-70)

## Layout System

**Spacing Primitives**: Use Tailwind units of **2, 4, 6, 8, 12, 16**
- Tight spacing (gaps, padding): p-2, gap-4, space-y-2
- Standard spacing: p-4, p-6, m-8
- Large spacing: py-12, px-16

**Container Strategy**:
- Floating orb: Fixed positioning, draggable with transform
- Expanded panels: max-w-2xl to max-w-4xl with backdrop blur
- Sidebar/Bookmarks: w-80 to w-96 fixed width

## Core Components

### 1. The ORBEE Orb (Hero Element)
- **Size**: 80px × 80px collapsed, expands to 120px on hover
- **Shape**: Perfectly circular with gradient border (border-4)
- **Animation**: Subtle float animation (animate-pulse custom), glow effect
- **Interaction**: Draggable via cursor, smooth spring physics
- **Visual Treatment**: Glass-morphism effect (backdrop-blur-xl, bg-opacity-20)
- **Logo**: Custom ORBEE logo centered, with pulsing glow ring

### 2. AI Response Panel
- **Layout**: Stacked AI responses in vertical flow
- **Cards**: Rounded containers (rounded-2xl) with subtle shadows (shadow-2xl)
- **AI Avatars**: 32px circular icons for Grok/ChatGPT with provider branding
- **Response Text**: Markdown-rendered, syntax highlighting for code blocks
- **Spacing**: gap-6 between responses, p-6 internal padding

### 3. Bookmark Manager
- **Layout**: Grid or list view toggle (grid-cols-2 lg:grid-cols-3)
- **Cards**: Compact bookmark cards with favicon, title, AI tags
- **Metadata**: Timestamp, category pills (rounded-full, px-3, py-1)
- **Actions**: Hover reveals quick actions (edit, delete, share) - slide-in from right

### 4. YouTube PiP Player
- **Position**: Fixed bottom-right (bottom-4, right-4)
- **Size**: 320px × 180px default, resizable with drag handles
- **Controls**: Minimal overlay controls, auto-hide after 2s
- **Frame**: Rounded corners (rounded-xl), drop shadow (shadow-2xl)

### 5. Navigation & Controls
- **Top Bar**: Thin horizontal strip when orb expanded (h-12)
- **Tab Switcher**: Segmented control style (rounded-lg, toggle states)
- **Icons**: Heroicons via CDN (24px standard, 20px compact)

## Animations

Use **sparingly** for polish:
- Orb entrance: Scale + fade-in (duration-500, ease-out)
- Panel expansion: Slide + fade with spring physics
- Hover states: Subtle scale (scale-105) and brightness shift
- Transitions: transition-all duration-300 ease-in-out

## Images

**ORBEE Logo**:
- Primary hero element inside the floating orb
- Size: 64px × 64px within collapsed orb, scales proportionally
- Treatment: Drop shadow, slight glow effect via filter
- Placement: Centered within orb container

**AI Provider Icons**:
- ChatGPT/Grok logos as 32px circular avatars
- Positioned top-left of each AI response card

**No large hero image** - the floating orb IS the hero element.

## Accessibility

- Focus rings on all interactive elements (focus:ring-2, focus:ring-offset-2)
- Keyboard navigation: Tab through bookmarks, Escape to collapse panels
- ARIA labels for icon-only buttons
- Minimum touch target: 44px × 44px for mobile dragging

## Visual Hierarchy

**Primary Focus**: The ORBEE orb - always visible, always accessible
**Secondary**: AI response panel when active - takes visual precedence
**Tertiary**: Bookmark grid/list - supporting content layer
**Background**: Subtle gradient or solid backdrop with low contrast

**Depth Layers** (via shadow and blur):
1. Orb: shadow-2xl, highest z-index
2. Active panels: shadow-xl, backdrop-blur-xl
3. Bookmarks: shadow-md
4. Background: No shadow, base layer

## Component Density

**Rich, Feature-Complete UI**:
- Orb shows status indicators (AI processing, bookmark count badge)
- AI panel includes model selector dropdown, copy buttons, regenerate actions
- Bookmark cards show preview thumbnails, AI-generated tags, quick filters
- Settings accessible via gear icon in orb's expanded state

This creates a **polished, production-ready floating assistant** that feels magical yet functional.