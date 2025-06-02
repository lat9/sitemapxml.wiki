To uninstall `Sitemap XML` from your site, first remove all the files that you copied to the site from the plugin's zip-file distribution.

Once those files are removed, copy the following SQL statements, paste into your Zen Cart admin's _**Tools :: Install SQL Patches**_ and run those queries.  That removes all previously-configured settings from your site's database.
```
DELETE FROM configuration WHERE configuration_key LIKE '%SITEMAPXML%';
DELETE FROM configuration_group WHERE configuration_group_title IN ('SitemapXML', 'Sitemap XML');
DELETE FROM admin_pages WHERE page_key IN ('sitemapxml', 'sitemapxmlConfig');
```