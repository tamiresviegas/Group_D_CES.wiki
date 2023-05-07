# Issue

### Issue Identification: [Fix #32 Create Button order by start and date](https://github.com/lucavallin/first-issue/issues/32)

### Description:

The repository chosen as described in the home on GitHub was FirstIssues, one of the 3 issues chosen was the functionality to sort the Issues on the screen by date, star and the internal Issues. The dynamics of the page was complicated to understand because the route worked with dynamic values and the structure adopted by the author did not redirect to the home page. To work according to the structure imposed by the author, it was necessary to create two ordering buttons and then click on the name FirstIssue again to redirect the home with the chosen ordering.

# Requirements

<img width="619" alt="image" src="https://user-images.githubusercontent.com/8641078/235544291-992dfc31-f328-48e1-aba9-80c57fa5702e.png">


The functionality created to solve the open issue was "Order by sort", illustrated in the user case in yellow.

<img width="392" alt="image" src="https://user-images.githubusercontent.com/8641078/235545219-c76a88c0-e973-4838-9744-f155d78feea8.png">


Page with the new buttons that perform the action of sorting the Issues by last date and stars.

<img width="590" alt="image" src="https://user-images.githubusercontent.com/8641078/235545921-c94f63dc-f97e-42d0-840c-b007f799ce97.png">


# Source Code Files

Changed Files:

* first-issue\pages\language[tag].tsx
* first-issue\pages\topic[tag].tsx
* first-issue\pages\search[tag].tsx
* first-issue\pages\index.tsx
* first-issue\components\Sidebar.tsx
* first-issue\components\RepositoryList.tsx

# Design of the Fix

<img width="544" alt="image" src="https://user-images.githubusercontent.com/8641078/236345674-7020df15-21d5-4306-a63b-8b8deb944351.png">


The illustrated state diagram shows how the sort button states work. When the user clicks on the order by date button, the button becomes active and the order by star button becomes inactive, but to activate the other button, it is also necessary to click on the home page of the site and thus click on the star button, after clicking on the star button, the button sort by date is inactive.

# Fix Source Code

To add the new functionality it was necessary to change existing files and create 2.

The first one was the order.json where the flag is located to turn off and on the ordering of the "last update" and "by star" function. [Index 1 - Create json with variables](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#index-1---create-json-with-variables)

The second file created was SidebarOrder.tsx, following the pattern of nomenclatures proposed by the author of the code, in which was the creation of the buttons and the logic to turn off and on the ordering. [Index 2 - Create SidebarOrder](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#index-2---create-SidebarOrder)

Changed existing files:

Sidebar.tsx file responsible for orchestrating function calls, it was necessary to add the new section of SidebarOrder. [Index 3 - Change Sidebar](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#index-3---change-sidebar)

RepositoryList.tsx responsible for managing the list, the logic of the last visualization and sorting by star was added. Due to the new functionality, it was necessary to change 3 more files, as they all use the RepositoryList to map the result. The files changed were: language->[tag].tsx, topic->[tag].tsx and index.tsx [Index 4 - Change files RepositoryList language topic index](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#index-4---change-files-repositorylist-language-topic-index)

# Submit the fix

To submit the fix the owners' repo was forked, cloned to the local computer, changed (with the explained changes), and pushed to the remote forked repository. Once everything was ok a PR was performed. The PR can be seen in the [index 5](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#index-5---pull-request-from-forked-repo).


## [Index 1 - Create json with variables](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#fix-source-code)
![image](https://user-images.githubusercontent.com/8641078/236329076-c1b10cbe-3853-4217-b74a-2959dbd43d7d.png)

## [Index 2 - Create SidebarOrder](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#fix-source-code)

![image](https://user-images.githubusercontent.com/8641078/236341988-ae635a97-f30d-4554-bcac-0e9c61e31834.png)


## [Index 3 - Change Sidebar](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#fix-source-code)

![image](https://user-images.githubusercontent.com/8641078/236342525-6eeb80a9-0602-4257-ac3c-08ff3d9086fc.png)


## [Index 4 - Change files RepositoryList language topic index](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#fix-source-code)

![image](https://user-images.githubusercontent.com/8641078/236343095-29dd0152-bead-4aa4-927d-19cf323d4b84.png)

![image](https://user-images.githubusercontent.com/8641078/236343301-8d55f9e3-ddac-4ff7-85c2-501a5c63077e.png)

![image](https://user-images.githubusercontent.com/8641078/236343351-d7ce5fb4-bd8b-46d6-b528-d27a3b406456.png)

![image](https://user-images.githubusercontent.com/8641078/236343377-7075f100-1327-46f8-a8d4-3243f94973c2.png)


## [Index 5 - Pull Request from Forked Repo](https://github.com/tamiresviegas/Group_D_CES/wiki/1st-issue:-%22Add-button-to-sort-by-starts,-last-updated,-new-issues%22#submit-the-fix)

![image](https://user-images.githubusercontent.com/8641078/236343467-10b0262a-a7ea-4fd0-b65d-6e84a3e39f11.png)
