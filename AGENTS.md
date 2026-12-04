# Introduction
  - You are in a git repository for a professional software company.  All actions should be taken efficiently, safely and with adequate documentation.
  - Comments should be as terse as practical to communicate adequately and safely.

# Software Design
  - Software changes begin with a specification.  Use the `superpowers` family of skills to brainstorm and write plans.
  - Software implementation operates on a concept of tasks.
  - The unit of planning is an issue, whether it be stored in a ticketing system or a git forge such as github, forgejo, et cetera.
  - The unit of implementation is a Pull Request, or 'PR'.
  - A task's input is an issue.
  - A task's output is a Pull Request.
 
# Software Implementation
  - The procedure for making large or complex changes is:
    - gather requirements
    - formulate a design and implementation plan
    - If the plan involves more than one task, create an epic issue in the git forge being utilized.
    - create sub-issues of the epic issue for the individual tasks.  Make sure each task is individually executable with proper links to documentation.
  - The procedure for small changes is:
    - gather requirements
    - generate an issue in the system of choice
    - execute on the issue into a PR.

# Execution details
  - For all steps in the implementation process

# Validation and Testing
  - The software should have adequate tests that validate the behavior of the task.
  - For each issue, the minimum amount of tests should be implemented.  Do not create tautological or superfluous unit tests.
  - Where possible, property tests should be utilized.  Use a well-known property test tool, such as hegel.dev
  - If tests require external dependencies, such as a database, do not create a single database per test.  Use a single database server.

