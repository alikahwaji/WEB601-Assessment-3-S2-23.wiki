# Environment

Our development environment will be Visual Studio Code.

# Frameworks

We will be using the MERN stack for this project.
- MongoDB: will give us a flexible backend to store data about the ecommerce web service.
- Express: will handle our API calls for navigating the website and using sales functionality.
- React: is a front-end framework that will make developing the user interfaces much easier.
- Node.js: will handle the connections between the API, server and frontend.


# Style Guide

Our style guide will be based off Airbnb's JavaScript Style Guide: [style guide](https://github.com/airbnb/javascript).

# Communication

We have decided to use Slack as our primary digital communication, along with the discussions tab in GitHub.
We will have in-person meetings during class when possible.

# Branching Strategy.

We have decided to base our git flow off the following model:

| Branch Type   | Naming Example              | Purpose & Description                                                                                                        |
|---------------|-----------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **main**      | `main`                      | The production branch. Code here is live in production. No direct commits; only merges or fast-forwards from other branches. |
| **develop**   | `develop`                   | Main development branch. Serves as an integration branch for features. Merged into `main` for releases.                      |
| **feature**   | `feature/new-checkout-flow` | For every new feature or improvement. Branched from `develop`, and merged back into `develop` once complete.                 |
| **release**   | `release/1.2.0`            | Created from `develop` for a new release. No new features, only bug fixes and documentation updates. Merged to `main` & `develop`. |
| **hotfix**    | `hotfix/1.2.1-missing-images` | For emergency fixes applied directly to production. Branched from `main`, then merged back to both `main` and `develop`.    |
| **bugfix**    | `bugfix/cart-issue`        | Specific to bug fixes. Essentially treated the same as feature branches.                                                     |
| **chore**     | `chore/update-dependencies`| Tasks that neither add a feature nor fix a bug, e.g., dependency updates or refactoring. Treated like feature branches.       |


