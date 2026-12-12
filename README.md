# Case Document Index

A public GitHub Pages page linking to case-related PDF documents hosted at `docs.ramachandran.xyz`. The PDFs are not copied into this repository.

## Temporarily opting out of search indexing

The page sends a `noindex,nofollow` meta directive. `robots.txt` allows crawlers to fetch the page so they can see that directive. The sitemap was removed while indexing is paused.

This controls the GitHub Pages index only. The PDF files are served from a separate host; to prevent those URLs from being indexed, configure that host to send `X-Robots-Tag: noindex` for the PDFs. Previously indexed URLs may take time to disappear and may require removal requests in search-engine webmaster tools.
