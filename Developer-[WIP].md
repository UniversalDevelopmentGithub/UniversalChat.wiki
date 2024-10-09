## To add a JAR file in IntelliJ, follow these steps:

1. Navigate to `File` in the top menu.
2. Select `Project Structure`.
3. Click on `Modules`.
4. Choose the desired plugin from the list.
5. Go to the `Dependencies` tab.
6. Click the `+` button to add a new dependency.
7. Select the Universal Chat JAR you want to include.

UniversalChat is now added to the project.

## Translating Messages:

The `UniversalChatAPI` class provides functionality for translating messages into different languages using our API. (More features coming soon!)

### Key Features

- **Encoding Messages:** The `makeTranslation` method encodes the input message to ensure it's URL-safe.
- **HTTP Request:** It constructs a URL to access the translation service and sends an HTTP GET request.
- **Response Handling:** It reads the response from the service and returns the translated text as a string.
- **Error Handling:** If any exceptions occur during the process, it logs a warning message.

### Method 
Import the function:
```kotlin
import org.UniversalDevelopment.universalChat.UniversalChatAPI.Companion.makeTranslation
```
Overview:
```kotlin
fun makeTranslation(message: String, language: String): String?
```

### Example
```kotlin
MakeTranslation("Hello!", "nl") // Translates "Hello" to dutch and returns the translated message
```

### Full Example:
[Click Here](https://github.com/UniversalDevelopmentGithub/UniversalChat/blob/main/DeveloperExample.kt)
