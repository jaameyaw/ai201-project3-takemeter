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

### Hard Edge Cases
1. but, it's $160/month(unless you buy a one-year plan that gets cheaper), not too far from $200/month from claude and codex? why should I switch? This sits between opinion and analysis. I chose opinion because the comment is mainly skepticism, with the price comparison used as support rather than as a full argument.
2. And if the company didn't need $XX,XXX*0.90 (or more) that you would have paid them to further develop their product and stay in business? Maybe the overall flow of money in the economy went from ... This sits between analysis and opinion. I chose opinion because the reasoning is too vague and speculative to count as grounded analysis.
3. Same here, apparently it's a major ADHD thing. I can take notes or I can pay attention and try to understand, but I can't do both. This sits between anecdote and analysis. I chose anecdote because the core evidence is the writer's own experience.
4. >> This is the number one thing I optimize for now: the ability to quickly and safely change significant parts of the code and product.>This was always a good thing. Its value has nothing to do with the advent of AI coding. The value of type safe code did not go up, the cost of development speed has gone down. This sits between analysis and opinion. I chose analysis because it makes a structured claim about development economics.
5. No, it did not. I found the link interesting like anything else open source. Will I use it? No. But I didn’t pick up on any of what you said... This sits between anecdote and opinion. I chose anecdote because it primarily relies on the writer's own personal experience with the post.

## Why These Labels Matter
Hacker News rewards substantive reasoning, but the feed is full of quick stance-taking and personal reports too. Separating analysis from opinion and anecdote lets the classifier surface comments that add the most signal to a thread, rather than treating every confident or first-person remark as equally useful.

## Data Collection Plan
I will collect public comments from HN front-page stories, Ask HN threads, and technical show-and-tell posts via the Algolia API. My target is about 70 examples per label, or roughly 210 total comments, with a balanced sample across story types so the model does not overfit to one style of thread.

If a label is still underrepresented after the first 200 examples, I will keep sampling from threads that naturally produce that label instead of forcing ambiguous examples into the minority class. My fallback rule is to continue until each label has at least 50 examples and the class counts are within about 15 percent of one another.

## Evaluation Metrics
I will use a stratified train/test split and report macro F1, per-class precision, per-class recall, and a confusion matrix. Macro F1 matters because class balance may drift as I collect data, and accuracy alone can hide a model that predicts the most common label too often. Per-class precision and recall matter because the costs of false positives and false negatives are different for each label, especially for analysis, where a false positive would surface a weak comment as if it were substantive.

## Definition of Success
I will consider the classifier genuinely useful if it reaches macro F1 of at least 0.80 on a held-out test set and no class falls below 0.70 F1. For a real community tool, I would also want analysis precision of at least 0.80 so that comments surfaced as substantive are usually actually substantive.

If the model lands between 0.75 and 0.80 macro F1, I would treat it as a borderline assistive sorter rather than something ready for automatic use.

## AI Tool Plan
### Label Stress-Testing
Before I annotate the full dataset, I will ask Copilot or another LLM to generate 5-10 boundary comments between analysis and opinion, and between anecdote and analysis. If several examples are hard to classify cleanly, I will tighten the definitions before labeling anything else.

### Annotation Assistance
I will not use AI pre-labeling for the main dataset. All labels in the CSV will be human-assigned, and any AI output from stress-testing will stay in a scratch note outside the dataset.

### Failure Analysis
After evaluation, I will feed the false positives and false negatives to Copilot or another LLM and ask it to cluster error patterns. I will verify those patterns manually by re-reading the misclassified comments and checking whether the issue is ambiguous labeling, missing context, or surface-form bias.
