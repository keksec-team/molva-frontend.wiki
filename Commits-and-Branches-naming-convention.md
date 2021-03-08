It's very conveinient when all developers write code in one style. It's the same when you work with Git. When any person writes commits in one style you can easily and quickly understand what is going on in this branch or in this commit.

So there are simple rules to follow:

## Rules of clear commit message:

1. Limit the title line to 50 characters.
2. Always start title with capital letter.
***
For example:
  * Improve navbar component

Instead of:
  * improve navbar component
***

3. Do not end the title line with a period.
***
For example:
* Update hardcoded data

Instead of:
* Update hardcoded data.
***

4. Use the imperative mood

Imperative mood means "written as giving a command or instruction".

***
For example: 

* Fix bug with getting user's data
* Create list component for projects

Instead of:

* Fixed bug with updating user profile
* Creating list component for images in the project
***

## Branch and commit naming convention in Molva.

1. Branch should be named based on the rule: Project_Name - №_of_task - Short task name
For example: 

* MOLVA-217-Profile_page_projects_carousel
* MOLVA-420-Bug_There_is_nothing_rendered_in_profile_page

2. Commit can contain the same information but without underscore symbols: MOLVA-217 - Profile page projects carousel
3. If your commit fixed some bug then add 'Bug' after story number, like: MOLVA-420 - Bug - There is nothing rendered in profile page
