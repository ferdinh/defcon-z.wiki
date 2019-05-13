## Testing Framework
Unity Test Runner, NUnit 3.0 or higher.

## Commonly used Assertion
[Assert.That](https://github.com/nunit/docs/wiki/Assertions)

## Asserting Numeric
`Assert.That(2.0, Is.EqualTo(2.0).Within(0.0001))`

`Assert.That(2.0, Is.EqualTo(2.0).Within(1.0).Percent)`

### Asserting Exception
[Assert.Throws<TException>](https://github.com/nunit/docs/wiki/Assert.Throws)

[Assert.Multiple](https://github.com/nunit/docs/wiki/Multiple-Asserts)