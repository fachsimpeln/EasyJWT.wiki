## Description
The options for the JWT are saved in this object. It contains the Signature Algorithm and it provides the header.

> This object is optional, if you don't define it, it will be automatically created with the default settings.

## Parameters
The JWTOptions constructor accepts a string for the algorithm and that's it.

Parameter | Description
-------- | --------
`$jwt_algorithm` | The algorithm to use for signing

The default value is HS256.

### Supported Algorithms
Signing Algorithm | What is this? 
-------- | --------
HS256   | HMAC-SHA256
HS384   | HMAC-SHA384
HS512   | HMAC-SHA512
none    | not recommended

## Example
Instead of the default algorithm HS256, let's use HS512:
```php
$jwt_options = new EasyJWT\JWTOptions('HS512');
```
