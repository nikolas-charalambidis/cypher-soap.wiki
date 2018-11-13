# Contents
1. [Augustus cipher](https://github.com/NicharNET/UNIM-4IT475-SoapWS/wiki/Operations#1-augustus-cipher)
2. [Caesar cipher](https://github.com/NicharNET/UNIM-4IT475-SoapWS/wiki/Operations#2-caesar-cipher)
3. [Morse code](https://github.com/NicharNET/UNIM-4IT475-SoapWS/wiki/Operations/_edit#3-morse-code)

# 1. [Augustus cipher](https://en.wikipedia.org/wiki/Caesar_cipher#History_and_usage)

## 1.1. Encryption
- `encrypt` is a string to be encrypted. Must match `[A-Za-z ]+`.

Sample request:

```xml
<fis:AugustusEncryptRequest>
    <fis:encrypt>Hello world</fis:encrypt>
</fis:AugustusEncryptRequest>
```

Sample response:

```xml
<ns2:AugustusEncryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:encrypted>IFMMP XPSME</ns2:encrypted>
</ns2:AugustusEncryptResponse>
```

## 1.2. Decryption
- `decrypt` is a string to be decrypted. Must match `[A-Za-z ]+`.

Sample request:

```xml
<fis:AugustusDecryptRequest>
    <fis:decrypt>ifmmp xpsme</fis:decrypt>
</fis:AugustusDecryptRequest>
```

Sample response:

```xml
<ns2:AugustusDecryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:decrypted>HELLO WORLD</ns2:decrypted>
</ns2:AugustusDecryptResponse>
```

# 2. [Caesar cipher](https://en.wikipedia.org/wiki/Caesar_cipher)

## 2.1. Encryption
- `encrypt` is a string to be encrypted. Must match `[A-Za-z ]+`.
- `shift` is a shift index number. Must match `[0-9]+` and be larger than or equal `0` and smaller than [`Integer.MAX_VALUE`](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html#MAX_VALUE).

Sample request:

```xml
<fis:CaesarEncryptRequest>
    <fis:encrypt>Hello world</fis:encrypt>
    <fis:shift>5</fis:shift>
</fis:CaesarEncryptRequest>
```

Expected response:

```xml
<ns2:CaesarEncryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:encrypted>MJQQT BTWQI</ns2:encrypted>
</ns2:CaesarEncryptResponse>
```

## 2.2. Decryption
- `decrypt` is a string to be decrypted. Must match `[A-Za-z ]+`.
- `shift` is a shift index number. Must match `[0-9]+` and be larger than or equal `0` and smaller than [`Integer.MAX_VALUE`](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html#MAX_VALUE).

Sample request:

```xml
<fis:CaesarDecryptRequest>
    <fis:decrypt>mjqqt btwqi</fis:decrypt>
    <fis:shift>5</fis:shift>
</fis:CaesarDecryptRequest>
```

Expected response:

```xml
<ns2:CaesarDecryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:decrypted>HELLO WORLD</ns2:decrypted>
</ns2:CaesarDecryptResponse>
```

# 3. [Morse code](https://en.wikipedia.org/wiki/Morse_code)

## 3.1. Encryption
- `encrypt` is a string to be encrypted. Must match `[A-Za-z ]+`.

Sample request:

```xml
<fis:MorseEncryptRequest>
    <fis:encrypt>Hello world</fis:encrypt>
</fis:MorseEncryptRequest>
```

Expected result:

```xml
<ns2:MorseEncryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:encrypted>.... . .-.. .-.. --- / .-- --- .-. .-.. -..</ns2:encrypted>
</ns2:MorseEncryptResponse>
```

## 3.2. Decryption
- `decrypt` is a string to be decrypted. Must match `[\\.\\-/ ]+` and be consisted of morse alphabet valid letters.

Sample request: 

```xml
<fis:MorseDecryptRequest>
    <fis:decrypt>.... . .-.. .-.. --- / .-- --- .-. .-.. -..</fis:decrypt>
</fis:MorseDecryptRequest>
```

Expected result:

```xml
<ns2:MorseDecryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:decrypted>HELLO WORLD</ns2:decrypted>
</ns2:MorseDecryptResponse>
```