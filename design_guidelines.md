# SMARTTOUR PANIAI - Design Guidelines

## Design Approach

**Hybrid Reference System**: Combining Airbnb's tourism-focused visual presentation with Material Design's structured data handling for the admin interface.

**Core Principles**:
- Map-first experience with immersive destination discovery
- Clear visual hierarchy separating natural vs cultural tourism
- Professional admin interface for efficient data management
- Indonesian cultural sensitivity in visual treatment

---

## Typography

**Font Families** (Google Fonts):
- Primary: 'Inter' - Clean, modern sans-serif for UI and body text
- Accent: 'Playfair Display' - Elegant serif for destination names and hero headlines

**Type Scale**:
- Hero Headlines: text-5xl to text-7xl (Playfair Display, font-bold)
- Section Headers: text-3xl to text-4xl (Inter, font-bold)
- Destination Names: text-2xl (Playfair Display, font-semibold)
- Body Text: text-base (Inter, font-normal)
- Captions/Meta: text-sm (Inter, font-medium)

---

## Layout System

**Spacing Units**: Tailwind units of 2, 4, 6, 8, 12, 16, 24 (e.g., p-4, m-8, gap-6)

**Grid Structure**:
- Container: max-w-7xl mx-auto px-4 md:px-8
- Map Container: Full viewport height minus header (h-[calc(100vh-4rem)])
- Destination Cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
- Admin Tables: Full-width with horizontal scroll on mobile

---

## Component Library

### Public-Facing Interface

**Header/Navigation**:
- Fixed top navigation (h-16) with logo, main menu, and search icon
- Items: Home, Wisata Alam, Wisata Budaya, Tentang, Admin Login
- Mobile: Hamburger menu with slide-in drawer

**Hero Section**:
- Full-width hero image (h-[70vh]) showcasing Paniai landscapes
- Overlay with blurred backdrop-blur-sm background for text/CTA
- Centered headline: "Jelajahi Keindahan Alam & Budaya Paniai"
- Search bar with category filter (Alam/Budaya/Semua)
- CTA buttons with backdrop-blur-md bg-white/20 treatment

**Map Interface**:
- Interactive Leaflet map taking 60% viewport width on desktop, full-width on mobile
- Sidebar (40% width) for destination list and filters
- Custom map markers: Different icons for natural (mountain/tree) vs cultural (temple/traditional house) sites
- Cluster markers for grouped destinations
- Popup cards on marker click: Image thumbnail, name, category badge, "Lihat Detail" button

**Destination Cards**:
- Aspect ratio 4:3 image with rounded-xl borders
- Overlay gradient on hover with quick action buttons
- Badge system: Category (Alam/Budaya), Distance indicator
- Card structure: Image → Name → Short description (2 lines) → Rating/Reviews → CTA

**Detail Page**:
- Split layout: Image gallery (60%) + Info panel (40%) on desktop
- Sticky info panel with scrolling gallery
- Gallery: Main image + thumbnail grid (4-6 images)
- Info sections: Name, Category, Description, Facilities (grid icons), Location Map (embedded mini-map), Recommendations (similar destinations)

**Recommendation Section**:
- "Destinasi Serupa" horizontal scrollable cards
- Algorithm badge: "Direkomendasikan berdasarkan kategori dan fasilitas"
- 4-5 cards visible, smooth scroll behavior

**Footer**:
- Three columns: About SmartTour, Quick Links, Contact Info
- Newsletter signup: "Dapatkan update destinasi terbaru"
- Social media icons (Instagram, Facebook, YouTube)
- Government/Tourism board logos for credibility

### Admin Interface

**Admin Dashboard Layout**:
- Side navigation (w-64) with hierarchical menu
- Main content area with breadcrumb navigation
- Dashboard cards: Total Destinations, Published, Draft, Recent Activity

**Data Management Table**:
- Sortable columns: Name, Category, Status, Created Date, Actions
- Inline filters: Search, Category dropdown, Status toggle
- Row actions: Edit (pencil), Delete (trash), Preview (eye)
- Bulk actions: Publish, Unpublish, Delete selected
- Pagination: Bottom-aligned with page numbers

**Add/Edit Form**:
- Two-column layout: Form fields (left 60%) + Preview (right 40%)
- Form sections with clear headings and dividers
- Image upload with drag-drop zone and preview thumbnails
- Map picker for coordinates: Click map to set location
- WYSIWYG editor for descriptions
- Toggle switches for Published/Draft status
- Save buttons: "Simpan Draft" (outline) + "Publikasikan" (solid)

**Status Indicators**:
- Badge system: Published (green), Draft (yellow), Archived (gray)
- Consistent badge styling across all admin views

---

## Icons

**Library**: Heroicons (via CDN)
- Navigation: home, map, photo, user-circle, menu
- Actions: pencil, trash, eye, plus, check, x-mark
- Categories: mountain (alam), building (budaya)
- Features: wifi, parking, restaurant, camera

---

## Images

**Hero Image**: 
- Wide landscape shot of Paniai's natural beauty (lake, mountains, traditional houses)
- Placement: Top of homepage, full-width
- Treatment: Subtle gradient overlay for text readability

**Destination Images**:
- High-quality photos (minimum 1200x800px)
- Showcase: Natural landscapes, cultural sites, traditional activities
- Placement: Card thumbnails, detail page galleries, recommendation sections

**Placeholder Strategy**:
- Use descriptive placeholders: `<!-- IMAGE: Danau Paniai sunset view -->`
- Maintain aspect ratios even with placeholders

---

## Responsive Behavior

**Breakpoints**:
- Mobile: Stack all columns, full-width map, drawer navigation
- Tablet (md:): Two-column grids, side-by-side map/list
- Desktop (lg:): Full multi-column layouts, persistent sidebars

**Map Responsiveness**:
- Mobile: Full-width with bottom sheet for destination list
- Desktop: Split-pane with resizable divider

---

**Key Distinction**: Public interface prioritizes visual immersion and discovery; admin interface emphasizes efficiency and data density. The design bridges Indonesian tourism aesthetics with modern web application functionality.