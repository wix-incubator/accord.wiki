# Getting started

Accord provides [ScalaTest](http://www.scalatest.org/) matchers on validation results; the intended use case is to be able to write a test spec for your domain model and its associated validation rules. To enable ScalaTest integration, add a dependency on the `accord-scalatest` module:

## Using sbt

Add the following to your build.sbt or to the settings in your Scala build configuration:

```scala
libraryDependencies += "com.wix" %% "accord-scalatest" % "0.1" % "test"
```

## Using Maven

Add the following to your POM:

```xml
<dependency>
    <groupId>com.wix</groupId>
    <artifactId>accord-scalatest_${scala.tools.version}</artifactId>
    <version>0.1</version>
    <scope>test</scope>
</dependency>
```

# API

All matchers are provided by the `com.wix.accord.scalatest.ResultMatchers` trait. Simply mix it into your suite or spec as follows:

```scala
import org.scalatest.{FlatSpec, Matchers}
import com.wix.accord._
import com.wix.accord.scalatest.ResultMatchers

class DomainValidationSpec extends FlatSpec with Matchers with ResultMatchers {
  // Your tests...
}
```

As an example, consider the following domain model:
```scala
import com.wix.accord.dsl._

object PrimitiveSchema {
  case class Person( firstName: String, lastName: String )
  case class Classroom( teacher: Person, students: Seq[ Person ] )

  implicit val personValidator = validator[ Person ] { p =>
    p.firstName is notEmpty
    p.lastName is notEmpty
  }

  implicit val classValidator = validator[ Classroom ] { c =>
    c.teacher is valid
    c.students.each is valid
    c.students have size > 0
  }
}
```

All subsequent examples will refer to this domain model.

## Testing success/failure

To test a validation result for success, simply use the provided `aSuccess` matcher:

```scala
"The Person validator" should "return Success on a valid Person object" in {
  val sample = Person( "Wernher", "von Braun" )
  val result = validate( sample )
  result should be aSuccess
}
```

## Testing rule violations

## Testing group violations
