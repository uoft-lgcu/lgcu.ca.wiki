## Basic Resources

- The syntax for editing Markdown files (extension `.md`) is [Kramdown](https://kramdown.gettalong.org/syntax.html).
- The syntax for the files in `_data` (extension `.yml`) is [YAML](https://yaml.org/).
- The site is hosted and built using [GitHub Pages](https://docs.github.com/en/pages).
- The software used to build the site (which is done automatically by GitHub Pages) is [Jekyll](http://jekyllrb.com/). If you are so inclined and have cloned the site locally, you can install Jekyll on your machine and build the site locally for testing but if you are not comfortable doing this, it should not be necessary unless you are making major changes.
- In general, if you aren't sure how to do something, check an existing page that does that, or ask for help.

## Creating a New Page

1. Create a new file (`.html` or `.md` both work, but the latter is preferred for ease of editing)
2. Add a preamble to the top of the file, as follows:
```
---
layout: page
title: My New Page
permalink: /mynewpage/
modified: 2021-03-14
exclude: false
---
```
`layout: page` means format the page using the default 'page' layout.
`title` determines the name displayed at the top of the page and in the navigation bar.
`permalink` determines the URL (this page would be found at `lgcu.ca/mynewpage`).
`modified` is an optional date in [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601), and if specified prints the given date as the last-modified date in the page footer. Useful if information on the page may go out of date.
`exclude` is optional; if set to `true` the page will not be displayed in the navigation bar. If not specified, it will be `false` by default.

3. Enter your content using the appropriate syntax.

## Editing an existing page

Simply edit the existing file to add/remove/change whatever content you like. If the preamble at the top of the file includes a last modified date (explained in the previous section), make sure to update it. If there is no last modified date and you think it would be useful for the reader to know when the page was last updated, you can also add it.

## Internal links

When writing Markdown, to link to another page on the site, you can either:

1. Write out the full URL, e.g. `[link](lgcu.ca/page)`
2. Refer to the page based on its position in the repository, e.g. `[link]({{ site.base_url }}{% link pages/page.md %})`

Option 2 is more verbose, but is more robust in the event that the domain name changes or the public URL of the page changes. If we change the permalink of `page.md` from `/page/` to `/page-2/`, option 1 will stop working and will have to be updated, but option 2 will automatically change to link to the correct location. Similarly, if we change our site's domain name from `lgcu.ca` to `lgcu.pizza`, option 1 will stop working but option 2 will automatically change to use the correct domain name.

The other benefit of option 2 is that it will return an error if you link to a file that does not exist, and the site will not build. With option 1 you can write a broken link and not know it until a user tells you; with option 2 you will see that the site failed to build and can then fix your mistake.

## Regular Updates

The following content may need to be updated regularly:

- temporary information, e.g. COVID guidelines, upcoming events
- position and committee data files (see "Updating Names" below)
- links if broken

### Updating Names

Due to high levels of turnover, names of LGCU members have to be changed regularly on the website, as roles and committee memberships change. For efficiency, this is primarily done through variables. In essence: the webpages themselves should reference the variable name (e.g. 'secretary') and then the variable names refer to the person who is currently fulfilling that role (e.g. 'Vorpath Dubelgrok').

#### Editing the variables

In the '_data' folder, there are a number of YAML files (extension `.yml`); inside each of these file is a list of variable names followed by the name of the person fulfilling the role in question. For example, LGCU committee positions are in `_data/committees.yml`, relevant faculty members are in `_data/faculty.yml`, people who run various listservs are in `listservs.yml`, and so on.

The syntax for most roles is as follows:

```
role:
   name: "Preferred Name"
   fullname: "Departmentwebsite Name"
```

The 'name:' category is filled by the individual's preferred name (this is what will appear in text and metatext on the LGCU website). The 'fullname:' category is filled by the individual's name as it appears on the Linguistics Department website (this is what will be used to derive the link to the individual's contact information page on the department website). If the preferred name is what appears on the department website, write the same name in both categories.

To update, replace the existing names with the appropriate LGCU member (roles usually change at the LGCU annual general meeting in the Fall, with some roles changing at the mid-year meeting in the Spring, the secretary should have access to the committee membership list after the meeting, even if the minutes have not been released yet); **do not** modify the variable name (e.g. 'role'), since this will break the link in every page that references that variable, so that people's names don't appear.

**Note:** Make sure to place the person's name within quotation marks ("") as written above; this makes it a string, to which the string filter 'slugify' can be applied. If you do not store the variable as a string, it will still appear as text on the page, but the contact page links will not work.

#### Referring to people when writing markdown

##### Referring to positions with a single entry

Some committees/positions, such as the secretary position, have a single entry in `_data`, as follows:
```
secretary:
  name: "Wug Wugson"
  fullname: "Wugworth Wugson"
```
These individuals can be referred to directly by writing `{{site.data.FILE.ROLE.name}}`, where `FILE` is the file in `_data` that contains the position in question, with no extension (e.g. `committees` for `committees.yml`), and `ROLE` is the variable name of the person that needs to be referenced (e.g. the executive role, the committee contact person, etc.). For example, to refer to the secretary, you would write `{{site.data.committees.secretary.name}}`.

In order to produce the person's name as a hyperlink which leads to their contact information page on the department website (along with appropriate link metatext), use the following code (with 'ROLE' replaced by the variable name):

```
[{{site.data.members.ROLE.name}}](https://www.linguistics.utoronto.ca/people/directories/graduate-students/{{site.data.members.ROLE.fullname | slugify}} "Department directory entry for {{site.data.members.ROLE.name}}")
```

**Note 1**: In this previous example, and all of the examples that follow, we assume you are referring to a graduate student (and thus link to <https://www.linguistics.utoronto.ca/people/directories/graduate-students/blablabla>). If you are referring to faculty or staff, you will need to edit the link accordingly.

**Note 2:** The 'slugify' filter makes text lowercase, and replaces spaces or special characters with '-'; if for some reason it were to stop working, the filters 'downcase' and 'replace: " ", "-"' would collectively perform the same role.

##### Referring to multiple committee members

Many committees have multiple members. If you want to refer to them, you have two options. If you want to print all of them, like on the "committees" page, you can use a for loop, like so:

```
{% assign length = site.data.committees.aht.size %}
{% for member in site.data.committees.aht %} {% if length == site.data.committees.aht.size %}\*{% endif %}{% assign length = length | minus: 1 %}[{{member.name}}](https://www.linguistics.utoronto.ca/people/directories/graduate-students/{{member.fullname | slugify}} "Department directory entry for {{member.name}}"){% if length != 0 %},{% endif %}{% endfor %}
```

In most cases it is best to just refer to the contactperson (who should always be the first person listed in the data file). You can extract that person's entry like so:

```
{%- assign contact = site.data.committees.library | first %}
The catalogue and other materials related to the library are maintained by the [LGCU Library Committee]({{site.base_url}}{% link committees.md%}#library-committee "LGCU Committees Page section on the Library Committee"); contact [{{contact.name}}](https://www.linguistics.utoronto.ca/people/directories/graduate-students/{{contact.fullname | slugify}} "Department directory entry for {{contact.name}}") for more information, or for help with using the library.
```

## Accessibility

Accessibility is very important; for resources and instructions see the [[Accessibility]] page of this wiki.

## Oh No! What Have I Done? (Troubleshooting)

To avoid making errors in the first place, edit carefully and use the resources above, and existing pages, as reference. If something you did broke the site or the page you are editing, and you can't figure out why, go to the [list of 'commits' (revisions)](https://github.com/uoft-lgcu/lgcu.ca/commits/main). When viewing this list:

- If your change caused the site to fail to build, there will be a red 'x' next to it in the list of commits. You can click on this 'x' and then click 'details' to view the error message. 
- If the site was still built successfully, there will be a green checkmark next to it.
- To see exactly what was changed in a particular commit, click on the link to it. You can use this as a reference to try again, or just undo your change entirely.

If you are using `git` on the command line, you can use the [`git revert` command](https://git-scm.com/docs/git-revert) to roll back to a previous commit.