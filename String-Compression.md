# Details
**REIMPLEMENTATION NEEDED**
Strings are compressed based on the following list:
```
abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`1234567890-=[]\\;'/~@#$%^&*()_+{}|\"<>
```

Each compressed word is mapped from the dictionary found [here](https://github.com/ZippyMagician/Arn/blob/master/src/dictionary.js).
The word encoded can be represented by the following equation: `F * 100 + S` where `F` is the index of the first character in the key and `S` is the index of the second character in the key. 

The characters `! :.,` are ignored, and parsed as regular characters. If the encoded word only requires one character, the equation would be `F * 100`. Compressed strings are delimited with ``` ` ``` for the first word capitalized, and `\'` for all words capitalized 