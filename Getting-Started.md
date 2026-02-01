## Getting MyPoio up and running takes less than 5 minutes.

Installation

### 1. Add the following dependency to your `pom.xml`:

```xml
<dependency>
  <groupId>io.github.cm-ms</groupId>
  <artifactId>mypoio</artifactId>
  <version>1.0.4</version>
</dependency>
```

### 2. Your First Model (The "Hello World")

Create a DTO and annotate it. This tells MyPoio how to translate the Excel columns into Java fields.

```java
@ExcelModel(index = 0) // Target the first sheet
public class UserDto {

    @ExcelColumn(index = 0)
    @ExcelRequired
    private String name;

    @ExcelColumn(reference = "B") // or b
    @ExcelEmail
    private String email;
}
```

### 3. Reading the File
Use the ExcelReader to transform your InputStream into a list of valid objects.

```java
try (InputStream is = new FileInputStream("users.xlsx")) {
    ExcelReader<UserDto> reader = new ExcelReader<>(UserDto.class);
    ExcelResult<UserDto> result = reader.initRead(is);

    List<UserDto> users = result.getValidData();    
    
    if (result.hasErrors()) {
        result.getRowErrors().forEach(System.out::println);
    }
}
```