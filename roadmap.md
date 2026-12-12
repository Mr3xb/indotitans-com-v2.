# Roadmap

- [x] Verify lovable-tagger and componentTagger are absent from package.json and vite.config.ts; replace the root README with a simple project description.

- [x] Fix category-only ebooks across cart, checkout, downloads, confirmation emails and admin ebook orders; 13 regression tests pass and guest checkout verified with a real ebook temporarily given a nonprefixed slug, then restored. No live payment or publication.

- [x] Remove Explore the Academy and all Academy links, retaining Learned on the mat and the footer; verified 15 pages at 360/390/414/1280 px with no Academy links, overflow or gap between content and footer. Not published.

- [x] Adapt admin navigation, product/PDF editing and order lists/details for small screens; verified with an admin session at 360/390 px, plus tablet/desktop checks. Ebook-order list currently empty; paid link copying not exercised.
- [x] Increase mobile ADD TO BAG buttons to 44 px and verify adding a product; desktop stays at 32 px.

- [x] Remove home narrative and restrict home collections to the four requested categories.
- [x] Remove public search and wishlist surfaces.
- [x] Enable secure guest checkout and verify the mobile purchase flow up to the live Stripe form without a charge; signed-in ownership also verified.
- [x] Show two products per row in the mobile shop.

- [x] Hide zero-price ebooks publicly and block their checkout, keeping admin editing available.
- [x] Replace only the two Partners visuals with the latest 1.png and 2.png uploads.
- [x] Identify the uncategorized product without modifying it: THEO (movement-tee).

- [x] Contact page is a mailto link until the email domain is verified.
- [x] Seller details in legal pages were confirmed by the user and published.
- [ ] Complete purchase/email E2E after Stripe live setup and email-domain verification are finished.
- [x] Replace Partners SVG diagrams with optimized uploaded tee and shorts mockups.
- [x] Align sponsor tier copy and repair the Partners contact CTA.
- [x] Replace the footer newsletter with the Instagram “DM TITANS” free-guide CTA.
- [x] Checkout: wallets (Apple/Google Pay), phone country prefix, standard shipping only.
- [x] Banner "Free shipping from 150€".
- [x] Admin: ebooks editable, category renames propagate, list orphan categories/collections.
- [x] About pillars + Partners copy.
- [x] Partners new visuals.
- [x] Remove home DM TITANS block; contact form -> mailto.
- [x] Answer webhook events + order email questions.
- [x] Ebooks: 6 products, private PDFs, free download, paid downloads page + email link, admin file management.
