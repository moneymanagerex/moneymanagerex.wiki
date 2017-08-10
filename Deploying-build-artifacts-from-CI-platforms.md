# Deploying build artifacts from CI platforms

There are ready to use [Travis] and [AppVeyor] scripts distributed with MMEX sources. They can be used not only by offical MMEX repo but by all interested developers too.

These scripts cover deployment part too. Artifacts build on CI platform can be distributed (aka deployed):
* from Travis to [GitHub Releases]
* from Travis to [packageloud] (only deb or rpm packages)
* from AppVeyor to [GitHub Releases]

There are many additional possibilities for [Travis][Travis deploy] or [AppVeyor][AppVeyor deploy] not currently used in MMEX sources.

## Secret tokens

To upload any files to target platform user must have account created and authenticate using credentials. Hosting platforms offer plain password or secure tokens authorization. Access level can be granted to all account functions or to store files only.

For security reason passwords or tokens cannot be stored in the same place as open-source files (i.e. git repo). They can be stored in public place only after encryption with PKI so only designated person can decrypt it.
CI platform allows to mark some user data as secure and never displays it in logs, webpages etc.

Possibility to have multiple separate tokens dedicated to different project or propouses and ability to revoke them is main tokens advantage over passwords.

## Branch vs repo configuration

Secure encrypted passwords/tokens can be assigned to specific branch, version etc. or be used globally in the repo.
Second approach is better for deploy scenario and is preferred way for building and publishing MMEX artifacts.

Each user can have his own credentials for the given repo configured and all users can share the same build script in this scenario. All MMEX repo clones created by users are pre-configured to start building on free public CI platforms and deploy artifacts.

Here are the requirements:
1. User must [clone git repo] preserving [travis.yml] and [appveyor.yml] scripts  
   These scripts cannot:
   1. have hard-coded user and repository names
   2. store hard-coded authorization tokens from specific user
2. User must create own account on CI platform
3. User can authorize CI platform to create webhooks to automatically start jobs on git push or must start CI manually
4. User must create won account on target hosting platform
5. User must get authorization token from target hosting platform
6. User must configure CI platform to use secure encrypted tokens for deployment

***Warning: appveyor.yml must be corrected - it uses hard-coded token now!***

## Configuration HOWTO

### Travis

1. Login and select repository (crate account and attach git repo earlier)
2. Click `More options` button on the right and select `Settings`  
   or  
   Navigate to `https://travis-ci.org/USER/REPO/settings` URL
3. Scroll to [`Environment Variables`][Travis tokens] section
4. Enter `GitHub_auth_token` into name field and GitHub token into value field
5. Check if *Display value in build log* option is set to `OFF` and click `Add` button
6. Enter `PACKAGECLOUD_TOKEN` into name field and packagecloud token into value field
7. Check if *Display value in build log* option is set to `OFF` and click `Add` button

Values are encrypted with specific Travis repo private key and can be decrypted by Travis
worker for this user and repo combination only.

### AppVeyor

1. Login and select repository (crate account and attach git repo earlier)
2. Click `SETTINGS` on the middle of the screen below repo name
3. Select `Environment` from left side menu  
   or  
   Navigate to `https://ci.appveyor.com/project/USER/REPO/settings/environment` URL
4. Click `Add variable` link
5. Enter `GitHub_auth_token` into name field and GitHub token into value field
6. Click on the :lock: lock icon on the right to *toggle variable encryption*
7. Click `Save` button at the bottom of the page

### GitHub

1. You must [clone git repo] and [verify your email address][GitHub email] at GitHub before
2. Login and go to https://github.com/settings/tokens to [manage tokens][GitHub tokens]
3. Click `Generate new token` button and confirm password
4. Put some descriptive text like *deployment from Travis* into
   `Token description` field
5. Select `public_repo` scope **only**
6. Click `Generate token` button at the bottom of the page
7. Copy displayed token to the CI platform - its value cannot be displayed later!
8. You can regenerate lost token using `Edit` button on this page
   and then `Regenerate token`

GitHub token is connected to specific user not repo.

### packagecloud

1. Login (crate account and repo earlier)
2. Click on the avatar in upper right corner to open menu
2. Select `API token` from left side menu  
   or  
   Navigate to https://packagecloud.io/api_token
4. Click `copy` button to copy displayed token

Packagecloud token is connected to specific user not repo.

## Working examples

[MMEX Travis builds] |
[MMEX AppVeyor builds] |
[MMEX releases] |
[MMEX deb/rpm repo]

[Travis]: https://travis-ci.org/dashboard
[AppVeyor]: https://ci.appveyor.com/
[GitHub Releases]: https://help.github.com/articles/about-releases/
[packageloud]: https://packagecloud.io/
[Travis deploy]: https://docs.travis-ci.com/user/deployment/
[AppVeyor deploy]: https://www.appveyor.com/docs/deployment/#overview
[Travis tokens]: https://docs.travis-ci.com/user/environment-variables/#Defining-Variables-in-Repository-Settings
[MMEX Travis builds]: https://travis-ci.org/moneymanagerex/moneymanagerex/branches
[MMEX AppVeyor builds]: https://ci.appveyor.com/project/guanlisheng/moneymanagerex/history
[MMEX releases]: https://github.com/moneymanagerex/moneymanagerex/releases
[MMEX deb/rpm repo]: https://packagecloud.io/moneymanagerex/moneymanagerex
[travis.yml]: https://github.com/moneymanagerex/moneymanagerex/blob/master/.travis.yml
[appveyor.yml]: https://github.com/moneymanagerex/moneymanagerex/blob/master/appveyor.yml
[clone git repo]: https://help.github.com/articles/cloning-a-repository/
[GitHub tokens]: https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/
[GitHub email]: https://help.github.com/articles/verifying-your-email-address