To be added: documentation on how to maintain and update the current github website.

## Basic Resources

Insert some links to basic how-to guides on: Kramdown/Markdown, Jekyll, Github pages, etc. (Future committee members may not have background in these, but there's no need to reinvent the wheel)

## Creating a New Page

(How to create a new page, what is obligatory, how to determine where it shows up in the navigation)

## Changing an Old Page

(How to change an old page)

## Regular Updates

(What needs to be updated regularly: peoples' names/committees, links if broken, temporary information like stuff about covid guidelines)

(How to regularly update things - either a list of where all these things are throughout the site, or which 'master' page keeps track of all the updateable information -- and how to reference that 'master' page when creating new material)

### Updating Names

Due to high levels of turnover, names of LGCU members have to be changed regularly on the website, as roles and committee memberships change. For efficiency, this is primarily done through variables. In essence: the webpages themselves should reference the variable name (e.g. 'secretary') and then the variable names refer to the person who is currently fulfilling that role (e.g. 'Vorpath Dubelgrok').

#### When writing markdown

Instead of writing a person's name directly, write in {{site.data.members.ROLE.name}}, where 'ROLE' is the variable name of the person that needs to be referenced (e.g. the executive role, the committee contact person, etc.). Each role usually needs to be followed by a number, as most roles can be filled by more than one person.

In order to produce the person's name as a hyperlink which leads to their contact information page on the department website (along with appropriate link metatext), use the following code (with 'ROLE' replaced by the variable name):

> [{{site.data.members.ROLE.name}}](https://www.linguistics.utoronto.ca/people/directories/graduate-students/{{site.data.members.ROLE.fullname | slugify}} "Department directory entry for {{site.data.members.ROLE.name}}")

**Note:** The 'slugify' filter makes text lowercase, and replaces spaces or special characters with '-'; if for some reason it were to stop working, the filters 'downcase' and 'replace: " ", "-"' would collectively perform the same role.

#### Updating the list

In the '_data' folder, there is a file called 'members.yml'; inside this file is a list of variable names followed by the name of the person fulfilling the role in question.

The syntax for a role is as follows:

> role:
>    name: "Preferred Name"
>    fullname: "Departmentwebsite Name"

The 'name:' category is filled by the individual's preferred name (this is what will appear in text and metatext on the LGCU website). The 'fullname:' category is filled by the individua's name as it appears on the Linguistics Department website (this is what will be used to derive the link to the individual's contact information page on the department website). If the preferred name is what appears on the department website, write the same name in both categories.

To update, replace the existing names with the appropriate LGCU member (roles usually change at the LGCU annual general meeting in the Fall, with some roles changing at the mid-year meeting in the Spring, the secretary should have access to the committee membership list after the meeting, even if the minutes have not been released yet); **do not** modify the variable name (e.g. 'role'), since this will break the link in every page that references that variable, so that people's names don't appear.

**Note:** Make sure to place the person's name within quotation marks ("") as written above; this makes it a string, to which the string filter 'slugify' can be applied. If you do not store the variable as a string, it will still appear as text on the page, but the contact page links will not work.

## Specific to the LGCU Site

(Link to the style/accessibility guidelines page of this wiki)

(Other general plans/decisions, e.g. the decision to keep links redundant by copying them to the main link page)

## Oh No! What Have I Done? (Troubleshooting)

(Any common/recurring issues we've noticed specific to this site, easy ways to break things, and how we fixed it)

(Link to any troubleshooting resources we've found? or suggestions of where to go searching for a fix?)