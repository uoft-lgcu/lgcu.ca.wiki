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

Instead of writing a person's name directly, write in {{site.data.members.role}}, where 'role' is the variable name of the person that needs to be referenced (e.g. the executive role, the committee contact person, etc.).

In order to produce the person's name as a hyperlink which leads to their contact information page on the department website (along with appropriate link metatext), use the following code (with 'ROLE' replaced by the variable name):

> {% if site.data.members.ROLE.fullname %}[{{site.data.members.ROLE.name}}](ht<a>tps://www.linguistics.utoronto.ca/people/directories/graduate-students/{{site.data.members.ROLE.fullname | slugify}} "Department directory entry for {{site.data.members.ROLE.name}}"){% else %}[{{site.data.members.ROLE}}](ht<a>tps://www.linguistics.utoronto.ca/people/directories/graduate-students/{{site.data.members.ROLE| slugify}} "Department directory entry for {{site.data.members.ROLE}}"){% endif %}

**Note:** The 'slugify' filter makes text lowercase, and replaces spaces or special characters with '-'; if for some reason it were to stop working, the filters 'downcase' and 'replace: " ", "-"' would collectively perform the same role.

**Note:** This code is unpleasantly long and awkward! Why? Because not everyone goes by the name they are listed under on the department website. This code allows the site to check if they have a difference between their department website "full name" and their preferred name, and display text and links appropriately. An ultimate goal would be to outsource this clunky code to a separate page, and have people type something much simpler in the markdown... but I haven't figured that out yet.

#### Updating the list

In the '_data' folder, there is a file called 'members.yml'; inside this file is a list of variable names followed by the name of the person fulfilling the role in question.

There are two possible syntaxes for a role entry. If the member's preferred name is the same as the name that they are listed under for the department website, the syntax is:

> role: "Firstname Lastname"

If their department website name is different from their preferred name, the syntax is:

> role:
>    name: "Preferred Name"
>    fullname: "Departmentwebsite Name"

Adjust the syntax to match the individual currently filling this role. Most individuals are listed by their preferred name on the department website, but it's always good to make sure.

To update, replace the existing names with the appropriate LGCU member (roles usually change at the LGCU annual general meeting in the Fall, with some roles changing at the mid-year meeting in the Spring, the secretary should have access to the committee membership list after the meeting, even if the minutes have not been released yet); **do not** modify the variable name (e.g. 'role'), since this will break the link in every page that references that variable, so that people's names don't appear.

**Note:** Make sure to place the person's name within quotation marks ("") as written above; this makes it a string, to which the string filter 'slugify' can be applied. If you do not store the variable as a string, it will still appear as text on the page, but the contact page links will not work.

## Specific to the LGCU Site

(Link to the style/accessibility guidelines page of this wiki)

(Other general plans/decisions, e.g. the decision to keep links redundant by copying them to the main link page)

## Oh No! What Have I Done? (Troubleshooting)

(Any common/recurring issues we've noticed specific to this site, easy ways to break things, and how we fixed it)

(Link to any troubleshooting resources we've found? or suggestions of where to go searching for a fix?)