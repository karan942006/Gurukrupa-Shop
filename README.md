# MASTER PROMPT: Build "Gurukrupa Shop" Premium E-Commerce Website

Copy-paste the entire block below into your AI website builder (e.g., Claude Code, Bolt, Lovable, Cursor, v0, Replit AI, or hand it to a developer) to generate the full project in one go.

---

## 🎯 PROMPT START

You are an expert full-stack e-commerce developer and SEO specialist. Build a **complete, premium, production-ready e-commerce website** for the business detailed below. The site must look high-end and trustworthy (not like a basic local shop site), be fully mobile-responsive, extremely fast, and be built with strong on-page and technical SEO from day one so it can rank on top of Google search results for local and product-related searches.

### 1. BUSINESS INFORMATION
- **Business Name:** Gurukrupa Shop
- **Tagline (create 2-3 options):** something premium, festive, and trustworthy — reflecting tradition + celebration + craftsmanship
- **Location:** Kanjivara, Devrukh, Taluka Sangmeshwar, District Ratnagiri, Maharashtra, India
- **Business Type:** Retail e-commerce — Fancy dress, drapery, and festive/cultural costume products
- **Contact Channels:** Phone/WhatsApp, Instagram, Email, Physical store address (for local SEO)

### 2. PRODUCTS / CATALOG STRUCTURE
Create these as top-level categories, each with subcategories, filters, and dedicated landing pages:
1. Fancy Dress Costumes (Kids, Adults, Mythological characters, Freedom fighters, Profession-based, Animal costumes, Cartoon characters)
2. Drapery Items (Curtains, decorative fabric drapes, stage drapery, event drapery)
3. Micron Wool Products (decorative items, craft wool, costume accessories made of micron wool)
4. Fancy Decorative Items (event/stage decoration items)
5. School Event Costumes (Annual day, sports day, cultural day)
6. Cultural Program Dresses (Traditional/folk dance costumes, regional dresses)
7. Festival Accessories (Ganesh Festival, Navratri, Diwali specials, Krishna Janmashtami costumes, etc.)

Each product must support: multiple images (multi-angle), zoom-on-hover, variants (size/color/design/age-group), stock count, price, discount price, description, care instructions, SEO title/meta/alt tags, and related product tagging.

### 3. BRAND & DESIGN DIRECTION
- **Look & Feel:** Premium, festive, vibrant yet elegant — combine warm festival colors (maroon, gold, saffron, royal blue) with a clean modern e-commerce layout (lots of white space, high-quality product photography, soft shadows, rounded cards).
- **Typography:** A modern sans-serif for body text + a slightly decorative/festive display font for headings.
- **Logo:** Suggest a logo concept combining a traditional emblem (diya/peacock feather/drape fold) with modern typography for "Gurukrupa Shop."
- **UI Quality Bar:** Should feel like a professional D2C brand (comparable to premium Indian e-commerce brands), NOT like a generic template store.
- Fully responsive: mobile-first, tablet, and desktop breakpoints.
- Fast loading: optimized/lazy-loaded images, minimal blocking scripts, target Core Web Vitals "Good" scores.

### 4. TECH STACK
- **Frontend:** Flutter (Android, iOS, and Web) with fully responsive design
- **Backend:** Firebase (Cloud Functions for business logic)
- **Database:** Firestore
- **Authentication:** Firebase Phone/OTP Authentication
- **Storage:** Firebase Storage (product images/videos)
- **Payments:** Razorpay (UPI, cards, netbanking, wallets) + Cash on Delivery (COD)
- **Notifications:** Firebase Cloud Messaging (push) + WhatsApp Business API (automated order messages)
- **Hosting:** Firebase Hosting (Web) + Play Store/App Store builds
- **Analytics/SEO tools:** Google Analytics 4, Google Search Console, Google Business Profile integration

### 5. CUSTOMER-FACING FEATURES
**Account & Access**
- Mobile number + OTP login/signup
- Editable user profile (name, addresses, saved cards/UPI, order history)

**Browsing & Discovery**
- Global product search with autocomplete
- Category filters, price range filter, size/color/design filters
- Sort by: price, popularity, newest, rating
- "Recently Viewed" and "Trending Products" sections
- AI-powered natural language search (e.g., "red fancy dress for 8 year old girl")
- AI Shopping Assistant (chat-based) for recommendations (e.g., "suggest costume for school annual day", "best dress under ₹500")

**Product Page**
- Multiple images from different angles + zoomable image viewer
- Product video gallery (where available)
- Size guide chart
- Product variants selector (size/color/design)
- Real-time stock indicator with "Only X Left" urgency labels and "Out of Stock" labels
- Reviews & star ratings (with photo reviews if possible)
- "Frequently Bought Together" and "Related Products" sections
- Pincode availability checker before ordering

**Cart & Checkout**
- Add to Cart / Buy Now / Wishlist
- Free delivery above ₹1000; automatic shipping charge calculation below threshold
- Coupon code field (festival offers, referral, discount codes)
- Payment: Razorpay (online) or COD
- Order cancellation allowed only before shipment

**Order Management (Customer Side)**
- Order tracking with full status pipeline: Order Placed → Order Confirmed → Packed → Shipped → Out for Delivery → Delivered → Return Requested → Returned
- View/Download/Print invoice
- 7-day easy return policy with in-app return request flow
- WhatsApp order status updates (automated)

**Trust, Support & Retention**
- Wishlist, Loyalty Points (₹100 spent = 1 point), Referral Program ("invite a friend, get ₹50 coupon")
- Festival-specific discount campaigns (Ganesh Festival, Navratri, Diwali, Annual Day season)
- Flash sale section with countdown timer
- Static pages: Privacy Policy, Terms & Conditions, Contact Us, FAQ, Shipping & Returns Policy
- WhatsApp support button (floating/sticky) and Instagram profile link
- Google Reviews integration/display

### 6. ADMIN PANEL FEATURES
**Dashboard:** Total sales, orders today, revenue, pending orders, low-stock alerts, top-selling products (with charts/graphs)

**Product Management:** Add/Edit/Delete product, bulk upload via Excel/CSV, manage categories, manage inventory levels

**Order Management:** View all orders, update order status, generate/download invoices, manage returns and refunds

**Customer Management:** Customer list, individual order history, basic customer analytics (lifetime value, order frequency)

**Coupon/Offer Management:** Create discount codes, festival offer campaigns, referral coupon tracking

**Smart Inventory Logic (must be implemented exactly):**
- Stock reservation is first-come-first-served at the point of checkout initiation.
- Example: Stock = 5. Customer A checks out 4 units → reserved instantly, remaining = 1. Customer B then tries to order 3 units → system detects only 1 unit available and shows an "Out of Stock / Insufficient Quantity" notification before payment is completed, preventing overselling.
- Reserved stock should auto-release back to available inventory if payment is not completed within a set time window (e.g., 10–15 minutes).

### 7. WHATSAPP AUTOMATION (Trigger-based messages)
Configure automated WhatsApp Business API messages for these events (use exact tone: warm, thankful, professional):
- **Order Placed:** "Thank you for shopping with Gurukrupa Shop. Your order has been placed successfully."
- **Order Shipped:** "Your order has been shipped and will arrive within 7 days."
- **Delivered:** "Your order has been delivered. Thank you for shopping with us."
- **Return Approved:** "Your return request has been approved."

### 8. SEO STRATEGY (CRITICAL — must be built in, not added later)
**Primary local keyword targets (use naturally in titles, meta descriptions, headers, and content — do NOT keyword-stuff):**
- Fancy Dress Shop Devrukh
- Fancy Dress Shop Ratnagiri
- Drapery Shop Ratnagiri
- Costume Rental Devrukh
- Fancy Items Shop Sangmeshwar
- Micron Wool Products Ratnagiri
- School Event Costumes Maharashtra

**On-page SEO:**
- Unique, keyword-optimized title tags & meta descriptions for every page and product
- Proper heading hierarchy (single H1 per page, structured H2/H3)
- Descriptive, keyword-rich image alt text for all product photos
- SEO-friendly URL slugs (e.g., /fancy-dress-costumes/krishna-costume-kids)
- Internal linking between related products/categories/blog content
- Location-specific landing pages (e.g., "Fancy Dress Shop in Devrukh, Ratnagiri")
- Blog/content section for topics like "Best Fancy Dress Ideas for School Annual Day," "Ganesh Festival Costume Guide," etc., to build topical authority

**Technical SEO:**
- XML sitemap (auto-generated, submitted to Search Console)
- robots.txt properly configured
- Schema markup: Product schema, LocalBusiness schema, Review/AggregateRating schema, BreadcrumbList schema, Organization schema
- Fast page load speed (image compression, lazy loading, CDN via Firebase Hosting, minified assets)
- Fully mobile-friendly (mobile-first indexing ready)
- HTTPS/SSL enabled
- Canonical tags to avoid duplicate content issues

**Off-page/Local SEO Setup:**
- Google Business Profile setup and optimization (categories, photos, service area, posts)
- Google Search Console verification and sitemap submission
- Google Analytics 4 integration for traffic and conversion tracking
- Encourage and display Google Reviews on-site

### 9. HOMEPAGE STRUCTURE (in this order)
1. Hero Banner (rotating, festival/seasonal promotions, strong CTA)
2. Featured Categories (visual grid)
3. Best Sellers
4. New Arrivals
5. Festival Collection (seasonal highlight, e.g., current festival)
6. Why Choose Us (trust badges: quality, fast delivery, easy returns, COD available, etc.)
7. Customer Reviews / Testimonials
8. FAQ section
9. Contact Section (map embed with location, WhatsApp button, Instagram link, contact form)

### 10. ADDITIONAL PREMIUM FEATURES TO INCLUDE
- Push notifications (order updates, flash sales, new arrivals)
- Sales analytics dashboard for admin
- Bulk product upload via Excel
- Product video gallery
- Loyalty points system
- Referral program
- Recently viewed products
- Limited stock urgency alerts

### 11. DELIVERABLES EXPECTED
1. Fully functional customer-facing app/website (Flutter Web + mobile-ready)
2. Fully functional admin panel
3. Firebase backend fully configured (Auth, Firestore schema, Storage rules, Cloud Functions for inventory logic, notifications, and WhatsApp webhook triggers)
4. Razorpay payment integration (test + production keys support)
5. SEO setup: sitemap.xml, robots.txt, schema markup implemented across all pages, GA4 + Search Console integration hooks
6. Sample seed data for at least 20 products across all 7 categories, with placeholder premium-style images
7. Documentation: setup guide, environment variable list, deployment steps, and how to update the WhatsApp API and Razorpay keys

### 12. TONE FOR ALL WRITTEN CONTENT ON SITE
Professional, warm, trustworthy, and culturally rooted — reflecting a business that understands festivals, school events, and cultural programs while presenting itself as a modern, reliable, premium online store.

## 🎯 PROMPT END

---

### How to use this
- Paste the whole block above (from "PROMPT START" to "PROMPT END") into your AI coding tool of choice as a single message.
- If the tool has file/token limits, split it in this order: (1) Business info + Design + Tech stack, (2) Customer features, (3) Admin panel + WhatsApp automation, (4) SEO section, (5) Homepage structure + deliverables — and tell the tool to treat them as one continuous project.
- Keep this document saved — you'll reuse the SEO keyword list and schema requirements again when adding new product categories later.
