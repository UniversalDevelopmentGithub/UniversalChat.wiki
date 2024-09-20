ChatDesign.yml

```
ChatFormat:
  default: <bold>[PLAYER] ?playername >> <reset><white>?playermessage
  example-rank: <bold><blue>[EXAMPLE-RANK] ?playername >> <reset>?playermessage

Messages:
  JoinServer: <bold>[+] ?playername
  LeaveServer: <bold>[-] ?playername

Other:
  cfg-version: 1
```

Translation.yml
```
#
# Get the language codes here: https://lingohub.com/blog/what-are-iso-639-language-codes
#

Translation:
  enabled: True
  allowedLanguages: ["en", "es", "fr", "de", "it", "nl", "ru", "zh", "ja", "ko", "pt", "ar", "hi", "bn", "ur", "tr", "vi", "pl", "uk", "ro", "hu", "cs","el", "he", "sv", "no", "da", "fi", "th", "id", "ms"]

Other:
  cfg-version: 2
```

ChatProfanityFilter.yml
```
Enabled: True
Message: your message contains profanity!
```