Welcome to the Ski-Resort-Dashboard wiki!

This wiki will act as a source of documentation for the project as well as a place to jot down my thoughts when I am building the application. Here I'll be recording the overall software development process as well as UI, front-end, and backend design and implementation.

# Release Documentation
I will be using Git tags to version the project and mark releases. I will be using GitHub's release feature create releases and release notes. For now I plan to do manual release notes as I don't believe the changes will be large enough to warrant automated release notes. 

## Tagging Scheme
I will be using semantic versioning as the main tagging scheme. Since this is a web application and doesn't really adhere to the main criteria that [SemVer](https://semver.org/) requires, I will have somewhat of a custom versioning scheme for when to bump the different version types. 

### Major Version
This is for when a major feature is implemented. For the initial site, this will be when I complete the Home Page and Resort Page with all of the UI complete for both pages. In the future it might be when a brand new page is added to the site or a complete overall is done on one of the pages.

### Minor Version
This will be for major changes within a particular feature. For instance, either adding a new endpoint with completed functionality or adding a new design to a particular page in the UI. It won't necessarily change how anything behaves on the page or affect the overall user experience, but it is to denote major advances in the implementation of a large feature. I might go through a couple of minor version changes before bumping to a new major version.

### Patch Version
This will be bumped for run of the mill changes, whether its a bug fix or just adding minor implementation details.

## Version Bumping implementation
Ideally I would like to bump the patch version of the project anytime a new PR is merged in with the main branch. It would be great to be able to choose to bump the minor or major versions if I so desire when merging a PR. Not sure what tool I could use to that, maybe GitHub Actions?

### [Semantic Release Github Action](https://github.com/marketplace/actions/action-for-semantic-release)
So it looks like there is a Github Action for this which uses the Semantic Release library. 
[Here](https://github.com/semantic-release/semantic-release/blob/master/docs/usage/configuration.md#existing-version-tags) is a page for implementing semantic release within an existing project. Since Semantic Release uses git tags, I need to update my commit history with git tags as well. More documentation on that is [here](https://git-scm.com/book/en/v2/Git-Basics-Tagging).

### Commit Message
Semantic Release relies on particularly formatted commit messages in order to work. The commit message should have a header and a body. The header contains information to be used by Semantic Release and must be formatted accordingly. Below are some examples of what one would like for different version bumps.

| Commit message                                                                                                                                                                                   | Release type               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------- |
| `fix(pencil): stop graphite breaking when too much pressure applied`                                                                                                                             | ~~Patch~~ Fix Release      |
| `feat(pencil): add 'graphiteWidth' option`                                                                                                                                                       | ~~Minor~~ Feature Release  |
| `perf(pencil): remove graphiteWidth option`<br><br>`BREAKING CHANGE: The graphiteWidth option has been removed.`<br>`The default graphite width of 10mm is always used for performance reasons.` | ~~Major~~ Breaking Release <br /> (Note that the `BREAKING CHANGE: ` token must be in the footer of the commit) |

More information on the commit message format can be found [here](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format). The 'pencil' in the parentheses represents the scope of the change. It's optional but I am thinking of using it to help categorize commits. I believe the following categories would work well for this field:
* scraper - anything pertaining to the scraping of data, either the schedulers or the scrapers themeselves
* data - changes to the DAO or and how we store data
* pipeline - this would encompass the controllers and models used to transfer data around
* display - any changes to the views or front-end code associated with them
* Infrastructure - anything involving the build and release cycle as well as deploying to production

