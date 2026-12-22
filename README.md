# PlaywrightAmazonTask: Amazon.eg add-to-cart automation

[![UI tests](https://github.com/momagdinayel/PlaywrightAmazonTask/actions/workflows/tests.yml/badge.svg)](https://github.com/momagdinayel/PlaywrightAmazonTask/actions/workflows/tests.yml)
![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-1.66-2EAD33?logo=playwright&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-7.13-FF7F00)
![ExtentReports](https://img.shields.io/badge/ExtentReports-5.1-blue)

A Playwright for Java UI test (Page Object Model, TestNG) for [amazon.eg](https://www.amazon.eg/). It switches the site to English, browses to **Video Games**, filters and sorts the results, adds every item priced below 15,000 EGP to the cart, and compares the sum of those prices with the total it reads back.

## What it covers

| # | Test | Checks |
|---|------|--------|
| 1 | `LoginPageTest.loginPageNavigationTest` | Language switch, All menu > See all > Video Games > All Video Games, free-shipping and New filters, sort by price high to low, add items under 15,000 EGP to the cart, choose Cash on Delivery, and compare the collected prices with the page total |

## Tech stack

- **Playwright for Java 1.66.1** (Chromium, Firefox, WebKit, Chrome and Edge channels)
- **TestNG 7.13** with a suite XML (`testng_regressions.xml`), driven by Surefire 3.5.6
- **ExtentReports 5.1.2** (Spark HTML report with screenshots) through a TestNG listener
- **Lombok 1.18.48** for the page object
- Page Object Model, with per-thread `Playwright`, `Browser`, `BrowserContext` and `Page` in `PlaywrightFactory`
- **GitHub Actions** CI and a **Jenkinsfile**

## Project structure

```
src
├── main/java/com/qa/opencart
│   ├── constants/AppConstants.java
│   ├── factory/PlaywrightFactory.java      # browser start-up, config, screenshots
│   ├── listeners/ExtentReportListener.java # ExtentReports TestNG listener
│   └── pages/LoginPage.java                # page object (locators and actions)
└── test
    ├── java/com/qa/opencart
    │   ├── base/BaseTest.java
    │   └── tests/LoginPageTest.java
    └── resources
        ├── config/config.properties        # browser, url, headless
        └── testrunners/testng_regressions.xml
```

## Run it

You need JDK 21+, Maven 3.9+ and internet access. Install the Playwright browser once:

```bash
mvn exec:java -e -D exec.mainClass=com.microsoft.playwright.CLI -D exec.args="install --with-deps chromium"
```

Then:

```bash
# headed (opens a browser window)
mvn clean test

# headless, as in CI
mvn clean test -Dheadless=true
```

The browser comes from the suite XML (`chromium`); `config.properties` holds the URL and a default for `headless`. `-Dheadless=true` overrides the file. Headless runs use a 1920x1080 viewport so Amazon serves the desktop layout. The `username` and `password` keys in `config.properties` are commented out and empty; no credentials are needed.

## Reports

| Report | Location |
|--------|----------|
| ExtentReports (Spark) | `build/TestExecutionReport.html` |
| Screenshots | `screenshot/` |
| Surefire / TestNG | `target/surefire-reports/` |

On CI these are uploaded as the **test-reports** artifact of each run.

## Notes and known limitations

- **The live test currently fails on amazon.eg**, headed and headless. After the modernization it passes the language switch and opens the All menu, then times out waiting for the `See all` entry (`//div[normalize-space()='See all']`): Amazon has changed that markup. The test and its assertions were left as they are; the locators need updating against the current site.
- Amazon often shows a "Continue shopping" bot interstitial or a cookie banner to automated browsers, and results vary by IP and region. Some runs stop on that page instead.
- Because of that, the CI workflow compiles the code, installs Chromium and runs the suite, but the live run is **informational**: a failing run adds a warning and the reports instead of failing the workflow.
- Surefire is kept on 3.5.6 because 3.6+ removed `suiteXmlFiles`, which this project uses to load the TestNG suite XML.

## Changelog

- **2026-12**: modernized to Java 21, Playwright 1.66.1, TestNG 7.13 and ExtentReports 5.1.2. Added a `-Dheadless=true` flag (and a `headless` config default), declared Lombok explicitly (the old transitive one does not compile on current JDKs), fixed `String.valueOf(ElementHandle)` being used as a selector, refreshed the Jenkinsfile, added GitHub Actions CI and a `.gitignore`, and rewrote this README.
- **2024-02**: first version.
