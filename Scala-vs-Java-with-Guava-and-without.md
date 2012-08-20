# FP vs _barely_ OO
## Scala vs Java with Google Guava vs plain vanilla JDK Java

I've been using FP in Java quite successfully; [Google Guava](http://code.google.com/p/guava-libraries/)'s FP features helped me, in some cases, to decimate the pre-existing Java code leaving no room for bugs with that.

[Scala ] (http://www.scala-lang.org/)took it next step up.

To match those, out of the blue, I picked a very common progam developers like to poke at each other, the one [Lutz Prechelt](http://www.mi.fu-berlin.de/w/Main/LutzPrechelt) used back in 2000 to match 7 different languages. He never published the code he used, go figure. I wrote 100% of the Guava part, borrowed the most of Scala implementation from [Martin](http://en.wikipedia.org/wiki/Martin_Odersky) (fixed one small bug he had) and most the plain vanilla one from [Josh Bloch](http://en.wikipedia.org/wiki/Joshua_Bloch)

Here's what I ended up with in the repository:
* [Scala version](https://github.com/mub/brainYard/blob/master/puzzlers/phoneMnemos/PhoneMnemos.scala)
* [Guava version](https://github.com/mub/brainYard/blob/master/puzzlers/phoneMnemos/PhoneMnemosGuava.java)
* [Plain Java version](https://github.com/mub/brainYard/blob/master/puzzlers/phoneMnemos/PhoneMnemosJdk.java)

All runnable with the data files in the same directory passed as the first and the second parameter. Scala tested with the version [2.9.2](http://www.scala-lang.org/node/12603), Guava with [13.0](http://code.google.com/p/guava-libraries/wiki/Release13) along with Oracle JDK `1.7.0_06`.

For this one task, Guava didn't save me much typing; I attribute this for the lack of FP features featured by the Java 7 platform. Guava team did a great job providing what they could but what can you do if the platform does not sport `yield` for one thing. Scala won the lines of code medal hands down -- 33 vs 77 and 84. Didn't test the runtime performance like Lutz did in his match; by the mere guts feelings whatever they worth, I'd expect the plain vanilla JDK run the best.