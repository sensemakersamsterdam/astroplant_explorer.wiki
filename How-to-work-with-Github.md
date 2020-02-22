# How to share

### GitHub
If you want to contribute you will do so on GitHUb. To do this GitHub and Sensemakers Amsterdam need to know whom you are.  So you'll need a GitHUub account. If you already have one, great.  And if you still need one [GitHub's subscribe](https://github.com/join) page will help you. Please make sure you pick a decent password. And it won't harm to enable two factor security too. If you have an account you can [update security here](https://github.com/settings/security). Don't forget to create a recovery option for your 2FA.

You will use the `git` command line tool to access the GitHub Astroplant Explorer repository from the command line on your RasPi and your PC. If you have enabled 2FA your GitHub password won't work for `git`; you'll need to [create and use a Personal Access Token.](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line)

### Git
Now you have your GitHub account and your Personal Access Token, you will need to install `git`.  You will need it on your Astroplant Explorer's RasPi and if you also use a PC or Notebook with a nice Python editor, you will need git on there as well.  Since git is quite common for development, it may already be present on your machine(s). To verify type `git --version` from a command window.  When `git`  reports a version number, you already have it; but if you don't remember installing it, it may be a good idea to re-install to get the last version. So if you don't have `git` or want to upgrade, please follow [these instructions for Linux/Mac/WI
ndows](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). For the RasPi use the Linux/Debian procedure.

### Fork
To maintain your own Astroplant Explorer code with your modification and additions, and maintain this independently from all others, you need to create your own linked copy of the official Sensemakers Astroplant Explorer repository. You will own this copy so you can do what you like. The copy stays linked to Sensemaker's repository.  Using this link you can pull bug fixes, upgrades, other contributors creations and more from the Sensemakers repository. And the other way around, Sensemakers can pull your contributions into the official repository.

So, how to make a fork:
*  If you haven't logged on to GitHub, please do.  On the upper right of this web-page you can see if you are already logged-in. And if not there is a log-in button there
*  Next open [Sensemakers' Astroplant Explorer repository](https://github.com/sensemakersamsterdam/astroplant_explorer).
*  At the top-right you will see these buttons: ![Watch_Fork_Button](images/watch_fork_button.PNG).
   *  If you see the Watch button, please press it to get news about the official repository. If it shows Unwatch, you are already watching.
   * If you see the Star button and you like the Astroplant Explorer repo, please press the button. If it says Unstar, you are already liking the repo.
   * Now the fork:
        * First click the **number** right to the Fork button. This shows a list of all existing forks. If your GitHub User Name is already in the list, you have created a fork in the past. No need to create a new one. Just press the name of your repository on the right hand side of your user name in the list and you will teleport right to your own fork's web-page.
        * If you don't have fork yet, just press the **Fork** button.  GitHub may ask you where to create the fork; select your own username if this happens. And presto - GitHub will create your own fork and teleport you there. 

So, now you have your very own copy...<br/>And somewhat below the top of the page the difference between Sensemaker's official repo and yours is shown: ![diff-bar](images/fork_behind.PNG)<br/>There are various ways to re-synchronise your fork to Sensemaker's. This and more is discussed in [[repository synchronisation]].

# Repository (re-)synchronisation
### Sync your fork against Sensemaker's official repo
Sorry, **work in progress**.  But have a look here: [Syncing-your-fork-to-the-original-repository](https://github.com/KirstieJane/STEMMRoleModels/wiki/Syncing-your-fork-to-the-original-repository-via-the-browser).

If you are **100% sure** that an old fork has never been used or sensibly changed and you do not have dependent clones on your local machines it may be easiest to just permanently toss away your own copy and then fork again.

 ## Links
[learn azure: inleiding tot versiebeheer met git](https://docs.microsoft.com/nl-nl/learn/paths/intro-to-vc-git/)