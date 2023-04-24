## Do I have git installed in my computer?

Open your terminal, and type `git version`. If you don't have git, install it from [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

## I don't think I have a Github account!

No problem. You can register [here](https://docs.github.com/en/get-started/signing-up-for-github/signing-up-for-a-new-github-account). Remember your username and email

## Configure your git setup

To set your global username/email configuration:
Open the command line.

Set your username (use the Github username):
`git config --global user.name "FIRST_NAME LAST_NAME"` 

Set your email address (use the email address your Github account is using):
`git config --global user.email "MY_NAME@example.com"`

## Connecting Git and GitHub:

We want to connect Git and Github so that changes we made locally (in our computer) can be pushed to github (and shared with others) from the command line. There are a few ways to do that. Here, we will focus on using an SSH key to securely interact with Github. 

_This pipeline has been tested on a macOS Monterey_

### What is an SSH key? 

An SSH key is an access credential for the SSH (secure shell) network protocol. It can be used as an alternate way to identify yourself that doesn't require you to enter you username and password every time when interacting with something remote (such as github)

"SSH uses a pair of keys to initiate a secure handshake between remote parties. The key pair contains a public and private key. The private vs public nomenclature can be confusing as they are both called keys. It is more helpful to think of the public key as a "lock" and the private key as the "key". You give the public 'lock' to remote parties to encrypt or 'lock' data. This data is then opened with the 'private' key which you hold in a secure place." Extracted from [here](https://www.atlassian.com/git/tutorials/git-ssh) 

### Generating an SSH key and linking it to Github account:

Github has an excellent tutorial on this topic:
1. First, [check for existing SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys)
2. If you don't have any or you want to create a new key, click here to[Generate a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent). Follow steps 1-3
3. [Add SSH key to SSH agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent). The ssh-agent is responsible for holding private keys. In addition to holding private keys it also brokers requests to sign SSH requests with the private keys so that private keys are never passed around unsecurely. Extracted from [here](https://www.atlassian.com/git/tutorials/git-ssh)
4. Finally, [add a newly created ssh key to your github account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account). You will be copying the public key onto github

### Test SSH connection

Go [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection) and follow steps 1-3.

If everything worked, you should get a message that looks like: 

" Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access. "


## Working with repositories

### Cloning repositories

- Github allows you to clone repositories using different protocols. We will be using SSH
<img width="401" alt="image" src="https://user-images.githubusercontent.com/74140759/234084694-dde30b0b-8da8-49a7-b060-16097b74959c.png">
 
`git clone git@github.com:nih-megcore/nih_to_mne.git`

### Installing repositories using pip

If the repository you are trying to clone can be installed through, say, pip install, then you can use the https route: 
`pip install git+https://github.com/nih-megcore/nih_to_mne`
or the ssh route:
`pip install git+ssh://git@github.com/nih-megcore/nih_to_mne.git`

### Creating a repository on github, and syncing it with git

Upstream branches define the branch tracked on the remote repository by your local remote branch. 
We can set it for this to be done automatically:
`git config --global push.autoSetupRemote true`

1. Create a new repository on Github with a README.md file
2. In your laptop, go to a directory where you have files you want to add to your newly created repository. Ensure there is no existing git repository in that directory
3. In the terminal:

`git init` to initialize a repository

`git remote add origin git@github.com:AmaiaBA/testytest.git` tell git what the origin of the repository is

`git pull origin main`, where 'origin' is the repo, 'main' is the branch

`echo "add text to README file" >> README.md`

`git commit -m "first commit"`

`git push`


