# Estimate recovery guide

Give every open estimate an owner, a next step and a date.

Version 0.2, 2026-12-11. Not yet tested with users.

- **Time required:** We have not timed this yet.
- **Last tested:** not yet. The date is added at release.
- **Downloads:** [worksheet.csv](worksheet.csv), [example.csv](example.csv)
- **Related guides:** none yet.
- **License:** Gruntworks owns this guide and both worksheets. You may use and adapt them inside your own company, but you may not sell or resell them.

## The problem

You send an estimate. The customer does not answer. Nobody is clearly in charge of the next step, so the estimate goes quiet.

## Who this is for

The owner, estimator or office lead at a home service company.

## What you will have at the end

One list of your open estimates. Each one has:

- an owner (one named person),
- a next action,
- a date for that action.

This guide does not promise more sales. It shows you which estimates have no next step.

## What you need

- A list or export of estimates that are not yet won or closed. Your field-service software, a spreadsheet or a stack of paper all work.
- A spreadsheet program, or a printed copy of the worksheet.

You do not need an account, and you do not upload anything.

Your list holds customer information. Keep it where you already keep customer records. Do not paste it into public tools.

## The files

- [worksheet.csv](worksheet.csv): a blank list for your estimates.
- [example.csv](example.csv): a made-up list you can practice on. All of its data is synthetic.

Read the example as if today is 2026-12-11. In step 3, 6 of its 16 rows are current and 10 are marked. 6 rows have a blank `next_action`. One current row is a customer who said no, which step 4 catches.

| Column | What to write |
|---|---|
| `date_sent` | The day the estimate went to the customer |
| `value` | The estimate total |
| `customer` | The customer name |
| `last_contact` | The last day you and the customer were in touch, either direction |
| `owner` | The one person who does the next action |
| `next_action` | What that person will do, for example "Call to ask about questions" |
| `next_action_date` | The day they will do it |

Write dates as year-month-day, for example 2026-12-11.

## Steps

### 1. Get every open estimate onto one list

Copy each one into the worksheet. Check the places estimates hide: your software, sent email, text threads, technicians' notebooks and the truck.

### 2. Fill in what you know

Fill in the date sent, value, customer and last contact. If you do not know a date, leave it blank. Do not guess. A blank tells you something is not being recorded.

### 3. Find the gaps

Mark every row where any of these is true:

- `owner`, `next_action` or `next_action_date` is blank.
- `next_action_date` is in the past.
- `date_sent` or `last_contact` is blank.

A row with none of these is current.

Before you change anything else, count the rows with a blank `next_action`. Write the number down. It tells you how many estimates had no next step.

If `date_sent` or `last_contact` is blank, look it up in your email, phone log or software. If you find no sign that the customer got the estimate, and the row has no next action, use "Confirm the customer received the estimate". A date you cannot find can stay blank. The row is done when it passes step 6.

**Before you contact anyone, check the consent rules that apply to you, and skip anyone who asked you to stop.**

### 4. Take out the exceptions

Some estimates should not get a normal follow-up. Check every row on the list against this table, including current rows.

| Situation | What to do |
|---|---|
| **The customer said no** | Take it off the open list. Keep a separate closed list with the reason, if they gave one. If they asked you to stop contacting them, record that where your whole team will see it. |
| **Waiting on financing** | Keep it open. Name an owner. Next action: check where the financing stands. Date: the day the customer expects an answer, or a day you agree with them. |
| **Waiting on the season** | Keep it open. Name an owner. Next action: "Contact before the season". Date: early enough to schedule the work. |
| **You have no room for the work** | Decide before anyone follows up. Either tell the customer your real earliest start date and ask if that works, or close the estimate and tell them. Do not chase work you cannot do. |

### 5. Assign an owner, an action and a date

Work through the marked rows that are left. Start with the highest value. Finish every row. If you cannot act soon, set a later date that you can keep.

- **Owner:** one person's name. "Office" or "the team" is not an owner.
- **Next action:** something you can see get done. "Call and ask what questions they have" works. "Follow up" is too vague.
- **Date:** a specific day that the owner can really keep.

If an estimate may be out of date, for example because your prices changed, make the next action "Check the price before contacting".

### 6. Check your list

You are done when every row on the open list has an owner, a next action and a next action date of today or later. Filter or scan all three columns for blanks. Then sort by `next_action_date` and look for past dates.

### 7. Keep it current

Pick one day each week. Sort by `next_action_date`. For every row that is due or past due, do the action. Then write the next action and its date, or close the row. After each contact, update `last_contact`. Add new estimates when you send them.

If you decide to close a quiet estimate, send the "Last check before closing" message below, then move the row to the closed list.

## Sample messages

Send these yourself, one at a time. Change them so they sound like you. Nothing here sends automatically.

**Before you call, text or email anyone, check the rules on messages and consent that apply to you.** They differ by place and by how you contact people. This guide is not legal advice. If someone asks you to stop, stop, and record it where your team will see it.

**A few days after sending**

> Hi [name], this is [your name] with [company]. I sent your estimate for [job] on [date]. Did it come through, and do you have any questions about it?

**No answer yet**

> Hi [name], [your name] with [company]. I wanted to check on the estimate for [job]. Is it still something you want to do? A "not right now" is fine too.

**Waiting on financing**

> Hi [name], [your name] with [company]. You mentioned you were sorting out financing for [job]. Where does that stand? Is there anything you need from me?

**Waiting on the season**

> Hi [name], [your name] with [company]. We talked about doing [job] in [season]. I'm planning that schedule now. Would you like me to hold a time for you?

**You are booked out**

> Hi [name], [your name] with [company]. I want to be straight with you: the earliest we could start [job] is [date]. Does that work for you?

**Last check before closing**

> Hi [name], [your name] with [company]. I haven't heard back about [job], so I'm going to close out the estimate for now. If you want to pick it up later, just let me know.

## Limits

- This is a manual method. It does not send messages or connect to your software.
- Your current software may already have follow-up tasks or reminders. If it does, use them. The test is the same: every open estimate has an owner, a next action and a date.
- Following up does not guarantee that a customer buys.

## Next step

**Do it yourself:** put a weekly time on the calendar for step 7 and name who runs it.

**Want help:** if you would rather have this built into the tools you already use, so open estimates don't sit without a next step, we can talk it through with you. Gruntworks wrote this guide. Gruntworks helps home service companies become AI-native, from the first call to the final invoice. [gruntworkslabs.com](https://gruntworkslabs.com)
