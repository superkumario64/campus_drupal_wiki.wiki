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

