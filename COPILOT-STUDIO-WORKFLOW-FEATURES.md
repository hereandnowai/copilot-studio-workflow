# Copilot Studio workflows: the features and components explained

This guide explains every part of a Copilot Studio workflow, from the trigger at the start to the last step, with a practical example for each. It uses the ten workflows in this folder as the examples. Read it first, then open a workflow folder and build it step by step.

Labels marked **(verify on your screen)** are not in the verified canvas list for this course. Microsoft may name them differently in your editor, so check the name on your screen before you rely on it.

---

## 1. What a workflow is

A workflow is a set of steps that runs in order, from start to finish, without you clicking through each app yourself. Each step does one job: read some text, ask a question, make a decision, send a message, or save a row. The steps are called **nodes**, and the lines between them show the order.

Everyday example: a school sends a field trip reminder. A person must check the list of families, write an email, and send it to each parent. A workflow does this in one run: it reads the list, writes each message, and sends it only after a teacher has approved the message.

---

## 2. The editor at a glance

When you open a new workflow in Copilot Studio, you see these parts:

| Part | Where it is | What it does |
|---|---|---|
| **Tabs: Build, Activity, Monitor** | Top center | **Build** is where you design. **Activity** shows the history of runs. **Monitor** is for watching runs (verify on your screen what it shows). |
| **Status badge** | Next to the title | A new workflow shows **Draft**. Draft means it is not yet published. |
| **Top bar** | Top right | Undo, redo, version history, save, run (the play button), a more menu (...), **Review**, and **Publish**. |
| **Review** | Top bar | Checks the workflow for problems before you publish. A number on the badge shows how many items need attention (verify on your screen). |
| **Publish** | Top bar | Makes the workflow available to run. On a new draft it appears greyed out. |
| **Add panel** | Left side | The list of nodes you can add: Agent, Classify, Extract, Copilot, Human review, Connector, Function, Variable, If/Else, Loop and Note. |
| **Canvas** | Center | The drawing area. Nodes sit on it and lines join them. |
| **Start node** | On the canvas | The first node. Every workflow begins here. |
| **Plus (+) on a line** | Between nodes | Click it to insert a new node between two existing nodes. |
| **Side panel** | Right side | Opens when you click a node. It shows that node's settings. The **X** closes it and the **...** holds more options. |
| **Zoom controls** | Bottom left | Zoom in, zoom out, and the zoom level (97% in the screenshot). |

**Example:** you click the Start node. The right side panel opens with the title **Manual** and the trigger settings. You close it with the X and click the + on the line to add your first step.

---

## 3. The trigger: how a run starts

The **trigger** is the first node, called **Start**. It decides what starts a run. The Start node offers five trigger types, shown in the trigger panel:

| Trigger type | What the screen says | When to use it | Example |
|---|---|---|---|
| **Manual** | Start a run on demand with a button click. | You want to start it yourself, with a form of inputs. | A supervisor types a shop-floor issue and runs the triage workflow. |
| **Recurrence** | Run on a schedule. | The same job repeats at a set time. | A digest of overdue tasks each weekday morning (set the time on your screen, verify). |
| **Connector** | Trigger from an external service. | Another app starts the run, such as a new form response. | A new Microsoft Forms response starts the feedback summary (verify the exact trigger name on your screen). |
| **When a HTTP request is received** | This trigger fires when a HTTP request is received. | Another system calls the workflow over the web. | Advanced. Not used in this course. The editor creates the address for you (verify on your screen). Never paste keys or tokens into a workflow file. |
| **When called by an agent** | Trigger as a tool from an agent. | An agent uses this workflow as one of its tools. | A customer agent calls a leave-request workflow (verify on your screen). |

### Manual trigger with trigger inputs

The **Manual** trigger is the one this course uses most. Under **Trigger inputs** you see **Add an input**. Each input is a question the person fills in before the run starts. Later steps then read the answer.

- Click **Add an input**, give it a name, choose its type, and save it.
- Each input appears in the dynamic content picker in later steps.
- The input form is shown to the person who clicks the run button.

**Example:** [shop-floor-issue-triage](./shop-floor-issue-triage/workflow.md) asks for **Machine ID**, **Issue** and **Reported by**. A later Teams step reads all three from the picker. No one types them twice.

---

## 4. The components (nodes)

Every node below has a name from the Add panel, what it does, an everyday example, and a manufacturing example. The last line of each entry shows where to practice it in this folder.

### 4.1 Agent

**What it does:** sends text to an agent you have built and receives its answer. An agent is an AI helper with its own instructions (verify on your screen how you pick the agent).

**Everyday example:** a friend writes a long message. The agent turns it into a short to-do list.

**Manufacturing example:** a meeting about a production line is pasted into the workflow. The agent lists the action items and owners.

**Practice:** [meeting-follow-up](./meeting-follow-up/workflow.md)

### 4.2 Classify

**What it does:** reads a piece of text and sorts it into one of the categories you name. You list the categories yourself.

**Everyday example:** sorting email into Bills, Friends and Shopping.

**Manufacturing example:** a supplier delivery note is sorted into On time, Late or Short shipment. If more than one applies, the rule you wrote decides which one wins.

**Practice:** [supplier-delivery-check](./supplier-delivery-check/workflow.md)

### 4.3 Extract

**What it does:** reads messy text and pulls out named fields, such as a name, a date or a course. You name each field you want.

**Everyday example:** a receipt email turns into a row with Store, Date and Total.

**Manufacturing example:** a training confirmation email gives Employee name, Course, Completion date and Score.

**Practice:** [training-completion-log](./training-completion-log/workflow.md)

### 4.4 Copilot

**What it does:** asks a prompt you write and returns a text answer. Use it when you need a short written judgment, not a fixed category.

**Everyday example:** "Write a one-line summary of this news article."

**Manufacturing example:** a weekly report is checked. The first word of the answer is ALERT or OK, and an If/Else step reads that word.

**Important:** the answer can change from run to run. Write prompts that ask for one fixed word or a short format, then test several times.

**Practice:** [weekly-production-report](./weekly-production-report/workflow.md)

### 4.5 Human review

**What it does:** pauses the run and sends the item to a person. The person decides, and the decision controls the next step. Options include Approve and Reject (verify the exact options on your screen).

**Everyday example:** a parent must approve a school trip before the letter is sent.

**Manufacturing example:** a supplier's corrective action must be approved by a quality lead before the email goes to the supplier.

**Rule for this course:** any workflow that sends an email or posts a message has a Human review step before the send. The reviewer's decision leads to the send path only on Approve.

**Practice:** [document-review-approval](./document-review-approval/workflow.md)

### 4.6 Connector

**What it does:** performs one action in an app. Each connector is one app, and each action is one job inside that app. Action names are listed in the picker. Names not in the verified list are marked (verify on your screen).

The apps used in this course:

| App | Typical action | Used in |
|---|---|---|
| Outlook | Send an email (V2); Get events (V4) | Meeting follow-up, calendar reminder |
| Teams | Post message in a chat or channel | Shop-floor triage, document review |
| SharePoint | Create item; Get file content | Leave requests, weekly report |
| Excel Online | Add a row into a table; List rows present in a table | Supplier check, feedback summary, overdue digest |
| Planner | Create a task | Shop-floor triage |
| Microsoft Forms | Get response details | Feedback summary |
| OneDrive | Create file | Weekly report |

**Everyday example:** a grocery list in a notes app is saved as a row in a spreadsheet.

**Manufacturing example:** a shop-floor issue becomes a Planner task for the maintenance team.

**Sign-in:** the first time you add a connector, a Microsoft sign-in window opens. Sign in there. Never type a password, token or key into a workflow or a file.

**Practice:** [shop-floor-issue-triage](./shop-floor-issue-triage/workflow.md) and [feedback-survey-summary](./feedback-survey-summary/workflow.md)

### 4.7 Function

**What it does:** calculates a value with a built-in formula. Use it for dates, text and numbers. The list of functions is on your screen (verify the exact labels).

**Everyday example:** counting the days between today and a birthday.

**Manufacturing example:** counting working days for a leave request, Monday to Friday, so a 5-day leave is not counted with weekends.

**Practice:** [leave-request-approval](./leave-request-approval/workflow.md)

### 4.8 Variable

**What it does:** holds a value that a later step can read or change. Use it to keep a count, a total or a flag.

**Everyday example:** a jar that holds the number of cookies left. You add to it or take from it.

**Manufacturing example:** a variable counts the number of overdue tasks, and the final message reads that number.

**Practice:** [calendar-reminder](./calendar-reminder/workflow.md)

### 4.9 If/Else

**What it does:** checks a condition and sends the run down a **Yes** path or a **No** path. Every workflow in this course has at least one If/Else.

**Everyday example:** "If it is raining, take an umbrella. Otherwise, take sunglasses."

**Manufacturing example:** "If the scrap rate is greater than 3%, send an ALERT. Otherwise, send OK."

**Common operators:** is equal to, is less than or equal to, is empty, starts with (verify the exact names on your screen).

**Test mode pattern:** add a Manual input named **Test mode** (Yes or No). An If/Else checks it. On Yes, the workflow posts to your own address only. On No, it sends to the real audience after the Human review.

**Practice:** [weekly-production-report](./weekly-production-report/workflow.md) and [leave-request-approval](./leave-request-approval/workflow.md)

### 4.10 Loop

**What it does:** repeats the steps inside it once for each item in a list. Without a Loop, a step handles the whole list as one thing.

**Everyday example:** washing each dish in a sink, one after another.

**Manufacturing example:** each open Planner task in an export is checked, and the overdue ones are added to a digest.

**Tip:** if a step reads a list of rows, put a Loop around it. A common beginner mistake is to skip the Loop and expect each row to be handled one at a time.

**Practice:** [overdue-task-digest](./overdue-task-digest/workflow.md). Note: [calendar-reminder](./calendar-reminder/workflow.md) processes a list without a Loop, as a classroom simplification. Compare the two and decide which one you would fix.

### 4.11 Note

**What it does:** a sticky note on the canvas. It explains a step to the next person. A Note does not run and does not change the result.

**Everyday example:** a sticky note on the fridge that says "Use the blue milk".

**Manufacturing example:** a Note above the Excel step says "Test with the sample file only. Do not use live data."

**Practice:** [shop-floor-issue-triage](./shop-floor-issue-triage/workflow.md)

---

## 5. Dynamic content: how one step uses another step's output

Every step produces an output, and later steps can use it. In a field, click the dynamic content picker and choose the value you want. The picker lists:

- the trigger inputs (for example Machine ID),
- the outputs of earlier steps (for example the Classify category),
- and the values of Variables.

**Example:** the supplier check classifies a delivery as Late. The If/Else reads the category from the Classify output. The Outlook email then uses the supplier name from the Extract output in its subject line.

Rule of thumb: a step can only use outputs from steps **above** it. If the picker does not show a value, check the order of your steps.

---

## 6. Build, test, publish, and read the history

Follow this order for every workflow:

1. **Build:** add the Start node inputs, then add each node in order and fill in its settings.
2. **Save:** use the save button in the top bar often.
3. **Test:** run it from the run button (the play icon in the top bar, verify on your screen). Give it the sample data from the workflow's `sample-data/` folder, and check every path in `test-cases.md`.
4. **Review:** open **Review** and fix every item it lists.
5. **Publish:** when every test passes, publish. The status changes from Draft.
6. **Activity:** after a run, open the **Activity** tab. It lists each run, its status and the steps it passed through. Use it to see which path a run took.

**Example:** a run of the feedback summary fails on the Excel step. In Activity, you see the step that failed, the error text, and the input it received. You fix the step and run again.

---

## 7. Safety: the rule in this course

Before a workflow sends an email or posts a message, it must do one of two things:

- pause at a **Human review** step, or
- pass through an **If/Else test mode** that sends only to a safe test address.

Every workflow in this course with an email or Teams post follows this rule. Use example.com addresses in every sample.

---

## 8. Common mistakes and how to avoid them

| Mistake | What to do instead |
|---|---|
| Sending to real people while testing | Use the test mode pattern, or Human review, before every send. |
| Expecting a list to be handled row by row without a Loop | Put a Loop around the steps that read each row. |
| Using a value before the step that makes it | Check the order. Only steps above can be used. |
| Writing a Copilot prompt that returns a long essay | Ask for one fixed word or a fixed format, then test several times. |
| Typing a password or key into a field | Sign in through the Microsoft sign-in window only. |
| Changing a published workflow without testing | Make a copy, change the copy, test it, then publish it. |

---

## 9. Quick map: workflow to concept

| Workflow | Main concept | Other features used |
|---|---|---|
| [shop-floor-issue-triage](./shop-floor-issue-triage/workflow.md) | Manual trigger with trigger inputs | Note, If/Else, Human review, Teams, Planner |
| [supplier-delivery-check](./supplier-delivery-check/workflow.md) | Classify | If/Else, Human review, Excel Online, Outlook |
| [training-completion-log](./training-completion-log/workflow.md) | Extract | If/Else, Human review, Excel Online, Outlook |
| [meeting-follow-up](./meeting-follow-up/workflow.md) | Agent | Human review, Outlook |
| [weekly-production-report](./weekly-production-report/workflow.md) | Copilot | If/Else, SharePoint, OneDrive, Outlook |
| [document-review-approval](./document-review-approval/workflow.md) | Human review | Teams, Outlook |
| [feedback-survey-summary](./feedback-survey-summary/workflow.md) | Connector chain | Microsoft Forms, Excel Online, Teams, Outlook |
| [leave-request-approval](./leave-request-approval/workflow.md) | Function | If/Else, SharePoint, Outlook |
| [calendar-reminder](./calendar-reminder/workflow.md) | Variable | Outlook, Teams, Human review |
| [overdue-task-digest](./overdue-task-digest/workflow.md) | Loop | If/Else, Variable, Excel Online, Teams |

For the full index and the one-paragraph introduction, see the [workflows index](./README.md).
