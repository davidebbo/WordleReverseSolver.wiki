A few days ago, Ian Mercer wrote a [tweet](https://twitter.com/ianmercer/status/1482381219585150977) that really got my attention:

> Meta Wordle : create an algorithm that uses all the colored squares posted to social media to solve it on the first try.

So you've all seen it a zillion times (and many of you are sick of it!): people play [Wordle](https://www.powerlanguage.co.uk/wordle/) and tweet their results, but in a 'spoiler-free' way that doesn't show any actual letters, e.g.

```
Wordle 208 3/6

⬜🟨🟩⬜🟨
🟩⬜🟩🟩⬜
🟩🟩🟩🟩🟩
```

And the challenge is: given enough of these (for a given problem number), can you get enough information to find the daily word? I found this to be a fascinating challenge, so I decided to make a go at it during the weekend.

## The basic algorithm

Frankly, I couldn't find a brilliant algorithm, so I ended up doing something that is mostly brute force. And since it ran fast enough, I left it at that.

One initial key observation is that there is a rather small set of possible score lines that people can end up with. Each square is either gray (letter not in the word), yellow (in the wrong place), or green (in the right place). So the total number of possible score lines is just 3 to the power of 5, which is 243, and can be represented as an integer (or even just a byte).

The basic algorithm I used to solve it is:
- Read in the same word list that Wordle uses, which has 12,972 words.
- Use Twitter search and get a bunch of tweets for that puzzle. It keeps getting tweets until it gathers 100 distinct result lines (kind of arbitrarily, it's not a magic number). Let's call this the **score set**.
- Go through each word in the dictionary, and look at it as a **potential solution** to the problem
  - Start with a clean copy of the score set for this potential solution
  - For this one candidate word, go through all the other words and treat them as a **guess**. Calculate the score for this `{guess, solution}` pair.
    - if the score is part of the score set, remove it from the score set.
  - After you've looked at all the guess words, look at what's left in the score set:
    - If it's empty, we have found a solution. i.e. a word does doesn't violate any of the score lines.
    - If it's not empty, then it cannot be a solution because there are no guess words that would have led to the leftover score lines.

So yeah, it's totally O(n^2) on the dictionary size, so about 168M score calculations. I suspect that someone smarter than me can find a solution with lower complexity, but again, since it ran fast enough, I just called it done :)

## How does the size of the 'score set' and the specific score lines affect things

In my code, I used a score set with 100 distinct entries, which meant going over several hundred tweets (remember that they're are many duplicate score lines across tweets). Generally, the more you use, the more likely you are to end up with a single solution. If you just use a few score lines, you'll end up with hundreds of solutions.

Also, it's worth noting that some score lines are more useful than others.

e.g. for the score line 🟨⬜⬜⬜⬜, every word in the dictionary would be a 'possible solution', because for every candidate solution, there surely exists another word that shares a letter with it (in a different place). So this score line is effectively useless to solve the problem.

I think that generally, the fewer gray squares there are in the score line, the more it helps reduce the possible solutions. But in any case, the algorithm doesn't differentiate, and uses all the ones it finds (the cost is the same).

## Language choice

I wrote this in C#, mostly because it's the language that I know best. Despite being a Googler now and working more with golang, as a manager I don't get to write much code, and I had a lifetime at Microsoft before that. And generally, I just like C# way better, and the IDE is just amazing. So while I'm *mostly* a Google fanboy, when it comes to development environments I think I'm still a Microsoft fanboy!

I hadn't coded in C# / .NET for a while, and it was my first time using top level statements, which are cool. And I was happy to find that you can do a top level `await`! Used to be much harder with a Main().

## Running multi-threaded

The only real optimzation I made was to use AsParallel() to process the candidate solutions in parallel. That cut down the time by about 5x for me (obviously, it will depend on your CPU and number of cores). Really amazing how this one AsParallel() call takes care of everything without needing to worry about threads at all. That was my first time using it, and I came away impressed.

## Challenges

Interestingly, the biggest challenge had nothing to do with the algorithm itself. Instead, getting the right data from Twitter proved tricky.

First of all, there are multiple color sets that are used. e.g. sometimes the 'no match' square is gray, and sometimes black.

Also, I had to figure out how to parse those characters. They're actually emojis, which use high unicode characters that are made up of two underlying 16 bit characters, known as a surrogate pair. I'm not going to claim to fully understand this, but I learned just enough to parse the damn things.

An even bigger challenge is that some players post results with the incorrect problem number! e.g. it'll say Wordle 211 4/6 when it's really from problem 210. And that completely screws things up! At least, I was able to run my code is a special way to detect those bad tweets (with advance knowledge of the actual solution), which helped me understand the problem. They don't do it on purpose, but it may be due to incorrect clocks, or something. I didn't really solve this, but if I had to, I would try to reduce the tweet time to a certain window, with the the idea that most tweets for a given problem should happen during that day's problem.

## What's the point of this?

Hopefully, it is clear is that the point of this was never to find a way to cheat and get the answer to the day's puzzle. That would be an incredibly inefficient way of cheating, especially given that you can get all the solutions for the next 5 years by just [doing a View Source on the Wordle page](https://twitter.com/davidebbo/status/1483159126733557763)!

Instead, I was just curious whether it would actually work. I knew I could write the algorithm, but I wasn't sure whether it would get things down to one solution, and for the most part it seems that it does if you use enough lines.

And mostly, I needed an excuse to write some code over the long weekend!