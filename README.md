# Discord server discovery blocklist

This supplemental Adblock Plus list targets public Discord server directories and discovery pages. Each rule uses the full-page `$document` modifier. The rules for multi-purpose sites are limited to their server directory routes.

## Subscribe in Cromite

Open `discord-discovery.txt` on GitHub and copy its **Raw** HTTPS address. In Cromite, open **Settings → Adblock → Custom subscriptions**, add that address, and refresh subscriptions.

## Add or update a rule

1. Open `discord-discovery.txt` on GitHub from your PC and choose **Edit this file**.
2. Add one line such as `||example.com^$document`. To limit the rule to a directory path, use a line such as `||example.com/servers^$document`.
3. Commit the change to `main`. Cromite can refresh the same subscription URL.

Keep the subscription header on the first line. The list applies to webpages opened in a browser with this subscription enabled.
