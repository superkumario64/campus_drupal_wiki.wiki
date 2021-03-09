# Overview
## Architecture
![pantheon developer workflow architecture](https://user-images.githubusercontent.com/1696357/110527046-5b18cb00-80cb-11eb-93ff-64f97582283a.jpg)

UC Santa Cruz uses GitHub and Pantheon to develop and host campus Drupal sites. Sites are created in Pantheon from an upstream repository in GitHub. Production sites are created in Pantheon from the main custom upstream repository in GitHub and development sites are created from forks of the main custom upstream repository.

This design enables developers to test out changes to the main custom upstream without having to make commits to it directly. This, in turn, enables developers to perform isolated testing and development without the risk of damaging or affecting production resources.

## Workflow

The main custom upstream is a GitHub repository, and in order to begin work on a feature, a developer needs to fork the main custom upstream. After the fork is created, changes may be made to the fork. Once the changes have been tested, these changes may be merged with the main custom upstream through the pull request process. This workflow is illustrated in the diagram below.

![workflow](https://user-images.githubusercontent.com/1696357/110527432-ce224180-80cb-11eb-814d-f2a18919f2ce.jpg)

At the point where changes are made to the fork of the main custom upstream, there are several ways to do tests. One method of testing is to replicate the Pantheon environment locally using a virtual machine, and then working on the codebase inside of the VM. Another method is to use Pantheon to test the changes by creating an upstream from the fork, and then creating a site from the upstream from the fork. Then, an SFTP syncing connection may be established between the site and the forked repository, making updates to the working directory mirrored in Pantheon for testing purposes. The following sections explore how to set up these testing methods in greater detail.

# Processes: Project Based Development with Pantheon

## Start New Project

### How-To

1. Team Forked Repo is created & permissions to developers granted
2. Create Custom Upstream from forked Repo
3. Developers can now clone the upstream and either work locally or remotely

### Example

1. Visit: [https://github.com/ucsc/site-template-drupal](https://github.com/ucsc/site-template-drupal)
    * And click “Fork” button at top right
      * ![fork button location](https://user-images.githubusercontent.com/1696357/110528295-da5ace80-80cc-11eb-8798-9288a25ac4fb.png)
    * Your forked repo should now be created.
      * Note if more than one developer will be working on this project, grant them access by clicking “settings” on the forked repo and then “Manage Access” on the left. You can then Invite a collaborator.
2. We can create a pantheon custom upstream
    * Visit this URL: [https://dashboard.pantheon.io/organizations/52348843-8ac4-45dc-9600-effecd959de8#upstreams](https://dashboard.pantheon.io/organizations/52348843-8ac4-45dc-9600-effecd959de8#upstreams)
      * And click “Add New Upstream” button on the right
      * ![Add New Upstream Button Location](https://user-images.githubusercontent.com/1696357/110528565-2148c400-80cd-11eb-88ae-6e95f9c95f22.png)
      * If you don’t see the “Add New Upstream” button, request a role change from pantheon admin.
    * On the Next Page:
    * ![Create a Custom Upstream form](https://user-images.githubusercontent.com/1696357/110528822-68cf5000-80cd-11eb-9b8d-4ef44abe5593.png)
    * Fill in a unique Name, the url to the newly forked repo, select “Drupal 8 or Drupal 9” and a description if needed.
3. Your Custom Upstream is created. Developers can now clone the repo and get to work which will be described below.

## Development Environment Setup

### LocaL

* TBD & Individual developers may already have their own local dev systems.
* Potential Local Docker Environment 
  * `git clone TBD`
  * `cd site-template-drupal/`
    * Intall Docker Desktop: [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
  * `./setup.sh`
    * Visit “localhost” in your browser
    * Visit “localhost/user” in your browser to login with your credentials.
  * Note: following commands assume you are in root folder of the project:
    * Stop Containers: `docker-compose stop`
    * Start Containers: `docker-compose up -d`
    * Destroy Containers and Volumes: `docker-compose down -v --rmi all`
    * Rebuild Containers and Volumes: `./setup.sh`

### Remote
1. Install Visual Studio Code (VS Code): https://code.visualstudio.com/
    * To allow the use of the "code" command from your command line, you need to add it to your PATH. In VS Code, this command will do that for you: `cmd + shift + p` then type “shell command”
    * ![install shell command](https://user-images.githubusercontent.com/1696357/110530049-d465ed00-80ce-11eb-8012-fbe9bed350ba.png)
    * Install plugin: [https://marketplace.visualstudio.com/items?itemName=liximomo.sftp](https://marketplace.visualstudio.com/items?itemName=liximomo.sftp)
2. Clone the forked repo and open the root dir of the repo in VS Code
    * `git clone {url_to_forked_repo}`
    * `cd site-template-drupal/`
    * `code .`
3. In Pantheon Create a site from the forked Custom Upstream
    * Navigate to the ITS org in Pantheon: [https://dashboard.pantheon.io/organizations/52348843-8ac4-45dc-9600-effecd959de8#sites/sites](https://dashboard.pantheon.io/organizations/52348843-8ac4-45dc-9600-effecd959de8#sites/sites)
    * Click “Create Site”:
    * ![Create New Site Button](https://user-images.githubusercontent.com/1696357/110530428-48a09080-80cf-11eb-827c-6ee0e187f4ff.png)
    * Give the site a name, make sure the Organization is set to “Information & Technology Services” and the United States region is fine:
    * ![Create Your Pantheon Site Form](https://user-images.githubusercontent.com/1696357/110530525-6b32a980-80cf-11eb-8304-9e2023a99059.png)
    * Click “Continue” and select the upstream you created above. Your site will be created in a few minutes.
    * Once on the Site Dashboard:
    * ![SFTP connection information](https://user-images.githubusercontent.com/1696357/110530674-94533a00-80cf-11eb-9496-57cf52ea461a.png)
      * Make sure the site is in SFTP mode and note the Host, Username and Port
4. Add an SSH Key to Pantheon
    * If you have not added your SSH keys to pantheon follow instructions here: [https://pantheon.io/docs/ssh-keys](https://pantheon.io/docs/ssh-keys)
5. Back in VS Code
    * Use the keyboard shortcut: `cmd + shift + p` or `ctrl + shift + p`
    * ![SFTP: Config](https://user-images.githubusercontent.com/1696357/110531335-4854c500-80d0-11eb-9100-3a85e2747240.png)
    * Then type `SFTP: Config`
    * A file should open that looks like:
    * ![sftp config file](https://user-images.githubusercontent.com/1696357/110531477-73d7af80-80d0-11eb-812a-f25c0ce83dd7.png)
    * Using the values from the Pantheon Site Dashboard Set:
      * Host
      * Username
      * Port
    * Set the `remotePath` to `/code/`
      * Note that if you want to open a specific part of the repo, you can change this to map to the part of the repo you want to edit specifically
    * Save the file
    * Your VS code is configured to push a file to your patheon site when you save the file.
      * You can now write some code, on the first file you save of your coding session and it will ask for your pantheon password. Subsequent file saves will just automatically push to your remote dev server. You may need to re-enter your password if your session expires.
      * You may need to clear your Drupal cache but you should be able to see your changes on the pantheon site
6. Happy Coding!

### Remote w/ vim & rclone
1. Install [https://rclone.org/](https://rclone.org/)
2. Configure rclone sftp [remote](https://rclone.org/sftp/)
    * `rclone config`
    * Follow the interactive instructions to set up an “sftp” remote.
    * It’s possible to leave the password blank and set rclone to use ssh-agent. Ensure that your public key is configured in your Pantheon account.
3. Map a binding for copying the current buffer to the remote site. In the line below 20201208 is the name of my sftp remote. I am running vim from the root of the git repository, and that is important so that the paths match from local to remote. The :w\| is for saving the current buffer before calling the rclone copy command.

```
:map ,t :w\|:!rclone copy % 20201208:/code/%:h<cr>
```

## Feature/Bugfix

### How-To

1. Ensure local codebase is in sync with remote pantheon site (if using remote dev)
2. Checkout feature or bugfix branch (locally)
3. Write code and commit concise descriptive message
4. Create PR and resolve any issues that arise
5. Merge into master
6. All remote developers on the project will need to resync with master at some point
7. Onto the next Feature/Bugfix
8. Merge forked Repo into Master Repo

### Example
1. Remote Devs: Now that your local codebase is in sync with the code on the Pantheon server, we can begin to develop a Feature or Bugfix.
    * If you are unsure if you are in sync. Delete your Pantheon site, pull down master locally: `git checkout master` then `git pull origin master`.
    * Then redo the Remote setup starting with step 3
2. To create a new feature: `git checkout -b feature/newfeature`. Or for a bugfix: `git checkout -b bugfix/fxndoesntwork`
    * Use a unique descriptive name when creating your branch
3. Write code and test on pantheon server or locally
    * Write code and test on pantheon server or locally… and on and on etc...
    * Once the code is ready add the files and commit them to the repo
      * `git add .` then `git commit -m "good commit msg"`
4. Create a PR and resolve any issues that arise
    * Finally push the changes to the remote branch: `git push`
    * Navigate to your forked github repository in your web browser
    * Click the “Pull requests” tab:
    * ![Pull request tab](https://user-images.githubusercontent.com/1696357/110534065-81426900-80d3-11eb-9bd1-5b6615ba2547.png)
    * Click “New pull request” button:
    * ![New Pull Request button](https://user-images.githubusercontent.com/1696357/110534279-b9e24280-80d3-11eb-8e6f-0c54a17f5906.png)
    * Click the “compare” button, select your branch and click “Create pull request”:
    * ![Compare: master button](https://user-images.githubusercontent.com/1696357/110534279-b9e24280-80d3-11eb-8e6f-0c54a17f5906.png)
      * If the PR cannot be merged via the ui, locally run these commands
        * `git checkout master` then `git pull origin master` then `git checkout {workingbranch}` then `git merge master`, resolve any merge conflicts, then `git push`
        * Check that PR can now be merge via the UI
    * Share the pull request with other developers working on that forked repository and begin to review the diff.
    * Revolve any issues, once approved merge PR into master. (By clicking the button on the PR in the browser)
    * Any developers working on that forked repo will eventually need to update their working branch.
      * `git checkout master` then `git pull origin master` then `git checkout {workingbranch}` then `git merge master`
        * Note: remote devs could get in a tricky sync situation here. But if we dont let branches get too stale, it won’t be bad.
    * Onto the next story.
5. Project is ready to deploy or merge into master custom upstream
    * After all commits are in master, check to see if your forked repo is behind on commits, if so: `git pull https://github.com/ucsc/site-template-drupal.git master`.
      * Resolve any merge conflicts and push to forked repo
    * Create a new pantheon site from the forked custom upstream and test all the features etc.
    * On a forked repo, when creating a PR you must select the base repo and branch as well as the head repo and branch:
    * ![Comparing Changes](https://user-images.githubusercontent.com/1696357/110535419-1abe4a80-80d5-11eb-9e96-fb59e8e140b4.png)
      * We would probably add a semantic version to this PR’s title
    * Create the PR, resolve issues, merge into master custom upstream
      * Tag master with semantic version (this might not be a developer task, but a task of someone who has access to the master custom upstream repo)
    * Now any sites created from the master custom upstream can apply all the new commits.
