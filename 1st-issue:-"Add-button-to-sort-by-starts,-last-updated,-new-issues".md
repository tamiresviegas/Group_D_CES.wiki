# Issue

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

{Do a short UML diagram that helps illustrate how you plan to fix the problem. You may use one or all UML diagrams (classes, sequence, states, etc.)}

# Fix Source Code

{Describe the code you wrote to resolve the issue, packaging it as a patch file.}

# Submit the fix

{Submit the fix to the project as a pull request or a patch, depending on how it is supposed to submit fixes in your project.}