# Project Plan

## Community
I am studying Hacker News comments. HN is a good fit because the discussion is public, text-heavy, and mixed in quality: some comments make careful technical or economic arguments, some are quick reactions, and some are first-person reports from people who have actually used the tools or systems being discussed. That mix makes it useful for a small classification task that tries to separate substantive reasoning from stance and personal experience.

I will collect examples from public HN threads through the Algolia API so I can reach 200+ labeled comments without relying on private data.

## Labels
The labels are intended to be mutually exclusive. If a comment seems to fit more than one label, I will assign the label that matches the comment's dominant purpose.

### analysis
Definition: A comment makes a structured claim backed by concrete facts, causal reasoning, numbers, technical explanation, or a checkable comparison.

Examples:
1. In a thread about OpenBSD on Loongson hardware, a commenter explained that the keyboard really does sit behind an AMD CS5536 PCI-ISA bridge and cited specific OpenBSD device details.
2. In a discussion about universities and venture capital, a commenter argued that universities provide cross-disciplinary expertise, recruitment, grants, credibility, and equipment, which is a reasoned case rather than a bare opinion.

Hard edge case:
And if the company didn't need $XX,XXX*0.90 ... Maybe the overall flow of money in the economy went from ... equals or is greater to ...? This looks analytical because it gestures at an economic model, but the math is too loose to be truly grounded. I will label a post like this as analysis only when the evidence is specific enough that it could survive without the rhetorical framing.

### opinion
Definition: A comment mainly states a stance, judgment, or reaction without enough evidence or explanation to stand on its own.

Examples:
1. Australia - particularly the Albanese administration - is extremely anti democratic. They have no principled understanding of civil rights.
2. Wishful thinking has it that we rally our representatives to let OpenAI and consorts rot. The last thing people should do is bail these delusional people out.

Hard edge case:
but, it's $160/month ... why should I switch? This has a concrete price comparison, but the real function of the comment is skeptical judgment. I will keep it in opinion unless the price comparison is used as part of a broader argument with more evidence.

### anecdote
Definition: A comment primarily reports the writer's own experience, observation, or situation, even if it hints at a broader pattern.

Examples:
1. They're a mainstay at my local Japanese and Korean BBQ restaurants.
2. I love going to restaurants that were built when smoking indoors was a thing and trying to figure out where the smoking section used to be.

Hard edge case:
Same here, apparently it's a major ADHD thing. I can take notes or I can pay attention and try to understand, but I can't do both. This is personal experience plus a generalization. I will label it anecdote because the writer is grounding the comment in lived experience, not making a fully supported general claim.

