# FoodShare Pretoria - POC Static Website

A static Proof-of-Concept (POC) website demonstrating the frontend design and data model for FoodShare Pretoria, a food-waste reduction platform.

## Overview

FoodShare Pretoria connects restaurants, shops, charities, and individuals to reduce food waste in the Pretoria community. The platform allows businesses to list surplus food instead of throwing it away, while community members can discover and reserve food items—either for free or at reduced prices.

## Purpose

This POC demonstrates:
- **Frontend Design**: HTML pages styled with Bootstrap 5 showing the user interface
- **Data Model**: SQLite database schema with seed data representing real-world scenarios
- **User Flows**: Key user journeys including browsing listings, viewing details, creating listings, and tracking impact

**Note**: This is a static prototype. No backend logic or JavaScript functionality is implemented.

## Project Structure

```
BFB/
├── README.md                          # This file
├── db/
│   └── foodshare-schema-seed.sql     # SQLite schema and seed data
└── site/
    ├── index.html                     # Landing page (homepage)
    ├── pages/                         # Application pages
    │   ├── browse-listings.html       # Main listing feed
    │   ├── listing.html               # Individual listing detail page
    │   ├── create-listing.html        # Create new listing form
    │   └── impact.html                # Community impact tracker
    ├── assets/
    │   ├── css/
    │   │   └── styles.css             # Custom styles
    │   └── images/                    # SVG placeholder images
    │       ├── lasagna.svg
    │       ├── bread.svg
    │       ├── veggies.svg
    │       └── hero-banner.svg
    └── content-mapping.md             # HTML-to-Database mapping guide
```

## Pages

### 1. Landing Page (`index.html`)
The homepage provides an introduction to FoodShare Pretoria and includes:
- **Hero Section**: Eye-catching banner with call-to-action buttons
- **Statistics**: Real-time community impact (37.5kg saved, 3 listings, 8 reservations)
- **Introduction**: Explains how the platform serves businesses, charities, and individuals
- **Background**: Highlights the food waste challenge in South Africa
- **How It Works**: Three-step process for listing, finding, and collecting food
- **About Us**: Mission, vision, and values
- **Call to Action**: Links to browse listings, create listings, and view impact

### 2. Browse Listings (`pages/browse-listings.html`)
Shows all available food listings:
- 3 sample listings: Lasagna, Bread (Reserved), and Fresh Vegetables
- Card-based layout with images, titles, descriptions, and metadata
- Visual indicators for free items and reserved status
- Links to individual listing detail pages

### 3. Listing Detail (`pages/listing.html`)
Detailed view of a single listing (Artisan Bread):
- Full item information including category, quantity, price, and location
- Expiry date and pickup window
- Owner/donor information with contact details
- Reserved status badge

### 4. Create Listing (`pages/create-listing.html`)
Form for creating a new food listing:
- All fields from the database schema (title, description, category, quantity, etc.)
- Static form with HTML5 validation attributes
- No backend submission (POC only)

### 5. Impact Tracker (`pages/impact.html`)
Community impact dashboard:
- Total food saved (37.5 kg)
- Active listings count (3)
- Reservation statistics (8 total)
- Breakdown by food category and user role
- Environmental impact metrics (CO₂ and water saved)

## Database

The SQLite schema (`db/foodshare-schema-seed.sql`) includes:

### Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ listings : "lists"
    users ||--o{ reservations : "reserves"
    listings ||--o{ reservations : "has"
    
    users {
        INTEGER id PK
        TEXT name
        TEXT email UK
        TEXT role
        TEXT location
    }
    
    listings {
        INTEGER id PK
        TEXT title
        TEXT description
        TEXT quantity
        REAL price
        INTEGER is_free
        TEXT expiry_date
        TEXT pickup_window
        TEXT address
        TEXT category
        TEXT image_url
        INTEGER listed_by FK
        TEXT created_at
    }
    
    reservations {
        INTEGER id PK
        INTEGER listing_id FK
        INTEGER reserved_by FK
        TEXT reserved_at
        TEXT expires_at
    }
    
    impact_tracker {
        INTEGER id PK
        REAL total_kg_saved
        INTEGER total_listings
        INTEGER total_reservations
    }
```

### Tables
- **users**: Donors and recipients (4 sample users)
- **listings**: Available food items (3 sample listings)
- **reservations**: Booking records (1 sample reservation)
- **impact_tracker**: Aggregated impact statistics

### Seed Data
- **Users**: Bella's Bakery (donor), Green Grocer PTA (donor), FeedPTA Charity (recipient), Jane Smith (individual)
- **Listings**: Lasagna, Artisan Bread (reserved), Fresh Vegetables
- **Reservations**: FeedPTA Charity reserved bread from Bella's Bakery
- **Impact**: 37.5 kg saved, 75 kg CO₂ reduced, 7500 L water conserved

## Technologies

- **HTML5**: Semantic markup with accessibility features
- **CSS3**: Custom styling with CSS variables, flexbox, and grid
- **Bootstrap 5.3.3**: Responsive grid system, components, and utilities
- **Bootstrap Icons 1.11.3**: Icon set for UI elements
- **SQLite**: Database schema and seed data (no live connection)
- **SVG**: Scalable vector graphics for placeholder images

## Features

### Design
- Fully responsive layout (mobile, tablet, desktop)
- Accessible navigation with ARIA attributes
- Consistent color scheme with CSS custom properties
- Professional typography and spacing

### Data Model Mapping
- All HTML content corresponds to database schema fields
- See `site/content-mapping.md` for detailed mapping
- Demonstrates how dynamic data would populate the frontend

### User Experience
- Clear call-to-action buttons
- Visual status indicators (badges, icons)
- Breadcrumb navigation on detail pages
- Impact visualization with statistics

## How to View

1. **Clone or download this repository**

2. **Open the homepage**:
   ```bash
   open site/index.html
   ```
   Or navigate to `site/index.html` in any web browser.

3. **Explore the pages**:
   - Click navigation links to view different pages
   - Browse the listing feed
   - View listing details
   - Explore the create listing form
   - Check out the impact tracker

4. **Review the database** (optional):
   ```bash
   sqlite3 foodshare.db < db/foodshare-schema-seed.sql
   sqlite3 foodshare.db "SELECT * FROM food_listings;"
   ```

## Limitations

This is a **static POC** with the following limitations:
- No backend server or API
- No database connection (schema provided for reference)
- No user authentication or session management
- No form submissions or data persistence
- No real-time updates or dynamic content
- No JavaScript interactivity (forms don't submit, buttons don't perform actions)

## Next Steps for Full Implementation

To turn this POC into a fully functional application:

1. **Backend Development**:
   - Set up a Node.js/Express or Python/Flask server
   - Implement RESTful API endpoints
   - Connect SQLite database with ORM (Sequelize, SQLAlchemy)

2. **User Authentication**:
   - Add user registration and login
   - Implement role-based access control (donor vs recipient)
   - Session management with JWT tokens

3. **Dynamic Functionality**:
   - AJAX/Fetch API for listing creation and browsing
   - Real-time reservation system
   - Search and filter functionality
   - Image upload and storage

4. **Enhanced Features**:
   - Map integration for location-based search
   - Email/SMS notifications for reservations
   - User profiles and ratings
   - Admin dashboard for moderation

5. **Deployment**:
   - Host on cloud platform (AWS, Azure, Heroku)
   - Set up CI/CD pipeline
   - Domain name and SSL certificate
   - Analytics and monitoring

## Contributing

This is a POC project for demonstration purposes. If you'd like to contribute or have suggestions, please reach out!

## License

This project is for educational and demonstration purposes.

---

**FoodShare Pretoria** - Fighting Food Waste, One Meal at a Time 🌱
