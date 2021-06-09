# check(data:)

Check for valid multiserver addresses using the following regular expresion:​

``` swift
public func check(data: String) -> Bool 
```

  - **name:** `"[a-z][a-z\\-0-9]+"`

  - **data:** `"(?:["-9]|[<-}]|![!~:;])*"`

  - **prototype:** `"\(name)(?::\(data))*"` <br> `"[a-z][a-z\\-0-9]+(?::(?:["-9]|[<-}]|![!~:;])*)*"`

  - **address:** `"\(prototype)(?:~\(prototype))*"` <br> `"[a-z][a-z\\-0-9]+(?::(?:["-9]|[<-}]|![!~:;])*)*(?:~[a-z][a-z\\-0-9]+(?::(?:["-9]|[<-}]|![!~:;])*)*)*"`

  - **multi:** `"\(address)(?:;\(address))*"` <br> `"[a-z][a-z\\-0-9]+(?::(?:["-9]|[<-}]|![!~:;])*)*(?:~[a-z][a-z\\-0-9]+(?::(?:["-9]|[<-}]|![!~:;])*)*)*(?:;[a-z][a-z\\-0-9]+(?::(?:["-9]|[<-}]|![!~:;])*)*(?:~[a-z][a-z\\-0-9]+(?::(?:["-9]|[<-}]|![!~:;])*)*)*)*"`

## Parameters

  - data: Multiserver address to check.

## Returns

Is a valid multiserver address.
