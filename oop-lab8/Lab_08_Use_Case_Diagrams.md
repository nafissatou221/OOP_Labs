# Object-Oriented Programming — DAUST Fall 2026

# Lab 8 — UML, Part 4: Use-Case Diagrams 

A short guided lab: you turn a written request into a use-case diagram and a use-case description. In Steps 1 to 5 you copy what is given, look at the result, and read the notes (**Read it** explains, **See it** says what to look for). Only Step 6 asks you to work alone.

## Setup

1. Create a folder `oop-lab8`. Inside it, create a file `ANSWERS.md`.
2. In `ANSWERS.md`, write one heading per step, `## Step 1` to `## Step 6`, and put each step's work under its heading.
3. All pictures (`.png` files) go in the same `oop-lab8` folder, next to `ANSWERS.md`.

### How to draw a diagram in this lab

Mermaid has a **use-case diagram** (`usecase-beta`) that draws real UML: stick figures, ovals, the system boundary and the hollow triangle. It is new (Mermaid 12), and VS Code's preview and GitHub may not draw it yet: they may show an error instead. That is expected. Use **mermaid.live**, a free website, to see it.

For every diagram (Steps 3, 4 and 6):

1. **In `ANSWERS.md`:** paste the whole block, including the first line ` ```mermaid ` and the last line ` ``` `.
2. **In [mermaid.live](https://mermaid.live):** delete the example code in the code panel on the left, then paste only the diagram code, **without** the ` ```mermaid ` and ` ``` ` lines. The picture appears on the right. If you see an error, check that you did not paste those two lines.
3. **Save the picture:** use mermaid.live's download button and choose **PNG**. Rename the file to the name the step gives (for example `step3.png`) and move it into `oop-lab8`.
4. **Link the picture in `ANSWERS.md`:** on a new line just after the code block, write `![Step 3](step3.png)` (with that step's number and file name).

The syntax, in case you need it in Step 6:

| UML element | What you type in Mermaid |
|---|---|
| Start of the diagram, drawn left to right | `usecase-beta` on the first line, `direction LR` on the second |
| Actor (stick figure) | `actor ID("Name")` |
| Use case (oval) | `ID("Verb object")` |
| System boundary (rectangle) | `systemBoundary ID("System name")`, then the use cases, then `end` |
| Association (plain line) | `A -- B` |
| Actor generalization (hollow triangle) | `Child --|> Parent` |

`ID` is a short name of your choice with no spaces (`RD`, `RENT`). It is used only to draw the lines and does not appear in the picture. The text in quotes is what appears.

UML is the standard, Mermaid only the tool: in an exam you draw stick figures and triangles by hand.

---

## Step 1 — Read the Request

The head of transport wants a bike-share service on campus. Here is the email:

> Students should be able to **rent a bike** and **return** it at any station. They pay from a balance in the app, which they **top up** with mobile money through our payment provider.
>
> Our technician needs to **mark a bike as repaired** once it is fixed.
>
> Staff members can do everything a student rider can, and they can also **book a cargo bike**.

**To do:** copy the email under `## Step 1`, as it is.

**Read it.** The people and outside systems that *use* the service become **actors**. The goals in bold become **use cases**.

---

## Step 2 — Sort the Candidates

When you read a request, you list everything that *might* be an actor or a use case (the "candidates"), then keep only the right ones.

**To do:** copy this table under `## Step 2`, as it is.

| Candidate | Kept as | Why |
|---|---|---|
| Rider | Actor | A role outside the system. |
| Technician | Actor | A role outside the system. |
| Payment provider | Actor | An **outside system**, not a person, but still an actor. |
| The bike database | Not kept | **Part** of the system, so not an actor. |
| Rent a bike | Use case | Verb + object, and the rider gets a result. |
| Return a bike | Use case | Result: the ride ends. |
| Top up balance | Use case | Result: more money in the balance. |
| Mark bike as repaired | Use case | Result: the bike can be rented again. |
| Scan the QR code | Not kept | A **step** of *Rent a bike*, not a goal. |

**Read it.**

- The email says "students", but the actor is called **Rider**: an actor is named after the **role** a person plays with the system (here, riding bikes), not after who they are.
- An actor is always **outside** the system. The database is inside it, so it is never an actor, even though nobody wrote it in the email.
- A use case is a **goal** named *verb + object*: when it is done, the actor has a result they care about. Nobody goes to a station just to scan a code, so *Scan the QR code* is not a goal.
- Staff members are not in this table yet: they come in Step 4.

---

## Step 3 — Draw the Diagram

**To do:** under `## Step 3`, paste this block, draw it on mermaid.live, save the picture as `step3.png`, and link it (see *How to draw a diagram in this lab*):

```mermaid
usecase-beta
direction LR
actor RD("Rider")
actor TE("Technician")
systemBoundary SYS("Campus Bike Share")
  RENT("Rent a bike")
  RET("Return a bike")
  TOP("Top up balance")
  FIX("Mark bike as repaired")
end
actor PG("Payment Provider")
RD -- RENT
RD -- RET
RD -- TOP
TE -- FIX
TOP -- PG
```

**Read it.**

- The rectangle is the **system boundary**: use cases inside, actors outside. Its title is the name of the system.
- Each line is an **association**: "this actor takes part in this use case". It has **no arrowhead** and says nothing about the order of things.

**See it.** Three stick figures, four ovals inside a box titled *Campus Bike Share*. Rider and Technician are on the left; the Payment Provider is on the right, because its line is written from the oval to the actor (`TOP -- PG`). The exact positions may differ a little from one version of mermaid.live to another: that is fine.

---

## Step 4 — Add the Staff Member

The email says: *"Staff members can do everything a student rider can, and they can also book a cargo bike."*

**To do:** under `## Step 4`, paste this new version, draw it on mermaid.live, save the picture as `step4.png`, and link it. Compared with Step 3, it adds four lines: the actor `ST`, the use case `CARGO`, the line `ST --|> RD` and the line `ST -- CARGO`.

```mermaid
usecase-beta
direction LR
actor ST("Staff Member")
actor RD("Rider")
actor TE("Technician")
systemBoundary SYS("Campus Bike Share")
  RENT("Rent a bike")
  RET("Return a bike")
  TOP("Top up balance")
  CARGO("Book a cargo bike")
  FIX("Mark bike as repaired")
end
actor PG("Payment Provider")
ST --|> RD
RD -- RENT
RD -- RET
RD -- TOP
ST -- CARGO
TE -- FIX
TOP -- PG
```

**Read it.**

- `ST --|> RD` is **actor generalization**: "a Staff Member **is a** Rider", like inheritance between classes. It is drawn as a line with a **hollow triangle** at the Rider end.
- Staff Member inherits Rider's three use cases, so you do **not** draw lines from Staff Member to them again. It gets only one line, to its extra use case, *Book a cargo bike*.

**See it.** Staff Member is to the left of Rider. The hollow triangle touches Rider.

---

## Step 5 — Describe One Use Case

The diagram says *what* the system does; a **use-case description** says *how it goes*, step by step.

**To do:** under `## Step 5`, copy the text inside this box. Do **not** copy the ` ```markdown ` and ` ``` ` lines, so that the text shows as normal formatted text in the preview.

```markdown
**Rent a bike** — Actor: Rider

1. The rider chooses a bike at a station.
2. The system checks that the balance covers one ride (200 FCFA).
3. The system unlocks the bike and starts the ride.

**If something goes differently:**

- **2a.** The balance is too low: the system asks the rider to top up. End.
```

**Read it.**

- **Main steps (1, 2, 3):** what happens when everything goes well. One sentence each, saying *who* does *what*: "The rider…" or "The system…".
- **Alternative (2a):** what happens if something goes wrong. It is numbered after the step where the problem appears (the balance is checked at step 2, so **2**a; a second problem at step 2 would be 2b). It ends with **End.** (the use case stops) or **Back to N.** (the actor tries again from step N).
- Write what happens, not how the screen looks: not "the rider taps the green button".
- *Scan the QR code*, not kept in Step 2, is part of step 1 here (the rider chooses a bike by scanning it). Steps go in descriptions; goals go in the diagram.

---

## Step 6 — On Your Own

A second email arrives:

> Riders should be able to **reserve a bike** for 10 minutes. When the reservation runs out, the system sends them an SMS through our **SMS gateway**.

Under `## Step 6`, do three things:

1. **The diagram.** Paste your Step 4 code and add exactly **one** new use case and **one** new actor, both named from the email. Then add the lines that connect them: which actor takes part in the new use case? Is the new actor a person or an outside system, and where does it go? Draw it on mermaid.live, save the picture as `step6.png`, and link it.
2. **The description.** Write the description of the new use case in the same format as Step 5 (not in a code block):
   - a title line: the use-case name and its actor;
   - **3 main steps**, numbered 1 to 3, for when everything goes well;
   - **at least 1 alternative**, numbered after the step where it branches (for example 2a or 3a) and ending with *End.* or *Back to N.* You choose what can go wrong; the SMS from the email is a good candidate.
3. **The question.** The email says the system "sends them an SMS". Should *Send SMS* be an oval in your diagram? Answer in one sentence that starts with "*Send SMS* is a use case because…" or "*Send SMS* is a step because…", using the definitions from Step 2.

---

## Deliverables

Push this folder to your repository:

```text
oop-lab8/
├── ANSWERS.md     # Steps 1 to 6, each under its own heading
├── step3.png
├── step4.png
└── step6.png
```

Open `ANSWERS.md` on GitHub and check that the **three pictures** show. A diagram's code block may show an error on GitHub because GitHub does not support `usecase-beta` yet: that is expected and does not cost marks. A **missing picture** counts as a missing diagram.
