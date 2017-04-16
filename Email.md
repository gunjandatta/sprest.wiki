[[Home|Home]]

This is a static class which allows you to send an email.

## Example
```
JavaScript:
$REST.Email.send({ ... });

NodeJS:
import {Email} from "gd-sprest";

Email.send({ ... });
```

## Properties
* AdditionalHeaders - Optional array of key-value pairs.
* BCC?:string | Array<string>
* Body:string
* CC?:string | Array<string>
* From: string
* To: string | Array<string>
* Subject: string

## Methods

### send(properties)
* properties - An object containing the defined properties from above.