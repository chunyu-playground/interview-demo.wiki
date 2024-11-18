# Introduction
This article shows you how to create a GitHub Workflow to automatically convert a markdown file to PDF and HTML for presentation.

# Steps
1. **Create a GitHub Repository**
2. **Enable read and write permissions for GitHub Workflow**
* Settings -> Actions (in left panel) -> General -> Enable "Read and write permissions" under Workflow permissions -> Save
3. **Configure YAML file for GitHub Actions**
* Actions -> set up a workflow yourself -> copy and paste [the template](https://raw.githubusercontent.com/KoharaKazuya/marp-cli-action-gh-pages-template/refs/heads/main/.github/workflows/publish-gh-pages.yml) in Edit new file -> change the last line `publish_dir: ./` to `publish_dir: ./test` -> Start commit -> Commit new file
4. **Clone the repository locally on your pc**
5. **Create a test folder and add a test markdown file**
6. **Add, commit, and push your changes to GitHub**
7. **Verify a new branch gh-pages is created and PDF and HTML are generated under the branch**
8. **Navigate to the URL to see the live page of HTML**
* The URL will be `http://<username>.github.io/<repository>/<markdown name>.html`
9. **Change the source directory of the markdown file in YAML file (we have finished the test; it's time for the release version)**
* `.github/workflows` -> edit YAML file -> change the last line `publish_dir: ./test` to `publish_dir: ./public`
10. **Create a folder called public and a markdown file of your slide on your pc**
11. **Add, commit, and push your changes to GitHub**
12. **Verify gh-pages again to check PDF and HTML are properly generated**
13. **Continue to edit your markdown file and repeat the step 11 and 12**

# Result
An example slide will be https://chunyu-playground.github.io/interview-demo/presentation.html