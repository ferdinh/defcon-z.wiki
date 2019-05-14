## Testing Framework
Unity Test Runner, NUnit 3.0 or higher.

## Base Test Class (Optional)
You may inherit `BaseTest` class if you are trying to test `MonoBehaviour` objects. It exposes `GameObject _gameObject` field.
Methods are safe to override and ensure that the methods are tagged with its relevant attribute.

> Note: Although it is allowed to decorate multiple methods with the same attribute (`SetUp`, `TearDown`, etc). It is **not recommended** as the order of execution cannot be guaranteed.

Example
```c#
public class SampleMonoBehaviourTest : BaseTest
{
    // Additional fields for your test class
    private float _extraFields;

    [SetUp]
    public override void SetUp()
    {
        base.SetUp();

        // Do the things that you need here
        _extraFields = 10.0f;
    }

    [TearDown]
    public override void TearDown()
    {
        base.TearDown();

        // Do the things that you need here
        _extraFields = 0.0f;
    }

    [Test]
    public void DoSomeTestHere()
    {
        // Arrange
        ...
        // Act
        ...
        // Assert
        ...
    }
}
```

## Commonly used Assertion
[Assert.That](https://github.com/nunit/docs/wiki/Assertions)

## Asserting Numeric
`Assert.That(2.0, Is.EqualTo(2.0).Within(0.0001))`

`Assert.That(2.0, Is.EqualTo(2.0).Within(1.0).Percent)`

### Asserting Exception
[Assert.Throws<TException>](https://github.com/nunit/docs/wiki/Assert.Throws)

[Assert.Multiple](https://github.com/nunit/docs/wiki/Multiple-Asserts)