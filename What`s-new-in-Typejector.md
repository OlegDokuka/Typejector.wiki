# Typejector 0.3

***

## Introduce own test engine

For full own integration **Typejector** provide own test engine with default **Mocha** implementation.

To start using it just add extra annotation to your code and enjoy it!

    @testCase
    export class MyFirstTestCase {
        @testMethod
        public firstTestMethod() {
            expect(false).toBe(true);
        }
    }

*[More about it]()*

## More annotation and features

In new version **Typejector** introduce several annotation

 - ***[@postConstructor]()*** - mark some method, that would be invoked after instance creation;
 - ***[@config]()*** - configuration class marker;
 - ***[@factoryMethod]()*** - method annotation allowed only in configuration. Mark method as factory method for special class;
