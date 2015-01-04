## Java Development Kit (JDK)

* Download the latest version of JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and install.
* Make sure the version is 1.8.x or higher by typing `java -version` on a terminal.

## Eclipse

* Download the latest version of Eclipse from [here](http://www.eclipse.org/downloads/) and install.
* Launch Eclipse by double-clicking [the icon](http://www.eclipse.org/downloads/images/classic2.jpg).
 * If it prompts to specify a working directory, keep the default one (`Workspace`).
 * If it shows a `Welcome` tab, close the tab.
* Create a new project `CS323` by choosing `File -> New -> Java Project`.
* Create a package `cs323.utils` by right-clicking `[CS323] -> New -> Package`.
* Create a class [`MathUtils`](../../blob/master/src/main/java/edu/emory/mathcs/cs323/utils/MathUtils.java) by right-clicking `{cs323.utils} -> New -> Class`.
* Add the following methods to the `MathUtils` class:
```
static public int sum(int[] array)
{
    int sum = 0;

    for (int i : array)
        sum += i;

    return sum;
}

static public void main(String[] args)
{
    System.out.println(sum(new int[]{1,2,3,4,5}));
}
```
* Run the program by choosing `Run -> Run`.
* If you see `15` on the console, your program is successfully run.

## JUnit Test

* Right click on the `CS323` project and choose `Build Path -> Add Libraries`.
* Choose `JUnit` and add `JUnit 4`.
* Create a class [`MathUtilsTest`](../../blob/master/src/test/java/edu/emory/mathcs/cs323/utils/MathUtilsTest.java) under the `utils` package.
* Add the following method to the `MathUtilsTest` class.
 * Make sure to include the [`@Test`](http://junit.sourceforge.net/javadoc/org/junit/Test.html) annotation.
```
@Test
public void testSum()
{
    assertEquals(MathUtils.sum(new int[]{1,2,3,4,5}), 15);
}
```
* Run the test by choosing `Run -> Run`.
* If you see a green bar, all your tests have passed.
