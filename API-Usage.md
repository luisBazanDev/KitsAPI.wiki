# Get all kits
```java
KitsAPI.getKits(); // return a List<Kit>
```

# Get specific kit
```java
KitsAPI.getKit(kitName); // return a Kit object, can be null
```

# Get kitsHelper
```java
KitsAPI.getHelper(); // return a KitsHelper, it is the specific class for plugins that want to use the API in a formal way.
```

# Get KitsNanager
```java
KitsAPI.getManager(); // return a KitsManager, it is a slightly more minimalist API compared to KitsHelper but both options are valid.
```