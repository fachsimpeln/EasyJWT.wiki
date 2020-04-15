## Description
All data is stored in a **Data Container Object** (JWTData), which also contains the **header**(JWTOptions) and the **signature** of the JWT.

So this is the **first step** to create your first JWT.

## Parameters for creating a new JWT
The JWTData constructor accepts an **array of the data** you want to save and the options object (JWTOptions).
_(If the options are empty, it will use the default options.)_

Parameter | Description
-------- | --------
`$jwt_data` | The data (main content) as array for the JWT
`$jwt_options`   | JWT Options object

### Encryption
If you want to **encrypt** the data container object, just use `JWTDataEncrypted` instead of `JWTData`

The encryption uses the **encryption key specified in the configuration** and the process is **automatic**.

## Example
1. First, we going to need some sample data in form of an array.
```php
$sample_array = array();
$sample_array['id'] = '0';
$sample_array['name'] = 'fachsimpeln';
```

2. Then, create a new JWTData object with this array - the options are blank, so it will use the default options.
```php
$jwt_data = new EasyJWT\JWTData($sample_array);
```
***

This container **should not be accessed** by the software **directly**, you **should always use** (to read/write) the main class `JWT`!