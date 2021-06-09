# decode(data:)

Parse a multiserver address string.

``` swift
public func decode(data: String) throws -> [[Address]] 
```

### Format

  - *name:*\* `[a-z] [a-z0-9\-]+`            =\> Name may contain lower case, digits, and -. must start with lower case.

  - *escaped:*\* `![!:;~] `                  =\> Special characters \!:;~ may be escaped with \!.

  - *data:*\* `["-9] | [<-}] | escaped`      =\> Data field may contain any non-space character, but special characters must be escaped.

  - **prototype:** `name (:data)*`           =\> A protocol is a name and zero or more data elements.

  - **address:** `protocol (~ protocol )*`   =\> An address is 1 or more protocols.

  - **multi:** `address (; address )*`       =\> A multiaddress is 1 or more addresses.

### Examples

``` 
net:wx.larpa.net:8008~shs:DTNmX+4SjsgZ7xyDh5xxmNtFqa6pWi5Qtw7cE8aR9TQ=
ws://wx.larpa.net~shs:DTNmX+4SjsgZ7xyDh5xxmNtFqa6pWi5Qtw7cE8aR9TQ=
```

*Notice how both* `ws://` *and* `ws:` *are valid multiserver addresses.*

## Parameters

  - data: Multiserver address string.

## Throws

Throws invalidMultiserverAddressString error if the string is not a valid multiserver address.

## Returns

Decoded multiserver address.
