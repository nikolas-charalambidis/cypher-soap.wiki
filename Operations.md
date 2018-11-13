# Contents
1. [Augustus cipher](https://github.com/NicharNET/UNIM-4IT475-SoapWS/wiki/Operations#1-augustus-cipher)
2. [Caesar cipher](https://github.com/NicharNET/UNIM-4IT475-SoapWS/wiki/Operations#2-caesar-cipher)
3. [Morse code](https://github.com/NicharNET/UNIM-4IT475-SoapWS/wiki/Operations/Operations#3-morse-code)
4. [Polybius square](https://github.com/NicharNET/UNIM-4IT475-SoapWS/wiki/Operations#4-polybius-square)
5. [Gronsfeld cipher](https://github.com/NicharNET/UNIM-4IT475-SoapWS/wiki/Operations#5-gronsfeld-cipher)
6. [Vigenère code](https://github.com/NicharNET/UNIM-4IT475-SoapWS/wiki/Operations#6-vigen%C3%A8re-cipher)

# 1. [Augustus cipher](https://en.wikipedia.org/wiki/Caesar_cipher#History_and_usage)

The cipher keeps spaces.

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

The cipher keeps spaces.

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

The cipher keeps spaces.

## 3.1. Encryption
- `encrypt` is a string to be encrypted. Must match `[A-Za-z ]+`.

Sample request:

```xml
<fis:MorseEncryptRequest>
    <fis:encrypt>Hello world</fis:encrypt>
</fis:MorseEncryptRequest>
```

Expected response:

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

Expected response:

```xml
<ns2:MorseDecryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:decrypted>HELLO WORLD</ns2:decrypted>
</ns2:MorseDecryptResponse>
```

# 4. [Polybius Square](https://en.wikipedia.org/wiki/Polybius_square)

The cipher omits spaces.

## 4.1. Encryption
- `encrypt` is a string to be encrypted. Must match `[A-Za-z ]+`.
- `key` is an encryption key. Must match `[A-Za-z ]+`.

Sample request:

```xml
<fis:PolybiusSquareEncryptRequest>
    <fis:encrypt>Hello world</fis:encrypt>
    <fis:key>SOAP</fis:key>
</fis:PolybiusSquareEncryptRequest>
```

Expected response:

```xml
<ns2:PolybiusSquareEncryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:encrypted>31 23 35 35 12 53 12 44 35 22</ns2:encrypted>
</ns2:PolybiusSquareEncryptResponse>
```

## 4.2. Decryption
- `decrypt` is a string to be decrypted. Must match `^(?:[1-5][1-5](?: |$))+$` which stands for the numeric pairs separated with a space. Both ones and tens must be in the range between `1` and `5`.
- `key` is a decryption key. Must match `[A-Za-z ]+`.

Sample request:

```xml
<fis:PolybiusSquareDecryptRequest>
     <fis:decrypt>31 23 35 35 12 53 12 44 35 22</fis:decrypt>
     <fis:key>SOAP</fis:key>
</fis:PolybiusSquareDecryptRequest>
```

Expected response:

```xml
<ns2:PolybiusSquareDecryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:decrypted>HELLOWORLD</ns2:decrypted>
</ns2:PolybiusSquareDecryptResponse>
```

# 5. [Gronsfeld cipher](https://en.wikipedia.org/wiki/Vigen%C3%A8re_cipher#Variants)

The cipher keeps spaces.

## 5.1. Encryption
- `encrypt` is a string to be encrypted. Must match `[A-Za-z ]+`.
- `key` is an encryption periodic key. Must match `[0-9]+`

Sample request:

```xml
<fis:GronsfeldEncryptRequest>
    <fis:encrypt>Hello world</fis:encrypt>
    <fis:key>1234</fis:key>
</fis:GronsfeldEncryptRequest>
```

Expected response:

```xml
<ns2:GronsfeldEncryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:encrypted>IGOPP ASSNG</ns2:encrypted>
</ns2:GronsfeldEncryptResponse>
```

## 5.2. Decryption
- `decrypt` is a string to be decrypted. Must match `[A-Za-z ]+`.
- `key` is a decryption periodic key. Must match `[0-9]+`

Sample request:

```xml
<fis:GronsfeldDecryptRequest>
     <fis:decrypt>igopp assng</fis:decrypt>
     <fis:key>1234</fis:key>
</fis:GronsfeldDecryptRequest>
```

Expected response:

```xml
<ns2:GronsfeldDecryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:decrypted>HELLO WORLD</ns2:decrypted>
</ns2:GronsfeldDecryptResponse>
```

# 6. [Vigenère cipher](https://en.wikipedia.org/wiki/Vigenère_cipher)

The cipher keeps spaces.

## 6.1. Encryption
- `encrypt` is a string to be encrypted. Must match `[A-Za-z ]+`.
- `key` is an encryption periodic key. Must match `[A-Za-z]+`.

Sample request:

```xml
<fis:VigenereEncryptRequest>
     <fis:encrypt>Hello world</fis:encrypt>
     <fis:key>SOAP</fis:key>
</fis:VigenereEncryptRequest>
```

Expected response:

```xml
<ns2:VigenereEncryptResponse xmlns:ns2="https://fis.vse.cz/">
     <ns2:encrypted>ZSLAG KOGDR</ns2:encrypted>
</ns2:VigenereEncryptResponse>
```

## 6.2. Decryption
- `decrypt` is a string to be decrypted. Must match `[A-Za-z ]+`.
- `key` is an decryption periodic key. Must match `[A-Za-z]+`.

Sample request:

```xml
<fis:VigenereDecryptRequest>
    <fis:decrypt>zslag kogdr</fis:decrypt>
    <fis:key>SOAP</fis:key>
</fis:VigenereDecryptRequest>
```

Expected response:

```xml
<ns2:VigenereDecryptResponse xmlns:ns2="https://fis.vse.cz/">
    <ns2:decrypted>HELLO WORLD</ns2:decrypted>
</ns2:VigenereDecryptResponse>
```