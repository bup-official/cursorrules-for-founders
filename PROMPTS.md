# Prompt patterns

Patterns that work when you cannot yet read the code you are shipping. Steal the shapes, replace the specifics.

## Starting something

**Describe the user, not the feature.**

> A person lands on my site with a photo of a receipt. They upload it and get back a table of the line items they can copy into a spreadsheet. Build the smallest version of that which actually works.

Describing the outcome gets you a working thing. Describing the architecture gets you an architecture.

## When you do not know the right word

> I want the thing where a list updates on the screen without the page reloading. I do not know what that is called. Tell me the term, then build it.

Never pretend to know a term. Asking is faster and you keep the word.

## When it is broken

> Here is exactly what I did, here is what I expected, here is what happened, and here is the full error text.

Four parts. Paraphrasing the error is the single most common reason a fix takes three tries instead of one. Paste the whole thing.

## When you are stuck in a loop

If the same bug survives three attempts, stop patching:

> We have tried three fixes and it is still broken. Stop. Explain what you think is happening, list two other things that could cause this, and tell me how to check which one it is.

## Before you accept a big change

> Before you write anything: what files will change, what could this break, and is there a smaller version we should do first?

## When it feels too complicated

> This feels heavier than what I asked for. What is the simplest version that gets the same result for a user?

Usually it is heavier. Asking costs nothing.

## Understanding your own project

> Explain this file to me like I am the person who has to maintain it, because I am.

> If I wanted to change the color of the button on the home page, which file would I open?

## Before a demo

> Walk the exact path a judge will take, start to finish. Tell me every place it could break and what happens if the network is slow.

## What to avoid

- "Make it better." Better how? Name the outcome.
- "Fix everything." One at a time, or you will not know what fixed it.
- "Add users, payments, and email." Three features is three prompts.
- Approving code you do not understand. Ask what it does first. Every time.
