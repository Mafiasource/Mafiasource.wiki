Updates from our end should be easy to implement:
1. Pull our latest commits, git ignoring install crucial files. (View our shipped /install/README to locate changes files during install)
2. If in any given commit /install/config/clean-database.sql changes, you'll copy those changes over to database.
3. If /web/public/css/* chages you might want to copy those as well replacing our static.mafiasource.nl with your static subdomain.
