### Contribution Guidelines for The Open Process Library

Welcome to The Open Process Library! We are excited to have you contribute to our vendor-agnostic library for process automation. To ensure a smooth and effective collaboration, please follow these contribution guidelines.

### 1. Getting Started

#### 1.1. Code of Conduct
Please read and adhere to our [Code of Conduct](link-to-code-of-conduct).

#### 1.2. Project Scope
The Open Process Library aims to provide reusable, standardized, and vendor-agnostic components for process automation. Contributions should align with this goal.

#### 1.3. Fork the Repository
Start by forking the repository to your GitHub account.

```sh
git clone https://github.com/your-username/open-process-library.git
cd open-process-library
```

### 2. Creating an Issue

#### 2.1. Search for Existing Issues
Before creating a new issue, check if a similar issue already exists.

#### 2.2. Open a New Issue
If no similar issue exists, open a new issue using the appropriate template:
- **Bug Report**
- **Feature Request**
- **Documentation Improvement**

### 3. Making Changes

#### 3.1. Branch Naming Convention
Create a new branch for your work. Use descriptive names for your branches, specifying the component type and the nature of the change (process automation logic or HMI visualization):

- **Component Type**: Describe the component (e.g., `sensor`, `actuator`, `hmi`).
- **Nature of Change**: Specify if it’s process automation logic or HMI visualization.
- **Description**: Brief description of the change.

Format:
- **Process Automation Logic**: `logic/<component-type>/<short-description>`
- **HMI Visualization**: `hmi/<component-type>/<short-description>`

Examples:
- For a new temperature sensor module logic: `logic/sensor/temp-module`
- For an update to the HMI for a valve: `hmi/valve/update-display`

```sh
# Example for process automation logic
git checkout -b logic/sensor/temp-module

# Example for HMI visualization
git checkout -b hmi/valve/update-display
```

#### 3.2. Code Style
Follow the coding standards and style guide provided in the repository. Ensure your code is clean, readable, and well-documented.

### 4. Writing Tests

#### 4.1. Unit Tests
Write unit tests for your code. Ensure all tests pass before submitting a pull request.

#### 4.2. Test Coverage
Aim for high test coverage to maintain the integrity of the library.

### 5. Documentation

#### 5.1. Update Documentation
Update the documentation to reflect your changes. This includes updating README files, code comments, and any relevant tutorials or examples.

### 6. Committing Changes

#### 6.1. Commit Message Guidelines
Write clear and concise commit messages. Follow the conventional commit format:

```
type(scope): subject
```

Types:
- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation changes
- **style**: Code style changes (white-space, formatting, etc.)
- **refactor**: Code refactoring
- **test**: Adding or updating tests
- **chore**: Maintenance tasks

Example:

```
feat(sensor): add new temperature sensor module
```

#### 6.2. Commit Your Changes
Commit your changes with a descriptive message.

```sh
git add .
git commit -m "feat(sensor): add new temperature sensor module"
```

### 7. Pushing Changes

Push your changes to your forked repository.

```sh
git push origin logic/sensor/temp-module
# or
git push origin hmi/valve/update-display
```

### 8. Creating a Pull Request

#### 8.1. Open a Pull Request
Go to the original repository and open a pull request (PR) from your branch.

#### 8.2. PR Description
Provide a detailed description of your changes. Link to any related issues and provide context for the reviewers.

### 9. Review Process

#### 9.1. Respond to Feedback
Be responsive to feedback and make necessary changes. The maintainers will review your PR and may request modifications.

#### 9.2. Merge Approval
Once approved, your PR will be merged by a maintainer.

### 10. Post-Merge

#### 10.1. Clean Up
After your PR is merged, you can delete your branch.

```sh
git branch -d logic/sensor/temp-module
# or
git branch -d hmi/valve/update-display
```

#### 10.2. Stay Updated
Pull the latest changes from the main repository to keep your fork up to date.

```sh
git checkout main
git pull upstream main
```

### Conclusion

Thank you for contributing to The Open Process Library! Your efforts help us build a robust, vendor-agnostic resource for the process automation community. If you have any questions, feel free to reach out to the maintainers.

---

These guidelines provide a structured approach to contributing to The Open Process Library, ensuring consistency and quality across contributions. The inclusion of branch naming conventions specific to component types and the nature of the change (process automation logic or HMI visualization) helps maintain clarity and organization within the repository.