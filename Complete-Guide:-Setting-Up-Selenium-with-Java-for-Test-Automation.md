Below is a **step-by-step guide** to install and run **Selenium with Java** on your system.

---

### **1. Install Java Development Kit (JDK)**
✅ Download **JDK**: [https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/)  
✅ Install and configure **JAVA_HOME** environment variable:  
   - Open **System Properties** → Advanced → Environment Variables.  
   - Add a new system variable:  
     ```text
     JAVA_HOME = C:\Program Files\Java\jdk-XX
     ```
   - Add Java’s bin folder to the **Path** variable:  
     ```text
     C:\Program Files\Java\jdk-XX\bin
     ```

---

### **2. Install an IDE**
🔹 **IntelliJ IDEA** (Recommended) – [[Download IntelliJ IDEA](https://www.jetbrains.com/idea/download/)](https://www.jetbrains.com/idea/download/)  
🔹 **VS Code** – [[Download VS Code](https://code.visualstudio.com/)](https://code.visualstudio.com/)  
🔹 **Eclipse IDE** – [[Download Eclipse](https://www.eclipse.org/downloads/)](https://www.eclipse.org/downloads/)  

---

### **3. Install Selenium WebDriver**
✅ Download the **Selenium Java Client Library**:  
   - Visit [https://www.selenium.dev/downloads/](https://www.selenium.dev/downloads/)  
   - Extract the **JAR files**.  
   - Add them to the project’s dependencies.  

✅ Install **WebDriver** for your browser:
   - **ChromeDriver** (for Chrome): [https://chromedriver.chromium.org/downloads](https://chromedriver.chromium.org/downloads)  
   - **GeckoDriver** (for Firefox): [https://github.com/mozilla/geckodriver/releases](https://github.com/mozilla/geckodriver/releases)  

🔹 Place the downloaded **chromedriver.exe** or **geckodriver.exe** inside your project folder.  

---

### **4. Set Up Maven for Dependency Management**
✅ Install **Maven**: [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi)  
✅ Verify installation by running:
   ```bash
   mvn -version
   ```

✅ Create a **Maven Project** (Skip if using a standard Java project).
✅ Add Selenium dependencies to `pom.xml`:
   ```xml
   <dependencies>
       <dependency>
           <groupId>org.seleniumhq.selenium</groupId>
           <artifactId>selenium-java</artifactId>
           <version>4.x.x</version>
       </dependency>
   </dependencies>
   ```

---

### **5. Write a Basic Selenium Java Test**
Create a **Java class** and write a simple Selenium script:

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class SeleniumTest {
    public static void main(String[] args) {
        // Set path for ChromeDriver
        System.setProperty("webdriver.chrome.driver", "C:\\path\\to\\chromedriver.exe");

        // Launch Chrome
        WebDriver driver = new ChromeDriver();
        driver.get("https://www.google.com");

        // Print page title
        System.out.println("Page Title: " + driver.getTitle());

        // Close browser
        driver.quit();
    }
}
```

---

### **6. Running the Test**
✅ Open a terminal in **VS Code or IntelliJ IDEA** (`Ctrl + ~`)  
✅ Navigate to your **Java project folder**:
   ```bash
   cd path/to/your/project
   ```
✅ Compile & Run:
   ```bash
   javac SeleniumTest.java
   java SeleniumTest
   ```

✅ If using **Maven**, run:
   ```bash
   mvn test
   ```

---

### **7. Optional: Setting Up TestNG for Better Test Management**
✅ Install **TestNG** in `pom.xml`:
   ```xml
   <dependency>
       <groupId>org.testng</groupId>
       <artifactId>testng</artifactId>
       <version>7.x.x</version>
       <scope>test</scope>
   </dependency>
   ```

✅ Create a `TestNG.xml` file for structured test execution:
   ```xml
   <suite name="Test Suite">
       <test name="GoogleTest">
           <classes>
               <class name="SeleniumTest"/>
           </classes>
       </test>
   </suite>
   ```

✅ Run TestNG:
   ```bash
   mvn test
   ```

---

### **You're All Set! 🚀**
