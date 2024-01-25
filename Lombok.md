## Gotchas
Custom [Lombok Builder](https://projectlombok.org/features/Builder) method for setting [BigDecimal](https://docs.oracle.com/en/java/javase/19/docs/api/java.base/java/math/BigDecimal.html) value on 2 decimal digit scale by rounding half way up.


Lombok @Builder doesn't use field initializer.
A class private field initialized is not retained by the @Builder. Specifically annotate the field with @Builder.Default

```
@Builder
@Data
public class Person {
    @Builder.Default
    private UUID id = UUID.randomUUID();
    private String name;
}

var p = Person.builder().name("Giri"); // the id is initialized with random uuid, without @Builder.Default, it won't
```

## References
* [The Hidden Dangers of Lombok Annotations in Your Java Code: What You Need to Know](https://medium.com/@miguelangelperezdiaz444/the-hidden-dangers-of-lombok-annotations-in-your-java-code-what-you-need-to-know-8acdce2d6b89)
* [Lombok Builder With Default Value](https://www.baeldung.com/lombok-builder-default-value)