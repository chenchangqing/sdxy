# Jev's Three Question Types

## Resources

* [Introduction to Jev](introduction_to_jev.md)
* [TypeSafe](typesafe.md)
* [jes](jes.md)
* [Tev1](tev1.md)
* [TypeSafe docs: Primitives](https://docs.typesafe.ai/primitives)
* [Noul](https://docs.typesafe.ai/primitives/noul)
* [Choice](https://docs.typesafe.ai/primitives/choice)
* [Score](https://docs.typesafe.ai/primitives/score)
* [LangChain: TypeSafe integration](https://docs.langchain.com/oss/python/integrations/providers/typesafe)
* [Jev Primitive Noul Playground](https://console.typesafe.ai/playground?share=shr_14f6c0b5755747147d18e0222e2aecafc60)
* [Jev Primitive Choice Playground](https://console.typesafe.ai/playground?share=shr_14f378c66060ac9408b82cfa0800677cf8f)
* [Jev Primitive Score Playground](https://console.typesafe.ai/playground?share=shr_14fdd804cec5b124deeb082938a67fddabc)

A chat model can answer any question, but it answers in text. Jev can't write text at all. Instead, every question you ask it has a fixed type, and the type decides the shape of the answer. There are exactly three: Noul, Choice, and Score.

All three take the same input: state (a string, a JSON object), plus the questions you want answered about it. Throughout this lesson, the state is one support ticket:

```text
"Hi, I've been trying to connect my Stripe account for 3 days and the integration keeps failing. I'm losing sales. Please help ASAP"
```

## Noul: yes or no

A Noul is a yes/no question. The answer is not True or False. It is the probability that the answer is yes, a number between 0 and 1. The name comes from Bernoulli: a single trial with two outcomes and a known chance of each.

```python
"urgent": Noul(instructions="Does this ticket require a response within the hour?")
```

For the ticket above, `response.nouls["urgent"].noul` comes back around 0.67: probably urgent, but not certain. Because it's a number, your code decides what "urgent enough" means: with `if urgent >= 0.8: page_on_call()`, this ticket goes to the normal queue.

## Choice: pick one label

<img src="images/jev_choice.jpg" width=100%/>

This slide is the Choice path in three steps. The title says it plainly: pick **ONE** option, like an enum.

1. **Criteria** is a map from option name to description. Here the labels are `billing`, `technical`, `sales`, and `other`.
2. **A probability for every option** comes back for the same four labels. In this run, `technical` is 96%, `billing` is 4%, and `sales` and `other` are 0%. The bars add up to 100%.
3. **The answer** is the winning label: `choice = technical`.

A Choice picks one label from a set you define. The labels have no order. You describe each one, and it's good practice to include an escape hatch like `other`.

```python
"department": Choice(
    instructions="Which team should handle this ticket?",
    criteria={
        "billing": "Payments, invoices, refunds, or subscription changes.",
        "technical": "Bugs, errors, outages, or integration failures.",
        "sales": "Pricing, plans, or purchasing questions.",
        "other": "None of the above.",
    },
)
```

You get back the winning choice (`technical`) and a `probabilities` entry for every label (`technical` 0.95, `billing` 0.05, …). Official Choice answers also include `confidence`: a number from 0 to 1 computed from how spread out those probabilities are. One sharp peak means high confidence; probability split across several labels means low confidence.

课里这份 Choice 例子可以在 [Jev Primitive Choice Playground](https://console.typesafe.ai/playground?share=shr_14f378c66060ac9408b82cfa0800677cf8f) 里打开。`share=shr_...` 会还原当时保存的 state 和 questions。分享链接要先登录 TypeSafe Console；没登录时会停在登录页。

## Score: a level on a scale

A Score places the state on an ordered scale. You list the levels from lowest to highest, and they are numbered from 0.

```python
"frustration": Score(
    instructions="How frustrated does the customer appear?",
    criteria=["Calm and neutral.", "Concerned but civil.", "Angry or using strong language."],
)
```

You get back a score, a legend mapping each number to its description, and probabilities per level. For this ticket the score is about 1.1: 90% "Concerned but civil", 10% "Angry". The score is an expected value, so it lands between levels when the probability is split.

## Asking several at once

You rarely need just one answer. Put all your questions in one request, and Jev answers them in parallel. Three questions take about as long as one.

```python
response = classifier.invoke({
    "state": ticket,
    "questions": {"urgent": ..., "department": ..., "frustration": ...},
})
```

## Which one should I use?

| If your question is… | Use | You get |
| :--- | :--- | :--- |
| yes or no | Noul | P(yes) |
| which of these (unordered) options | Choice | label, probabilities |
| how much, on a scale | Score | level, legend, probabilities |

更新日期：12/25/2026
