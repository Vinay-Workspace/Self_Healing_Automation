# Self-Healing Test Automation - Quick Reference Guide

## 🚀 Quick Start (5 Minutes)

```bash
# 1. Install dependencies
mvn clean install

# 2. Run tests
mvn test

# 3. Check results in test output
```

## 📁 Project Structure

```
untitled/
├── pom.xml                          # Maven configuration
├── src/
│   ├── Main.java                    # Original entry point
│   ├── SelfHealingElement.java      # ⭐ Core healing mechanism
│   ├── SelfHealingTestBase.java     # ⭐ Test base class
│   ├── PageObject.java              # ⭐ Page object base
│   ├── LoginPageObject.java         # Example: Login page
│   ├── CalculatorPageObject.java    # Example: Calculator page
│   ├── SelfHealingCalculatorTest.java       # 5 basic tests
│   ├── AdvancedSelfHealingTests.java        # 10 advanced tests
│   └── main/resources/
│       └── logback.xml              # Logging configuration
├── README.md                        # Full documentation
├── SETUP_GUIDE.md                   # Setup and configuration
└── QUICK_REFERENCE.md               # This file
```

## 🎯 Core Components

### 1. SelfHealingElement
```java
// Create element with self-healing
SelfHealingElement button = new SelfHealingElement(
    driver,
    By.id("button"),           // Primary locator
    By.xpath("//button"),      // Backup locators
    By.className("btn")
);

// Use element - automatically heals on failure
button.click();              // Auto-retry with healing
button.sendKeys("text");     // Handles stale elements
String text = button.getText();  // Gets text with recovery
```

### 2. SelfHealingTestBase
```java
public class MyTest extends SelfHealingTestBase {
    @BeforeEach
    void setUp() {
        initializeDriver(new ChromeDriver());  // Setup WebDriver
    }
    
    @Test
    void test() {
        navigateTo("https://example.com");     // Navigate with retry
        refreshPage();                          // Refresh with wait
        String url = getCurrentUrl();           // Get current URL
    }
    
    @AfterEach
    void tearDown() {
        quitDriver();                           // Cleanup
    }
}
```

### 3. PageObject Pattern
```java
public class MyPage extends PageObject {
    private final SelfHealingElement button = 
        createElement(By.id("btn"), By.xpath("//button"));
    
    public MyPage(WebDriver driver) {
        super(driver);
    }
    
    public void clickButton() {
        button.click();  // Self-healing click
    }
}
```

## 🛠️ Healing Strategies

```
┌─────────────────────────────────────────────────────────┐
│ Strategy      │ Speed │ Reliability │ Use Case          │
├─────────────────────────────────────────────────────────┤
│ FALLBACK      │ Fast  │ Good        │ Known alternatives│
│ FUZZY_MATCH   │ Med   │ Better      │ Dynamic elements │
│ VISUAL        │ Slow  │ Best        │ Complex DOM      │
│ ADAPTIVE      │ Slow  │ Best (All)  │ Maximum safety   │
└─────────────────────────────────────────────────────────┘
```

**Usage:**
```java
// Use FALLBACK for known alternatives (fastest)
SelfHealingElement.HealingStrategy.FALLBACK

// Use ADAPTIVE for critical elements (most reliable)
SelfHealingElement.HealingStrategy.ADAPTIVE
```

## 📝 Common Code Patterns

### Pattern 1: Fluent Interface (Recommended)
```java
loginPage
    .clearForm()
    .enterUsername("user")
    .enterPassword("pass")
    .clickLogin();
```

### Pattern 2: Element Creation with Backups
```java
private final SelfHealingElement element = createElement(
    By.id("primary"),                    // 1st choice
    By.name("element"),                  // 2nd choice
    By.xpath("//div[@class='elem']"),   // 3rd choice
    By.xpath("//div[contains(@id,'el')]") // 4th choice
);
```

### Pattern 3: Error Handling
```java
try {
    page.clickButton();
} catch (NoSuchElementException e) {
    logger.error("Element not found after healing: {}", e);
    fail("Element should be found with self-healing");
}
```

### Pattern 4: Conditional Operations
```java
if (page.isElementVisible()) {
    page.clickElement();
}

String errorMsg = page.getErrorMessage();  // Returns null if not found
if (errorMsg != null) {
    // Handle error
}
```

## 🔧 Configuration

### Quick Adjustments
```properties
# In PageObject.java
HEALING_MAX_RETRIES = 3         # Change to 5 for more retries
HEALING_WAIT_TIME = 500         # Change to 1000 for longer waits

# In SelfHealingTestBase.java
DEFAULT_WAIT_TIME = 10          # WebDriver wait (seconds)
DEFAULT_PAGE_LOAD_TIME = 15     # Page load timeout (seconds)
```

### Per-Element Configuration
```java
new SelfHealingElement(
    driver,
    primaryLocator,
    backupLocators,
    5,                          // Max retries
    1000,                       // Wait time (ms)
    HealingStrategy.ADAPTIVE    // Strategy
);
```

## 🧪 Test Examples

### Example 1: Basic Test
```java
@Test
public void testLogin() {
    navigateTo("https://example.com/login");
    loginPage.login("user", "password");
    assertTrue(loginPage.isLoggedIn());
}
```

### Example 2: Page Refresh
```java
@Test
public void testPageRefresh() {
    navigateTo("https://example.com");
    String titleBefore = getPageTitle();
    refreshPage();
    String titleAfter = getPageTitle();
    assertEquals(titleBefore, titleAfter);
}
```

### Example 3: Fluent Operations
```java
@Test
public void testFluentOps() {
    calculatorPage
        .clear()
        .clickButton5()
        .clickButtonPlus()
        .clickButton3()
        .clickButtonEquals();
    assertEquals("8", calculatorPage.getResult());
}
```

### Example 4: Error Handling
```java
@Test
public void testErrorHandling() {
    navigateTo("https://example.com/login");
    loginPage.login("invalid", "wrong");
    String error = loginPage.getErrorMessage();
    assertNotNull(error);
}
```

## ⚡ Performance Tips

### ✅ DO
- Use specific locators
- Provide multiple backup locators
- Use FALLBACK strategy for known elements
- Implement page ready checks
- Use fluent interface

### ❌ DON'T
- Use generic XPaths like `//*`
- Hard-code Thread.sleep()
- Store element references
- Use ADAPTIVE for every element
- Create elements in test methods

## 🐛 Troubleshooting

### "NoSuchElementException"
```java
// Add more backup locators
createElement(primary, backup1, backup2, backup3, backup4)

// Use ADAPTIVE strategy
new SelfHealingElement(driver, locator, backups, 5, 500, HealingStrategy.ADAPTIVE)
```

### "Tests running slowly"
```java
// Use FALLBACK for known elements
HealingStrategy.FALLBACK

// Reduce wait time
new SelfHealingElement(driver, locator, backups, 3, 200, strategy)
```

### "Flaky tests"
```java
// Add explicit page ready check
public boolean isPageReady() {
    return createElement(By.id("main")).findElement() != null;
}

// Wait for page in test
assertTrue(page.isPageReady());
```

## 📊 Test Execution Commands

```bash
# Run all tests
mvn test

# Run specific test
mvn test -Dtest=SelfHealingCalculatorTest

# Run specific method
mvn test -Dtest=SelfHealingCalculatorTest#testLogin

# Run with pattern
mvn test -Dtest=*Advanced*

# Run with detailed output
mvn test -X

# Skip tests
mvn clean install -DskipTests

# Run tests in parallel
mvn test -DparallelTestClasses=true
```

## 📚 Key Classes Reference

### SelfHealingElement Methods
```java
findElement()              // Find with healing
click()                    // Click with healing
sendKeys(text)            // Type with healing
getText()                 // Get text with healing
getAttribute(attr)        // Get attribute with healing
```

### SelfHealingTestBase Methods
```java
initializeDriver(driver)   // Setup WebDriver
navigateTo(url)           // Navigate with retry
getPageTitle()            // Get title
getCurrentUrl()           // Get URL
refreshPage()             // Refresh with wait
quitDriver()              // Cleanup
sleep(ms)                 // Sleep utility
waitForPageLoad()         // Wait for load
```

### PageObject Methods
```java
createElement(locator)    // Create self-healing element
createElement(primary, backup...)  // Create with backups
getPageTitle()            // Get title
getCurrentUrl()           // Get URL
```

## 🎓 Learning Path

1. **Start Here**
   - Read: README.md (Overview)
   - Look at: SelfHealingCalculatorTest.java (Basic examples)
   - Run: `mvn test` (See it work)

2. **Understand Framework**
   - Read: SETUP_GUIDE.md (Setup and config)
   - Study: SelfHealingElement.java (Core mechanism)
   - Study: SelfHealingTestBase.java (Base class)

3. **Practice**
   - Read: AdvancedSelfHealingTests.java (Advanced patterns)
   - Create: Your own page objects
   - Write: Your own tests

4. **Optimize**
   - Tune: Configuration parameters
   - Profile: Test execution time
   - Improve: Locators and strategies

## 💡 Pro Tips

### Tip 1: Multiple Locators
```java
// Use 3-4 different locator strategies for reliability
createElement(
    By.id("specific"),          // Exact match
    By.name("fallback"),        // Alternative
    By.xpath("semantic"),       // Text-based
    By.cssSelector(".selector") // CSS-based
)
```

### Tip 2: Fluent Interface
```java
// Chain operations for clean code
page.operation1().operation2().operation3();
// vs
page.operation1();
page.operation2();
page.operation3();
```

### Tip 3: Page Ready Checks
```java
// Verify page is ready before operations
assertTrue(page.isPageReady(), "Page not loaded");
page.clickButton();
```

### Tip 4: Meaningful Logging
```java
logger.info("User logged in: {}", username);
logger.warn("Element not immediately available");
logger.error("Critical operation failed: {}", reason);
```

### Tip 5: Separate Concerns
```java
// Page object: Element interaction
// Test class: Test logic and assertions
// Base class: Common setup and utilities
```

## 📞 Support Resources

- **Framework Docs**: README.md
- **Setup Guide**: SETUP_GUIDE.md
- **Test Examples**: See test classes
- **Selenium Docs**: https://www.selenium.dev/
- **JUnit 5 Guide**: https://junit.org/junit5/

## 🎉 You're Ready!

You now have a complete self-healing test automation framework. Start by:

1. Reading the README.md
2. Running example tests: `mvn test`
3. Creating your first page object
4. Writing your first test
5. Customizing for your needs

**Happy Testing!** 🚀

