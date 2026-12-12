<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Use the shared ebook-availability predicate for public catalog, cart and checkout guards; keep raw catalog fetching unfiltered so admin can price hidden ebooks.
- Classify digital checkout from catalog products and delivery from order snapshots plus linked product categories using the shared ebook predicate, so admin-generated slugs do not change fulfillment.

- Guest checkout uses server-validated catalog prices and a hashed random per-order capability; orders remain private under existing RLS, while signed-in ownership comes only from verified bearer identity.

- Ebook PDFs live in the private `ebooks` bucket listed by `ebook_files`; buyers only get short-lived signed URLs from server functions, authorized by an HMAC order link token (DOWNLOAD_LINK_SECRET), guest capability or bearer owner.

- Admin mobile lists reuse desktop table rows with labelled stacked cells and scoped touch styles; this preserves existing actions and data without duplicate mobile business logic.
