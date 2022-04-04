
![Screen Shot 2022-04-04 at 10 05 39 PM](https://user-images.githubusercontent.com/2582652/161577454-995d6718-1cad-4738-8d95-a80de069103d.png)

## Develop and main branches
* **main branch** stores the official release history
* **develop branch** serves as an integration branch for features
* tag all commits in the **main** branch with a version number
* default branch: **develop**

## Feature branches
* each new feature should reside in its own branch
* **feature** branches are generally created off to the latest **develop** branch
* **feature** branches use develop as their parent branch
* when a feature is complete, it gets merged back into **develop**
* **features** should never interact directly with **main**

## Hotfix branches
* **“hotfix”** branches are used to quickly patch production releases
* **hotfix** branches are based on **main** instead of **develop**. This is the only branch that should fork directly off of **main**. 
* as soon as the fix is complete, it should be merged into both **main** and **develop**, and **main** should be tagged with an updated version number.

## Pull Request

![Screen Shot 2022-04-04 at 10 27 46 PM](https://user-images.githubusercontent.com/2582652/161578333-ac4208cd-03e2-435c-857b-0dfabef65d1f.png)

1. When creating a pull request, you add a brief overview of your feature, select the branch to which the code needs to be merged, and select the assignee who will be reviewing it.
2. Once it is created, it is open for discussion or modifications.
3. Sometimes conflicts occur after creating a pull request, and you must resolve these conflicts. 
4. Usually, the assigned person reviews the code, but it is not mandatory that only the assignee performs the review. Any team member can take part in the review process and give their feedback or discuss potential modifications to the code.
5. Any feedback or modifications are added in the form of comments near the code line.
6. The developer resolves comments and replies to the reviewer.
7. This process continues until all comments are resolved.
8. Once all discussions are resolved, the code is merged to the branch that was selected when the pull request was created.

## Pull Requests in a Gitflow Model
* **Develop Branch:** A pull request is created by developers from their respective feature branches to merge code to the develop branch. Usually, it is created after features are completed. A pull request is merged to the develop branch by the reviewer. In most cases, a reviewer is a technical lead.
* **Hotfix Branch:** A pull request is created by developers from their respective bugfix branches to merge code to both the main and develop branches. Usually, a it is created to provide a critical fix in the deployed code. The pull request is merged by a reviewer. In most cases, a reviewer is a technical lead. This merge request should be reviewed with more care as it will directly merge code to the main branch.
* **Note:** Although it is possible to skip pull requests and push code directly to branches, they shouldn’t be avoided as they provide better quality and stability for code.

## Issue as a feature
* For each issue (feature), you should create a feature/hotfix branch. The name of the branch should follow the following naming convention:
* feature/feature-name-or-short-description
* hotfix/bug-short-description
* After completing an feature/hotfix, you create a pull request to merge the code into its based branch. In the pull request, you can link the pull request to the issue by using a supported keyword in the pull request's description or in a commit message:
  * close
  * closes
  * closed
  * fix
  * fixes
  * fixed
  * resolve
  * resolves
  * resolved

## Example
Step 1: A new issue/task is opened

![Screen Shot 2022-04-04 at 10 25 40 PM](https://user-images.githubusercontent.com/2582652/161577842-560ab6fb-a704-4aab-bed8-2c77a8fc9319.png)

Step 2: Create a feature branch for the above issue/task

![Screen Shot 2022-04-04 at 10 26 17 PM](https://user-images.githubusercontent.com/2582652/161577958-63458f7a-d6af-4a6a-888f-00f76c5cf467.png)

Step 3: After completing the feature, create a pull request to based branch (develop, in this case)

![Screen Shot 2022-04-04 at 10 26 45 PM](https://user-images.githubusercontent.com/2582652/161578042-365fcb2d-bd50-406e-afff-b43d8a68e689.png)

The pull request will automatically link to the above issue. When pull request is merged, the issue will be closed automatically.

![Screen Shot 2022-04-04 at 10 27 09 PM](https://user-images.githubusercontent.com/2582652/161578155-d51c543c-e7c8-4af9-b4b3-50415c7a4453.png)


