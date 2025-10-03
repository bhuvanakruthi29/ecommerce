# E-Commerce Platform Design Guidelines

## Design Approach: Reference-Based (Amazon/Flipkart Inspired)

**Justification**: E-commerce platforms are experience-focused with visual-rich content where design differentiation drives conversion. Drawing from Amazon's functional clarity and Flipkart's modern aesthetic while creating a distinctive identity.

**Key Design Principles**:
- Product-first visual hierarchy
- Trust and credibility through social proof
- Frictionless shopping experience
- Clear call-to-actions at every stage

---

## Core Design Elements

### A. Color Palette

**Dark Mode (Primary)**:
- Background: 217 33% 10% (deep slate)
- Surface: 217 25% 15% (elevated surfaces)
- Primary Brand: 210 100% 55% (vibrant blue for CTAs)
- Success/Cart: 142 76% 45% (green for add-to-cart actions)
- Text Primary: 0 0% 95%
- Text Secondary: 0 0% 70%

**Light Mode**:
- Background: 0 0% 98%
- Surface: 0 0% 100%
- Primary Brand: 210 100% 50%
- Success/Cart: 142 71% 45%
- Text Primary: 0 0% 10%
- Text Secondary: 0 0% 40%

**Accent Colors**:
- Warning (Deals/Discounts): 25 95% 53% (orange)
- Rating Stars: 45 93% 47% (gold)

### B. Typography

**Font Families**:
- Primary: 'Inter' (Google Fonts) - UI, product names, body text
- Secondary: 'Poppins' (Google Fonts) - headings, promotional text

**Scale**:
- Hero/Promo: text-4xl to text-6xl, font-bold
- Product Names: text-xl, font-semibold
- Pricing: text-2xl, font-bold
- Body: text-base, font-normal
- Labels: text-sm, font-medium

### C. Layout System

**Tailwind Spacing Primitives**: 2, 4, 6, 8, 12, 16, 20, 24

**Container Strategy**:
- Main wrapper: max-w-7xl mx-auto
- Product grids: grid-cols-2 md:grid-cols-3 lg:grid-cols-4
- Content sections: px-4 md:px-6 lg:px-8

---

## Component Library

### Navigation & Header
- **Top Bar**: Dark background with delivery location, account links, cart icon with item count badge
- **Main Navigation**: Logo, search bar (prominent center position), category mega-menu, cart (always visible)
- **Sticky behavior**: Header remains fixed on scroll
- **Cart Badge**: Circular count indicator with success color background

### Product Display Components

**Product Cards**:
- Card: Soft shadow, rounded-lg, hover:shadow-xl transition
- Image: aspect-square, object-cover with overlay gradient on hover
- Rating: Star icons (1-5) with review count
- Price: Bold with original price strike-through if discounted
- Quick Actions: Add to cart button, wishlist icon (top-right)

**Product Grid Layouts**:
- Homepage: 4-column grid (responsive: 2→3→4)
- Category Pages: 3-column grid with left sidebar filters
- Search Results: 4-column grid with top filters bar

### Shopping Cart System

**Cart Drawer/Page**:
- Slide-in drawer (mobile) or dedicated page (desktop)
- Line Items: Product thumbnail, name, variant, quantity stepper, remove button
- Price Summary: Subtotal, shipping estimate, tax, total (sticky bottom on mobile)
- Empty State: Illustration with "Continue Shopping" CTA

**Quantity Controls**:
- Outlined buttons with minus/plus icons
- Center number display with text-lg
- Real-time price updates

### Checkout Flow

**Multi-Step Process**:
1. **Address**: Saved addresses grid, add new address form
2. **Payment**: Payment method cards (credit/debit/UPI), Stripe integration UI
3. **Review**: Order summary with edit options

**Progress Indicator**: Step numbers with connecting lines, active state highlighted

### Forms & Inputs

**Input Fields**:
- Border: 2px solid with focus:ring effect
- Height: h-12 for consistency
- Icons: Leading icons for context (search, email, phone)
- Validation: Inline error messages in warning color

**Buttons**:
- Primary CTA: bg-primary with white text, px-8 py-3, rounded-lg
- Secondary: outline variant with blurred background on images
- Add to Cart: Success color, font-semibold, with cart icon

### Trust & Social Proof

**Review Components**:
- Star rating with percentage breakdown bars
- Review cards with user avatar, verified purchase badge
- Helpful votes count

**Security Badges**:
- Payment icons row (Visa, Mastercard, UPI)
- SSL security badge
- Return policy highlight

---

## Page-Specific Guidelines

### Homepage Layout
1. **Hero Carousel**: Full-width image slider with promotional banners (h-96), category overlays
2. **Category Grid**: 6-8 cards with category images and names
3. **Featured Products**: "Best Sellers" section with 4-column grid
4. **Deals Section**: Time-limited offers with countdown timer
5. **Brand Showcase**: Logo grid of popular brands

### Product Detail Page
- **Image Gallery**: Main image (60% width) with thumbnail strip, zoom on hover
- **Product Info** (40% width): Title, rating, price, variant selector (size/color), quantity, add to cart
- **Tabs Section**: Description, Specifications (table), Reviews
- **Recommendations**: "Frequently Bought Together" and "Similar Products" grids

### Category/Search Pages
- **Left Sidebar** (25% width): Collapsible filter groups (price, brand, rating, features)
- **Product Grid** (75% width): With sort dropdown (relevance, price, rating)
- **Active Filters**: Chip display with clear-all option

---

## Images Strategy

**Hero Section**: YES - Large carousel images
- Promotional banners: 1920x600px lifestyle/product shots
- Category highlights with text overlays

**Product Images**:
- Primary: 800x800px minimum, white/neutral background
- Lifestyle: In-use context shots for detail page gallery
- Thumbnails: 100x100px for cart and quick view

**Category Cards**: 400x400px category representative images

**Trust Elements**: Brand logos, payment icons, security badges (SVG preferred)

---

## Interactions & Animations

**Minimal & Purposeful**:
- Card hover: Subtle shadow elevation, scale(1.02) on product cards
- Cart add: Brief success checkmark animation
- Loading states: Skeleton screens for product grids
- Image transitions: Smooth fade between gallery images
- NO page transitions, NO scroll-triggered animations

---

**Design System Reference**: Amazon's functional clarity + Flipkart's modern visual treatment, adapted for contemporary web standards with emphasis on conversion optimization and mobile-first responsiveness.