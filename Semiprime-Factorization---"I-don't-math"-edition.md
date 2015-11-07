## What is Semiprime Factorization? ##

- [A brief refresher](#a-brief-refresher)
- [Other numbers to worry about](#other-numbers-to-worry-about)
- [How to factor semiprimes](#how-to-factor-semiprimes)
- [Why are you doing this?](#why-are-you-doing-this)
- [Okay, I'm ready to help!](#okay-im-ready-to-help)

**If you consider yourself a "math person", there is [a more congenial version](https://github.com/entangledloops/heuristicSearch/wiki/Semiprime-Factorization) of this page available, just for you!**

DISCLAIMER:

All claims and discussion concerning numbers on this website are restricted to the whole numbers only! This project treats decimals like alternative medicine&mdash;they don't exist and we aren't interested in them.

### A brief refresher ###


There are two words in the page title that might be confusing you: The first is **semiprime** and the second is **factorization**.

Recall from grade school that if you multiply any two numbers, the result is called a **product**. The numbers you multiplied together are called **factors**.

- Example: Multiply `11` by`13` and you get `143`. Here, `143` is the product while `11` and `13` are its factors.

Not all numbers have factors. For example, `7`, `11`, `13`, and `41` do not have any factors. Numbers that don't have factors are called **prime** numbers. Every other number is called a **composite** number, simply because they are all *composed* of primes.

- Example: `7 * 5 = 35`. The number `35` is a composite number because it can be rewritten as `7 * 5`.
- Example: `6 * 4 = 24`. Although `24` is a composite number that can indeed be broken into `6` and `4` (and yes, they are technically factors), we can do even better. (Maybe you realized that `12 * 2` is also `24`&mdash;a sort of mathematical "hint" that there is a better solution available.) 

The process of finding a number's prime factors is called **factorization**. On this website, in my research, and in the general world of mathematics, we are only interested in **prime factors**. Why? Because they can't be broken down any further, and so we think of them as being the building blocks. The primes are like the foundation that composite numbers are built from. Notice that `4`, `6`, and `12` are not prime, they are composite because `2 * 2 = 4`, and `2 * 2 * 3 = 12`, and so forth. Therefore, the "true" or interesting factorization of `24`&mdash;the *prime factorization*&mdash;is: `2 * 2 * 2 * 3 = 24`, which is more interesting because it cannot be further broken down.

Now you've learned that when somebody on the street hands you piece of paper with a number scribbled on it, it's either prime or composite. That is, it has either zero factors or it has some factors. That's it; there is no other kind of number to worry about.

### Other numbers to worry about ###

Not all products are created equal. As we have just seen, `24` has more than one set of composite factors: `2 * 12` and `4 * 6`. However, take `143` from the first example. Now *there's* a number! It only has two factors: `11` and `13`. With `143`, there isn't a single composite factor to be found, isn't that nice? Numbers like `143` are dear to my heart because they are called **semiprime:** *numbers that have exactly two prime factors*. No more, no less.

Semiprime numbers are easy to create! All you have to do is take any pair of prime numbers and multiply them together.

- Example: `3 * 7 = 21`. `21` is semiprime.
- Example: `19 * 31 = 589`. Guess what? `589` is semiprime.
- Example: `43 * 101 = 4343`. Yup.
- Example: `37975227936943673922808872755445627854565536638199 * 40094690950920881030683735292761468389214899724061 = 1522605027922533360535618378132637429718068114961380688657908494580122963258952897654000350692006139`

Perhaps that last one struck you as an odd choice. Or maybe your name is [Arjen Lenstra](https://en.wikipedia.org/wiki/Arjen_Lenstra) and you thought it was pefectly reasonable, being [RSA-100](https://en.wikipedia.org/wiki/RSA_numbers#RSA-100) and all.

You see, it's easy to *create* large semiprime numbers&mdash;all you need are two large prime numbers and a calculator. But by now, you might have realized that going *the other way* isn't quite so easy. In fact, it's really really hard. So hard that it's currently the basis of most encrypted communication on the internet, whether you're shopping on Amazon or connecting to your home WiFi router. 

The enormously-abridged version of modern cryptography goes like this: 

1. Your computer has a secret, gigantic prime number. So does the WiFi router. 
1. You and your router share your numbers with each other, and (cross your fingers) hope that nobody is looking.
1. You and your router make a gigantic, semiprime baby by old-fashioned multiplication.
1. You and your router then "use" your baby to encrypt all of your communications. When you want to read an encrypted message, you simply "divide" it by your secret prime number, and recover the original message.

Somebody working at the NSA or RSA just spit out their coffee at that treatment...but hey, I'm not getting paid here. There exist other forms of encryption that are still far away from being adopted, but may offer much better security in the long run. (See [elliptic curve cryptography](https://en.wikipedia.org/wiki/Elliptic_curve_cryptography).)

Now you can see why there's at least one practical reason to factor semiprime numbers in your spare time with me. Woo-hoo!

### How to factor semiprimes ###

A bunch of different techniques have been developed and I'm not going to explain any of those; we're only going to look at my technique; sorry about that! But not only would discussing other techniques exhaust both of us, but this page would be so long you wouldn't have started reading it.

Here is my idea in a nutshell: 

1. Start building a tree of possible factors from the [bottom-up](https://en.wikipedia.org/wiki/Top-down_and_bottom-up_design).
1. Choose which branch in the tree to follow based upon statistical and theoretical analysis of semiprime numbers.
1. Split the work up onto as many processors as possible, and hopefully find a solution.

Let's look at an example:

- Suppose you want to factor our old friend `143`. Let's pretend that `143` looks soooo big to you, that you'll just never be able to guess that it's `11 * 13`. (If you want, pick your own custom-made semiprime instead of `143`, it doesn't make any difference.)
- Now that we've agreed `143` is so big that guessing is out of the question, we'll instead start by "building" a tree of possible factors out of the information available.
- Notice that the number `143` ends in a `3`. This is useful, because it means that its two factors must either be: `...1 * ...3 = 143` **or** `...7 * ...9 = 143`. Right? Right. (Because `7 * 9 = 63`, so we'd have written a `3` in the first place and carried the `6` over.) So you can see that the first **node** in the tree has two **edges** (or branches):

![143 Tree](http://www.entangledloops.com/img/143-tree-b10.png)

We repeat this process until we eventually multiply two of our partially constructed factors together and reach our desired goal. In this case, we would reach `...11 * ...13 = 143`, and suddenly realize we don't need the `...` anymore. Hooray!

### Why are you doing this? ###

Because it's interesting to me, and there is [a list](https://en.wikipedia.org/wiki/RSA_numbers) of never-before-factored semiprime numbers that I would like to try and tackle. [RSA Security](https://en.wikipedia.org/wiki/RSA_Security) used to pay $$$ if you found the listed semiprimes' factors, but sadly that part is over. However, I'm still interested in this problem and would like to try my technique (which is really called **heuristic search**. You can find somewhat technical definition [here](http://artint.info/html/ArtInt_56.html), and you can find my explanation of the most popular use-case, known as A-star [here](https://github.com/entangledloops/heuristicSearch/wiki/A*)).

### Okay, I'm ready to help! ###

Awesome! Thanks for reading this and your willingness to help. In return, I will include your name and organization (if you have one) in the final publication of my work in whatever academic journal receives it, whether or not you actually crack a number. If one of your devices actually is responsible for finding the factors, I will list you first in the "special thanks" section. You have a pretty good chance of cracking a number, seeing as not many people are likely to help me! I will also post a link to the final publication here (probably in an AI or math journal, but it isn't decided yet.)

All you need to do is [download and run the semiprime factorization client](https://github.com/entangledloops/heuristicSearch/blob/master/SemiprimeFactor/out/artifacts/SemiprimeFactor_jar/SemiprimeFactor.jar?raw=true)! If you don't trust me, [build it from source](https://github.com/entangledloops/heuristicSearch/tree/master/SemiprimeFactor).

If you want a more detailed treatment that will be updated more frequently with my latest results, [checkout this page](https://github.com/entangledloops/heuristicSearch/wiki/Semiprime-Factorization). Thanks again!