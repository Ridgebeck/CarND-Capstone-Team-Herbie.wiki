We will work on different files (ROS nodes) in parallel. Those nodes depend on each other and therefore it is very important to keep the master branch clean. Please follow the following rules to allow a good collaboration in this project.

* when working on any feature or update, please make sure you are **always working in a separate branch**
* the master branch is protected and a direct push to it is not possible. All changes have to be merged into the master branch as described in the following example:
1. For the first time only: Clone the repository via `git clone repo_URL`. You know how that works. :)
2. Create a new branch with a name that describes the feature. For example `git branch dbw_node_1` creates a new branch named "dbw_node_1".
3. Checkout the branch via `git checkout dbw_node_1`.
4. It is good practice to always verify which branch you currently have checked out via `git branch`, which gives you a list of all branches and shows which one is selected. I would recommend to do this every time before you commit changes.
5. Add and commit your changes as usual.
6. You should push your commits (in the branch) frequently to the repo even if not everything is 100% finished. This helps the team to see where we are and if we can help out. In this example you would use the command `git push origin dbw_node_1` to push the changes to the remote.
7. Once you think everything is ready to be merged into the master branch you can create a pull request. You can do this directly on GitHub. Select your branch and click the button "New Pull Request". Everybody can check the code and comment on it if necessary. The pull request can then be approved and the feature will be merged into the master branch.
8. Everyone should update their local master branch after a feature has been merged to make sure you are working with the latest running version. Make sure you have checked out your local master via `git checkout master` and pull the master from the remote via `git pull origin master`.