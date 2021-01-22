This page describes the Search Engine Optimization (SEO) currently in place on the page, and how to modify it.

## Seeing what's been indexed already

Typing "site:https<nolink>://uoft-lgcu.github.io/" into google allows you to search within the site in question. This will let you see a list of pages for the site that have been indexed by google.

As of January 21st, 2021: Main page, Health, COVID-19, Committees, CUPE 3902, Books, and Events have all been indexed.

## robots.txt file

This file is located in the root directory of the website, and suggests which parts of the site search engines should and shouldn't crawl. Some pages you may not want to show up in general search results (e.g. user profiles), and you can use the robots.txt file to discourage the crawler from indexing them.

**Note:** This file should not be considered a way to keep pages private, as malicious actors (such as email scrapers) do not have to obey the commands in the robots.txt file. Putting private pages in robots.txt will only make it easier for malicious actors to find them.

### Structure of the file

A complete robots.txt file minimally consists of two lines, of the form:

User-agent: [user-agent name]\
Disallow: [URL string not to be crawled]

A user-agent (i.e. that search engine's crawler) will only obey the commands directly under its specific user-agent call out. In this way, different search engines can be given separate instructions.

To instruct all user-agents that are not more specifically identified, put "*" as the user-agent name. To allow a webcrawler to access all the content of the site, leave the disallow field blank. To forbid a webcrawler from accessing all the content of the site, put "/" as the URL string not to be crawled.

**Note:** Be careful, as a command to the user-agent "*" to disallow "/" will forbid all webcrawlers from accessing the site. Not generally recommended.

You can disallow a specific page, or an entire subfolder. You can give an individual user-agent multiple following disallow commands.

Finally, the robots.txt file can tell the webcrawler where to find the sitemap file. This is done with the "Sitemap:" command, followed by the URL of the sitemap .xml file.

## sitemap file

A sitemap is an XML file where you list the URLs of the pages in the site. It can assist search engines in finding their way through the site. Search engines index by following links, so listing a page in the sitemap can allow search engines to find it even if it is not linked to by any other pages in the site.

Additional information can also be included (such as the relative priority of pages, and when a page was last updated), but not all search engines pay attention to that info.

To change: add new pages or remove pages you don't want crawled. Each link consists of a \<url> tag and the \<loc> tag contained within it. Do not mess with the \<urlset> tag or the \<xml> tag unless you know what you're doing.

### Structure of the file

* Must begin with an opening \<urlset> tag, and end with a closing \</urlset> tag

* Must include a \<url> entry for each URL, as a parent XML tag

* Must include a \<loc> child entry for each \<url> parent tag (\<loc> must begin with the protocol and end with a trailing slash)

* All other tags are optional (other tags include 'priority' and 'changefreq'; the google crawlers ignore these tags, not sure which, if any, search engine crawlers obey them)

* All URLs in the sitemap file must be from a single host (i.e. all URLs in the sitemap must start the same way, depending on where the sitemap file is located, and have the same protocol)

* The order of URLs in the sitemap does not matter

## Keywords et al.

* SEO can be used to make the page more findable via search engine using keywords. This has not yet been done for the LGCU site.