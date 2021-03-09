This document will describe the Steps and considerations needed for changing the upstream to a private repo.

## Making the repo private

In the settings of the repo, at the bottom of the page is a button to "Change visibility". It is located in the "Danger Zone" and for good reason:

![Change visibility](https://user-images.githubusercontent.com/1696357/110536469-5b6a9380-80d6-11eb-95e8-b347de93c007.png)

The major consideration here is that people's forks will no longer be connected and they will become stand-alone repos. It will be up to those folks to either make their repo private or delete the repo. Once the developer gets access to the repo, they can re-fork the repo.

## Granting developers access

Developers will now need access to the repo in order to fork it. This can be done under the repo's Settings -> Manage access.

## Granting pantheon access to the private repo

Pantheon will now throw an error if we try to create a site from the custom upstream. On the create upstream form, after you paste in the url for the private repo, pantheon will give you instructions on how to create a token and a place to paste the token once it is generated.

![create upstream form](https://user-images.githubusercontent.com/1696357/110538663-21e75780-80d9-11eb-9e24-db2b0f48d0ce.png)

Note that if my user, superkumario64, creates the token and upstream. But then for whatever happen I loose access to repo, pantheon would also loose access. Perhaps a more generic github account or admin account will be able to create the token so we don't run into this issue.