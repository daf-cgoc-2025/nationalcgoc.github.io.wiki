# Welcome team, to the nationalcgoc.github.io wiki!

## First, Thank you! 😊 for your time in making the DAF CGOC website better and to keep it updated and accurate.


## Next, Watch these videos for a good intro to git & github

- [The gitflow workflow - in less than 5 mins.](https://www.youtube.com/watch?v=1SXpE08hvGs)
- [Git & GitHub Tutorial for Beginners #11 - Collaborating on GitHub](https://www.youtube.com/watch?v=MnUd31TvBoU)
- [Issues and Projects in GitHub](https://www.youtube.com/watch?v=fFrq28RY1SQ)

### The workflow of our team will be as follows:

1. Go to the [DAF CGOC web development project](https://github.com/orgs/daf-cgoc-2025/projects/2) Kanban view for the best place to begin

![image](https://github.com/user-attachments/assets/e9b6ea77-9ab7-4fe4-bf4d-ad087e4b00aa)

- From here you will be able to view and accept tasks that need to be accomplished located in the **Ready** bucket. 
2. Choose a task that you will be able to accomplish and assign yourself to that task then move it to the in progress bucket.
3. Clone the daf-cgoc-2025 [DAF CGOC repo](https://github.com/daf-cgoc-2025/nationalcgoc.github.io) if not done so already. OR `git pull` the latest to begin working your task.
- This repository will act as our development branch (See the reference image below from the [gitflow](https://www.youtube.com/watch?v=1SXpE08hvGs) video, the development branch is the blue line)

![image](https://github.com/user-attachments/assets/61d584cc-7430-420b-9ef9-4354cbf0ebe8)

4. Once you have a task and the repo has been cloned to your local machine create a "feature" branch (green line in the reference image above) with a name that makes sense using hyphens (-) instead-of-spaces. For example:

`git checkout -b sub-navigation` 

would be the command to create a suitable branch title to work a sub-navigation issue.

5. Lastly, when you have accomplished the task push it back to the remote repository and put the issue in the **review** bucket with detailed notes.

The below commands are good to run when ready to push to the remote repository

```
git status
git add .
git status
git commit -m "message goes here"
git push origin sub-navigation
```
_The last line in the above code block creates a branch in the GitHub remote repository, the name of the branch will be whatever you put after the word 'origin'. I have used the example I gave previously which is the same name of the branch I made on my local machine when working the code._

- Doing this will allow for good communication so that the code review goes smooth for your "feature" to be merged into the master branch.

### some things to consider when working in a team:
- Tasks could inadvertently cause two developers to work in the same file simultaneously causing conflicts when merging.
  - I will do my best to prevent this from happening by being as descriptive as I can when creating the tasks, if you think a conflict could occur due to multiple tasks affecting the same files please communicate it or deconflict with the other developer directly to time when you both with work on the code and push your changes.
- Pair programming is effective especially if there is a difference in skill level or if a task seems difficult or time consuming to accomplish
- Speak up if you have ideas for improvement or ways to make the process more efficient. Communication is key.

For any questions or clarification needed on the above please reach out to me. I can update this page to make it more clear.
use [this link](https://github.com/daf-cgoc-2025/nationalcgoc.github.io/issues) to see all issues for this repo.