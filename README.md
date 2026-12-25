<div align="center">

# Selenium Infographics

### Java • Selenium • TestNG • Page Object Model • Extent Reports

<p>
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Selenium-4.44.0-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium" />
  <img src="https://img.shields.io/badge/TestNG-7.12.0-25A162?style=for-the-badge" alt="TestNG" />
  <img src="https://img.shields.io/badge/POM-Page%20Object%20Model-6C5CE7?style=for-the-badge" alt="Page Object Model" />
  <img src="https://img.shields.io/badge/Extent-Reports-8E44AD?style=for-the-badge" alt="Extent Reports" />
</p>

<p>
  <strong>Visual, step-by-step infographics for building a hybrid Selenium framework — in the order you learn and build it.</strong>
</p>

<p>
  <a href="https://github.com/Sameer-Programmer/EndtoEndJavaSeleniumPhase1HybridFramworkOpenCart"><img src="https://img.shields.io/badge/Framework-OpenCart%20Hybrid%20Framework-00A98F?style=flat-square" alt="OpenCart hybrid framework" /></a>
  <img src="https://img.shields.io/badge/Infographics-12%20Files-FF6F00?style=flat-square" alt="12 infographics" />
</p>

</div>

---

## Contents

- [How to use this collection](#how-to-use-this-collection)
- [Learning order](#learning-order)
- [Infographic index](#infographic-index)

## How to use this collection

These infographics explain the pieces of the [OpenCart hybrid Selenium framework](https://github.com/Sameer-Programmer/EndtoEndJavaSeleniumPhase1HybridFramworkOpenCart), in framework-building order: configuration first, then setup, page objects, Excel data, reporting, and retries. File names start with `01`–`12` so the GitHub file list itself reads top-to-bottom as a syllabus. Read them in number order the first time; afterwards, jump straight to the number you need.

## Learning order

```text
Configuration          01 Prerequisites → 02 FileReader/Properties → 03 Dotenv
Setup                  04 BaseClass (browser init) → 05 BasePage (POM)
Test data              06 ExcelUtility basics (PDF) → 07 ExcelUtility + DataProvider
Reporting              08 TestNG Listeners → 09 ExtentReportManager line-by-line
                       → 10 ExtentReportManager variables → 11 ExtentReportManager workflow
Reliability            12 RetryAnalyzer + AnnotationTransformer
```

## Infographic index

| # | File | Topic | Learn |
|---|---|---|---|
| 01 | [`01-Framework-Prerequisites-and-Responsibilities.png`](01-Framework-Prerequisites-and-Responsibilities.png) | Framework prerequisites and responsibilities | Why `.env` + `config.properties` + `ConfigReader` + `BaseClass` exist, and who does what |
| 02 | [`02-Java-FileReader-and-Properties.png`](02-Java-FileReader-and-Properties.png) | Java FileReader and Properties | Reading `config.properties`, `load()`, and why `close()` matters |
| 03 | [`03-Java-Dotenv-configure-ignoreIfMissing-load.png`](03-Java-Dotenv-configure-ignoreIfMissing-load.png) | Dotenv `configure().ignoreIfMissing().load()` | Each call in the chain, and the `.env` present vs missing scenarios |
| 04 | [`04-BaseClass-Browser-Initialization-and-Setup.png`](04-BaseClass-Browser-Initialization-and-Setup.png) | BaseClass browser initialization | `@BeforeClass` setup flow, multi-browser launch, teardown |
| 05 | [`05-BasePage-and-Page-Object-Model.png`](05-BasePage-and-Page-Object-Model.png) | BasePage and the Page Object Model | `PageFactory.initElements(driver, this)` and `@FindBy` initialization |
| 06 | [`06-ExcelUtility-Reading-Excel-with-Apache-POI.pdf`](06-ExcelUtility-Reading-Excel-with-Apache-POI.pdf) | ExcelUtility with Apache POI (PDF) | `getRowCount`, `getCellCount`, `getCellData` — row/column index rules |
| 07 | [`07-ExcelUtility-and-DataProvider-Connection.png`](07-ExcelUtility-and-DataProvider-Connection.png) | ExcelUtility + DataProvider connection | Excel → ExcelUtility → `@DataProvider` → `@Test` full flow |
| 08 | [`08-TestNG-Listeners-Complete-Guide.png`](08-TestNG-Listeners-Complete-Guide.png) | TestNG Listeners complete guide | `ITestListener` methods, registration in `testNg.xml`, adapter vs interface |
| 09 | [`09-ExtentReportManager-Line-by-Line-Explanation.png`](09-ExtentReportManager-Line-by-Line-Explanation.png) | ExtentReportManager line by line | Every method (`onStart` → `onFinish`) of the report listener |
| 10 | [`10-ExtentReportManager-Variables-Explained.png`](10-ExtentReportManager-Variables-Explained.png) | ExtentReportManager variables | `sparkReporter` vs `extent` vs `test` — what each variable owns |
| 11 | [`11-ExtentReportManager-Team-Workflow.png`](11-ExtentReportManager-Team-Workflow.png) | ExtentReportManager team workflow | The report lifecycle as a team story: setup → pass/fail/skip → finish |
| 12 | [`12-TestNG-RetryAnalyzer-and-AnnotationTransformer.png`](12-TestNG-RetryAnalyzer-and-AnnotationTransformer.png) | RetryAnalyzer + AnnotationTransformer | Automatic retries (2 retries / 3 attempts) attached to every `@Test` |

---

<div align="center">

**Learn in order: 01 → 12**

</div>
