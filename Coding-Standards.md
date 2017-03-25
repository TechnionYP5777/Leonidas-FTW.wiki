# IntelliJ Spartanizer's Coding Standards

This wiki page will cover the coding standards used throughout the project, which one must follow in order to contribute to this project. Most requirements will follow the Java 8 spirit, along with some that are unique for this project.

## Class Documentations

Each class must have a Javadoc preceding its delaration that includes the author of the class, and the date it was created. Preferably, this Javadoc will also include a short explanation about the class and how to use it.

## Stream API

Use the newly introduced stream API instead of old fashioned loops. This means that simple loops that operate on all variables, perform maps, reductions, etc... should be replaced with the appropiate calls to the functions in the stream API. Of course not all for loops can be replaced with stream calls - use your discretion and tools provided by IntelliJ to make sure the new API is used where possible.

## Return Empty Containers Instead of `null`s

When a method returns a containers and receives an illegal parameter, an empty containers should be returned instead of `null`. For example, instead of writing the following method:

```Java
public List<Integer> yes(String a) {
    if (a == null) {
        return null;
    }

    return Arrays.asList(1, 2, 3);
}
```

you should write something like:

```Java
public List<Integer> yes(String a) {
    if (a == null) {
        return new ArrayList<>();
    }

    return Arrays.asList(1, 2, 3);
}
```

This prevents overhead caused by many null checks.

## Warnings Policy ##