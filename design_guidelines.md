# DreamNote Design Guidelines

## Design Approach
**Selected Approach**: Custom aesthetic design based on glassmorphism and soft pastel themes
**Key Principle**: Create a calm, beautiful personal space with modern web aesthetics combining transparency, blur effects, and gentle gradients

## Typography System

**Primary Font**: "Poppins" (sans-serif, rounded, modern)
**Alternative**: "Quicksand" (if Poppins unavailable)
**Load via**: Google Fonts CDN

**Hierarchy**:
- App Title (Navbar): 1.5rem, font-weight 600
- Page Headings: 2rem, font-weight 600
- Note Titles: 1.25rem, font-weight 500
- Body Text: 1rem, font-weight 400
- Button Text: 0.95rem, font-weight 500
- Input Labels: 0.875rem, font-weight 500

## Color Palette

**Light Mode**:
- Background: Soft pastel gradient (lavender #E0BBE4 → pink #FFC8DD → cream white #FFF4E6)
- Card Background: White with 60-70% opacity (glassmorphism)
- Text Primary: #2D2D2D
- Text Secondary: #6B6B6B
- Accent/Interactive: Soft purple #A06CD5 or rose #FF9ECD

**Dark Mode**:
- Background: Deep gradient (dark purple #1A1625 → navy #0F1419 → charcoal #18181B)
- Card Background: Dark with 50-60% opacity + blur
- Text Primary: #F5F5F5
- Text Secondary: #B8B8B8
- Accent/Interactive: Lighter purple #C8A2E0 or soft pink #FFB3D9

## Layout System

**Spacing Primitives**: Use Tailwind units 2, 4, 8, 12, 16
- Element padding: p-4, p-6
- Card padding: p-8
- Section margins: m-8, m-12
- Icon spacing: gap-2, gap-4

**Container Widths**:
- Auth Pages (Login/Signup): max-w-md (centered)
- Notes Dashboard: max-w-6xl
- Individual Note Cards: Full width within container, responsive grid

**Responsive Breakpoints**:
- Mobile: Single column, full-width cards
- Tablet (md): 2-column note grid
- Desktop (lg): 3-column note grid

## Component Library

### Navigation Bar
- Position: Fixed top, full width
- Height: 64px
- Background: Glassmorphism card with backdrop blur-lg
- Content: Left-aligned "DreamNote" title with 🌸 emoji, right-aligned user profile icon and dark mode toggle button
- Border: Subtle bottom border with low opacity

### Authentication Cards (Login/Signup)
- Layout: Centered vertically and horizontally
- Card Style: Glassmorphism with backdrop-blur-xl, border-radius-3xl
- Padding: p-10
- Width: max-w-md
- Shadow: Soft glow effect (box-shadow with color matching gradient)
- Form Elements:
  - Input fields with glowing focus states (subtle colored border on focus)
  - Rounded inputs (border-radius-xl)
  - Padding: p-4 for inputs
  - Submit button: Full width, glassmorphism effect, elevated on hover
  - Link to alternate page (signup/login): Underlined, accent color

### Note Cards (Dashboard)
- Card Background: Glassmorphism effect (backdrop-blur, semi-transparent)
- Border Radius: rounded-2xl
- Padding: p-6
- Shadow: Soft shadow (0 4px 15px rgba(0,0,0,0.1))
- Structure:
  - Top row: Note title (truncated if long) + favorite star icon ⭐
  - Middle: Note preview (first 2-3 lines, faded ellipsis)
  - Bottom: Timestamp + action buttons (Edit 📝, Delete 🗑️, Download 💾)
- Hover State: Slight scale transform (scale-102), shadow intensifies
- Transition: All transitions 300ms ease-in-out

### Note Editor Modal/View
- Full-screen overlay or large centered modal
- Background: Semi-transparent backdrop with blur
- Card: Large glassmorphism card (max-w-4xl)
- Header: Note title input (large, borderless, placeholder style)
- Body: Textarea for content (auto-resize, borderless, minimum height)
- Footer: Auto-save indicator, favorite toggle, download button, close/save button

### Buttons
- Primary: Glassmorphism background, rounded-full or rounded-xl
- Padding: px-6 py-3
- Icons: Emoji icons inline with text (🌸 📝 ⭐ 💾 🗑️)
- Hover: Brightness increase, subtle scale (scale-105)
- Active: Slight scale down (scale-98)
- Transition: 200ms ease

### Search Bar
- Position: Top of notes dashboard
- Width: Full width or max-w-2xl centered
- Style: Glassmorphism input with search icon 🔍
- Padding: p-4
- Border Radius: rounded-full
- Placeholder: "Search your notes..." with soft color

### Dark Mode Toggle
- Style: Icon button (moon 🌙 / sun ☀️)
- Position: Navbar top-right
- Background: Subtle glassmorphism circle
- Size: 40px × 40px
- Transition: Smooth rotation on toggle (360deg)

### Empty State
- Icon: Large 📝 emoji or illustration
- Message: "No notes yet. Start writing your dreams!" 
- CTA: "Create Your First Note" button (prominent, glassmorphism)

## Visual Effects

**Glassmorphism Recipe**:
- Background: rgba with 60-70% opacity (light mode) or 50-60% (dark mode)
- Backdrop Filter: blur(16px) to blur(24px)
- Border: 1px solid rgba(255,255,255,0.2)
- Box Shadow: Soft, colored shadows matching gradient theme

**Transitions**:
- All interactive elements: 300ms ease-in-out
- Theme toggle: 400ms for background gradient transition
- Modal appearance: 250ms with slight scale-up animation

**Animations** (minimal):
- Button hover: Subtle scale and brightness
- Note card hover: Gentle lift with shadow
- Modal open: Fade in + scale from 95% to 100%

## Icons
**Library**: Use emoji icons for visual warmth:
- 🌸 - App branding
- 📝 - Edit/Write
- ⭐ - Favorite
- 💾 - Download
- 🗑️ - Delete
- 🔍 - Search
- 🌙 - Dark mode
- ☀️ - Light mode
- 👤 - User profile

## Accessibility
- All inputs have proper labels (visually styled, not hidden)
- Focus states with visible outlines (colored glow matching theme)
- Sufficient color contrast in both light and dark modes
- Keyboard navigation support for all interactive elements
- Alt text for user profile icon

## Images
**No hero images required** - The aesthetic relies on gradient backgrounds and glassmorphism effects rather than photographic imagery. The design uses emoji icons for visual interest instead of traditional iconography.