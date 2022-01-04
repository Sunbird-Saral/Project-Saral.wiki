![Git Branching Strategy](https://github.com/Sunbird-Saral/Project-Saral/blob/v1-develop/images/Git%20Guidelines.jpg)


1. Make sure **long-lived branches** (eg. main, develop, master) in git repo are identified. These are the branches where established and quality checked source code is maintained.

2. Based on Project if the team have admin access, block direct commit and push permissions to **long-lived branches**. This will help in enforcing Pull Request and review process. This will minimize potential code overwrites/conflicts.

3. Teams should always create a **feature/** or **bugfix/** sub-branches from **long-lived branches** to work on features or bug fixes. Also during their unit testing, developers need to ensure the latest code from long-lived branches are pulled from time to time and merged with their changes.

4. Once the feature or bugfix is unit tested, raise a PR(Pull Request) to long-lived branches(eg. main, develop, master) for review.

5. Reviewer or tester to whom the PR(Pull Request) is assigned needs to validate the following. In future, we can also plan to automate some of these steps using tools like [sonarqube](https://www.sonarqube.org/)
   * Coding standards are followed.
   * Any security risks with the coding
   * Does the code meet functional and non-functional requirements

6. Reviewer needs to do peer review and testing if possible to double-check the code quality and fitment before approving and merging code to **long-lived branches**.

7. Once the PR(Pull Request) gets merged from a **feature/** or **bugfix/** branch to **long-lived branches**, make sure feature/ or bugfix/ are deleted.

8. Once a set of features are bugfixes are regression tested on a long-lived branch say **develop/**, make sure a release is cut and a tag is created for the same. This helps in having milestone code bases for future reference and maintenance for a given release.

9. For project milestone releases, fill in details of the release and attach related artefacts that are not maintained in GitHub (eg. binary files, documents etc.) in the Assets section if GitHub release. Refer [Sunbird-Saral Beta4 release notes](https://github.com/Sunbird-Saral/Project-Saral/releases/tag/v1.0.0-beta.4) 

10. For any maintenance on a given release , create maintenance branches from release tags with naming convention **<release version>_<client/impl name>_maint**. This can be used for implementation and release specific maintenance. Example: **v1.0.0_odisha_maint**

Refer [Git Branching model](https://nvie.com/posts/a-successful-git-branching-model/)