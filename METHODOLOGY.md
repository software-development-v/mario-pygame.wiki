### Introduction

Our team has decided to adopt the Scrum methodology for our project. Scrum is an agile framework that allows us to work collaboratively and iteratively towards our project goals. The following guidelines and events have been defined and agreed upon by the team:

### Roles

#### Non-Core Roles

* **Carlos Pammo:** Stakeholder
* **Denis Gandarillas Delgado:** UI / UX Designer
* **Victor Alejandro Cespedes Cartagena:** Assets Manager

#### Core Roles

* **Jose Manuel Morales Patty:** Scrum Master | DevOps | Developer
* **Denis Gandarillas Delgado:** Team Lead | Developer
* **Daniel Espinoza Escalera:** Product Owner | Developer
* **Victor Alejandro Cespedes Cartagena:** Developer
* **Jheremy Tancara Zambrana:** Software Architect | Developer
* **Jefersson Coronel Lavadenz:** Developer

### PRD

* **Date:** 14/05/2023
* **Time:** 3 pm - 5 pm

### Grooming Session 

* **Date:** 16/05/2023
* **Time:** 3 pm - 4:30 pm

### Sprint Planning 

* **Schedule:** Every Sunday at 7 pm
* **Sprint Planning Sprint 0:** Duration 2 and half hours.

### Stand-Ups 

* **Frequency:** Twice a week
* **Days:** Tuesday and Thursday
* **Time:** 10 am - 10:30 am

### Retrospectives 

* **Schedule:** Every Saturday after the demo
* **Time:** 10:15 am - 11:15 am

### Team Building 

* **Date:** Friday, June 7th
* **Time:** To be determined at the end of the term

### Pocker Planing

Our team decided to use 'Pocker Planning' for the estimation of effort for each ticket within the 'Sprint Planning' these will have by default an estimated time for the completion of the tasks according to the estimated values within the Fibonacci progression:

* 1 - 6 hours
* 2 - 12 hours
* 3 - 1 day
* 5 - 36 hours
* 8 - 2 day
* 13 - 60 hours

### Team Rules

* Raise a flag at least 5 hours in advance and with a visible and tangible intent.
* No absenteeism or arriving 20 minutes late to class without an excuse will be one absence, 5 absences will be a pizza for the team.
* Each programmer is in charge of selecting the ticket or tickets to be worked in each sprint, always in order of priority.
* If the programmer takes more than 70 percent of the estimated time for a ticket it should raise a flag.
* Each ticket status change must be documented in the task comments in taiga.
* The maximum value for estimating a task is 13 in poker planning.
* Do not get ahead of the sprint, everything must start on Mondays at 9 am.
* Every friday from 8 pm start the sprint code freeze
* From the time each programmer is assigned a ticket his ticket estimate time runs

### Team Stand-Ups

[Link](https://miro.com/app/board/uXjVNwrI7_g=/?share_link_id=414180887138)

### Conventions

#### Commit Convention

To ensure a clean and readable commit history, we follow the commit convention described below. To commit your changes husky will run a pre commit hook to help you have the best commit message possible. To see more about the commit convention and the tool used, please visit [https://commitizen-tools.github.io/commitizen.](https://commitizen-tools.github.io/commitizen.)

#### Python Convetions

This document outlines the coding and naming conventions for this project.    
Please adhere to these guidelines when contributing.

**Coding Conventions**

We follow the    
Pyright strict style guide: [https://github.com/microsoft/pyright/blob/main/docs/configuration.md](https://github.com/microsoft/pyright/blob/main/docs/configuration.md)    
for our coding conventions. Here are some key points:

* Use 4 spaces per indentation level.
* Lines should be limited to 79 characters.
* Use blank lines to separate functions and classes, as well as large blocks of code inside functions.
* When possible, put comments on a line of their own.
* Use docstrings for all public modules, functions, classes, and methods.
* Imports should be on separate lines.

**Naming Conventions**

* **Variables:** Use a lowercase single letter, word, or word. Separate words with underscores to improve readability (e.g., \`my\_variable\`).
* **Functions:** Use a lowercase word or words. Separate words by underscores to improve readability (e.g., \`my\_function\`).
* **Classes:** Start each word with a capital letter. Do not separate words with    
 underscores. This style is called Camel Case (e.g., \`MyClass\`).

**File and Directory Conventions**

* Use lowercase letters and separate words with underscores (e.g.,    
 \`my\_directory\`, \`my\_file.py\`).
* Keep the file and directory names relevant to their purpose.
* Avoid using numbers in files and directory names unless necessary.

**Asset Naming Conventions**

* Use lowercase letters and separate words with hyphens (e.g., \`my-asset.png\`).
* Keep the asset names relevant to their content or usage.
* Avoid using spaces and special characters in asset names.

### Continuous Integration (CI) Model

Our CI model uses several GitHub Actions to ensure code quality, enforce branch naming conventions, and handle semantic versioning and release processes:

* **Branch Name Enforcement:**
* uses: deepakputhraya/action-branch-name@master
* **Semantic Pull Request Checks:**
* uses: amannn/action-semantic-pull-request@v5
* **Commit Message Checker:**
* uses: gsactions/commit-message-checker@v2

Additionally, we implement Semantic Release to manage versioning for different phases of our game development.

### **Code Checks and Testing**

We use the following tools to ensure code quality and run tests:

* **Pytest** for running tests
* **Pyright** for type-checking
* **Black** for code formatting
* **isort** for import sorting

### Pull Request Process

When you are ready to submit your changes, follow these steps:

- You need to commit your changes using the `git commit` command - without a
  message the husky hooks will be in-charge of that.
- You need to create a new branch with a semantic prefix (e.g.,
  `feature/last_name/`, `fix/last_name/`, `docs/last_name/`), the last name of
  the developer and a descriptive name.
- Push your changes to the branch and open a pull request on GitHub.
- Wait for the maintainers to review your pull request.

### Pull Request Review Guidelines

All pull requests will be evaluated based on the following criteria:

#### 1\. Semantic Commits:

* Ensure that commit messages follow semantic commit conventions as agreed upon by the team.

#### 2\. Code Conventions:

* Adhere to all code conventions enforced by Pyright.
* Follow additional coding rules and standards discussed and agreed upon by    
    the team.

#### 3\. Test Execution:

* Run all tests and ensure they pass successfully.
* Use Pytest for running tests.

#### 4\. CI Model and Pipelines:

* The pull request must pass all stages of the Continuous Integration (CI) model and associated pipelines.
* This includes using GitHub Actions for branch name enforcement (\`deepakputhraya/action-branch-name@master\`), semantic pull request checks (\`amannn/action-semantic-pull-request@v5\`), and commit message checking (\`gsactions/commit-message-checker@v2\`).

#### 5\. Task or Feature Completion:

* The pull request should complete the task or feature it is intended to address.

By adhering to these guidelines, we ensure that our codebase remains clean, maintainable, and aligned with our project goals and standards.

### Definition of Ready (DoR)

A user story is considered ready for development when it meets the following criteria:

#### 1\. Acceptance Criteria:

* Clearly defined acceptance criteria for the user story.

#### 2\. Ticket Status:

* The ticket is updated in Trello to reflect its current status.

#### 3\. Communication:

* A message is sent via the agreed communication channel to notify the team.

#### 4\. Guidelines and CI Model:

* The user story complies with all guidelines and the Continuous Integration (CI) model.

### Definition of Done (DoD)

A user story or task is considered done when it meets the following criteria:

#### 1\. Code Merge:

* The code is merged into the main branch.

#### 2\. Code Review:

* The code has been reviewed and approved by at least two maintainers.

### Branch Strategy

To ensure a consistent and organized workflow, we have established a branch naming convention and strategy for our project. This strategy leverages GitHub Actions to enforce branch naming rules and ensure all branches follow a specified pattern.

#### Conventional Branch Name

We use a GitHub Action to enforce branch naming conventions. The action checks branch names against a predefined regex pattern and validates the branch name based on the allowed prefixes, ignoring specific branch names, and ensuring branch name length constraints. Here are the details of our branch naming convention

#### Prefixes and Conventions

Our branch naming strategy follows a specific format and uses prefixes to indicate the purpose of the branch. The naming convention is structured as follows:

* **Format**: \`prefix/name/description\`
* **prefix**: Indicates the type of work being done.
* **name**: Provides the last name of the developer in charge of the ticket.
* **description**: A brief description of the branch's purpose.

#### Allowed Prefixes

The following prefixes are allowed and must be used at the beginning of branch names:

* **feature**: Used for new features or enhancements.
* **stable**: For stable branches ready for release.
* **fix**: For bug fixes.
* **chore**: For routine tasks or maintenance.
* **docs**: For documentation updates.
* **feat**: An alternative for feature branches.
* **build**: For changes that affect the build system or external dependencies.
* **ci**: For continuous integration changes.
* **test**: For testing changes.
* **refactor**: For code refactoring.
* **perf**: For performance improvements.

#### Ignored Branches

The following branch names are ignored by the convention check and do not need to follow the naming rules:

* **main**
* **stage**
* **develop**

#### Length Constraints

Branch names must adhere to the following length constraints:

* **Minimum Length**: 4 characters
* **Maximum Length**: 120 characters

By following this branch naming strategy, we ensure clarity and consistency in our workflow, making it easier to understand the purpose and context of each branch. This strategy also integrates seamlessly with our Continuous Integration (CI) model, enhancing our overall development process.    
 

### Git Flow

![](https://media-protected.taiga.io/attachments/7/6/9/a/b6a019b0e7d3b2d611639bcea50819a95968b5e088c262853275e791b519/git-flow.png?token=ZkrtdQ%3AC96HcC3wTJq7g0s_H0qffTTetYMoN-o7xSk66rrd5A7cc-udGMbNuX1vI0f7XBa_kLjK9OTUSBClZiNOOa2DPg#_taiga-refresh=wikipage:2812640)

Our Git Flow strategy ensures a smooth and organized development process, facilitating collaboration and efficient feature integration. Here is a detailed overview of our Git Flow:

#### Develop Branch

* The \`develop\` branch is the primary branch where all developers collaborate.
* All new features, fixes, and improvements are developed in this branch.

#### Branch Creation

* Developers create new branches from the \`develop\` branch following our branch naming strategy.
* Each branch must adhere to the naming conventions using the specified prefixes and format.

#### Branch Strategy

* \-Format: \`prefix/name/description\`
* \`prefix\`: Indicates the type of work (e.g., feature, fix, chore).
* \`name\`: The last name of the developer in charge of the ticket.
* \`description\`: Brief description of the branch's purpose.  
\- Allowed prefixes include: feature, stable, fix, chore, docs, feat, build, ci, test, refactor, perf.

#### Pull Requests and Merging

**1\. Feature Development:**

* Developers work on their branches and, upon completion, create a pull request (PR) to merge their branch into the \`stage\` branch.

**2\. Testing:**

* The \`stage\` branch serves as the integration branch where all features are tested throughout the week.
* Features and fixes are merged into \`stage\` and undergo thorough testing to ensure stability and functionality.

**3\. Sprint Completion:**

* At the end of each sprint, the \`stage\` branch is merged into the \`main\` branch.
* This merge signifies the completion of the sprint and the release of a new version of the application.

#### Release Process

* The \`main\` branch is updated weekly at the end of each sprint.
* A new release is created from the \`main\` branch, incorporating all the tested and approved features and fixes.

By following this Git Flow, we ensure that our development process is well-structured and efficient. This strategy helps us maintain a clean and stable codebase, enabling regular releases and continuous improvement.

### Conclusion:

By following the Scrum framework and adhering to these defined events, we aim to ensure effective communication, continuous improvement, and successful project delivery. Each team member is expected to actively participate in these events and contribute to the collective progress of the project.