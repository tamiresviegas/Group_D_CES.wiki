# Issue

In the issue "Create a Search Page" the goal would be to create a page that presents only the repositories that contain the query inserted, whether in name, languages, topics, issues, among others. For this, the default page was used, filtering only the repositories presented. 
Not only did they have to be filtered but it was also necessary to create a search bar for the input of this query.
Besides what was present in the issue, we also decided to implement an extra autocomplete feature which allows us to generate some suggestions as the user writes.

# Requirements

{If applicable, describe the application's requirements (web, mobile, desktop) underlying the issue in its context. You can tell it in the form of feature descriptions, user stories, use cases, and if applicable, add screenshots.}

- Have a new page displaying only the filtered repositories
- Having a search bar

Extra
- Autocomplete for the typed input


The mandatory functionalities of the issue are represented in yellow.

![CES_Issue drawio](https://user-images.githubusercontent.com/80461074/236446766-ef8927ed-8cc2-49f9-a4a7-b6a9ce7698c4.png)

# Source Code Files

Changed files:

- first-issue\components\Layout.tsx
- first-issue\components\Navbar.tsx
- first-issue\package-lock.json
- first-issue\package.json
- first-issue\pages\SearchBar\[tag].tsx
- first-issue\pages\search\[tag].tsx

# Design of the Fix

{Do a short UML diagram that helps illustrate how you plan to fix the problem. You may use one or all UML diagrams (classes, sequence, states, etc.)}

# Fix Source Code

{Describe the code you wrote to resolve the issue, packaging it as a patch file.}

# Submit the fix

{Submit the fix to the project as a pull request or a patch, depending on how it is supposed to submit fixes in your project.}