# check(data:)

Check for valid multiserver addresses using the following regular expresion:​

``` swift
public func check(data: String) -> Bool 
```

``` 
let name = #"[a-z][a-z\-0-9]+"#
let data = #"(?:["-9]|[<-}]|![!~:;])*"#
let prototype = "\(name)(?::\(data))*"
let address = "\(prototype)(?:~\(prototype))*"
let multi = "\(address)(?:;\(address))*"
```

## Parameters

  - data: Multiserver address to check.

## Returns

Is a valid multiserver address.
