### Naming of branches:
feature_numberOfTask_ShortNameOfTask_DeveloperName
bugfix_numberOfTask_ShortNameOfTask_DeveloperName
### Card
Do not fix the errors when you do feature task and it not depends for your feature. Create new task for this error.
When you do big or important task create documentation of it (add to README.md file).
When card is closed as a result it should have (one of this variants):
* merged pull request
* links
* presentation
* short conclusion at the comments for this task.
_You mustn't close empty card._

### Desk
1. When you choose task, add yourself at **Assignees**
1. When you start working with task, it must be in the column **InProgress**.
1. When you done task, it must be in the column Review in **Progress**
1. When Review approved card must be in the column **Reviewer approved**
1. When you finish working with task you should click on Close issue button (at the bottom of card) and your card should be in the column **Done**.


## Pull request

***

### Settings 
_Settings in the right part of Pull Request._

When you create Pull Request you should add:
* reviewers - people who should check your code (better 3)
* assignees - yourself
* labels - your team


After you created Pull Request you should add:

* projects - our project
* development - your card (issue)


### How to review
Click **Add your review**. 


Firstly you should pull this branch to your local repository and run project. To copy name of branch click button with 2 rectangles.


Commands to copy and run project:

* `git checkout main`
* `git pull`
* `git checkout branch_name`
* `run project`

**Comment**:

1. To comment ome string of code, you should click +, add your comment and Start a Review. 
1. Your comment with code will be on the main page of card, after commits. 
1. Assigner can start discussion with you and when all resolved click Resolve conversation. 

**Approve:**
When all great you should click on review changes, select approve and click Submit review.
