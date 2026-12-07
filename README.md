This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, install the dependencies using the committed npm lockfile:

```bash
npm ci
```

Then run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Scraping articles

Send a GET request to `/api/scrape` to scrape the configured articles into
`data/scrapedData.json`. URLs already in the file are skipped. A successful
response has status 200 and contains the newly saved articles in `data`.
Responses use `Cache-Control: no-store` so retries reach the scraper instead of
reusing a cached response.
The existing file must contain a JSON array and may include a UTF-8 byte order mark.
When no new articles need saving, the existing file is not rewritten.
Nested paragraphs and list items are extracted once in document order; articles
already saved in the file are not reprocessed. Line breaks and nested block
elements (such as divs, sections, and blockquotes) within paragraphs and list
items separate adjacent text onto new lines. Script and style content is excluded
from extracted text. HTML whitespace within each content line is normalized to
spaces. The first heading (h1 through h6) with nonempty text is used as the
title, ignoring script and style content. Heading line breaks, nested block
boundaries, and HTML whitespace are normalized to spaces.

If any page cannot be fetched or does not contain a title and content, the
response has status 502, with those URLs in `failedUrls`. Successfully scraped
articles are still saved and returned in `data`; retrying skips those articles
and attempts the missing URLs again. File read or write errors return status 500.
Overlapping requests handled by the same server process merge their results;
an article saved by another request is not reported as a failed URL.
Avoid concurrent scrapes across separate processes sharing the same data file.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
