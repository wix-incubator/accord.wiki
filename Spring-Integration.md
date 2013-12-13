# Getting started

Accord provides an integration layer for [Spring Validation](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/validation.html) as part of the `accord-spring3` module. The first step is to add the dependency to your build configuration:

## Using sbt

```scala
libraryDependencies += "com.wix" %% "accord-spring3" % "0.1"
```

## Using Maven

Add the following to your POM:

```xml
<dependency>
    <groupId>com.wix</groupId>
    <artifactId>accord-spring3_${scala.tools.version}</artifactId>
    <version>0.1</version>
</dependency>
```

# Hookup into Spring

Two elements are required to integrate Accord with Spring:

## Validator Resolver

Because Accord is intended to be used in Scala code directly, it does not provide any out-of-the-box facilities for registering validators with an IoC container. The Spring integration layer adds the concept of a _validator resolver_, which is essentially responsible for answering the question: given a type `T`, what is  `Validator[T]`? This is normally handled by the implicit parameter requirement of the Accord `validate` API.

A resolver extends the trait `AccordValidatorResolver`; currently the only implementation available out-of-the-box is the default `CompanionObjectAccordValidatorResolver`, which for any class `T` tries to find a suitable validator in the companion object for `T`. For example:

```scala
object ExampleModel {
  import dsl._

  case class Test1( field: Int )
  case object Test1 {
    implicit val validatorOfTest1 = validator[ Test1 ] { t => t.field should be > 5 }
  }

  case class Test2( field: String )
  implicit val validatorOfTest2 = validator[ Test2 ] { t => t.field is notEmpty }
}
```

In this case, the `Test1` validator will be correctly resolved. but the `Test2` validator will not be found because it does not reside in the `Test2` companion object. 

## Validator Factory

# Caveats

* ObjectError vs FieldError
* Error code
* Memoization
