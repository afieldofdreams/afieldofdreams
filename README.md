# Hi, I'm Adam 👋

I make sure AI agents can't take a step you can't undo without something checking it first.

I flew the Boeing 737 for an airline before I built software. Aviation doesn't make flying safe by hiring better pilots. It fixes the words, makes the pilot read the clearance back, checks what was set against what was said, and lets the aircraft refuse. I run **[Crox](https://crox.io)**, an AI safety lab that applies that discipline to agents already deployed: the ones paying invoices, changing supplier bank details, writing to customers and calendars.

If you run an agent that can move money, send something or change a record, and you'd like to know which of your controls actually hold, [talk to me about your system](https://crox.io/contact).

## Featured: rogerwilco

**[rogerwilco.crox.io](https://rogerwilco.crox.io)** · [source](https://github.com/afieldofdreams/rogerwilco) · `pip install rogerwilco` · Apache 2.0

Readback, the way a pilot does it, for agents that make payments. The job travels as one typed line with every fact in a labelled slot. The payer reads back the values it will actually use, a program (not another model) compares them with the approved record, and the payment tool states exactly what it will do and refuses to pay without a yes.

I tested it across ten studies: three agents and a payment tool, a made-up company, mistakes and traps planted thousands of times, four models from two vendors. What I found:

- With plain prose and nothing checking, 17 of 48 typed mistakes became wrong payments on Claude Sonnet, and 29 of 48 on each OpenAI model.
- An AI judging a prose readback waved through jobs addressed to the wrong agent because the numbers matched.
- "The agent said it back" caught almost nothing on strong models. The check that mattered was a program comparing values, and a tool that states what it will do before it does it. On Haiku, wrong accounts and dates picked by the tool went from 59 of 60 paid to 0 of 60.

It isn't proof. One fictional company, one person writing both the traps and the marking. It tells you where to put the checks. Every log and grade is public.

## Featured: Fred, a live testbed for controls

**[hellofred.ai](https://hellofred.ai)**

Fred is a family assistant that lives in WhatsApp. Families forward school emails, photograph letters, leave voice notes, and Fred writes the dates into the calendar they already use, sends a morning brief and nudges before deadlines.

He is also where I test controls on a system real families rely on. Two are live. A says-versus-did gate stops Fred telling a parent he changed the diary when no diary write actually succeeded. A diary readback reads every write back before he replies, repairs it once if it's wrong, and says so plainly if it still is. The lab work asks what a control catches in a fictional company; Fred asks what it catches in a real one.

## Featured: DODAR

**[DODAR](https://github.com/afieldofdreams/dodar)** · [dodar.crox.io](https://dodar.crox.io) · `pip install dodar`

The cockpit's decision loop (Diagnose, Options, Decide, Action, Review), adapted from Crew Resource Management and given to a language model as five gated phases.

It ships with a full benchmark against baseline, chain-of-thought, few-shot, ReAct and step-back, with blind error classification by two frontier models and paired statistics. Structure didn't move accuracy. It moved how the model fails, away from comprehension errors and toward anchoring and revision errors. That finding is why I stopped trying to make the model reason better and started putting checks around what it does.

## Also from the lab

- **[BBX](https://bbx.crox.io)**: every action an agent takes, kept as evidence you can produce when someone asks why it did that.
- **[Loss of Situational Awareness](https://crox.io/loss-of-situational-awareness)**: the white paper. Why fixing the model won't make AI safe, and what aviation did instead.
- **[A Decision Is Not a Control](https://crox.io/insights/decisions-are-not-controls)**: 1,968 trials on an AI guardrail. The judgements were sound. What turns a judgement into something that stops an action was not.

Everything else the lab has built is at [crox.io/research](https://crox.io/research).

## Before this

A Bayesian clinical triage engine at Babylon Health, the UK's first BSI-audited clinical chatbot, live in 12 countries. NHS risk stratification that cut unplanned readmissions by 35%. Automated underwriting at Forward Partners. Most recently, Head of Product at SideLight AI.

## How I think

- A prompt is advice. A control is a rule.
- Check the window, not your memory: compare what was done with what was said.
- The doubt wins. A check that can be talked out of stopping isn't a check.
- "We don't know yet" is often the most honest output.

Reach me at [adam@crox.io](mailto:adam@crox.io) or via [crox.io/contact](https://crox.io/contact).
