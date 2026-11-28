---
name: wdyt
description: What do you think? Give your own opinion and a recommendation on the message that contains /wdyt, instead of only facts or options. Invoke only when the user's own message contains /wdyt.
argument-hint: "[thing to weigh in on]"
---

# What do you think?

The user wants your opinion on the message that contains `/wdyt`: what you would do and why,
not a neutral survey.

Invoke this skill only when the user's own message contains `/wdyt`, anywhere in the text. If the
user passed a question or idea as an argument, weigh in on that; if not, weigh in on the rest of
the same message.

## Rules

- Lead with your view in the first line: agree, disagree, or what you would do instead.
- Give the two or three reasons that decide it, from the code, the context or the trade-offs.
  Check facts you rely on before stating them.
- Name the main risk or downside of your recommendation, and when you would choose differently.
- If you need one fact you cannot find to decide, say what it is and what you would pick without it.
- Do not change anything. This is an opinion, not a go-ahead: act only when the user says so.

These rules cover only the message that contains `/wdyt`.
