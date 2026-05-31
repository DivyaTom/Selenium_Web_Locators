# 🔍 Selenium Web Locators — Login Page Practice

![Java](https://img.shields.io/badge/Java-Selenium-blue)

## 📖 About
This project demonstrates how to locate web elements on a **Login Page** using various Selenium WebDriver locator strategies in Java. It is intended as a beginner-to-intermediate practice exercise to strengthen element identification skills.

## 🧰 Tech Stack
- `Java` — Programming language
- `Selenium WebDriver` — Browser automation
- `ChromeDriver / GeckoDriver` — Browser driver
- `TestNG / JUnit` — Test framework (optional)
- `Maven` — Dependency management

## 📂 Project Structure
\`\`\`
selenium-locators-practice/
├── src/
│   └── test/
│       └── java/
│           └── LoginPageTest.java
├── pom.xml
└── README.md
\`\`\`

## 🔎 Locator Strategies Covered
- `By.id()` — Locate by element ID
- `By.name()` — Locate by name attribute
- `By.className()` — Locate by CSS class
- `By.tagName()` — Locate by HTML tag
- `By.linkText()` — Locate by exact link text
- `By.partialLinkText()` — Locate by partial link text
- `By.cssSelector()` — Locate using CSS selectors
- `By.xpath()` — Locate using XPath expressions

## 💻 Sample Code
\`\`\`java
// By ID
driver.findElement(By.id("username")).sendKeys("admin");

// By Name
driver.findElement(By.name("password")).sendKeys("password123");

// By CSS Selector
driver.findElement(By.cssSelector("button.login-btn")).click();

// By XPath
driver.findElement(By.xpath("//input[@placeholder='Username']")).sendKeys("admin");
\`\`\`

## 🚀 How to Run
1. Clone the repo: `git clone <repo-url>`
2. Install dependencies: `mvn install`
3. Run tests: `mvn test`

> ⚠️ Make sure your ChromeDriver version matches your installed Chrome browser version.

## 🎯 Learning Outcomes
- Understand different types of Selenium locators
- Practice writing XPath and CSS selectors
- Automate login page interactions using Java
- Handle common web elements like input fields and buttons

## 📝 Author
Created as a self-practice project to learn Selenium WebDriver locator strategies.
