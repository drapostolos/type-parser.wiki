## Type Parser Library

This library parses a string (as read from an xml file for example) into java types. Currently the following types (and primitives) are supported:

* `Long` (`long`)
* `Boolean` (`boolean`)
* `Character` (`char`)
* `BigDecimal`
* `Byte` (`byte`)
* `Integer` (`int`)
* `Short` (`short`)
* `Float` (`float`)
* `Double` (`double`)
* `File`
* `String`
* `Class<?>`
* Any class that contains a static factory method with the following signature `valueOf(String)`. For example any `Enum`class

(more supported types will be added with time...)

**In addition to the above, this is also supported:**
* Any arrays of the supported types. Example `Double[]`, `int[]` etc.
* Any `Set<E>` of the supported types. Example `Set<File>`, `Set<Long>`
* Any `List<E>` of the supported types. Example `List<Class<?>>`, `List<Character>`
* Any `Map<K, V>` of the supported types. Example `Map<String, Boolean>`, `Map<Integer, File>`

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
java-doc will be uploaded soon...

### You got Questions/Feedback/Requests/contributions?
Please create a "new issue" in the issue tracker [here at github](https://github.com/drapostolos/type-parser/issues), for any communication. 

### Maven artifact
type-parser will be deployed in maven central repository: https://oss.sonatype.org/. anytime soon...

## Usage Examples
comming ...