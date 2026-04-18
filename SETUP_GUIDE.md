# Self-Healing Test Automation - Setup and Configuration Guide

## Quick Start

### Prerequisites
- Java 11 or higher
- Maven 3.8.9 or higher
- Chrome/Firefox browser
- Git (optional)

### Installation Steps

1. **Navigate to project directory**
   ```bash
   cd untitled
   ```

2. **Install dependencies**
   ```bash
   mvn clean install
   ```

3. **Run tests**
   ```bash
   mvn test
   ```

## Project Components

### Core Framework Files

1. **SelfHealingElement.java**
   - Main self-healing mechanism
   - Implements 4 healing strategies
   - Handles stale element references
   - ~250 lines of code

2. **SelfHealingTestBase.java**
   - Base class for all test classes
   - WebDriver management
   - Navigation utilities
   - Logging integration
   - ~100 lines of code

3. **PageObject.java**
   - Base for page object models
   - Self-healing element factory methods
   - ~50 lines of code

### Example Implementations

1. **CalculatorPageObject.java**
   - Example page object for calculator
   - Multiple locators per element
   - Fluent interface pattern

2. **LoginPageObject.java**
   - Example page object for login form
   - Advanced element handling
   - Error message validation

### Test Classes

1. **SelfHealingCalculatorTest.java**
   - 5 basic test examples
   - Demonstrates core self-healing features
   - JUnit 5 format

2. **AdvancedSelfHealingTests.java**
   - 10 advanced test examples
   - Complex scenarios
   - Best practices demonstration

## Healing Strategies Comparison

| Strategy | Speed | Reliability | Use Case |
|----------|-------|-------------|----------|
| FALLBACK | ⚡⚡⚡ | ⭐⭐ | Known alternative locators |
| FUZZY_MATCH | ⚡⚡ | ⭐⭐⭐ | Dynamic elements |
| VISUAL | ⚡ | ⭐⭐⭐⭐ | Complex DOM changes |
| ADAPTIVE | ⚡ | ⭐⭐⭐⭐⭐ | Maximum reliability |

## Configuration Parameters

### In PageObject Base Class
```java
protected static final int HEALING_MAX_RETRIES = 3;      // Number of retry attempts
protected static final long HEALING_WAIT_TIME = 500;    // Wait between retries (ms)
```

### In SelfHealingTestBase
```java
protected static final int DEFAULT_WAIT_TIME = 10;          // WebDriver wait timeout (seconds)
protected static final int DEFAULT_PAGE_LOAD_TIME = 15;     // Page load timeout (seconds)
```

### Customize per Element
```java
SelfHealingElement element = new SelfHealingElement(
    driver,
    primaryLocator,
    backupLocators,
    maxRetries,           // Custom retry count
    waitTimeMs,          // Custom wait time
    HealingStrategy.ADAPTIVE
);
```

## Maven Dependencies

### Core Testing
```xml
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-java</artifactId>
    <version>4.15.0</version>
</dependency>

<dependency>
    <groupId>io.github.bonigarcia</groupId>
    <artifactId>webdrivermanager</artifactId>
    <version>5.6.3</version>
</dependency>
```

### Test Frameworks
```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <version>5.9.3</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>7.8.1</version>
    <scope>test</scope>
</dependency>
```

## Running Tests

### Command Line

```bash
# Run all tests
mvn test

# Run specific test class
mvn test -Dtest=SelfHealingCalculatorTest

# Run specific test method
mvn test -Dtest=SelfHealingCalculatorTest#testCalculatorPageLoads

# Run tests matching pattern
mvn test -Dtest=*Advanced*

# Run with specific browser (via test code)
# Modify WebDriverManager configuration in test setup
```

### IDE Integration

#### IntelliJ IDEA
1. Right-click on test class → Run
2. Right-click on test method → Run
3. Use Ctrl+Shift+F10 for quick run
4. Configure run configurations in Run → Edit Configurations

#### Eclipse
1. Right-click on test class → Run As → JUnit Test
2. Right-click on test method → Run As → JUnit Test

#### VS Code
1. Install Java Test Runner extension
2. Use Test Explorer panel
3. Click Run next to test name

## Creating New Tests

### Step 1: Create Page Object
```java
public class MyPageObject extends PageObject {
    private final SelfHealingElement element1 = createElement(
        By.id("element1"),
        By.xpath("//div[@id='element1']")
    );
    
    public MyPageObject(WebDriver driver) {
        super(driver);
    }
    
    public void clickElement1() {
        element1.click();
    }
}
```

### Step 2: Create Test Class
```java
@DisplayName("My Feature Tests")
public class MyFeatureTest extends SelfHealingTestBase {
    private MyPageObject page;
    
    @BeforeEach
    public void setUp() {
        WebDriverManager.chromedriver().setup();
        initializeDriver(new ChromeDriver());
        page = new MyPageObject(driver);
    }
    
    @AfterEach
    public void tearDown() {
        quitDriver();
    }
    
    @Test
    @DisplayName("Test description")
    public void testFeature() {
        navigateTo("https://example.com");
        page.clickElement1();
        // Add assertions
    }
}
```

## Debugging Tips

### Enable Debug Logging
Modify `logback.xml`:
```xml
<root level="DEBUG">
    <appender-ref ref="CONSOLE"/>
    <appender-ref ref="FILE"/>
</root>
```

### Manual Element Inspection
```java
// Find element and inspect in browser dev tools
SelfHealingElement element = new SelfHealingElement(driver, By.id("test"));
WebElement found = element.findElement();
System.out.println("Text: " + found.getText());
System.out.println("Visible: " + found.isDisplayed());
System.out.println("Enabled: " + found.isEnabled());
```

### Test Execution Timeline
```java
long start = System.currentTimeMillis();
// Test code here
long end = System.currentTimeMillis();
logger.info("Test execution time: {} ms", end - start);
```

## Common Issues and Solutions

### Issue 1: NoSuchElementException after self-healing
**Solution:**
- Add more backup locators
- Use ADAPTIVE strategy
- Check element visibility
- Increase max retries

```java
// Add multiple backup locators
createElement(
    By.id("btn"),
    By.name("button"),
    By.xpath("//button[@type='submit']"),
    By.cssSelector(".action-btn")
)
```

### Issue 2: Tests running slowly
**Solution:**
- Reduce HEALING_WAIT_TIME
- Use FALLBACK strategy for known elements
- Optimize locators
- Remove unnecessary waits

```java
// Faster configuration
new SelfHealingElement(driver, locator, backups, 2, 200, HealingStrategy.FALLBACK)
```

### Issue 3: Flaky tests
**Solution:**
- Increase max retries for critical elements
- Add explicit waits for dynamic content
- Use better locators
- Implement page ready checks

```java
public boolean isPageReady() {
    try {
        return createElement(By.id("loader")).findElement() == null ||
               !createElement(By.id("loader")).findElement().isDisplayed();
    } catch (Exception e) {
        return true;
    }
}
```

### Issue 4: WebDriver not found
**Solution:**
- Ensure WebDriverManager is configured
- Check browser installation
- Install ChromeDriver manually if needed

```bash
# Manual ChromeDriver installation
# Download from: https://chromedriver.chromium.org/
# Place in: src/main/resources/drivers/
```

## Performance Optimization

### 1. Locator Optimization
```java
// ✅ Good - Specific, quick to find
By.xpath("//button[@id='submit' and @type='submit']")

// ❌ Bad - Traverses entire DOM
By.xpath("//*[contains(text(), 'Submit')]")
```

### 2. Strategy Selection
```java
// For known elements with backups
SelfHealingElement.HealingStrategy.FALLBACK

// For dynamic elements
SelfHealingElement.HealingStrategy.ADAPTIVE
```

### 3. Batch Element Operations
```java
// ✅ Good - Efficient
loginPage.login(username, password);

// ❌ Bad - Multiple creations
new SelfHealingElement(driver, By.id("user")).sendKeys(username);
new SelfHealingElement(driver, By.id("pass")).sendKeys(password);
```

## Continuous Integration

### GitHub Actions Example
```yaml
name: Test Automation

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-java@v2
        with:
          java-version: '11'
      - run: mvn clean install
      - run: mvn test
```

### Jenkins Pipeline
```groovy
pipeline {
    agent any
    stages {
        stage('Test') {
            steps {
                sh 'mvn clean install'
                sh 'mvn test'
            }
        }
    }
    post {
        always {
            junit 'target/surefire-reports/*.xml'
        }
    }
}
```

## Best Practices Checklist

- ✅ Use fluent interface in page objects
- ✅ Provide multiple locators for critical elements
- ✅ Implement page ready checks
- ✅ Use meaningful names for elements
- ✅ Log important test steps
- ✅ Handle exceptions gracefully
- ✅ Keep page objects focused
- ✅ Don't hard-code waits
- ✅ Use explicit waits when needed
- ✅ Implement teardown in afterEach

## Additional Resources

- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Page Object Model](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/)
- [WebDriverManager](https://github.com/bonigarcia/webdrivermanager)

---

**For questions or issues, refer to the README.md file for framework documentation.**

