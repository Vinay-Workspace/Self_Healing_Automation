# Self-Healing Test Automation Framework

A comprehensive test automation framework that provides self-healing capabilities to automatically recover from test failures and adapt to application changes.

## Features

### 1. **Self-Healing Elements**
- Automatic recovery from stale element references
- Multiple fallback locators for redundancy
- Fuzzy matching for partial element identification
- Visual property matching
- Adaptive healing strategy combining all approaches

### 2. **Healing Strategies**
- **FALLBACK**: Try backup locators when primary fails
- **FUZZY_MATCH**: Use partial text/attribute matching
- **VISUAL**: Use element properties to find similar elements
- **ADAPTIVE**: Combine all strategies for maximum robustness

### 3. **Test Base Class**
- Pre-configured WebDriver with retry logic
- Navigation with automatic recovery
- Page load waiting utilities
- Browser initialization and cleanup
- Comprehensive logging

### 4. **Page Object Model**
- Self-healing element initialization
- Fluent interface for test code readability
- Element locator encapsulation
- Reusable page components

## Project Structure

```
src/
├── SelfHealingElement.java          # Core self-healing element class
├── SelfHealingTestBase.java         # Base class for all tests
├── PageObject.java                  # Base page object model
├── CalculatorPageObject.java        # Example page object implementation
├── SelfHealingCalculatorTest.java   # Example test cases
└── Main.java                        # Original entry point

pom.xml                              # Maven configuration with dependencies
README.md                            # This file
```

## Key Classes

### SelfHealingElement
Provides self-healing capabilities for Selenium WebDriver elements.

**Features:**
- Automatic locator fallback
- Stale element recovery
- Multiple healing strategies
- Configurable retry mechanism
- Built-in logging

**Usage:**
```java
// Create with primary locator only
SelfHealingElement element = new SelfHealingElement(driver, By.id("button"));

// Create with backup locators
SelfHealingElement element = new SelfHealingElement(driver, 
    By.id("button"), 
    By.xpath("//button[@id='btn']")
);

// Use the element
element.click();
element.sendKeys("text");
String text = element.getText();
```

### SelfHealingTestBase
Base class for all test classes with WebDriver setup and utilities.

**Features:**
- WebDriver initialization
- URL navigation with retry logic
- Page load waiting
- Browser window management
- Comprehensive logging

**Usage:**
```java
public class MyTest extends SelfHealingTestBase {
    @BeforeEach
    public void setUp() {
        initializeDriver(new ChromeDriver());
    }
    
    @Test
    public void testExample() {
        navigateTo("https://example.com");
        String title = getPageTitle();
    }
}
```

### PageObject
Base class for page object models with self-healing support.

**Features:**
- Self-healing element creation
- Locator encapsulation
- Fluent interface support
- Centralized element management

**Usage:**
```java
public class LoginPage extends PageObject {
    private final SelfHealingElement username = createElement(By.id("username"));
    private final SelfHealingElement password = createElement(By.id("password"));
    private final SelfHealingElement loginButton = createElement(By.xpath("//button[@type='submit']"));
    
    public LoginPage(WebDriver driver) {
        super(driver);
    }
    
    public void login(String user, String pass) {
        username.sendKeys(user);
        password.sendKeys(pass);
        loginButton.click();
    }
}
```

## Example: CalculatorPageObject

Demonstrates a complete page object with self-healing capabilities:

```java
public class CalculatorPageObject extends PageObject {
    // Multiple locators for each element
    private final SelfHealingElement button5 = createElement(
        By.xpath("//button[contains(text(), '5')]"),
        By.id("btn-5"),
        By.xpath("//button[@data-value='5']")
    );
    
    public CalculatorPageObject clickButton5() {
        button5.click();
        return this;
    }
}
```

## Example Tests

The `SelfHealingCalculatorTest` class demonstrates:

1. **Page Loading** - Verify page loads with self-healing
2. **Element Recovery** - Automatic recovery from locator failures
3. **Page Refresh** - Handle page refreshes and stale elements
4. **Multiple Navigation** - Navigate between pages with recovery
5. **Stale Element Handling** - Automatic recovery from stale references

## Dependencies

- **Selenium WebDriver 4.15.0** - Web automation
- **WebDriverManager 5.6.3** - Automatic driver management
- **JUnit 5.9.3** - Test framework
- **TestNG 7.8.1** - Alternative test framework
- **SLF4J & Logback** - Logging
- **Maven 3.8.9+** - Build tool

## Installation

1. Clone or extract the project
2. Navigate to project directory
3. Install dependencies:
   ```bash
   mvn clean install
   ```

## Running Tests

### Run all tests
```bash
mvn test
```

### Run specific test class
```bash
mvn test -Dtest=SelfHealingCalculatorTest
```

### Run specific test method
```bash
mvn test -Dtest=SelfHealingCalculatorTest#testCalculatorPageLoads
```

## Configuration

### WebDriver Configuration
Modify in `SelfHealingTestBase`:
- `DEFAULT_WAIT_TIME` - WebDriver wait timeout (default: 10 seconds)
- `DEFAULT_PAGE_LOAD_TIME` - Page load timeout (default: 15 seconds)

### Self-Healing Configuration
Modify in `PageObject`:
- `HEALING_MAX_RETRIES` - Maximum healing attempts (default: 3)
- `HEALING_WAIT_TIME` - Wait between healing attempts (default: 500ms)

### Custom Healing Strategy
```java
SelfHealingElement element = new SelfHealingElement(
    driver, 
    primaryLocator, 
    backupLocators,
    maxRetries,      // Custom retry count
    waitTimeMs,      // Custom wait time
    HealingStrategy.ADAPTIVE  // Custom strategy
);
```

## Healing Strategies Explained

### FALLBACK Strategy
Tries backup locators in sequence when primary locator fails.
- **Use when:** You have alternative locators available
- **Performance:** Fast, minimal overhead

### FUZZY_MATCH Strategy
Uses partial text/attribute matching to find elements.
- **Use when:** Elements have similar properties
- **Performance:** Moderate, requires element traversal

### VISUAL Strategy
Finds elements based on visual properties (visibility, enabled state).
- **Use when:** Element structure is dynamic
- **Performance:** Slower, requires DOM traversal

### ADAPTIVE Strategy
Combines all strategies for maximum robustness.
- **Use when:** Maximum reliability is critical
- **Performance:** Slowest but most reliable

## Best Practices

1. **Always provide backup locators**
   ```java
   createElement(primaryLocator, backupLocator1, backupLocator2)
   ```

2. **Use semantic locators**
   ```java
   By.xpath("//button[contains(text(), 'Submit')]")  // Good
   By.xpath("//div/div/div[1]")  // Avoid
   ```

3. **Implement fluent interface** in page objects
   ```java
   loginPage.enterUsername("user")
            .enterPassword("pass")
            .clickLogin();
   ```

4. **Use meaningful element names**
   ```java
   private final SelfHealingElement submitButton  // Good
   private final SelfHealingElement el1          // Avoid
   ```

5. **Implement page ready checks**
   ```java
   public boolean isPageReady() {
       return createElement(By.id("main")).findElement() != null;
   }
   ```

## Logging

The framework uses SLF4J with Logback for comprehensive logging:

- **DEBUG**: Element healing attempts and recovery details
- **INFO**: Navigation, page load, test progress
- **WARN**: Transient failures and retry attempts
- **ERROR**: Critical failures

Configure logging in `logback.xml` (create in `src/main/resources/`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```

## Troubleshooting

### Element Not Found After Healing
- Add more backup locators
- Use ADAPTIVE healing strategy
- Increase `HEALING_MAX_RETRIES`
- Check element locators manually

### Tests Running Slowly
- Reduce `HEALING_WAIT_TIME`
- Use FALLBACK strategy instead of ADAPTIVE
- Optimize page object locators
- Check for DOM wait issues

### Stale Element Exceptions
- Ensure proper element re-location in healing
- Increase wait times between actions
- Avoid storing element references

## Contributing

To extend the framework:

1. **Add custom healing strategy**
   ```java
   // Add to HealingStrategy enum
   CUSTOM_STRATEGY
   
   // Implement in applyHealingStrategy()
   case CUSTOM_STRATEGY:
       return tryCustomHealing();
   ```

2. **Create specialized page objects**
   ```java
   public class SpecializedPage extends PageObject {
       // Custom implementation
   }
   ```

3. **Implement custom test utilities**
   ```java
   public class CustomTestBase extends SelfHealingTestBase {
       // Custom setup and utilities
   }
   ```

## License

This framework is provided as-is for testing and educational purposes.

## Support

For issues and feature requests, refer to the documentation and best practices section.

---

**Happy Testing with Self-Healing Automation!** 🚀

