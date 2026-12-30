# Joshua Normandin

I'm a builder in Ottawa. I make tools that check their own work.

Most of what I build comes down to one question: is this actually working, or does it just look like it is? So my projects test themselves, keep the failures, and publish the numbers either way. If a result can't be reproduced, I don't count it.

Before software I worked construction, welding, and mechanical repair. Same rule carried over: if it isn't load-tested, it isn't finished.

## What I've built

### Nemesis — attacks AI agents to see if they can be tricked
I point it at an AI agent and try to break it with prompt injection and tool abuse, then grade exactly what happened. No AI judge, just recorded evidence. It's on PyPI and I publish the results, including when I get them wrong and have to correct them.
[Repository](https://github.com/kopekijay11-hub/nemesis) · [PyPI](https://pypi.org/project/nemesis-harness/)

### Parapix — tells you if your trading edge is real or luck
Every trader has tried 200 versions of a strategy and picked the best-looking one. Parapix checks whether that winner is skill or just the luckiest coin flip. `pip install parapix`
[Repository](https://github.com/kopekijay11-hub/parapix) · [PyPI](https://pypi.org/project/parapix/)

### HarnessLab — proof instead of guessing about your agent
Change your agent's instructions and HarnessLab runs both versions on the same tasks so you can see if the change actually helped. My own operating rules didn't. I published that too.
[Repository](https://github.com/kopekijay11-hub/harnesslab)

### Feedline — my own news, jobs, and sports dashboard
It pulls from 62 sources, groups stories about the same thing together, and shows me one clean page on my phone. Java and Spring Boot, running on a small computer at home.
[Repository](https://github.com/kopekijay11-hub/feedline)

### KnockOn — release notes written from your real commits
It reads what actually changed and writes the release notes from that, so nothing gets invented. Honest status: it hasn't clearly beaten the free options yet, and I said so in the repo.
[Repository](https://github.com/kopekijay11-hub/knockon) · [PyPI](https://pypi.org/project/knockon/)

### OrbitAlgo — my trading system research
I test trading strategies by the million and keep only what survives honest testing. Most don't. One metals strategy out of 694,656 candidates made it to demo trading, and energy produced zero out of 995,328. I publish those numbers because they're the truth of how this works.
[DEV post](https://dev.to/kopekijay11hub/i-tested-1689984-trading-strategy-candidates-one-survived-1f4n)

## How I work

- I set the bar before I run the test, not after I see the results.
- Failures get published next to the wins. A miss is a miss.
- Python, Java / Spring Boot, Docker, PostgreSQL, Kafka.
- Open to backend, systems, and developer-tooling work in Ottawa or remote across Canada, and contract work.

## Contact

Email: [kopekijay11@gmail.com](mailto:kopekijay11@gmail.com) · [DEV](https://dev.to/kopekijay11hub)
