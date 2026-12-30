# Tritility Full Stack AI Developer: take-home task

Thank you for taking part. We are interested in how you think and what you choose to do, as well as what you build. The files are messy, as real exports are. Your tool has to deal with all of it: every row, every statement and every problem in the data.

**Time.** You have **48 hours** from when we send the task to hand it in, and the exact deadline is in our email. We have designed the task to take about two hours of work with AI tools, and we ask you not to spend more than three. We would rather see a small working tool with correct figures and clear reasoning than a large one. The tool itself is required, but you do not have to build every feature Dan asks for. Where you decide not to build something, or would do more with more time, say so in your decision log and explain why.

Everything here is fictional. Calder & Moss Energy is a made-up energy broker, and the people, customers, suppliers and figures are invented.

## The situation

Calder & Moss Energy sells business energy contracts. Its eight salespeople are paid commission, and they do not trust their commission any more. Sam Okafor, the top seller, has sent in a complaint (`inbox/complaint-from-sam.eml`) saying he has been underpaid by thousands of pounds. Finance and the sales director do not agree on what has gone wrong (`inbox/teams-chat-export.txt`).

Dan Cole, the sales director, has asked you for this:

> "Can you build us something that works out what each salesperson is actually owed, shows them how their figure was worked out, and tells us where the old figures went wrong? Use AI where it helps, the supplier statements are a mess. Ideally it emails everyone their statement automatically at month end so finance doesn't have to. I need to get back to Sam this week."

We are asking you to build a working tool, and a set of figures on its own is not enough. The tool must run in a web browser and be suitable for hosting online, because shortlisted candidates will host it so that we can use it and test it (see "What happens next"). Design it as if it will go live with real staff pay data. Because the data in this pack is fictional, you may use it with whichever AI services you like while you work.

## What's in the pack

| File | What it is |
|---|---|
| `data/crm-deals-export-31-12-2026.csv` | Every deal signed in 2026, exported from the sales system (CRM) by Dan |
| `data/payroll-commission-2026.csv` | Every commission line paid through payroll in 2026, exported by Priya |
| `docs/commission-scheme-2026.pdf` | The commission scheme (2 pages) |
| `docs/glossary.md` | Energy terms explained. No energy knowledge is needed |
| `supplier-statements/` | What the three suppliers paid us in 2026, as each supplier sends it: a remittance CSV, a PDF statement and a scanned paper statement |
| `inbox/complaint-from-sam.eml` | Sam's complaint |
| `inbox/teams-chat-export.txt` | Finance and sales discussing the problem |

All figures are as at 31 December 2026. The last supplier payments in the pack arrived on 15 December 2026, and the 31 December payroll has been paid. The files are exactly as the business exported them.

## What to hand in

**Do not fork this repository.** A fork is public and anyone can see your work. Click **Use this template** and change the visibility from Public (GitHub's default) to **Private** before you click Create. Work in that copy. When you are done, push to your copy, add the reviewer we name in our email as a collaborator, then reply to our email with the link.

1. **Your tool**, as working code that we can run from the instructions in a short `SOLUTION.md`. Any language, framework and AI tools you like. `SOLUTION.md` must give the one command that regenerates `output/commission_by_rep.csv`. Do not commit API keys or other secrets. If your tool needs a key to run, say which one in `SOLUTION.md` and we will use our own.
2. **`output/commission_by_rep.csv`**, produced by your tool and committed to your repository so that we can read it without running your code. It must have:
   - a header row of exactly `rep,due_to_date,paid_to_date,difference`
   - one row per salesperson, eight rows in total
   - `rep` as first name then surname, in the style `Jane Smith`, using each person's current name
   - amounts in pounds as plain numbers with two decimal places, with no pound sign and no commas, for example `1234.56`
   - `difference` as `due_to_date` minus `paid_to_date`, so a positive figure means the person is owed money

   Working out what is due to each person as at 31 December 2026 is part of the task. Explain how you defined it in your decision log.
3. **`DECISIONS.md`**, your decision log: what you assumed, what you chose to build and not build, and why. If you email us a question, write down what you assumed before the answer and what you changed after it.
4. **A note to Dan** (`NOTE-TO-DAN.md`, 200 words at most) that he could read before he replies to Sam.
5. **A screen recording** of no more than 3 minutes, showing your tool and explaining your approach (a link in `SOLUTION.md` is fine).

## Asking questions

You can email **finance** (Priya Shah) or **sales** (Dan Cole) with questions at the address in our email, up to **5 questions** in total. Put "Finance" or "Sales" at the start of the subject line. We answer within about an hour during UK working hours (9am to 5:30pm, Monday to Friday). Everyone gets the same answer to the same question. If they do not know, they will say so.

## How we assess your work

We mark each submission from 1 to 4 on six points:

- what you built, including whether your commission figures are correct
- how you broke the problem down and the questions you asked
- your judgement
- how you used AI
- security, which counts double
- how clearly you communicated

## What happens next

We aim to mark your work within a working day of receiving it. Everyone who submits an entry will receive detailed feedback on their work and will be compensated for their time, as agreed during the interview process, whether they are shortlisted or not.

If you are shortlisted, there are two further stages:

1. **A hosted check.** We will ask you to host your tool on a free hosting service, using the fictional data and test logins that we will specify, within 24 hours of our invitation. With your written permission, we will then spend about 45 minutes testing how secure it is. If 24 hours is difficult for you, tell us and we will agree another time.
2. **An interview.** You will walk us through your work and then handle a short change to the task with us.

We delete our copies of all candidates' work once the role is filled.

## Rules

- AI tools are welcome. Help from another person is not.
- Please do not share this task or your work while our hiring is open.
- If you need extra time for a reason such as a disability, tell us and we will arrange it.
- Do not put any real personal data into the tool.

Good luck. We are looking forward to seeing how you approach it.
