v4.0.0 of _Sitemap XML_ uses a different method to perform its installation and database upgrade and 'converts' its language files into zc158+ format; there are **many** files previously distributed that are no longer used.  The majority of these can be safely removed from your site during your upgrade.  In the table below, the /`admin` directory refers to your site's _secret_ admin directory.

| File/Directory Name | Description |
| ----- | ----- |
| /`admin`/includes/classes/ext_modules.php | Some other plugins also use this installation-helper class. If your site's `/admin/includes/installers` directory contains **only** the `sitemapxml` sub-directory, this class-file can be safely removed; otherwise, it's best to keep it! |
| /`admin`/includes/functions/extra_functions/zen_cfg_read_only.php | The function provided by this file is included in the zc158+ **core**; the file can be safely removed. |
| /`admin`/includes/installers/sitemapxml/\*.\* | No longer used, the entire sub-directory can be safely removed. |
| /`admin`/includes/languages/english/extra_definitions/sitemapxml.php | Renamed to `lang.sitemapxml.php`, using zc158+ formatting. |
| /`admin`/includes/languages/english/sitemapxml.php | Renamed to `lang.sitemapxml.php`, using zc158+ formatting. |
| /`admin`/includes/languages/russian/extra_definitions/sitemapxml.php | Renamed to `lang.sitemapxml.php`, using zc158+ formatting. |
| /`admin`/includes/languages/russian/sitemapxml.php | Renamed to `lang.sitemapxml.php`, using zc158+ formatting. |
| /includes/languages/english/sitemapxml.php | Renamed to `lang.sitemapxml.php`, using zc158+ formatting. |
| /includes/languages/russian/sitemapxml.php | Renamed to `lang.sitemapxml.php`, using zc158+ formatting. |