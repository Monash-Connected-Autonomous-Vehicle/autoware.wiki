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

# Discussions

- Please use Github Discussions as much as possible so that your questions are shared with the rest of the team (chances are, if you're thinking it, other people are too!). 
- Limit DMs to non-software related problems/questions.
- Ensure your notification settings are appropriately configured

