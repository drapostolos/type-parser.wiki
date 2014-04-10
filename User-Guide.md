# Type Parser Library

This library parses a simple string (as read from a properties file, System property etc.) into a java type. Currently the following types (and primitives) are supported:

* `java.lang.Long` (`long`)
* `java.lang.Boolean` (`boolean`)
* `java.lang.Character` (`char`)
* `java.lang.Byte` (`byte`)
* `java.lang.Integer` (`int`)
* `java.lang.Short` (`short`)
* `java.lang.Float` (`float`)
* `java.lang.Double` (`double`)
* `java.math.BigDecimal`
* `java.io.File`
* `java.lang.String`
* `java.lang.Class<T>`
* `java.lang.Enum<E>` (Actually any Enum type)
* Any class T that contains a static factory method with the following signature `T.valueOf(String)`. For example any `Enum` class.
(more supported types will be added in next release: 0.2.0)

**In addition to the above, this is also supported:**  
Any of the following generic types (where the type argument(s) is any of the above supported types)
* `java.util.LinkedHashSet<E>` (Example `LinkedHashSet<BigDecimal>`)
* `java.util.Set<E>` (Example `Set<File>`)
* `java.util.ArrayList<E>` (Example `ArrayList<Boolean>`)
* `java.util.List<E>` (Example `List<Boolean>`)
* `java.util.Collection<E>` (Example `Collection<Boolean>`)
* `java.lang.Iterable<E>` (Example `Iterable<Boolean>`)
* `java.util.LinkedHashMap<K,V>` (Example `LinkedHashMap<String, Boolean>`)
* `java.util.Map<K,V>` (Example `Map<Short, Boolean>`)
* Any arrays of the above supported types. Example `Double[]`, `int[]` etc.

# Quick Guide
```java
    StringToTypeParser parser = StringToTypeParser.newBuilder().build();
    
    Integer i = parser.parse("1", Integer.class);
    Set<Integer> setOfInts = parser.parse("1,2,3,4", new GenericType<Set<Integer>>(){});
    List<Boolean> listOfBooleans = parser.parse("true, false, false", new GenericType<List<Boolean>>(){});
    float[] arrayOfFloat = parser.parse("1.3, .4, 3.56", float[].class);
    Map<String, File> mapOfFiles = parser.parse("f1=C:\\temp\\f1.txt,f2=C:\\temp\\f2.txt", new GenericType<Map<String, File>>(){});

```


### API-DOCS
java-doc will be uploaded soon!

### You got Questions/Feedback/Requests/contributions?
Please create a "new issue" in the issue tracker [here at github](https://github.com/drapostolos/type-parser/issues), for any communication. 

### Maven artifact
```xml
<dependency>
  <groupId>com.github.drapostolos</groupId>
  <artifactId>type-parser</artifactId>
  <version>0.1.0</version>
</dependency>
```

## Usage Examples
Comming soon...