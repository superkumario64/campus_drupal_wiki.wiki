# Overview
## Architecture
![pantheon developer workflow architecture](https://user-images.githubusercontent.com/1696357/110527046-5b18cb00-80cb-11eb-93ff-64f97582283a.jpg)
UC Santa Cruz uses GitHub and Pantheon to develop and host campus Drupal sites. Sites are created in Pantheon from an upstream repository in GitHub. Production sites are created in Pantheon from the main custom upstream repository in GitHub and development sites are created from forks of the main custom upstream repository.

This design enables developers to test out changes to the main custom upstream without having to make commits to it directly. This, in turn, enables developers to perform isolated testing and development without the risk of damaging or affecting production resources.