# Github

## Conventions

- [PEP8 Python conventions](https://peps.python.org/pep-0008/) (Custom line length is an option) by [Ruff](https://github.com/astral-sh/ruff) linter 
- Documentation: File header, docstrings, references, maintainers and editors


### Commits

We will be using the [conventional commit specification](https://www.conventionalcommits.org/en/v1.0.0/) as a reference on how to write proper commit messages. Read it in it's entirety before making contributions. 

As a rough guideline, what we expect is for commits to be prefixed with a type, followed by a colon and space, followed by a description. For example:

- `feat: added sensing.py launch file`
- `fix: added missing dependency to dependencies.xml`

Make sure your descriptions are useful.


### Branching

- Branches will be prefixed with the stack/category it revolves around, followed by the specific package you are working in, followed by the task/issue being worked on
- Separate these with a forward slash
- Use lower camel case for branching names

For example
- `sensing/pointcloud_preprocessor/implement_pcl2_concatenation`
- `localization/launch/configure_loc_launch`

## Discussions

- Please use Github Discussions as much as possible so that your questions are shared with the rest of the team (chances are, if you're thinking it, other people are too!). 
- Limit DMs to non-software related problems/questions.
- Ensure your notification settings are appropriately configured

# MCAV Workshop PC Usage

Can we please make sure that we are all using our respective accounts for Github, Google, Slack, etc.

## Github
We will be using only SSH keys on the MCAV PCs from now on.

1. Generate an SSH key
`cd ~/.ssh/github
ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/mcav/.ssh/id_rsa): /home/mcav/.ssh/github/{YOUR_NAME}`
It's up to you if you want to protect the ssh key with a password.
put $YOUR_NAME as your first name in lower case.

[2. Add the SSH key to your Github Account
](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account#adding-a-new-ssh-key-to-your-account)

3. change-user script
We have made a script located at ~/admin/change-user to help ease switching between different Github accounts on the local PC.
Whenever you need to push/pull/fetch/commit, or if you're using git make sure you do the following on the local PC:
`change-user ${YOUR_NAME}`

As long as $YOUR_NAME is the same as the name of the ssh file you made, then git should have switched to using your respective Github SSH key!
(the script is only on the beast as this is the most common PC used. Feel free to put it on other PCs if needed)
![image](https://github.com/Monash-Connected-Autonomous-Vehicle/autoware/assets/45161987/d47a26e8-3471-4a50-b319-154face44fa7)

