Welcome to the Web_Automation_Framework2 wiki!

---

A robust and scalable **Automation Testing Framework** built with support for reporting, test data management, parallel execution, utilities, CI/CD integration, and sample usage examples.

---

## 📊 1. Reporting

The framework supports multiple reporting mechanisms to give complete visibility into test execution:
* **Batch file (`.bat`)** to auto-generate reports
* **TestNG Extent Reports** (HTML rich reporting)
* **Allure Reports**
* **Cucumber Reports**
* **JUnit Reports**
* **Email Integration** — automated sending of test reports after execution

---

## 📁 2. Test Data Management

Supports flexible test data input formats:
* **Single Excel File Input** (centralized test data)
* **Other file types** including *images*, *PDFs*, and more
* Easily adaptable to CSV, JSON, or Properties if required

---

## 🧪 3. Test Design Capabilities

Built with powerful test execution support:
* **Parallel Test Execution**
* **Cross-Browser Testing**
* **Retry Logic for Failed Tests**
* **Regular Test Execution Modes**
* **TestNG Listeners** for enhanced execution control

---

## 🌐 4. WebDriver / Manager

The framework supports browser drivers with automated management:
* **WebDriverManager integration**
* Configurable browser options (Chrome, Firefox, Edge, etc.)
* Capability to set headless mode, custom flags, and SSO extensions

---

## 🧰 5. Utilities (Utils)

Reusable utility classes included:
* **Common Methods** (generic wrappers & reusable actions)
* **Hooks / Setup & Teardown**
* **Properties Reader** (config reader)
* **Excel Utilities** (read/write)
* **Email Utilities**
* **SSO Chrome Extension loader**

---

## 🔁 6. CI/CD Integration

* Preconfigured **GitHub/GitLab pipeline compatibility**
* Support for test execution in CI with reports publishing

---

## 📘 7. Sample Code Usage

Includes working examples demonstrating:
* How to write tests
* How to call utilities
* How to use WebDriverManager
* TestNG XML for parallel runs