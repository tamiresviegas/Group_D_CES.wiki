# Issue

Issue Identification: [Reloading a language or topic page results in 404  #25](https://github.com/lucavallin/first-issue/issues/25)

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


**{ADD THE IMAGES}**

{Identify the issue using the issue system of the project (GitHub, Bitbucket, Track, etc.), study it, and describe it very shortly, compiling the most relevant information you found about it.}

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

## [Index 2 - add images: {unoptimized: true} to next.config.js](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

## [Index 3 - launched server](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

## [Index 4 - error execution: language](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

## [Index 5 - error execution: topic](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)
