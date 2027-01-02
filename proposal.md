# Dot Bookstore: Website Overhaul Proposal

**Author:** Jomana Essmat · Group 1 · 2 January 2027

## 1. Today’s site

The [live homepage](https://jomanaessmat.github.io/dot-bookstore-page/) lists three staff picks with summaries and manually updated stock labels. Readers who find *The Map of Quiet Streets* out of stock cannot request an alert. The mobile audit also found uncompressed HTML, five long tasks and a missing browser icon.

## 2. Lighthouse audit

Chrome Incognito, Mobile · Lighthouse 13.6.0 · 2 January 2027, Cairo

| Category | Score / 100 | Finding and location | Recommended action |
| --- | ---: | --- | --- |
| Performance | 98 | The homepage HTML lacked compression (about 5 KiB potential savings). Five long tasks contributed to 170 ms of total blocking time. The longest, 193 ms, was attributed to the homepage. | Verify compression on the deployed response and use a host or CDN with Brotli if needed. Profile the 193 ms task in DevTools before optimizing rendering. |
| Accessibility | 100 | Text contrast passed on the homepage. | Preserve contrast and test the new search and alert controls by keyboard. |
| Best Practices | 96 | The browser requested `/favicon.ico` and received HTTP 404. | Add an icon under `images/` and link it from `index.html` using `href="./images/favicon.ico"`. |
| SEO | 100 | The title and meta description in `index.html` passed. | Give every new book page a unique title and description. |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Maintain a median Mobile Performance score of at least 95 across three runs after adding search.
- Reduce median total blocking time to 150 ms or less across those runs.
- Eliminate the favicon error and reach 100 in Best Practices.
**Verification method**

After deployment, we will run Lighthouse three times
in Chrome Incognito using Mobile mode and identical
settings. We will calculate the median Performance
score and Total Blocking Time, compare them with
our targets, and document the results.
## 4. Proposed site

Keep About static because it changes rarely. Use a full-stack catalogue to search live inventory by title or author. Show “Notify me” on unavailable books so readers can subscribe to a specific title.

## 5. Tools

Serve HTML, responsive CSS and JavaScript on GitHub Pages. Run a separate Node.js and Express API with PostgreSQL for books, stock and subscriptions.

## 6. Plan

1. Ship accessible mobile pages, fix the icon and retest loading.
2. Import inventory and release search and book details.
3. Add signup, restock emails and unsubscribe, then test the entire alert cycle.

## 7. How we work

Branch from an updated `main`. A teammate reviews the pull request and requests a specific change. The author pushes a fix to the same branch. The repository owner merges after review and checks.

## 8. Risks

- **Stale stock.** Recheck availability before emailing readers.
- **Exposed emails.** Use HTTPS POST, restrict staff access and keep addresses out of logs.

## Part A answers

### 1. Which site type fits each feature?

Static HTML and CSS suit About because everyone reads the same information. A full-stack catalogue lets staff update inventory once and shoppers search current records. The alert form can appear on a static page, but an API must validate each email and save it with a book ID. A server can then notify active subscribers when stock returns.

### 2. Which three problems matter most on the old site?

Plain HTTP puts visitors’ contact details at risk, so I would enforce HTTPS before accepting submissions. Mobile readers face a 7.8-second Largest Contentful Paint, so I would resize the 2.4 MB hero photo, serve responsive WebP images and retest. Light grey text makes reading difficult for people with low vision, while missing cover descriptions leave screen reader users without context. I would darken the text and add meaningful alt text to informative covers.

### 3. What should the team build first, second and third?

First, build secure, accessible mobile layouts that all pages can reuse. Second, connect search to inventory because alerts depend on accurate stock and stable book IDs. Third, test the complete alert flow so readers receive the right notification and can opt out. Each developer uses a separate Git branch and a reviewed GitHub pull request to resolve conflicts before merging into `main`.
