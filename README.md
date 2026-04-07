# QA Automation SaaS Framework

Portfolio-ready QA automation project demonstrating **UI + API + database validation** for a SaaS-style application. The repository is designed to look like a practical senior-level contribution rather than a collection of isolated scripts.

## Why this repo is useful

This project mirrors the kind of work expected from a Senior QA Engineer / Automation Architect:

- UI automation using **Selenium WebDriver** and **Page Object Model**
- API automation using **REST Assured**
- Backend data validation using **SQL against H2**
- Centralized configuration and reusable utilities
- CI/CD execution using **GitHub Actions** and a sample **Jenkinsfile**
- Smoke, regression, and negative-path coverage patterns

## Business narrative you can use

This framework simulates enterprise quality validation for a modern SaaS platform where releases require validation across:

1. **UI behavior**
2. **API responses and contracts**
3. **Backend data integrity**
4. **Pipeline execution in CI/CD**

That is exactly the story hiring teams want to see for senior QA automation roles.

## Tech stack

- Java 17
- Maven
- TestNG
- Selenium WebDriver
- WebDriverManager
- REST Assured
- H2 Database
- GitHub Actions
- Jenkins

## Project structure

```text
qa-automation-saas-framework/
├── src/test/java/com/portfolio/ui/pages
├── src/test/java/com/portfolio/ui/tests
├── src/test/java/com/portfolio/api/tests
├── src/test/java/com/portfolio/db/tests
├── src/test/java/com/portfolio/utils
├── src/test/resources
├── .github/workflows
├── docs
├── Jenkinsfile
├── pom.xml
└── README.md
```

## Sample scenarios included

### UI
- Successful login validation
- Locked-out user negative-path validation
- Inventory smoke verification

### API
- Positive login/authentication validation
- Negative login validation for missing password
- User lookup validation
- Paged response verification

### Database
- Seeded dataset creation in H2
- Record count validation
- Status distribution validation

## Public demo systems used

To keep the portfolio easy to run and demonstrate, the framework uses public demo endpoints:

- UI demo: `https://www.saucedemo.com`
- API demo: `https://reqres.in/api`
- DB demo: in-memory H2 database

## How to run locally

### Prerequisites
- Java 17+
- Maven 3.9+
- Chrome browser installed

### Run the full suite

```bash
mvn clean test -Dheadless=true
```

### Run a specific test class

```bash
mvn -Dtest=LoginTest test
```

## What to customize before uploading to GitHub

1. Replace `<your-username>` in `docs/application-link-blurb.txt`
2. Update the author section below
3. Optionally add screenshots of GitHub Actions runs and test reports
4. Add a repository description in GitHub:  
   `Enterprise QA automation framework for UI, API, DB validation with CI/CD integration`

## Recommended GitHub description

**Enterprise QA automation framework demonstrating UI, API, DB validation and CI/CD-ready test execution for SaaS platforms.**

## Suggested application text

A ready-to-paste summary is included here:

`docs/application-link-blurb.txt`

## Future enhancements you can add later

- Playwright version of the UI suite
- Dockerized test execution
- Allure reporting
- FHIR/HL7 healthcare API examples
- Contract testing with JSON schema validation
- Parallel execution and environment profiles

## Author

**Ponnani Subramanian Ananthanarayanan**  
Senior QA Automation Architect | SaaS | Healthcare | Data Platforms
