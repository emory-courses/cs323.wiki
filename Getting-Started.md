## Java Development Kit (JDK)

* Download the latest version of JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and install.
* Make sure the version is 1.8.x or higher by typing `java -version` on a terminal.

## IntelliJ

* Download the community version of IntelliJ from [here](https://www.jetbrains.com/idea/download), install, and launch the program.
* Click `Create New Project`:
  * Choose `Java` on the left pane and set the project SDK to a java version `1.8.*`.
  * Set the project name to `CS323`.
* Right click on the `src` directory and create a new package called `edu.emory.mathcs.cs323.utils`.
* Right click on the `edu.emory.mathcs.cs323.utils` package and create a new class called [`MathUtils`](../tree/master/src/main/java/edu/emory/mathcs/cs323/utils/MathUtils.java).
* Add the following methods to the `MathUtils` class:
```
static public int getMiddleIndex(int beginIndex, int endIndex)
{
    return beginIndex + (endIndex - beginIndex) / 2;
}
	
static public void main(String[] args)
{
    System.out.println(getMiddleIndex(0, 10));
}
```
* Run the program by choosing `[Run] -> [Run]` on the top menu.
* If you see `5` on the console, your program is successfully run.

## JUnit Test

* Right click on the `edu.emory.mathcs.cs323.utils` package and create a new class called [`MathUtilsTest`](../tree/master/src/test/java/edu/emory/mathcs/cs323/utils/MathUtilsTest.java).
* Add the following method to the `MathUtilsTest` class.
 * Make sure to include the [`@Test`](http://junit.sourceforge.net/javadoc/org/junit/Test.html) annotation.
```
@Test
public void getMiddleIndexTest()
{
    assertEquals(MathUtils.getMiddleIndex(0, 10), 5);
}
```
* You must see `@Test` in red. Hover over and add `JUnit5` to the classpath.
* You must see `assertEquals` in red. Hover over and import the necessary component.
* Run the test by choosing `[Run] -> Run`.
* If you see a green bar, your test is passed.