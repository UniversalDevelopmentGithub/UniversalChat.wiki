# Explanation of Translation.yml

Default file:
```
#
# Get the language codes here: https://lingohub.com/blog/what-are-iso-639-language-codes
#

Translation:
  enabled: True
  allowedLanguages: ["en", "es", "fr", "de", "it", "nl", "ru", "zh", "ja", "ko", "pt", "ar", "hi", "bn", "ur", "tr", "vi", "pl", "uk", "ro", "hu", "cs","el", "he", "sv", "no", "da", "fi", "th", "id", "ms"]

Other:
  cfg-version: 1
```

# Configuration File Explanation

## Comments
- **Lines starting with `#`**: These are comments. They are meant for human readers and provide additional context or instructions. Comments are not processed by the program. For example, the comment in this file includes a URL to find ISO 639 language codes.

## Translation Section

- **`enabled: True`**
  - **Explanation**: This setting turns the translation feature on. When set to `True`, the plugin will perform translations as configured. If set to `False`, the translation functionality will be disabled.

- **`allowedLanguages`**
  - **Explanation**: This is a list of language codes that the system is allowed to use for translation. Each code is a two-letter abbreviation according to the ISO 639-1 standard. For example:
    - `"en"` stands for English
    - `"es"` stands for Spanish
    - `"fr"` stands for French
  - The plugin will only translate content into these specified languages that you allow.

## Other Section

- **`cfg-version: 1`**
  - **Explanation**: This specifies the version of the configuration file format. It helps keep track of different versions of the configuration format. For instance, `cfg-version: 1` indicates this is the first version of the configuration format. This is useful for ensuring compatibility between different versions of the configuration file and you wont need to change this.


