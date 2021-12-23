1. Make sure **long-lived branches** (eg. main, develop, master) in git repo are identified. These are the branches where established and quality checked source code is maintained.

2. Based on Project if the team have admin access, block direct commit and push permissions to **long-lived branches**. This will help in enforcing Pull Request and review process.

3. Teams should always create a feature/ or bug/ sub-branches from **long-lived branches** to work on features or bug fixes. Also during their unit testing, developers need to ensure the latest code from long-lived branches are pulled from time to time and merged with their changes.

4. Once the feature or bugfix is unit tested, raise a PR(Pull Request) to long-lived branches(eg. main, develop, master) for review.

5. Reviewer or tester to whom the PR(Pull Request) is assigned needs to validate the following. In future, we can also plan to automate some of these steps using tools like [www.sonarqube](https://www.sonarqube.org/)
   * Coding standards are followed.
   * Any security risks with the coding
   * Does the code meet functional and non-functional requirements

6.