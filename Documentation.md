If you're new to mutation testing, you might like to read [What is mutation testing?](https://ninjaturtles.codeplex.com/wikipage?title=What is mutation testing%3f) at the NinjaTurtles project and/or the [Wikipedia page](http://en.wikipedia.org/wiki/Mutation_testing) on the subject. 

But very briefly: Say you are testing a method to multiply 2 numbers. You pass numbers 3 and 1, and expect (assert) the number 3 as result (3 * 1 = 3)
**A good test will fail when the subject code does something else than expected.** But in this case, if the subject instead of multiplying divides the numbers, it will still return 3 and the test will be none the wiser. This means the test has been designed poorly.
Mutation analysis discovers this fault because it will actually try to inject changes (such as the division instead of multiplication) into your subject code and will expect tests to start failing. If they don't, something is wrong and you should know.
In this case you'd fix the test by say making the numbers 2, 3 and expecting 6.

## How to use it
This is extremely easy.
As long as you have the required coverage engine (opencover) installed, and your unit testing engine is supported (mstest currently), you just **run Splinter.exe in a directory where your test+subject code resides**, and see what happens. 
Let me know if you were impressed :)

In the above mentioned case, this would crunch on your code for a while and then report something like:
{"Missed mutation: method 'System.Int32 Subject::Multiply(System.Int32,System.Int32)', mutation '0003: Mul => Div'"}

## [How does it work](How-does-it-work)

[Links](Links)