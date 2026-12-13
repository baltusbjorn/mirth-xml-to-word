# Mirth XML to Word Converter v4.3
Client-side only. No application storage, analytics, cookies or external requests. CSP blocks network connections from scripts. Input is reset on page load, page exit and explicit reset. Browser/OS memory, history, downloaded files and hosting access logs are outside application control. Never commit internal exports. Review output for secrets. Word output not fully tested.

Empty revision history generates document version 1 and an initial history row with the entered author.

Existing revision rows with an empty comment use N.V.T. Blank rows are ignored.

V4.4: page breaks before main sections, TOC after revision history, blank GLIMS sections at end, table rows kept together.

V4.5: Generated Script for transformer steps; exported scripts preferred, simple Mapper and Message Builder reconstructed and labelled; unsupported steps explicitly marked.

V4.6: Descriptive Word Caption above every configuration table, kept with the next paragraph.

V4.8: Table of Contents includes Heading 1 only.

V4.9: Satoshi for Word text and headings; Consolas for code. Satoshi must be installed locally; no fonts are embedded or fetched.
