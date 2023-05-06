# Issue

### Issue Identification: [Fix #31 Create search page](https://github.com/lucavallin/first-issue/issues/31)

### Description:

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

Top of the page with the search bar

![Search Bar Top](https://user-images.githubusercontent.com/80461074/236489505-56f51c07-37fe-410d-b50a-68174f81b476.png)

The SearchBar working with the autocomplete

![Autocomplete](https://user-images.githubusercontent.com/80461074/236490671-b82e3c46-9e6e-4e94-a3f7-30b989b45c64.png)

The Search page working with the user input

![Search Page](https://user-images.githubusercontent.com/80461074/236490391-5f1f6c27-96ad-4ee2-96d6-f577a9b09804.png)

 

# Source Code Files

Changed files:

- first-issue\components\Layout.tsx
- first-issue\components\Navbar.tsx
- first-issue\package-lock.json
- first-issue\package.json
- first-issue\pages\SearchBar\[tag].tsx
- first-issue\pages\search\[tag].tsx

# Design of the Fix

![CES_Issue_StateMachine drawio](https://user-images.githubusercontent.com/80461074/236488696-34fb50ee-8bfc-4ac8-aac7-941844e2e9a4.png)

# Fix Source Code

To implement what has been described above some changes were necessary.

**Search Page**

Although the issue was still pending at the time we started the development of it, there was already some work done on it, however even the part that existed wasn't finished. For that were necessary some adjustments specially to fetch the query in a correct way.

**Search Bar**

After being reached the correct functioning of this page and this being properly stylized, it was then necessary the development of a Search Bar in order to make the connection between the initial page and the final page filtered by the intended query.
For this a new file was created that can be seen on the [index 1](https://github.com/tamiresviegas/Group_D_CES/wiki/3rd:-%22Create-a-Search-Page%22#index-1---create-search-bar), the "SearchBar" where the input is received and later sent to the Search page.

**Autocomplete**

Besides this, it is also in this new component of the project where the autocomplete suggestions for the users are generated like can be seen on the [index 2](https://github.com/tamiresviegas/Group_D_CES/wiki/3rd:-%22Create-a-Search-Page%22#index-2---search-bar-autocomplete).

**Navbar**

The Navbar file was also changed, like is possible to see on the [index 3](https://github.com/tamiresviegas/Group_D_CES/wiki/3rd:-%22Create-a-Search-Page%22#index-3---navbar-changes), in order to display the Search bar properly.


# Submit the fix

To submit the fix the owners' repo was forked, cloned to the local computer, changed (with the explained changes), and pushed to the remote forked repository. Once everything was ok a PR was performed. The PR can be seen in the [index 4](https://github.com/tamiresviegas/Group_D_CES/wiki/3rd:-%22Create-a-Search-Page%22#index-4---pull-request)

## [Index 1 - Create Search Bar](https://github.com/tamiresviegas/Group_D_CES/wiki/3rd:-%22Create-a-Search-Page%22#fix-source-code)

![image](https://user-images.githubusercontent.com/80461074/236527559-74961137-153c-414a-8459-eafe452908d0.png)

## [Index 2 - Search Bar Autocomplete](https://github.com/tamiresviegas/Group_D_CES/wiki/3rd:-%22Create-a-Search-Page%22#fix-source-code)

![image](https://user-images.githubusercontent.com/80461074/236527726-59551550-7bc0-4902-8172-d15ddbec5034.png)

## [Index 3 - Navbar Changes](https://github.com/tamiresviegas/Group_D_CES/wiki/3rd:-%22Create-a-Search-Page%22#fix-source-code)

![image](https://user-images.githubusercontent.com/80461074/236527903-21d3bb7b-5066-4d0c-bb97-d3483d6cd0cb.png)

## [Index 4 - Pull Request](https://github.com/tamiresviegas/Group_D_CES/wiki/3rd:-%22Create-a-Search-Page%22#submit-the-fix)

![image](https://user-images.githubusercontent.com/58510995/235790830-2ab31a3f-edc2-4a28-b875-bdf9a65c2295.png)
![image](https://user-images.githubusercontent.com/58510995/235790850-ee070b86-1c22-440e-aa7b-72627a26875b.png)