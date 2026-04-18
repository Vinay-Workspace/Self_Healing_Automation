# Self-Healing Test Automation - Implementation Scenarios

## Scenario 1: E-Commerce Product Page Testing

### Problem
Product page elements change based on inventory status, promotions, and backend data changes, causing tests to fail.

### Solution
```java
public class ProductPageObject extends PageObject {
    
    // Product name with multiple strategies
    private final SelfHealingElement productName = createElement(
        By.id("product-title"),
        By.xpath("//h1[@class='product-name']"),
        By.xpath("//div[@itemprop='name']")
    );
    
    // Price with fallback locators
    private final SelfHealingElement productPrice = createElement(
        By.className("current-price"),
        By.xpath("//span[@class='price']"),
        By.id("price-now")
    );
    
    // Add to cart button - might change based on availability
    private final SelfHealingElement addToCartButton = createElement(
        By.id("add-to-cart"),
        By.xpath("//button[contains(text(), 'Add')]"),
        By.className("primary-action")
    );
    
    // Out of stock message might appear
    private final SelfHealingElement outOfStockMessage = createElement(
        By.className("out-of-stock"),
        By.xpath("//span[contains(text(), 'Out of Stock')]")
    );
    
    public ProductPageObject(WebDriver driver) {
        super(driver);
    }
    
    public boolean isProductAvailable() {
        try {
            return !outOfStockMessage.getText().isEmpty();
        } catch (Exception e) {
            return true; // Product is available
        }
    }
    
    public String getProductName() {
        return productName.getText();
    }
    
    public String getPrice() {
        return productPrice.getText();
    }
    
    public ProductPageObject addToCart() {
        if (isProductAvailable()) {
            addToCartButton.click();
        }
        return this;
    }
}
```

### Test Implementation
```java
@Test
public void testProductPageWithDynamicElements() {
    navigateTo("https://ecommerce.example.com/product/12345");
    
    ProductPageObject product = new ProductPageObject(driver);
    assertTrue(product.isProductPageLoaded());
    
    String name = product.getProductName();
    String price = product.getPrice();
    
    if (product.isProductAvailable()) {
        product.addToCart();
        // Verify cart updated
    }
}
```

---

## Scenario 2: Single Page Application (SPA) Testing

### Problem
SPA elements load asynchronously, causing stale element references and timing issues.

### Solution
```java
public class SPAPageObject extends PageObject {
    
    // Loading indicator
    private final SelfHealingElement loadingSpinner = createElement(
        By.className("spinner"),
        By.id("loader"),
        By.xpath("//div[@role='progressbar']")
    );
    
    // Dynamic content area
    private final SelfHealingElement contentArea = createElement(
        By.id("main-content"),
        By.className("content"),
        By.xpath("//main[@role='main']")
    );
    
    // Search input with self-healing
    private final SelfHealingElement searchInput = createElement(
        By.xpath("//input[@placeholder='Search']"),
        By.id("search-box"),
        By.name("q")
    );
    
    // Search results
    private final SelfHealingElement searchResults = createElement(
        By.className("results"),
        By.id("search-results"),
        By.xpath("//div[@data-testid='results']")
    );
    
    public SPAPageObject(WebDriver driver) {
        super(driver);
    }
    
    // Wait for loading to complete
    public boolean waitForContentLoad() {
        int maxAttempts = 10;
        for (int i = 0; i < maxAttempts; i++) {
            try {
                if (!loadingSpinner.findElement().isDisplayed()) {
                    return true;
                }
            } catch (Exception e) {
                return true; // Spinner not visible - content loaded
            }
            sleep(500);
        }
        return false;
    }
    
    public SPAPageObject search(String query) {
        waitForContentLoad();
        searchInput.sendKeys(query);
        searchInput.sendKeys(Keys.ENTER);
        waitForContentLoad();
        return this;
    }
    
    public String getSearchResults() {
        waitForContentLoad();
        return searchResults.getText();
    }
}
```

### Test Implementation
```java
@Test
public void testSPASearch() {
    navigateTo("https://spa.example.com");
    
    SPAPageObject spa = new SPAPageObject(driver);
    assertTrue(spa.waitForContentLoad());
    
    spa.search("test query");
    String results = spa.getSearchResults();
    
    assertNotNull(results);
    assertFalse(results.isEmpty());
}
```

---

## Scenario 3: Mobile-Responsive Testing

### Problem
Elements change position and visibility on different screen sizes.

### Solution
```java
public class ResponsivePageObject extends PageObject {
    
    // Mobile menu icon (hidden on desktop)
    private final SelfHealingElement mobileMenuIcon = createElement(
        By.id("mobile-menu-toggle"),
        By.xpath("//button[@class='menu-toggle']"),
        By.xpath("//div[@class='hamburger']")
    );
    
    // Navigation menu (visible on desktop, hidden on mobile)
    private final SelfHealingElement navigationMenu = createElement(
        By.id("nav-menu"),
        By.className("navigation"),
        By.xpath("//nav[@role='navigation']")
    );
    
    // Content area adapts to screen size
    private final SelfHealingElement contentArea = createElement(
        By.className("responsive-content"),
        By.id("main"),
        By.xpath("//div[@data-responsive='true']")
    );
    
    public ResponsivePageObject(WebDriver driver) {
        super(driver);
    }
    
    public boolean isMobileView() {
        try {
            return mobileMenuIcon.findElement().isDisplayed();
        } catch (Exception e) {
            return false;
        }
    }
    
    public boolean isDesktopView() {
        return !isMobileView();
    }
    
    public ResponsivePageObject navigateToMenu(String menuItem) {
        if (isMobileView()) {
            mobileMenuIcon.click();
            sleep(500);
        }
        // Menu item search and click
        return this;
    }
    
    public void verifyContentResponsive() {
        WebElement content = contentArea.findElement();
        int width = content.getSize().getWidth();
        assertTrue(width > 0, "Content should be visible");
    }
}
```

### Test Implementation
```java
@Test
public void testResponsiveDesign() {
    navigateTo("https://responsive.example.com");
    
    ResponsivePageObject page = new ResponsivePageObject(driver);
    
    // Test desktop view
    page.verifyContentResponsive();
    
    // Simulate mobile view
    driver.manage().window().setSize(new Dimension(375, 667));
    sleep(500);
    
    assertTrue(page.isMobileView());
    page.navigateToMenu("About");
}
```

---

## Scenario 4: Dynamic Form Testing

### Problem
Form fields appear/disappear based on previous selections, types change, and validation messages are dynamic.

### Solution
```java
public class DynamicFormPageObject extends PageObject {
    
    // User type dropdown
    private final SelfHealingElement userTypeDropdown = createElement(
        By.id("user-type"),
        By.name("userType"),
        By.xpath("//select[@class='type-selector']")
    );
    
    // Conditional company field (appears for business users)
    private final SelfHealingElement companyField = createElement(
        By.id("company"),
        By.name("company"),
        By.xpath("//input[@placeholder='Company Name']")
    );
    
    // Conditional tax ID field (appears for business users)
    private final SelfHealingElement taxIdField = createElement(
        By.id("tax-id"),
        By.name("taxId"),
        By.xpath("//input[@placeholder='Tax ID']")
    );
    
    // Email field (always present)
    private final SelfHealingElement emailField = createElement(
        By.id("email"),
        By.name("email"),
        By.xpath("//input[@type='email']")
    );
    
    // Validation error messages
    private final SelfHealingElement errorMessage = createElement(
        By.className("error-message"),
        By.id("error-text"),
        By.xpath("//div[@role='alert']")
    );
    
    // Submit button
    private final SelfHealingElement submitButton = createElement(
        By.id("submit"),
        By.xpath("//button[@type='submit']"),
        By.className("primary-action")
    );
    
    public DynamicFormPageObject(WebDriver driver) {
        super(driver);
    }
    
    public DynamicFormPageObject selectUserType(String userType) {
        Select dropdown = new Select(userTypeDropdown.findElement());
        dropdown.selectByValue(userType);
        sleep(500); // Wait for conditional fields to appear
        return this;
    }
    
    public boolean isCompanyFieldVisible() {
        try {
            return companyField.findElement().isDisplayed();
        } catch (Exception e) {
            return false;
        }
    }
    
    public DynamicFormPageObject fillForm(String userType, String email, String company) {
        selectUserType(userType);
        
        if (isCompanyFieldVisible()) {
            companyField.sendKeys(company);
            taxIdField.sendKeys("12345"); // Example tax ID
        }
        
        emailField.sendKeys(email);
        return this;
    }
    
    public DynamicFormPageObject submit() {
        submitButton.click();
        return this;
    }
    
    public String getErrorMessage() {
        try {
            return errorMessage.getText();
        } catch (Exception e) {
            return null;
        }
    }
    
    public boolean hasError() {
        return getErrorMessage() != null && !getErrorMessage().isEmpty();
    }
}
```

### Test Implementation
```java
@Test
public void testDynamicFormForBusinessUser() {
    navigateTo("https://form.example.com");
    
    DynamicFormPageObject form = new DynamicFormPageObject(driver);
    
    form.selectUserType("business");
    assertTrue(form.isCompanyFieldVisible(), "Company field should appear for business users");
    
    form.fillForm("business", "user@example.com", "Acme Corp");
    form.submit();
    
    assertFalse(form.hasError(), "Form should submit without errors");
}

@Test
public void testFormValidation() {
    navigateTo("https://form.example.com");
    
    DynamicFormPageObject form = new DynamicFormPageObject(driver);
    
    form.selectUserType("individual");
    form.fillForm("individual", "invalid-email", "");
    form.submit();
    
    assertTrue(form.hasError(), "Form should show validation error");
}
```

---

## Scenario 5: Shadow DOM Elements (Web Components)

### Problem
Shadow DOM elements are hidden from normal DOM traversal.

### Solution
```java
public class WebComponentPageObject extends PageObject {
    
    // Custom web component with shadow DOM
    private final SelfHealingElement customButton = createElement(
        By.xpath("//custom-button"),
        By.tagName("custom-button"),
        By.cssSelector("custom-button")
    );
    
    // Slot content within shadow DOM
    private final SelfHealingElement slottedContent = createElement(
        By.xpath("//div[@slot='content']"),
        By.xpath("//slot[@name='content']")
    );
    
    public WebComponentPageObject(WebDriver driver) {
        super(driver);
    }
    
    public WebComponentPageObject clickCustomButton() {
        WebElement shadowHost = customButton.findElement();
        // Execute JavaScript to interact with shadow DOM
        ((JavascriptExecutor) driver).executeScript(
            "arguments[0].shadowRoot.querySelector('button').click();",
            shadowHost
        );
        return this;
    }
    
    public String getSlottedText() {
        WebElement element = slottedContent.findElement();
        return element.getText();
    }
}
```

---

## Scenario 6: Multi-Tab Testing

### Problem
Elements and handles change when switching between browser tabs.

### Solution
```java
public class MultiTabTestBase extends SelfHealingTestBase {
    
    protected void switchToTab(int tabIndex) {
        ArrayList<String> tabs = new ArrayList<>(driver.getWindowHandles());
        if (tabIndex < tabs.size()) {
            driver.switchTo().window(tabs.get(tabIndex));
            waitForPageLoad();
            logger.info("Switched to tab {}", tabIndex);
        }
    }
    
    protected int getTabCount() {
        return driver.getWindowHandles().size();
    }
    
    protected void switchToNewTab() {
        String originalTab = driver.getWindowHandle();
        int tabsBefore = getTabCount();
        
        // Wait for new tab
        for (int i = 0; i < 10; i++) {
            if (getTabCount() > tabsBefore) {
                switchToTab(getTabCount() - 1);
                return;
            }
            sleep(500);
        }
    }
}

@Test
public void testMultipleWindows() {
    navigateTo("https://example.com");
    String mainTab = driver.getWindowHandle();
    
    // Open new tab
    ((JavascriptExecutor) driver).executeScript("window.open();");
    switchToNewTab();
    
    navigateTo("https://another-site.example.com");
    assertNotNull(getCurrentUrl());
    
    // Switch back to main tab
    ArrayList<String> tabs = new ArrayList<>(driver.getWindowHandles());
    driver.switchTo().window(tabs.get(0));
    
    assertEquals(mainTab, driver.getWindowHandle());
}
```

---

## Scenario 7: API + UI Integration Testing

### Problem
UI tests need to verify API responses and state consistency.

### Solution
```java
public class IntegrationTestBase extends SelfHealingTestBase {
    
    protected static final String API_BASE_URL = "https://api.example.com";
    
    protected String performApiCall(String endpoint) {
        try {
            // Use REST client to make API calls
            return getApiResponse(endpoint);
        } catch (Exception e) {
            logger.error("API call failed: {}", e.getMessage());
            throw new RuntimeException("API call failed", e);
        }
    }
    
    private String getApiResponse(String endpoint) {
        // Implementation for API calls
        return "";
    }
    
    protected void verifyUiMatchesApi(String apiResponse, String uiElement) {
        assertTrue(uiElement.contains(apiResponse), 
            "UI should reflect API response");
    }
}

@Test
public void testUiApiConsistency() {
    navigateTo("https://example.com/products");
    
    String apiProduct = performApiCall("/api/products/123");
    String uiProduct = new ProductPageObject(driver).getProductName();
    
    verifyUiMatchesApi(apiProduct, uiProduct);
}
```

---

## Common Patterns Summary

| Scenario | Challenge | Solution |
|----------|-----------|----------|
| E-Commerce | Dynamic inventory | Multiple fallback locators |
| SPA | Async loading | Wait for loading indicator |
| Mobile | Responsive layout | Check viewport size |
| Forms | Conditional fields | Verify visibility before use |
| Web Components | Shadow DOM | Use JavaScript execution |
| Multi-Tab | Window switching | Manage window handles |
| API Integration | State verification | Compare API and UI data |

---

## Best Practices for Complex Scenarios

1. **Always use multiple locators** for elements that might change
2. **Implement page ready checks** before performing actions
3. **Handle conditional elements gracefully** with try-catch
4. **Log important decisions** for debugging
5. **Use fluent interface** for readable test code
6. **Separate concerns** between page objects and tests
7. **Implement custom strategies** for specialized scenarios

---

**For more examples, see the test classes in the project: `SelfHealingCalculatorTest.java` and `AdvancedSelfHealingTests.java`**

