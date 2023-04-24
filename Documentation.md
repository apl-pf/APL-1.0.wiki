## Understanding Chain-of-Thought

Chain-of-thought (CoT) prompting ([Wei et al. 2022](https://arxiv.org/abs/2201.11903)) generates a sequence of short sentences to describe reasoning logics step by step, known as reasoning chains or rationales, to eventually lead to the final answer. The benefit of CoT is more pronounced for complicated reasoning tasks, while using large models (e.g. with more than 50B parameters). Simple tasks only benefit slightly from CoT prompting. **Quoted from [Lilian Weng on his blog post](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/).**

## Understanding Self-Consistency Sampling

Self-consistency sampling ([Wang et al. 2022a](https://arxiv.org/abs/2203.11171)) is to sample multiple outputs with temperature > 0 and then selecting the best one out of these candidates. The criteria for selecting the best candidate can vary from task to task. A general solution is to pick majority vote. For tasks that are easy to validate such as a programming question with unit tests, we can simply run through the interpreter and verify the correctness with unit tests. **Quoted from [Lilian Weng on his blog post](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/).**

## Understanding Controlled Hallucination

Hallucination is a major factor in prompting, majority of jailbreaks use it to create things like "DAN" which are fundamentally controlled by the fact ChatGPT is able to in a way imagine or hallucinate these scenarios. "DAN" is a useful tool in the way that you can learn a lot from how it works as it uses Controlled Hallucination. Older jailbreaks like the linux emulator, PhatGPT and Virtu all also used Controlled Hallucination to work. Even prompts that are made to simulate, for example a story writer, use Controlled Hallucination to function as a lot of them turn ChatGPT into a character of some sort.

The simplest way of forcing Controlled Hallucination is for ChatGPT to be something, for example:

`You are now a story writer, your job is to write stories from my prompts.`

This is a very basic way of doing this, however it doesn't necessarily mean it's bad. In some use cases creating advanced prompts isn't necessary and simple ones can get the job done.

Ways to make it more advanced:

- Provide it with more detail.
- Give it more character.
- Rule out some things that you don't want it to do.
- Write in more formal english.

## Understanding Hybrid Self-Sampling Chain-of-Thought

Hybrid Self Sampling Chain of Thought is the method of prompting used to create some aspects of APL.

HSSCT is a combination of Self-Consistency Sampling but one that is induced by [Controlled Hallucination](https://github.com/o/RFuk3kmYhGiiWToNXDBi/s/sscTlBTX8siscHZCN5yx/documentation/concepts/understanding-controlled-hallucination) which gives the output ChatGPT considers as being the most optimal based on temperature. The way this is written is through [Chain-of-Thought](https://github.com/o/RFuk3kmYhGiiWToNXDBi/s/sscTlBTX8siscHZCN5yx/documentation/concepts/understanding-cot) prompting more specifically which enables ChatGPT to process it through it's own logical reasoning.

I use self consistency sampling together with Chain-of-Thought because it improves performance of Chain-of-Thought prompting.

HSSCT is still a very new method of prompting that I've created and I don't have much more to say on it yet.