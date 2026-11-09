**English** · [Bahasa Indonesia](Many-sites-and-entries-(ID))


### One entry on several sites

In the entry form, turn on **Only on this site**, then type another site in **Add a site** and press Enter.

| Type | Shows up on |
|---|---|
| `localhost` | localhost, on any port |
| `localhost:8080` | port 8080 only |
| `*.staging.acme.test` | staging.acme.test and every subdomain of it |

- You can paste a full URL. Tuckfill keeps just the site; http and https count as one.
- Wildcards that are too wide, like `*.com` or `*.co.id`, are refused.
- For a wildcard, click **Allow** to turn the in-field button on for all its subdomains at once, instead of one by one.
- With the switch on, you need at least one site to save. Turn the switch off to show the entry everywhere.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/add-sites.jpg" width="300" alt="Entry form with the sites localhost, localhost:8080 and *.staging.acme.test, and the Allow offer">

### When you have many entries

With more than 15 entries, the popup lists only **This site** and **Recent**. The rest is behind **N more in N groups**: click it, then pick a group.

**Search** covers every entry, including group and site names. Entries for this site come first, then the best match. Initials work too: `tpcm` finds "Test Payment Corp Maker". Use ↑/↓ and Enter; Esc clears the search. Secret values are never searched.

| <img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/list-long.jpg" width="280" alt="Popup with This site entries and a 14 more in 5 groups row"> | <img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/list-groups.jpg" width="280" alt="Group list in the popup with Manage all entries"> |
|---|---|

### The All entries page

From the group list, click **Manage all entries** (or Settings → Sites → **Manage sites**). There you can:

- see every entry by group, Recent, or the ones that show up everywhere (**Everywhere**);
- tick several entries, then **Move to group**, **Set sites** or **Delete** them at once;
- see every site Tuckfill is on, grouped by domain, and turn sites off (**Sites**).

> [!IMPORTANT]
> This page shows your whole vault, so it **asks for your PIN, Touch ID or passphrase every time it opens**, even when the popup is unlocked. It locks again when Tuckfill locks.

<img src="https://raw.githubusercontent.com/rmaw22/tuckfill-docs/main/images/manage.jpg" width="720" alt="All entries page: group sidebar, entry table, two entries ticked">
