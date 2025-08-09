Yay, copy and paste!

Find what file you need and CHANGE ALL FIELDS WITH "___ HERE"

Also, please be aware of what is in your code and what you NEED in your code. No extra code!

UNIT TEST
```java
class classNameHere {
  static final double DELTA = 1e-2; // acceptable deviation range

  Object objectsHere;

  @BeforeEach // this method will run before each test
  void setup() {
    objectsHere = new Object();
  }

  @AfterEach // this method will run after each test
  void shutdown() throws Exception {
    objectsHere.stop();
  }

  @Test // marks this method as a test
  void test() {
    objectsHere.run();
    assertEquals(
        true, objectsHere.isPhredAmazing(), DELTA); // make sure that the value is correct
  }
}
```