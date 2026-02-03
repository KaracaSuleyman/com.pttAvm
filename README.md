# pttAVM Test Automation Framework 🛒📦

[![Java](https://img.shields.io/badge/Language-Java-orange.svg)](https://www.oracle.com/java/)
[![Selenium](https://img.shields.io/badge/Web-Selenium-green.svg)](https://www.selenium.dev/)
[![Cucumber](https://img.shields.io/badge/Framework-Cucumber-brightgreen.svg)](https://cucumber.io/)
[![Maven](https://img.shields.io/badge/Build-Maven-blue.svg)](https://maven.apache.org/)
[![TestNG](https://img.shields.io/badge/TestRunner-TestNG-yellow.svg)](https://testng.org/)

A professional, scalable, and maintainable **End-to-End (E2E) Test Automation Framework** developed for the **pttAVM** platform. This project demonstrates best practices in quality assurance by integrating UI automation with a behavior-driven approach.

## 🚀 Framework Architecture

This framework is built on the **Page Object Model (POM)** and **Behavior-Driven Development (BDD)** patterns. This ensures that tests are easy to read, write, and maintain over time.

- **BDD (Cucumber):** Scenarios are defined in Gherkin, bridging the gap between technical and non-technical stakeholders.
- **Page Object Model:** Each web page is represented as a class, encapsulating locators and interactions.
- **Parallel Execution:** Configured to run multiple tests simultaneously to reduce execution time.
- **Config Management:** Centralized configuration for different environments (Stage, Test, Prod) and browser types.

## 🛠 Tech Stack

* **Programming Language:** Java 17+
* **Automation Library:** Selenium WebDriver
* **BDD Framework:** Cucumber (Gherkin)
* **Test Runner:** TestNG
* **Build Tool:** Maven
* **Reporting:** Allure Report / Extent Reports

[Image of Page Object Model and BDD framework architecture]

## 📁 Project Structure

```text
com.pttAvm
 ├── src/test/java
 │    ├── step_definitions  # Business logic for Gherkin steps
 │    ├── runners           # Cucumber TestRunner settings
 │    ├── pages             # Web element locators and page actions
 │    └── utils             # Driver factory, Config reader, and Browser utilities
 ├── src/test/resources
 │    ├── features          # Scenario files (.feature)
 │    └── configuration.properties # Global parameters
 └── pom.xml                # Dependency and plugin management
