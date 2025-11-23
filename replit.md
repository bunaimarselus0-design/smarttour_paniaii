# SmartTour Paniai - WebGIS Wisata Alam & Budaya

## Overview

SmartTour Paniai adalah aplikasi WebGIS (Geographic Information System) untuk rekomendasi wisata alam dan budaya di Paniai, Papua. Aplikasi ini menggunakan metode content-based filtering untuk memberikan rekomendasi destinasi wisata yang dipersonalisasi berdasarkan kategori dan fasilitas.

**Status**: MVP Development - Task 1 Complete (Schema & Frontend)

## Fitur Utama

### Public Interface
- **Hero Section**: Landing page dengan search bar dan kategori filter
- **Peta Interaktif**: WebGIS menggunakan Leaflet dengan custom markers untuk wisata alam dan budaya
- **Destination Cards**: Grid view destinasi wisata dengan gambar, kategori, dan fasilitas
- **Detail Page**: Halaman detail lengkap dengan galeri foto, deskripsi, fasilitas, dan mini map
- **Sistem Rekomendasi**: Content-based filtering berdasarkan kategori dan fasilitas
- **Filter & Pencarian**: Filter berdasarkan kategori (Alam/Budaya) dan pencarian teks
- **Dual View Mode**: Grid view dan Map view untuk eksplorasi destinasi

### Admin Panel
- **Dashboard**: Statistik total destinasi, published, draft, alam, dan budaya
- **Data Management**: CRUD lengkap untuk destinasi wisata
- **Map Picker**: Interactive map untuk set lokasi destinasi dengan click
- **Status Publikasi**: Draft/Published status untuk kontrol konten
- **Filter Management**: Filter by kategori dan status

## Tech Stack

### Frontend
- **React 18** dengan TypeScript
- **Wouter** untuk routing
- **TanStack Query (React Query)** untuk data fetching dan caching
- **Leaflet** untuk peta interaktif (WebGIS)
- **Shadcn UI** untuk komponen UI modern
- **Tailwind CSS** untuk styling
- **React Hook Form** dengan Zod validation

### Backend
- **Express.js** untuk REST API
- **In-memory storage** (MemStorage) untuk data persistence
- **Drizzle ORM** untuk schema definition dan typing

### Design System
- **Fonts**: Inter (primary), Playfair Display (accent untuk destination names)
- **Colors**: 
  - Primary: Ocean blue (#1282A2) untuk branding
  - Nature: Green (#10b981) untuk wisata alam
  - Culture: Orange (#f97316) untuk wisata budaya
- **Layout**: Responsive dengan breakpoints mobile-first

## Project Structure

```
client/
├── src/
│   ├── components/
│   │   ├── admin/
│   │   │   └── AppSidebar.tsx          # Admin sidebar navigation
│   │   ├── ui/                          # Shadcn UI components
│   │   ├── DestinationCard.tsx          # Card component untuk destinasi
│   │   ├── Footer.tsx                   # Footer dengan kontak info
│   │   ├── Hero.tsx                     # Hero section dengan search
│   │   ├── LeafletMap.tsx               # Leaflet map wrapper component
│   │   ├── Navigation.tsx               # Header navigation
│   │   └── RecommendationSection.tsx    # Content-based recommendations
│   ├── pages/
│   │   ├── admin/
│   │   │   ├── AdminDashboard.tsx       # Admin dashboard dengan stats
│   │   │   ├── AdminLayout.tsx          # Layout wrapper untuk admin
│   │   │   ├── DestinationForm.tsx      # Add/Edit form dengan map picker
│   │   │   └── DestinationsManagement.tsx # Table management CRUD
│   │   ├── DestinationDetail.tsx        # Detail page dengan recommendations
│   │   ├── Home.tsx                     # Homepage dengan hero & destinations
│   │   ├── WisataAlam.tsx               # Wisata Alam category page
│   │   ├── WisataBudaya.tsx             # Wisata Budaya category page
│   │   └── not-found.tsx                # 404 page
│   ├── App.tsx                          # Main app dengan routing
│   └── index.css                        # Global styles & design tokens
server/
├── routes.ts                            # API routes (to be implemented)
└── storage.ts                           # Storage interface & MemStorage
shared/
└── schema.ts                            # Shared types & Zod schemas
```

## Data Model

### Destination Schema
```typescript
{
  id: string (UUID)
  name: string
  category: "alam" | "budaya"
  description: string
  shortDescription: string
  latitude: decimal
  longitude: decimal
  imageUrl: string
  additionalImages: string[]
  facilities: string[]
  status: "draft" | "published"
}
```

## API Endpoints (To Be Implemented)

- `GET /api/destinations` - Get all destinations (admin)
- `GET /api/destinations/published` - Get published destinations (public)
- `GET /api/destinations/:id` - Get destination by ID
- `GET /api/destinations/recommendations/:id` - Get recommendations for destination
- `POST /api/destinations` - Create new destination
- `PUT /api/destinations/:id` - Update destination
- `DELETE /api/destinations/:id` - Delete destination

## Content-Based Filtering Algorithm

Rekomendasi didasarkan pada:
1. **Kategori Match**: Destinasi dengan kategori yang sama (alam/budaya)
2. **Facility Similarity**: Overlap fasilitas yang tersedia
3. **Score Calculation**: Weighted scoring berdasarkan kategori (60%) dan facilities (40%)

## Recent Changes

**2025-11-23**: Task 1 - Schema & Frontend Complete
- ✅ Defined complete destination schema dengan Zod validation
- ✅ Configured design tokens (Inter & Playfair Display fonts, color scheme)
- ✅ Built all public interface components (Hero, Navigation, Footer, DestinationCard, LeafletMap)
- ✅ Created all public pages (Home, DestinationDetail, WisataAlam, WisataBudaya)
- ✅ Built complete admin interface (Dashboard, DestinationsManagement, DestinationForm)
- ✅ Implemented interactive map with Leaflet and custom markers
- ✅ Added dual view mode (Grid/Map) untuk eksplorasi destinasi
- ✅ Created admin layout dengan Shadcn sidebar
- ✅ Setup all routing dengan wouter

## Next Steps

**Task 2**: Backend Implementation
- Implement API routes untuk CRUD operations
- Setup MemStorage dengan sample data
- Implement content-based filtering algorithm
- Add data validation dengan Zod

**Task 3**: Integration & Testing
- Connect frontend ke backend APIs
- Add loading states dan error handling
- Test semua user journeys
- Get architect feedback
- Final polish & UX improvements

## Development Notes

- Leaflet CSS loaded via CDN di index.html
- Custom marker icons dengan divIcon untuk category differentiation
- Map picker di admin form: klik peta untuk set coordinates
- Responsive design: mobile-first approach
- Indonesian language untuk semua UI text
- SEO optimized dengan meta tags
