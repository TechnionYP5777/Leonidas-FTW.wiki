# Parameterized tests
**Requires JUnit 4.**
Parameterized tests allow you to write a test once and run it multiple times with different values instead of writing a test for each set of values.

## Steps
To create parameterized tests several steps should be completed:
1. Add `@RunWith(Parameterized.class)` annotation to the test class. (the relevant imports should be added too). For example:

    ![image](https://cloud.githubusercontent.com/assets/22842727/24314811/a6f942a2-10f4-11e7-98ac-f4e912da8772.png)
2. Create instance variables as parameters to hold the different values. For example:

    ![image](https://cloud.githubusercontent.com/assets/22842727/24314864/eee2e6cc-10f4-11e7-9c36-d300f2068887.png)
3. To state the wanted values for the parameters, add a method that returns the wanted values as a Collection (using `Arrays.asList`). This method should be annotated with `@Parameters` and it should be `public static`. For example:

    ![image](https://cloud.githubusercontent.com/assets/22842727/24310036/5c90f9d6-10df-11e7-8054-399ebb0eb214.png)

    It is also possible to name the tests by adding a `name` parameter to `@Parameters`, like that:

    ![image](https://cloud.githubusercontent.com/assets/22842727/24315261/206bb2ee-10f7-11e7-8226-d93e0ddb91b8.png)

    Now when running the tests you will see this:

    ![image](https://cloud.githubusercontent.com/assets/22842727/24315336/7f85cd6e-10f7-11e7-9f76-bc72a8f5b06f.png)
4. To let the runner know which variable gets which value you have two options: (you should do **only one** of those options)
    * Create a public constructor that gets the values and sets the variables, like that:

        ![image](https://cloud.githubusercontent.com/assets/22842727/24315617/0c5b4772-10f9-11e7-91a6-66a334306ee8.png)
    * Add annotations on the variables, like that:

        ![image](https://cloud.githubusercontent.com/assets/22842727/24315677/7975ab2c-10f9-11e7-931c-80cf29d1e945.png)

        Notice that in this option the variables **have to be public**. The parameter to the annotation is the index for setting the values, this annotation without a parameter sets the index to default as 0, **so make sure to not use it twice!**

5. And finally you can write your test! Make sure to use the variables you created before for the parameterization. For example:

    ![image](https://cloud.githubusercontent.com/assets/22842727/24315403/dac10676-10f7-11e7-8d18-fe6f99ab5f4f.png)

# More info
More information about parameterized tests can be found here:
* [JUnit Javadoc](http://junit.org/junit4/javadoc/4.12/org/junit/runners/Parameterized.html)
* [JUnit github repo](https://github.com/junit-team/junit4/wiki/parameterized-tests)
* [Tutorials point](https://www.tutorialspoint.com/junit/junit_parameterized_test.htm)