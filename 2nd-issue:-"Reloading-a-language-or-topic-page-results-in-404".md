# Issue

### Issue Identification: [Reloading a language or topic page results in 404  #25](https://github.com/lucavallin/first-issue/issues/25)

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

### Communication with the repo owner

A lot of communication was made between us, as contributors, and the repository owner, as this repo is an active one (as seen on the ["Home"](https://github.com/tamiresviegas/Group_D_CES/wiki#contex) Page) we were able to have quick feedback.

- At first, we were trying to simulate the bug in a development environment - the owner said that we had to deploy the project as a static website.
- While trying to deploy as a static website we had authorization issues with Octokit API - the number of requests was being exceeded. Therefore, the owner suggested removing the prebuilt script from the package.json.

With this done we were able to proceed with the issue.

# Requirements

"The website should be able to filter repositories by programming language."
"The website should be able to filter repositories by topic."

# Source Code Files

**Changed Files:** 
- [tag].tsx file (C:\first-issue\pages\language\[tag].tsx) 
- [tag].tsx (C:\first-issue\pages\topic\[tag].tsx)

# Design of the Fix

{Do a short UML diagram that helps illustrate how you plan to fix the problem. You may use one or all UML diagrams (classes, sequence, states, etc.)}

# Fix Source Code

## Reload of language-filtered repositories on the static website

Before the current implementation, the method **"getServerSideProps"** was used to get the repositories with a certain language. This method renders data at every request and, as it runs on the server side and not on the browser, once the site was statically deployed a 404 error was sent.

With this being said, **"getStaticProps"** was used instead. This method fetches the data and generates the HTML pages on the server and cashes it. This way, when we navigate to the language filter page on the website, the cached HTML pages are served directly to the user.

This new method requires a second one: **"getStaticPaths"**. This second method is responsible for indicating which paths should be created on build time and what to do when a certain page doesn't exist (fallback parameter). 

With this being done, if we try to perform the previously detected bug we can see that it's now solved.

The code for this fix and the proof that it solved the problem can be seen on [index 6](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#index-6---fix-bug-language).

## Reload the topic-filtered repositories on the static website

The same approach as the one above was performed, but this time on the file: C:\first-issue\pages\topic\[tag].tsx, "getStaticProps" and getStaticPaths were added and once executing the code and performing the same steps as the ones described on the bug, we can see it no longer occurs.

The code for this fix and the proof that it solved the problem can be seen on [index 7](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#index-7---fix-bug-topic).

# Submit the fix

To submit the fix the owners' repo was forked, cloned to the local computer, changed (with the explained changes), and pushed to the remote forked repository. Once everything was ok a PR was performed. The PR can be seen in the [index 8](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#index-8---pull-request-from-forked-repo).

# Index

## [Index 1 - delete prebuild parameter from  package.json](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732047-7f990ef8-15e5-4a76-a9d4-b1e30842ae08.png)


## [Index 2 - add images: {unoptimized: true} to next.config.js](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732120-81aa5275-66c7-405e-90f3-10fb319008c1.png)

## [Index 3 - launched server](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732177-adffc1df-42a8-41e6-a604-32e4fc67384d.png)

## [Index 4 - error execution: language](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)(https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732297-0f904235-73cc-4929-a75e-44e9a16fbb1e.png)

![image](https://user-images.githubusercontent.com/58510995/235732381-71632337-016a-4794-8cc9-3c2f1d9cef5c.png)

![image](https://user-images.githubusercontent.com/58510995/235732450-e23d929d-dbf8-4b61-ae60-34ad0ef3c2e2.png)

## [Index 5 - error execution: topic](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)(https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#description)

![image](https://user-images.githubusercontent.com/58510995/235732589-71184bb3-ce5e-4692-86fd-422143fc4346.png)

![image](https://user-images.githubusercontent.com/58510995/235732630-3ff4d6ee-c954-4435-a327-62e6f9688f8e.png)

![image](https://user-images.githubusercontent.com/58510995/235732657-0ec94cde-418b-454d-96e7-7a6ed686f583.png)

## [Index 6 - Fix Bug: Language](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#reload-of-language-filtered-repositories-on-the-static-website)
![image](https://user-images.githubusercontent.com/58510995/235788947-9082bd98-1c0b-4d84-b339-ae9ffe21db74.png)
![image](https://user-images.githubusercontent.com/58510995/235788964-f793c282-2a5c-4f22-8172-c589f951f663.png)
![image](https://user-images.githubusercontent.com/58510995/235788985-485df4d9-7462-470f-ba6f-a4fdda849efb.png)
![image](https://user-images.githubusercontent.com/58510995/235789010-50594c9d-d40d-4620-8e3e-1820b11fc1fe.png)
![image](https://user-images.githubusercontent.com/58510995/235789024-bc5fca1a-427d-40bc-a323-af0069bea6bb.png)
![image](https://user-images.githubusercontent.com/58510995/235789042-488d53b4-13ad-4813-bc4b-7310b1577468.png)

## [Index 7 - Fix Bug: Topic](https://github.com/tamiresviegas/Group_D_CES/wiki/2nd-issue:-%22Reloading-a-language-or-topic-page-results-in-404%22#reload-the-topic-filtered-repositories-on-the-static-website)
![image](https://user-images.githubusercontent.com/58510995/235789059-416db52d-a642-4211-99d3-585548a950b1.png)
![image](https://user-images.githubusercontent.com/58510995/235789078-f9ff3828-9a82-4906-a6a1-e4d7c366bd50.png)
![image](https://user-images.githubusercontent.com/58510995/235789087-bc49751e-04ec-41fc-8453-6a6ec8ba43ce.png)
![image](https://user-images.githubusercontent.com/58510995/235789120-e816fcc7-58ee-46f6-8ae9-3cbf2432b700.png)
![image](https://user-images.githubusercontent.com/58510995/235789133-dafeef86-03bf-4b5d-9803-167f9e39500f.png)
![image](https://user-images.githubusercontent.com/58510995/235789144-52cd8ab5-d15e-4080-94e5-2d7e44cd5f2f.png)

## [Index 8 - Pull Request from Forked Repo]

![image](https://user-images.githubusercontent.com/58510995/235790810-822b52d2-43f5-4d62-a485-0a404248725c.png)
![image](https://user-images.githubusercontent.com/58510995/235790830-2ab31a3f-edc2-4a28-b875-bdf9a65c2295.png)
![image](https://user-images.githubusercontent.com/58510995/235790850-ee070b86-1c22-440e-aa7b-72627a26875b.png)

