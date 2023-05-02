# Issue

Issue Identification: [Reloading a language or topic page results in 404  #25](https://github.com/lucavallin/first-issue/issues/25)

### Communication with the repo owner

A lot of communication was made between us, as contributors, and the repository owner, as this repo is an active one (as seen on the ["Home"](https://github.com/tamiresviegas/Group_D_CES/wiki#contex) Page).

- At first, we were trying to simulate the bug in a development environment - the owner said that we had to deploy the project as a static website.
- While trying to deploy as a static website we had authorization issues with Octokit API

### Description:

**Problem:** In production (when the site is deployed statically), when a language-specific or topic-specific page is selected and reloaded, it returns 404 status.

**Problem Background:** A previous contributor had already tried to solve this bug but his solution was not appropriate since it only worked on dynamic websites and not static ones, not being suitable for the problem described above. This contributor used "getServersideProp" which does not work when the site is being exported as a static HTML - [Fixed reload 404 error. Implemented getServersideProps() to access content #68](https://github.com/lucavallin/first-issue/pull/68)

**Simulate the Bug:** The code must be exported as a static website to simulate the bug. Therefore, running just as "npm run dev" won't work.
1. Execute "npm i"
2. Go to "package.json" and delete the "prebuild" script. [Index 1 - delete prebuild parameter from package.json](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#index-1---delete-prebuild-parameter-from--packagejson)
3. Go to "next.config.js" and add the parameter images: {unoptimized: true}. [Index 2 - add images: {unoptimized: true} to next.config.js](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#index-2---add-images-unoptimized-true-to-nextconfigjs)
4. Execute "npm run build"
5. Execute "npm run export" - a ".out" folder is generated, it contains the static website.
6. cd to the .\out\folder.
7. Execute "npx serve" - once executed the static website is launched. [Index 3 - launched server](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#index-3---launched-server) 
8. Once accessing the launched website, select a language or a topic, reload the page and the 404 error appears. [Index 4 - error execution: language](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#index-4---error-execution-language) and [Index 5 - error execution: topic](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#index-5---error-execution-topic)

# Requirements

{If applicable, describe the application's requirements (web, mobile, desktop) underlying the issue in its context. You can tell it in the form of feature descriptions, user stories, use cases, and if applicable, add screenshots.}

# Source Code Files

{List the names of the files and code fragments, directly and indirectly, involved with the issue.}

# Design of the Fix

{Do a short UML diagram that helps illustrate how you plan to fix the problem. You may use one or all UML diagrams (classes, sequence, states, etc.)}

# Fix Source Code

{Describe the code you wrote to resolve the issue, packaging it as a patch file.}

# Submit the fix

{Submit the fix to the project as a pull request or a patch, depending on how it is supposed to submit fixes in your project.}

# Index

## [Index 1 - delete prebuild parameter from  package.json](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732047-7f990ef8-15e5-4a76-a9d4-b1e30842ae08.png)


## [Index 2 - add images: {unoptimized: true} to next.config.js](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732120-81aa5275-66c7-405e-90f3-10fb319008c1.png)

## [Index 3 - launched server](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732177-adffc1df-42a8-41e6-a604-32e4fc67384d.png)

## [Index 4 - error execution: language](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732297-0f904235-73cc-4929-a75e-44e9a16fbb1e.png)

![image](https://user-images.githubusercontent.com/58510995/235732381-71632337-016a-4794-8cc9-3c2f1d9cef5c.png)

![image](https://user-images.githubusercontent.com/58510995/235732450-e23d929d-dbf8-4b61-ae60-34ad0ef3c2e2.png)

## [Index 5 - error execution: topic](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732589-71184bb3-ce5e-4692-86fd-422143fc4346.png)

![image](https://user-images.githubusercontent.com/58510995/235732630-3ff4d6ee-c954-4435-a327-62e6f9688f8e.png)

![image](https://user-images.githubusercontent.com/58510995/235732657-0ec94cde-418b-454d-96e7-7a6ed686f583.png)



