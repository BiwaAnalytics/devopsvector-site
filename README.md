# www.devopsvector.com

The website of DevOps Vector LLC, with the pages of Little Pig and its support and privacy pages. GitHub Pages publishes
whatever is on `main`.

- Plain HTML and one `style.css`. Nothing has to be built.
- `CNAME` holds the address of the website. Don't delete it.
- `home.html`, `projects.html`, `services.html` and `contact.html` only lead visitors from the old website to the new one.
- The privacy page says the same as `AppStore/privacy.md` of the game. When one changes, change the other too.
- Cloudflare Web Analytics counts the visits. Its script stands before `</body>` on every page, so a new page needs it too. The
  four pages that only lead on don't have it, or a visitor would be counted twice.
- `sitemap.xml` lists the pages for search engines, and `robots.txt` leads there. A new page has to be added to the list.
- The pictures are WebP. `meadow-wide.jpg` stays for link previews, because not every one of them reads WebP.
- The fonts are Archivo and Fredoka, under the SIL Open Font License. The licenses are beside them in `fonts`.
- `little-pig/press` holds a video and the screenshots as a PDF, for people who are sent the links. No page leads there.
