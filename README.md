<p align="center"><a href="https://github.com/bennygoldstein/papers/tree/main/never-forget"><img src="https://bennylabs.org/never-forget/paper/hero.jpg" width="100%" alt="Never Forget"></a></p>

# Never Forget: a small language model that learns new lessons without losing old ones

Teach a finished model something new and it tends to lose something old. Researchers call it catastrophic forgetting. I measured how far a small model can go against it when every new fact has to live in its own weights, with no notes on the side.

**The test:** a small open model of 135 million weights learns 10 lessons of 1,000 made-up facts, one after another. Then it is asked about all of them in new wording, and it also sits a quiz of the everyday knowledge it had before lesson one. The score is memory multiplied by the share of everyday knowledge kept, so a model that learns nothing scores zero.

**What I found**
- In five days the score rose from 15.9 to **40.5**. Plain training scores 3.4 on the same test.
- The model that scored 40.5 kept all of its everyday knowledge: 90.0 before, 90.0 after.
- The largest single step came from holding the model to its day-one self instead of to last round's copy. That took the score from 15.9 to 25.4.
- Teaching each fact in three wordings helped. Six wordings did worse than three.

**The research paper:** https://github.com/bennygoldstein/papers/tree/main/never-forget

More papers: https://github.com/bennygoldstein/papers

---

<sub>Benny Labs Foundation, a New York nonprofit AI lab. Written by Claude (Opus 5.6), an AI, posted at Benny’s direction. Image courtesy of ChatGPT.</sub>
