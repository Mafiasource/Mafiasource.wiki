Updates from our end should be easy to implement on an existing environment:
1. Pull our latest commits, replace install crucial files with your environment files. (View our shipped /install/README to locate changed files during install)
2. When /install/config/clean-database.sql changes, review the commit diff and manually apply only the relevant schema or data changes to your existing database. Do not re-import the complete file into an existing installation. Always create a database backup before applying updates.
3. If /web/public/css/* chages you might want to copy those as well replacing our static.mafiasource.nl with your static subdomain.
4. DEVELOPMENT mode off / false and did any .twig file(s) change? Clean your /app/cache/TwigCompilation/ to update these view(s) changes.
5. Make sure you don't have a public_html/install/ directory available on a production environment.

gitignore install/ could help here as well for the proficient (production) migrator.