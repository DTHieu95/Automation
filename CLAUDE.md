# CLAUDE.md - AI Assistant Guide for nopCommerce Automation Framework

## Project Overview

This is a **Selenium-based Test Automation Framework** for the **nopCommerce e-commerce platform**. It uses a hybrid architecture combining Page Object Model (POM), Data-Driven Testing, and Factory Pattern to create maintainable, scalable automated tests.

**Project Identity:**
- Group ID: `com.hybrid.bankguru`
- Artifact ID: `com.hybrid.bankguru`
- Version: `0.0.1-SNAPSHOT`
- Target Platform: nopCommerce (both user-facing and admin portals)

## Technology Stack

### Core Technologies
- **Java**: 1.8 (Source & Target)
- **Selenium WebDriver**: 3.141.59
- **TestNG**: 6.14.3
- **Maven**: Build tool & dependency management

### Supporting Libraries
| Library | Version | Purpose |
|---------|---------|---------|
| WebDriverManager | 4.2.2 | Automatic browser driver management |
| ExtentReports | 4.0.9 | Advanced HTML test reporting |
| Allure TestNG | 2.13.5 | Test report generation |
| ReportNG | 1.1.4 | Alternative TestNG reporting |
| JavaFaker | 1.0.2 | Test data generation |
| Log4j | 1.2.16 | Logging framework |
| AspectJ | 1.8.10 | AOP for cross-cutting concerns |
| Jackson | 2.9.4 | JSON processing |
| JodaTime | 2.0 | Date/time operations |
| Owner | 1.0.12 | Configuration management |
| Guice | 4.1.0 | Dependency injection |

## Directory Structure

```
/home/user/Automation/
├── pom.xml                                      # Maven configuration
├── src/
│   ├── main/java/                              # Framework source code
│   │   ├── commons/                            # Core utilities
│   │   │   ├── BaseTest.java                   # Base test class with setup/teardown
│   │   │   ├── CommonFunctions.java            # 143+ utility methods (988 lines)
│   │   │   ├── GlobalConstants.java            # Global constants & timeouts
│   │   │   ├── VerificationFailures.java       # Soft assertion management
│   │   │   ├── TestNGAppender.java             # Logging bridge
│   │   │   └── MethodListener.java             # TestNG listener
│   │   ├── pageObjects/                        # Page Object classes
│   │   │   ├── admin/nopCommerce/              # Admin-side pages (10 files)
│   │   │   │   ├── loginPO.java
│   │   │   │   ├── dashboardPO.java
│   │   │   │   ├── customerSearchPO.java
│   │   │   │   ├── addNewCustomerPO.java
│   │   │   │   ├── editCustomerPO.java
│   │   │   │   ├── addNewAddressPO.java
│   │   │   │   ├── editAddressPO.java
│   │   │   │   ├── productSearchPO.java
│   │   │   │   ├── editProductPO.java
│   │   │   │   └── pageGenerator.java          # Admin page factory
│   │   │   └── user/nopCommerce/               # User-side pages (21 files)
│   │   │       ├── homePO.java
│   │   │       ├── loginPO.java
│   │   │       ├── registerPO.java
│   │   │       ├── customerInfoPO.java
│   │   │       ├── addressPO.java
│   │   │       ├── changePassPO.java
│   │   │       ├── productDetailPO.java
│   │   │       ├── productReviewPO.java
│   │   │       ├── searchPO.java
│   │   │       ├── reviewPO.java
│   │   │       ├── notebookPO.java
│   │   │       ├── computerPO.java
│   │   │       ├── desktopPO.java
│   │   │       ├── wishlistPO.java
│   │   │       ├── shoppingCartPO.java
│   │   │       ├── compareProductPO.java
│   │   │       ├── recentlyViewProductPO.java
│   │   │       ├── checkoutPO.java
│   │   │       ├── orderPO.java
│   │   │       ├── orderDetailPO.java
│   │   │       └── pageGeneratorManager.java   # User page factory
│   │   └── pageUIs/                            # UI locators (XPath/CSS)
│   │       ├── admin/nopCommerce/
│   │       │   ├── baseAdminUI.java            # Base admin locators
│   │       │   └── customerSearchPageUI.java
│   │       └── user/nopCommerce/
│   │           ├── BaseUserUI.java             # Base user locators (40+ selectors)
│   │           ├── homePageUI.java
│   │           ├── registerPageUI.java
│   │           ├── searchPageUI.java
│   │           ├── addressPageUI.java
│   │           ├── checkoutPageUI.java
│   │           ├── orderPageUI.java
│   │           ├── orderDetailPageUI.java
│   │           ├── productDetailPageUI.java
│   │           ├── productReviewPageUI.java
│   │           └── reviewPageUI.java
│   └── test/java/
│       └── nopCommerce/                        # Test classes
│           ├── user.java                       # User-side tests (20+ test methods)
│           └── admin.java                      # Admin-side tests
└── src/test/resources/
    └── runBankGuru${enviroment}.xml            # TestNG suite configuration
```

## Architecture Patterns

### 1. Page Object Model (POM)

**Principle**: Separate page structure from test logic.

**Implementation Pattern**:
```java
// Page Object class extends CommonFunctions
public class homePO extends CommonFunctions {
    WebDriver driver;

    // Constructor receives WebDriver
    public homePO(WebDriver driver) {
        this.driver = driver;
    }

    // Business methods use UI locators from separate UI class
    public boolean isHomePageTitleShow() {
        waitElementVisible(driver, homePageUI.TITLE_HOME_PAGE);
        return isElementDisplayed(driver, homePageUI.TITLE_HOME_PAGE);
    }
}
```

**Key Points**:
- All page objects extend `CommonFunctions` for utility methods
- UI locators stored separately in `pageUIs` package
- Each page object has a constructor accepting `WebDriver`
- Methods represent user actions or verifications

### 2. Factory Pattern

**Purpose**: Centralized page object instantiation.

**User-side Factory** (`pageGeneratorManager.java`):
```java
public class pageGeneratorManager {
    public static homePO getHomePage(WebDriver driver) {
        return new homePO(driver);
    }

    public static loginPO getLoginPage(WebDriver driver) {
        return new loginPO(driver);
    }
    // ... more factory methods
}
```

**Admin-side Factory** (`pageGenerator.java`):
```java
public class pageGenerator {
    public static loginPO getLoginPage(WebDriver driver) {
        return new loginPO(driver);
    }
    // ... more factory methods
}
```

**Usage in Tests**:
```java
homePage = pageGeneratorManager.getHomePage(driver);
loginPage = pageGeneratorManager.getLoginPage(driver);
```

### 3. Dynamic Locator Pattern

**Purpose**: Reduce locator duplication through parameterization.

**UI Locator Definition**:
```java
public class BaseUserUI {
    // Dynamic locator with placeholder
    public static final String HEADER_LINK = "//div[@class='header-links']//a[text()='%s']";
    public static final String FOOTER_LINK = "//div[@class='footer']//a[text()='%s']";
}
```

**Usage in CommonFunctions**:
```java
public String getDynamicLocator(String locator, String... values) {
    return String.format(locator, (Object[]) values);
}

// Used in page objects
clickToElement(driver, getDynamicLocator(BaseUserUI.HEADER_LINK, "Login"));
clickToElement(driver, getDynamicLocator(BaseUserUI.HEADER_LINK, "Register"));
```

### 4. Soft Assertion Pattern

**Purpose**: Continue test execution after assertion failures.

**Implementation** (`BaseTest.java`):
```java
protected boolean verifyTrue(boolean condition) {
    try {
        Assert.assertTrue(condition);
        log.info(" ---------- PASSED ---------- ");
        return true;
    } catch (Throwable e) {
        VerificationFailures.getFailures().addFailureForTest(
            Reporter.getCurrentTestResult(), e
        );
        log.info(" ---------- FAILED ---------- ");
        return false;
    }
}
```

**Available Soft Assertions**:
- `verifyTrue(condition)` - Soft assertTrue
- `verifyFalse(condition)` - Soft assertFalse
- `verifyEquals(actual, expected)` - Soft assertEquals

**Usage**:
```java
verifyTrue(homePage.isHomePageTitleShow());
verifyEquals(homePage.getTitle(), "Expected Title");
```

## Development Workflows

### Test Development Workflow

1. **Identify Test Scenario**
   - User story or test case requirement
   - Determine if user-side or admin-side

2. **Create/Update Page Objects**
   ```
   a. Add UI locators to pageUIs/[admin|user]/nopCommerce/[Page]UI.java
   b. Add business methods to pageObjects/[admin|user]/nopCommerce/[Page]PO.java
   c. Add factory method to pageGenerator[Manager].java if new page
   ```

3. **Write Test Method**
   ```
   a. Add test method to nopCommerce/[user|admin].java
   b. Use @Test annotation
   c. Initialize page objects via factory
   d. Call page object methods
   e. Add verifications
   ```

4. **Run Tests**
   ```bash
   mvn clean test                          # Run with default environment
   mvn clean test -Denviroment=DEV        # Run with specific environment
   ```

### Browser Configuration

**Supported Browsers**:
- `CHROME` - Google Chrome
- `FIREFOX` - Mozilla Firefox
- `EDGE_CHROMIUM` - Microsoft Edge (Chromium)
- `SAFARI` - Safari (macOS only)
- `H_CHROME` - Headless Chrome (1920x1080)
- `H_FIREFOX` - Headless Firefox (1920x1080)

**Configuration** (`BaseTest.java`):
```java
protected WebDriver getBrowserDriver(String browserName, String appURL) {
    BROWSER browser = BROWSER.valueOf(browserName.toUpperCase());
    // Browser setup with WebDriverManager
    driver.manage().timeouts().implicitlyWait(15, TimeUnit.SECONDS);
    driver.get(appURL);
    return driver;
}
```

**Test Execution with Parameters** (TestNG XML):
```xml
<parameter name="browser" value="chrome"/>
<parameter name="url" value="https://demo.nopcommerce.com"/>
```

### Adding New Page Objects

**Step-by-Step Guide**:

1. **Create UI Locator Class**:
   ```java
   // File: src/main/java/pageUIs/user/nopCommerce/newPageUI.java
   package pageUIs.user.nopCommerce;

   public class newPageUI {
       public static final String PAGE_TITLE = "//h1[@class='page-title']";
       public static final String SUBMIT_BUTTON = "//button[@id='submit']";
       // Add more locators...
   }
   ```

2. **Create Page Object Class**:
   ```java
   // File: src/main/java/pageObjects/user/nopCommerce/newPagePO.java
   package pageObjects.user.nopCommerce;

   import commons.CommonFunctions;
   import org.openqa.selenium.WebDriver;
   import pageUIs.user.nopCommerce.newPageUI;

   public class newPagePO extends CommonFunctions {
       WebDriver driver;

       public newPagePO(WebDriver driver) {
           this.driver = driver;
       }

       public String getPageTitle() {
           waitElementVisible(driver, newPageUI.PAGE_TITLE);
           return getElementText(driver, newPageUI.PAGE_TITLE);
       }

       public void clickSubmitButton() {
           waitElementClickable(driver, newPageUI.SUBMIT_BUTTON);
           clickToElement(driver, newPageUI.SUBMIT_BUTTON);
       }
   }
   ```

3. **Add Factory Method**:
   ```java
   // In pageGeneratorManager.java
   public static newPagePO getNewPage(WebDriver driver) {
       return new newPagePO(driver);
   }
   ```

4. **Use in Test**:
   ```java
   // In test class
   newPagePO newPage;

   @Test
   public void TC_01_NewFeature() {
       newPage = pageGeneratorManager.getNewPage(driver);
       String title = newPage.getPageTitle();
       verifyEquals(title, "Expected Title");
   }
   ```

## Coding Conventions

### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Page Object Class | `[PageName]PO.java` | `homePO.java`, `loginPO.java` |
| UI Locator Class | `[pageName]PageUI.java` or `[pageName]UI.java` | `homePageUI.java`, `BaseUserUI.java` |
| Test Class | `[TestArea].java` | `user.java`, `admin.java` |
| Package | lowercase, descriptive | `commons`, `pageObjects`, `pageUIs` |
| Test Method | `TC_[Number]_[Description]` | `TC_01_RegisterSuccess` |
| Variables | camelCase | `firstName`, `lastName`, `email` |
| Constants | UPPER_SNAKE_CASE | `SHORT_TIMEOUT`, `PROJECT_PATH` |
| Factory Class | `pageGenerator[Manager].java` | `pageGeneratorManager.java` |

### File Organization

**Page Objects**:
- One class per page
- Extends `CommonFunctions`
- Constructor accepts `WebDriver`
- Methods represent user actions

**UI Locators**:
- One class per page
- Only static final String constants
- XPath preferred over CSS
- Use dynamic locators with `%s` placeholders

**Test Classes**:
- Extends `BaseTest`
- Declare page objects as class variables
- Initialize driver in `@BeforeClass`
- Clean up in `@AfterClass` (inherited)

### Code Style

**Indentation**: Standard Java (4 spaces or 1 tab)

**Import Organization**:
```java
// 1. Java standard library
import java.util.List;

// 2. Third-party libraries
import org.openqa.selenium.WebDriver;
import org.testng.annotations.Test;

// 3. Project classes
import commons.BaseTest;
import pageObjects.user.nopCommerce.homePO;
```

**Method Organization in Page Objects**:
```java
// 1. Constructor
public homePO(WebDriver driver) { }

// 2. Navigation methods
public void clickToLoginLink() { }

// 3. Action methods
public void enterEmail(String email) { }

// 4. Verification methods
public boolean isHomePageTitleShow() { }

// 5. Getter methods
public String getPageTitle() { }
```

## Key Components

### 1. CommonFunctions.java (988 lines, 143+ methods)

This is the **most critical utility class** providing all Selenium interactions.

**Categories of Methods**:

#### Browser Operations
```java
openPageURL(driver, url)
getPageTitle(driver)
getPageURL(driver)
backToPage(driver)
forwardToPage(driver)
refreshPage(driver)
```

#### Element Waiting (Essential for stability)
```java
waitElementVisible(driver, locator)               // Wait until visible
waitElementInvisible(driver, locator)             // Wait until hidden
waitElementPresence(driver, locator)              // Wait until in DOM
waitElementClickable(driver, locator)             // Wait until clickable
overrideGlobalTimeout(driver, timeOut)            // Change implicit wait
```

#### Element Interaction
```java
clickToElement(driver, locator)
sendKeyToElement(driver, locator, value)
checktoCheckBoxOrRadio(driver, locator)
unCheckCheckBox(driver, locator)
selectDropDownByText(driver, locator, text)
```

#### Element Verification
```java
isElementDisplayed(driver, locator)              // Check if visible
isElementUndisplayed(driver, locator)            // Check if not visible
isElementSelected(driver, locator)               // Check if selected
isElementEnable(driver, locator)                 // Check if enabled
getElementText(driver, locator)                  // Get text content
getAttributeValue(driver, locator, attribute)    // Get attribute value
```

#### Advanced Interactions
```java
hoverElement(driver, locator)                    // Mouse hover
doubleClick(driver, locator)                     // Double click
rightClick(driver, locator)                      // Right click
DragAndDrop(driver, sourceLocator, targetLocator) // Drag and drop
pressKeyToElement(driver, locator, key)          // Keyboard actions
scrollToElement(driver, locator)                 // Scroll to element
```

#### JavaScript Execution
```java
executeForBrowser(driver, javaScript)
clickToElementByJS(driver, locator)
scrollToBottomPage(driver)
scrollToTopPage(driver)
highlightElement(driver, locator)
navigateToUrlByJS(driver, url)
getInnerText(driver)
```

#### Window & Frame Handling
```java
switchToWindowByID(driver, windowID)
switchToWindowByTitle(driver, title)
CloseAllWindowExceptParent(driver)
switchToFrameByElement(driver, locator)
switchToDefaultContent(driver)
```

#### Alert Handling
```java
waitAlertPresence(driver)
acceptAlert(driver)
cancelAlert(driver)
getAlertText(driver)
sendKeyToAlert(driver, value)
```

#### Dynamic Locator Support
```java
getDynamicLocator(locator, values...)            // Format string with values
// Example: getDynamicLocator("//a[text()='%s']", "Login")
```

### 2. GlobalConstants.java

**Purpose**: Centralized configuration values.

```java
public class GlobalConstants {
    public static final String PROJECT_PATH = System.getProperty("user.dir");
    public static final String UPLOAD_FILE_PATH = PROJECT_PATH + "/uploadFiles/";

    // Timeouts
    public static final long SHORT_TIMEOUT = 5;    // 5 seconds
    public static final long LONG_TIMEOUT = 30;    // 30 seconds
}
```

**Usage**:
```java
import commons.GlobalConstants;

// In page objects or tests
waitElementVisible(driver, locator, GlobalConstants.LONG_TIMEOUT);
```

### 3. BaseTest.java

**Purpose**: Foundation for all test classes.

**Key Features**:
- WebDriver initialization
- Browser setup with WebDriverManager
- Soft assertion methods
- Browser cleanup
- Screenshot cleanup

**Key Methods**:
```java
getBrowserDriver(browserName, appURL)    // Initialize driver
verifyTrue(condition)                     // Soft assertion
verifyFalse(condition)                    // Soft assertion
verifyEquals(actual, expected)            // Soft assertion
cleanBrowserAndDriver()                   // Cleanup (called in @AfterSuite)
```

**Usage**:
```java
public class user extends BaseTest {
    @BeforeClass
    @Parameters({"browser", "url"})
    public void beforeClass(String browserName, String appUrl) {
        driver = getBrowserDriver(browserName, appUrl);
        homePage = pageGeneratorManager.getHomePage(driver);
    }
}
```

### 4. VerificationFailures.java

**Purpose**: Track soft assertion failures.

**How it Works**:
- Captures all verification failures during test execution
- Allows test to continue even after assertions fail
- All failures reported at end of test

### 5. MethodListener.java

**Purpose**: TestNG listener for failure management.

**Configuration** (TestNG XML):
```xml
<listeners>
    <listener class-name="commons.MethodListener"/>
</listeners>
```

## Testing Guidelines

### Test Structure

**Standard Test Method Pattern**:
```java
@Test
public void TC_01_TestScenarioName() {
    // 1. Setup/Navigation
    loginPage = pageGeneratorManager.getLoginPage(driver);

    // 2. Action
    loginPage.enterEmail(email);
    loginPage.enterPassword(password);
    loginPage.clickLoginButton();

    // 3. Verification
    homePage = pageGeneratorManager.getHomePage(driver);
    verifyTrue(homePage.isHomePageTitleShow());
}
```

### Test Data Management

**Current Approach**: Test data defined as class variables.

```java
public class user extends BaseTest {
    // Test data variables
    String firstName, lastName, email, password;
    String productName, SKU, quantity, price;

    @BeforeClass
    public void beforeClass(String browserName, String appUrl) {
        driver = getBrowserDriver(browserName, appUrl);

        // Initialize test data
        firstName = "Hieu";
        lastName = "DT";
        email = "hieudt1095@gmail.com";
        password = "Han@123do";
        productName = "Apple MacBook Pro 13-inch";
    }
}
```

**Best Practice**: Consider using JavaFaker for dynamic data generation:
```java
import com.github.javafaker.Faker;

Faker faker = new Faker();
firstName = faker.name().firstName();
email = faker.internet().emailAddress();
```

### Test Execution Order

**Using TestNG Dependencies**:
```java
@Test
public void TC_01_Register() {
    // Registration logic
}

@Test(dependsOnMethods = "TC_01_Register")
public void TC_02_Login() {
    // Login logic using registered credentials
}
```

### Waits Strategy

**Implicit Wait**: Set globally in `BaseTest.java`
```java
driver.manage().timeouts().implicitlyWait(15, TimeUnit.SECONDS);
```

**Explicit Wait**: Use CommonFunctions methods
```java
waitElementVisible(driver, locator);          // Most common
waitElementClickable(driver, locator);        // Before clicking
waitElementInvisible(driver, locator);        // Wait for element to disappear
```

**Wait Order of Operations**:
1. Always wait for element visibility first
2. Then perform action
3. Wait for expected state change

```java
// Good practice
waitElementVisible(driver, homePageUI.LOGIN_BUTTON);
clickToElement(driver, homePageUI.LOGIN_BUTTON);
waitElementVisible(driver, loginPageUI.LOGIN_FORM);

// Bad practice - no waits
clickToElement(driver, homePageUI.LOGIN_BUTTON);  // May fail if element not ready
```

## Common Tasks for AI Assistants

### 1. Adding a New Test Case

**Task**: Add test for user logout functionality

**Steps**:
```java
// 1. Identify required page objects (already exist or need creation)
// 2. Add test method to appropriate test class

@Test
public void TC_XX_LogoutSuccess() {
    // Navigate to customer info (assuming already logged in)
    customerInfoPage = pageGeneratorManager.getCustomerInfoPage(driver);

    // Click logout link
    customerInfoPage.clickToLogoutLink();

    // Verify redirected to home page
    homePage = pageGeneratorManager.getHomePage(driver);
    verifyTrue(homePage.isHomePageTitleShow());
}
```

### 2. Fixing a Failing Test

**Diagnostic Steps**:
1. Check if locator is still valid (UI may have changed)
2. Check if wait is sufficient
3. Check if test data is valid
4. Review logs for error messages

**Common Fixes**:
```java
// If element not found -> Update locator in UI class
public static final String LOGIN_BUTTON = "//button[@id='login-button']";  // Old
public static final String LOGIN_BUTTON = "//button[@class='btn-login']";  // New

// If element not clickable -> Add explicit wait
waitElementClickable(driver, homePageUI.LOGIN_BUTTON);
clickToElement(driver, homePageUI.LOGIN_BUTTON);

// If stale element -> Re-find element or add wait
waitElementVisible(driver, locator);  // Forces re-finding element
```

### 3. Adding Support for a New Page

**Example**: Add "My Downloads" page

```bash
# Files to create/modify:
1. src/main/java/pageUIs/user/nopCommerce/downloadPageUI.java
2. src/main/java/pageObjects/user/nopCommerce/downloadPO.java
3. src/main/java/pageObjects/user/nopCommerce/pageGeneratorManager.java (add factory method)
4. src/test/java/nopCommerce/user.java (add tests)
```

**Implementation**:

```java
// 1. downloadPageUI.java
package pageUIs.user.nopCommerce;

public class downloadPageUI {
    public static final String PAGE_TITLE = "//div[@class='page-title']//h1";
    public static final String DOWNLOAD_LINK = "//a[@class='download-link']";
    public static final String NO_DOWNLOADS_MESSAGE = "//div[@class='no-data']";
}

// 2. downloadPO.java
package pageObjects.user.nopCommerce;

import commons.CommonFunctions;
import org.openqa.selenium.WebDriver;
import pageUIs.user.nopCommerce.downloadPageUI;

public class downloadPO extends CommonFunctions {
    WebDriver driver;

    public downloadPO(WebDriver driver) {
        this.driver = driver;
    }

    public String getPageTitle() {
        waitElementVisible(driver, downloadPageUI.PAGE_TITLE);
        return getElementText(driver, downloadPageUI.PAGE_TITLE);
    }

    public boolean isNoDownloadsMessageDisplayed() {
        waitElementVisible(driver, downloadPageUI.NO_DOWNLOADS_MESSAGE);
        return isElementDisplayed(driver, downloadPageUI.NO_DOWNLOADS_MESSAGE);
    }

    public void clickDownloadLink() {
        waitElementClickable(driver, downloadPageUI.DOWNLOAD_LINK);
        clickToElement(driver, downloadPageUI.DOWNLOAD_LINK);
    }
}

// 3. Add to pageGeneratorManager.java
public static downloadPO getDownloadPage(WebDriver driver) {
    return new downloadPO(driver);
}

// 4. Use in test class
downloadPO downloadPage;

@Test
public void TC_XX_VerifyDownloadPage() {
    downloadPage = pageGeneratorManager.getDownloadPage(driver);
    verifyEquals(downloadPage.getPageTitle(), "My downloads");
    verifyTrue(downloadPage.isNoDownloadsMessageDisplayed());
}
```

### 4. Debugging Locator Issues

**Problem**: Element not found or interaction failing

**Solutions**:

```java
// 1. Verify locator in UI class
// Check in browser DevTools that XPath/CSS returns element

// 2. Check for dynamic content
// If element loads dynamically, ensure proper wait
waitElementVisible(driver, locator);

// 3. Check for iframe
// If element is in iframe, switch to it first
switchToFrameByElement(driver, iframeLocator);
clickToElement(driver, elementLocator);
switchToDefaultContent(driver);

// 4. Try JavaScript click if standard click fails
clickToElementByJS(driver, locator);

// 5. Check if element is covered by another element
scrollToElement(driver, locator);
clickToElement(driver, locator);

// 6. Add explicit wait with custom timeout
overrideGlobalTimeout(driver, GlobalConstants.LONG_TIMEOUT);
waitElementVisible(driver, locator);
```

### 5. Refactoring Duplicate Code

**Before**:
```java
// Duplicate login code in multiple tests
public void TC_01_Test() {
    loginPage.enterEmail(email);
    loginPage.enterPassword(password);
    loginPage.clickLoginButton();
    homePage = pageGeneratorManager.getHomePage(driver);
}

public void TC_02_Test() {
    loginPage.enterEmail(email);
    loginPage.enterPassword(password);
    loginPage.clickLoginButton();
    homePage = pageGeneratorManager.getHomePage(driver);
}
```

**After**:
```java
// Create reusable method in loginPO.java
public homePO loginAsUser(String email, String password) {
    enterEmail(email);
    enterPassword(password);
    clickLoginButton();
    return pageGeneratorManager.getHomePage(driver);
}

// Use in tests
public void TC_01_Test() {
    homePage = loginPage.loginAsUser(email, password);
}

public void TC_02_Test() {
    homePage = loginPage.loginAsUser(email, password);
}
```

### 6. Running Specific Tests

**Maven Command Line**:
```bash
# Run all tests
mvn clean test

# Run with specific environment
mvn clean test -Denviroment=DEV

# Run specific test class
mvn test -Dtest=user

# Run specific test method
mvn test -Dtest=user#TC_01_Register

# Run in headless mode (modify TestNG XML)
# Change browser parameter to "h_chrome" or "h_firefox"
```

**TestNG XML Configuration**:
```xml
<suite name="nopCommerce Test Suite">
    <test name="User Tests">
        <parameter name="browser" value="chrome"/>
        <parameter name="url" value="https://demo.nopcommerce.com"/>
        <classes>
            <class name="nopCommerce.user"/>
        </classes>
    </test>
</suite>
```

## Best Practices for AI Assistants

### 1. Understanding Context

**Before Making Changes**:
- Always read the existing page object to understand current implementation
- Check if similar functionality exists elsewhere in the framework
- Verify the page structure by looking at UI locator classes
- Understand test dependencies (some tests depend on others)

### 2. Maintaining Consistency

**When Adding New Code**:
- Follow existing naming conventions exactly
- Match the code style of existing files
- Use the same patterns (Factory, POM, Dynamic Locators)
- Extend `CommonFunctions` for all page objects
- Always separate UI locators from page objects

**Example of Consistent Addition**:
```java
// DO: Follow existing pattern
public class newPagePO extends CommonFunctions {
    WebDriver driver;

    public newPagePO(WebDriver driver) {
        this.driver = driver;
    }

    public void clickSubmitButton() {
        waitElementClickable(driver, newPageUI.SUBMIT_BUTTON);
        clickToElement(driver, newPageUI.SUBMIT_BUTTON);
    }
}

// DON'T: Deviate from pattern
public class NewPage {  // Missing 'PO' suffix, not extending CommonFunctions
    WebDriver driver;

    public void submit() {
        // Directly using Selenium instead of CommonFunctions
        driver.findElement(By.id("submit")).click();
    }
}
```

### 3. Avoiding Common Pitfalls

**Locator Management**:
```java
// DO: Store locators in UI classes
public class homePageUI {
    public static final String LOGIN_LINK = "//a[text()='Login']";
}

// DON'T: Hardcode locators in page objects
public void clickLoginLink() {
    clickToElement(driver, "//a[text()='Login']");  // Bad!
}
```

**Wait Strategy**:
```java
// DO: Always wait before interacting
waitElementClickable(driver, locator);
clickToElement(driver, locator);

// DON'T: Interact without waiting
clickToElement(driver, locator);  // May fail on slow pages
```

**Page Object Returns**:
```java
// DO: Return next page object for method chaining
public loginPO clickToLoginLink() {
    waitElementClickable(driver, homePageUI.LOGIN_LINK);
    clickToElement(driver, homePageUI.LOGIN_LINK);
    return pageGeneratorManager.getLoginPage(driver);
}

// DON'T: Return void when navigation occurs
public void clickToLoginLink() {
    clickToElement(driver, homePageUI.LOGIN_LINK);
}
```

### 4. Code Quality Guidelines

**Method Granularity**:
```java
// DO: Separate methods for each action
public void enterEmail(String email) {
    waitElementVisible(driver, loginPageUI.EMAIL_TEXTBOX);
    sendKeyToElement(driver, loginPageUI.EMAIL_TEXTBOX, email);
}

public void enterPassword(String password) {
    waitElementVisible(driver, loginPageUI.PASSWORD_TEXTBOX);
    sendKeyToElement(driver, loginPageUI.PASSWORD_TEXTBOX, password);
}

// OR: Create a composite method
public homePO loginAsUser(String email, String password) {
    enterEmail(email);
    enterPassword(password);
    clickLoginButton();
    return pageGeneratorManager.getHomePage(driver);
}
```

**Error Handling**:
```java
// DO: Use soft assertions for non-critical verifications
verifyTrue(homePage.isWelcomeMessageDisplayed());  // Test continues if fails

// DO: Use hard assertions for critical verifications
Assert.assertTrue(loginPage.isLoginFormDisplayed());  // Test stops if fails
```

### 5. Documentation

**When Adding Complex Logic**:
```java
// DO: Add comments for complex interactions
public void selectMultipleProductOptions(List<String> options) {
    // Open dropdown
    clickToElement(driver, productPageUI.OPTIONS_DROPDOWN);

    // Select each option (requires checkbox interaction)
    for (String option : options) {
        String dynamicLocator = getDynamicLocator(productPageUI.OPTION_CHECKBOX, option);
        checktoCheckBoxOrRadio(driver, dynamicLocator);
    }

    // Close dropdown
    clickToElement(driver, productPageUI.OPTIONS_DROPDOWN);
}
```

### 6. Test Data Management

**Using Variables**:
```java
// DO: Define test data in @BeforeClass
String email, password, firstName, lastName;

@BeforeClass
public void beforeClass() {
    firstName = "John";
    lastName = "Doe";
    email = "john.doe@example.com";
    password = "Test@123";
}

// BETTER: Use JavaFaker for dynamic data
Faker faker = new Faker();
firstName = faker.name().firstName();
lastName = faker.name().lastName();
email = faker.internet().emailAddress();
password = faker.internet().password(8, 12, true, true);
```

### 7. Handling Framework Updates

**Before Modifying Core Files**:
- `CommonFunctions.java` - Be extremely careful; changes affect all tests
- `BaseTest.java` - Changes affect test initialization
- `GlobalConstants.java` - Safe to add new constants

**When to Add to CommonFunctions**:
- Method will be reused across multiple page objects (3+ uses)
- Method is a generic Selenium operation
- Method improves code reusability

**When NOT to Add to CommonFunctions**:
- Business logic specific to one page
- Application-specific logic

### 8. Debugging Approach

**Systematic Debugging**:
1. **Read Error Message**: Understand what failed
2. **Check Locator**: Verify in browser DevTools
3. **Check Timing**: Add/increase waits
4. **Check Test Data**: Ensure data is valid
5. **Check Test Order**: Ensure dependencies are met
6. **Check Logs**: Review Log4j output

**Adding Debug Information**:
```java
// Temporary debug logging
System.out.println("Current URL: " + getPageURL(driver));
System.out.println("Page title: " + getPageTitle(driver));
System.out.println("Element text: " + getElementText(driver, locator));
```

### 9. Git Workflow

**Commit Guidelines**:
```bash
# Clear, descriptive commit messages
git commit -m "Add login functionality test cases"
git commit -m "Fix product search locator"
git commit -m "Refactor checkout page object methods"

# NOT: Vague messages
git commit -m "Update"
git commit -m "Fix bug"
```

**Branch Strategy**:
- Main development happens on feature branches
- Branch names should be descriptive
- Current branch: `claude/claude-md-mibtuzmy6zplutz8-01S9xZGUVE76WGUsMRVwpxpZ`

### 10. Performance Considerations

**Optimize Test Execution**:
```java
// DO: Reuse browser session for related tests
@BeforeClass  // Setup once
public void beforeClass() {
    driver = getBrowserDriver(browserName, appUrl);
}

@AfterClass  // Cleanup once
public void afterClass() {
    cleanBrowserAndDriver();
}

// DON'T: Open/close browser for each test
@BeforeMethod
public void beforeMethod() {
    driver = getBrowserDriver(browserName, appUrl);  // Slow!
}
```

**Efficient Waits**:
```java
// DO: Use shortest sufficient wait
waitElementVisible(driver, locator);  // Uses implicit wait (15s)

// AVOID: Explicit sleeps
Thread.sleep(5000);  // Always waits 5s, slows tests
sleepInSecond(5);    // Only use for debugging
```

## Common Error Messages and Solutions

### 1. NoSuchElementException

**Cause**: Element not found

**Solutions**:
```java
// Add explicit wait
waitElementVisible(driver, locator);

// Check if locator is correct
// Verify in browser DevTools

// Check if element is in iframe
switchToFrameByElement(driver, iframeLocator);
```

### 2. ElementNotInteractableException

**Cause**: Element exists but can't be interacted with

**Solutions**:
```java
// Wait for element to be clickable
waitElementClickable(driver, locator);

// Scroll to element
scrollToElement(driver, locator);

// Use JavaScript click
clickToElementByJS(driver, locator);
```

### 3. StaleElementReferenceException

**Cause**: Element found but DOM changed

**Solutions**:
```java
// Add wait to re-find element
waitElementVisible(driver, locator);
clickToElement(driver, locator);

// Framework handles this in CommonFunctions methods
```

### 4. TimeoutException

**Cause**: Element not found within timeout period

**Solutions**:
```java
// Increase timeout
overrideGlobalTimeout(driver, GlobalConstants.LONG_TIMEOUT);

// Check if locator is correct
// Element might not be on page

// Check if page is fully loaded
waitForPageLoad(driver);  // If method exists
```

## Maven Commands Reference

```bash
# Clean and compile
mvn clean compile

# Run tests (default environment)
mvn clean test

# Run tests with specific environment
mvn clean test -Denviroment=DEV
mvn clean test -Denviroment=STAGING
mvn clean test -Denviroment=PROD

# Run specific test class
mvn test -Dtest=user
mvn test -Dtest=admin

# Run specific test method
mvn test -Dtest=user#TC_01_Register

# Skip tests
mvn clean install -DskipTests

# Generate reports (if configured)
mvn surefire-report:report

# Clean all generated files
mvn clean
```

## TestNG Configuration

**Environment-Specific XML Files**:
- `runBankGuruDEV.xml` - Development environment
- `runBankGuruSTAGING.xml` - Staging environment
- `runBankGuruPROD.xml` - Production environment

**Configured via**:
```bash
mvn test -Denviroment=DEV  # Uses runBankGuruDEV.xml
```

## Reporting

**Available Reporting Tools**:
1. **ExtentReports** (v4.0.9) - HTML reports with screenshots
2. **Allure** (v2.13.5) - Advanced reporting with history
3. **ReportNG** (v1.1.4) - Enhanced TestNG reports

**Screenshot Location**:
```
/home/user/Automation/screenshotreportNG/
```

## Important Notes for AI Assistants

### Critical Files - Handle with Care

**High Impact Files** (Changes affect entire framework):
- `commons/CommonFunctions.java` - Core utility class
- `commons/BaseTest.java` - Test foundation
- `commons/GlobalConstants.java` - Global configuration

**Medium Impact Files** (Changes affect specific area):
- `pageObjects/*/pageGenerator[Manager].java` - Page instantiation
- `pageUIs/*/BaseUserUI.java` or `baseAdminUI.java` - Shared locators

**Low Impact Files** (Safe to modify):
- Individual page objects (`*PO.java`)
- Individual UI locator classes (`*UI.java`)
- Test classes (`user.java`, `admin.java`)

### When Unsure

**Ask for Clarification**:
- If multiple implementation approaches are possible
- If change might break existing tests
- If you're modifying core framework files

**Provide Options**:
- When suggesting refactoring, show before/after
- When adding features, show minimal vs. comprehensive approach
- When fixing bugs, explain root cause

### Code Review Checklist

Before suggesting code changes, verify:
- [ ] Follows existing naming conventions
- [ ] Separates UI locators from page objects
- [ ] Uses CommonFunctions methods (not raw Selenium)
- [ ] Includes appropriate waits
- [ ] Returns correct page object type
- [ ] Adds factory method if new page object
- [ ] Test data defined in appropriate scope
- [ ] Soft assertions used appropriately
- [ ] No hardcoded waits (Thread.sleep)
- [ ] Consistent with existing code style

## Framework Strengths

✅ **Well-structured** - Clear separation of concerns
✅ **Reusable** - CommonFunctions provide 143+ utility methods
✅ **Maintainable** - Page Object Model with dynamic locators
✅ **Scalable** - Easy to add new pages and tests
✅ **Flexible** - Supports multiple browsers including headless
✅ **Robust** - Soft assertions allow test continuation
✅ **Professional** - Multiple reporting options integrated

## Areas for Potential Enhancement

💡 **Test Data**: Consider external data sources (JSON, CSV, Excel)
💡 **Configuration**: Could use properties files for environment config
💡 **Parallel Execution**: TestNG supports parallel test execution
💡 **CI/CD**: Can integrate with Jenkins, GitHub Actions, etc.
💡 **API Testing**: Could add REST API testing capabilities
💡 **Mobile Testing**: Could extend to Appium for mobile testing

## Quick Reference

### Most Used Methods
```java
// Navigation
openPageURL(driver, url)

// Waits
waitElementVisible(driver, locator)
waitElementClickable(driver, locator)

// Actions
clickToElement(driver, locator)
sendKeyToElement(driver, locator, value)

// Verifications
isElementDisplayed(driver, locator)
getElementText(driver, locator)

// Assertions
verifyTrue(condition)
verifyEquals(actual, expected)
```

### Most Used Patterns
```java
// Page Object
public class pagePO extends CommonFunctions {
    WebDriver driver;
    public pagePO(WebDriver driver) { this.driver = driver; }
}

// Factory Method
public static pagePO getPage(WebDriver driver) {
    return new pagePO(driver);
}

// Dynamic Locator
public static final String LINK = "//a[text()='%s']";
getDynamicLocator(LINK, "Login")

// Test Structure
@Test
public void TC_XX_Description() {
    // Navigate
    // Act
    // Verify
}
```

---

**Document Version**: 1.0
**Last Updated**: 2025-11-23
**Framework Version**: 0.0.1-SNAPSHOT
**Maintained for**: AI Assistants working with nopCommerce Automation Framework

---

## Getting Help

For framework-specific questions:
1. Check this CLAUDE.md first
2. Review existing page objects for patterns
3. Check CommonFunctions.java for available methods
4. Review test classes for usage examples

For Selenium-specific questions:
- Selenium Documentation: https://www.selenium.dev/documentation/
- TestNG Documentation: https://testng.org/doc/documentation-main.html

---

**Remember**: This framework prioritizes maintainability and reusability. Always follow established patterns, and when in doubt, look at how similar functionality is already implemented in the codebase.
