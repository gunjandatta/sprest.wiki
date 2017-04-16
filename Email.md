[[Home|Home]]

This is a static class which allows you to send an email.

## Example
```
$REST.Email.send({ ... });
```

## Properties
* AdditionalHeaders - Optional array of key-value pairs.
* BCC?:string
* Body:string
* CC?:string
* From: string
* To: string
* Subject: string

## Methods

### send()
* [[properties]]