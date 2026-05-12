# Google Dorking Cheatsheet

This repository contains a concise Google Dorking cheatsheet and examples to help security researchers, site owners, and auditors discover publicly exposed information using search operators.

Files
- [GoogleDorking.md](GoogleDorking.md): The main cheatsheet with search filters, examples, operators, and protective recommendations.

Quick usage
- Read the cheatsheet in [GoogleDorking.md](GoogleDorking.md) and use the example queries responsibly.
- Regularly run manual or automated audits against your own domains to find exposed files.

Responsible use
- Only run dorking queries against domains you own or have explicit permission to test.
- Do not use the techniques here for unlawful access or data theft.

How to protect your site (high level)
- Implement proper `robots.txt` rules, but do not rely solely on robots to protect sensitive content.
- Remove or restrict access to backups, config files, and credentials.
- Disable directory listing on your webserver.
- Monitor indexed content with Google Search Console and perform regular audits.

If you'd like, I can add a basic script to automate periodic dork audits or generate a checklist for remediation.

## Additional Google Dorking Guidance

- **Overview:** Google Dorking (advanced search operators) helps discover information that is publicly indexed but may be unintentionally exposed. Use these techniques only on domains you own or have permission to test.

- **Useful operators (additional / advanced):**
	- `AROUND(n)`: proximity operator to find terms within n words of each other (e.g., `password AROUND(5) admin`).
	- `cache:`: view Google's cached copy of a page (e.g., `cache:example.com/path`).
	- `info:`: gets information about a URL as indexed by Google (e.g., `info:example.com`).
	- `inanchor:` / `allinanchor:`: search for pages with anchor text containing the term.
	- `before:YYYY-MM-DD` and `after:YYYY-MM-DD`: date-constrained searches.
	- Grouping `()` and boolean operators `OR` / `-` (exclude) for complex queries.

- **File & format filters:**
	- `filetype:` (preferred) — use with types such as `pdf`, `sql`, `env`, `log`, `bak` to find exposed files.
	- Consider `ext:` in some tools/search engines, but prefer `filetype:` for Google.

- **Missing/commonly-overlooked filters to try:**
	- Look for backups and config files: `filetype:bak | filetype:old | filetype:backup` and `inurl:backup`.
	- Search for exposed credentials: `filetype:env | filetype:ini | filetype:properties intext:password`.
	- Database dumps & SQL: `filetype:sql "INSERT INTO"` (already in the cheatsheet; keep as a recommended example).
	- Exposed admin interfaces: `inurl:admin login` or `inurl:/admin/login` combined with `site:`.

- **Safety & mitigation tips (quick):**
	- Use Google Search Console to find and remove sensitive URLs from the index.
	- Restrict access to directories, add authentication, and remove unnecessary backup files.
	- Consider automating periodic checks (script or scheduled scan) to catch regressions.

For the full list of operators and example queries, see `GoogleDorking.md`. If you want, I can merge selected examples from `GoogleDorking.md` into this README or add a small audit script and a sample `requirements.txt` / `README` usage snippet.
