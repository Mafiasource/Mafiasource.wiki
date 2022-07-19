Updates from our end should be easy to implement on an existing environment:
1. Pull our latest commits, git ignoring install crucial files. (View our shipped /install/README to locate changed files during install)
2. If in any given commit /install/config/clean-database.sql changes, you'll copy those changes over to database.
3. If /web/public/css/* chages you might want to copy those as well replacing our static.mafiasource.nl with your static subdomain.
4. DEVELOPMENT mode off / false and did any .twig file(s) change? Clean your /app/cache/TwigCompilation/ to update these view(s) changes.
5. If you notice missing images after updates, manually download these and add them. (Try to avoid a complete re-download of all images)
6. Make sure you don't have a public_html/install/ directory available on a production environment.

gitignore install/ could help here as well for the proficient (production) migrator.