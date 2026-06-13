# Prompt Engineering Basics

AI is very good at searching and finding patterns in its training data. However, when a prompt is vague, it can be difficult for the AI to understand the user's exact intent. It may then generate an answer that is relevant to a broad group of people but not useful for the user's specific situation.

## A Simple Example

### Bad prompt

> Write a leave email.

This prompt does not explain who the email is for, why the leave is needed, when it is needed, or what tone to use.

### Better prompt

> Write a short, polite email to my manager Priya requesting 3 days of leave next week (Mon-Wed) for a family function. Mention that my current project is already finished. Keep it under 80 words.

The improved prompt provides the recipient, purpose, dates, relevant context, tone, and length.

## What Does a Good Prompt Look Like?

A useful prompt generally contains some or all of these elements:

| Element | Question to answer | Example |
| --- | --- | --- |
| **Role** | Who should the AI act as? | An experienced teacher, a football coach, or a scientist |
| **Task** | What exactly do you want it to do? | Explain a concept, draft an email, or compare two products |
| **Context** | What background information matters? | Explain it to a 10-year-old beginner |
| **Format** | How should the answer be structured? | Three bullet points, a table, CSV, or JSON |
| **Example** | Can you show what a good answer looks like? | Provide a sample sentence, tagline, or output record |
| **Constraints** | What limits should the answer follow? | Use fewer than 100 words and avoid technical terms |

### Building a Prompt Step by Step

1. **Basic task:**
   > Explain inflation.

2. **Add a role:**
   > You are a friendly economics teacher. Explain inflation.

3. **Add audience context:**
   > You are a friendly economics teacher. Explain inflation to a 15-year-old who has never studied economics.

4. **Add an example and output constraint:**
   > You are a friendly economics teacher. Explain inflation to a 15-year-old who has never studied economics. Use a simple real-life example about the price of school fees, then give a 1-line summary.

## Six Prompting Techniques

### 1. Zero-Shot Prompting

In **zero-shot prompting**, you ask the model to perform a task without giving it any examples. This works well for simple or familiar tasks.

**Bad prompt:**

> Suggest gifts.

**Better prompt:**

> Suggest 5 birthday gift ideas for my dad who loves gardening.

**Another example:**

> Classify the sentiment of this review as positive, negative, or neutral: "The delivery was late, but the product works perfectly."

### 2. Few-Shot Prompting

In **few-shot prompting**, you provide a few examples so the model can understand the style, pattern, or type of answer you expect. This is useful when instructions alone may be ambiguous.

**Bad prompt:**

> Write 5 creative taglines for my home bakery.

The word *creative* is subjective, so the result may not match the style you have in mind.

**Better prompt:**

> I'll give you examples of taglines I like, then you write more in the same style.  
> Example 1: "Brew the day right." (for a coffee shop)  
> Example 2: "Stitch your story." (for a tailor)  
> Now write 5 taglines for my home bakery.

**Another example:**

> Convert each customer message into a short support category.  
> "I was charged twice." -> Billing  
> "My package has not arrived." -> Delivery  
> "I cannot reset my password." -> Account Access  
> "The app crashes whenever I upload a photo." ->

### 3. Step-by-Step Reasoning

For problems involving several calculations or decisions, ask the model to work through the relevant steps before giving the answer. This reduces the chance of skipping an important detail.

**Bad prompt:**

> A toy store orders 4 boxes of basketballs. Each box contains 12 balls. They sell half of the balls from the first box, 3 balls from the second box, and none from the other two boxes. How many basketballs does the store have left? Give me just the final number.

Asking only for the final number makes it harder to notice or verify a calculation mistake.

**Better prompt:**

> A toy store orders 4 boxes of basketballs. Each box contains 12 balls. They sell half of the balls from the first box, 3 balls from the second box, and none from the other two boxes. How many basketballs does the store have left? Let's think step-by-step.

**Another example:**

> A monthly subscription costs $24. A customer receives a 25% discount for the first 3 months and then pays full price for the next 9 months. Calculate the total cost for the year. Show the calculation in clear steps, then give the final amount.

> **Note:** For sensitive decisions, ask the model to state its assumptions and verify the result rather than relying on its answer without checking.

### 4. Format Control

**Format control** tells the model exactly how to organize its response. A defined structure makes the output easier to read, compare, or use in another tool.

**Bad prompt:**

> Plan a Hyderabad food trip.

**Better prompt:**

> Plan a 2-day Hyderabad food trip. Give it as a table with columns: Day, Meal, Dish, and Where to get it. Keep it to local favourites only.

**Another example:**

> Compare Python, JavaScript, and Java. Return the answer as a Markdown table with the columns Language, Common Uses, Main Strength, and Beginner Difficulty. Use one short sentence per cell.

### 5. Role Prompting

In **role prompting**, you ask the model to respond from a particular professional or expert perspective. A role helps set the expected vocabulary, priorities, and tone.

**Bad prompt:**

> Review my resume.

**Better prompt:**

> Act as a technical recruiter hiring junior backend developers. Review my resume and identify the 5 most important improvements. Focus on clarity, measurable impact, and relevant technical skills. Present your suggestions as bullet points.

**Another example:**

> You are a patient mathematics tutor. Explain the difference between mean, median, and mode to a class 7 student. Use one everyday example and include a short practice question.

### 6. Context and Constraint Prompting

In **context and constraint prompting**, you provide relevant background and clearly define limits such as audience, length, scope, tone, or facts the model should use. This makes the response more specific and practical.

**Bad prompt:**

> Create a study plan for me.

**Better prompt:**

> Create a 7-day study plan for a college student preparing for a Python basics exam. I can study for 90 minutes each evening and already understand variables and loops. Cover functions, lists, dictionaries, file handling, and revision. Present the plan as a daily checklist.

**Another example:**

> Write a product description for a reusable stainless-steel water bottle. The audience is environmentally conscious office workers. Use a friendly, practical tone, mention the 750 ml capacity and leak-proof lid, avoid exaggerated claims, and keep the description under 120 words.

## RAG: Asking Questions from Your Own Documents

**RAG** stands for **Retrieval-Augmented Generation**. The name sounds technical, but the idea is simple:

> Before answering your question, the AI looks through the documents you have provided, finds the relevant information, and uses it to prepare the answer.

Think of RAG as an **open-book exam**. Instead of answering only from memory, the AI first opens the available books, finds the correct pages, and then answers the question.

### How RAG Works

1. You provide documents, such as company policies, manuals, reports, or PDFs.
2. You ask a question in normal language.
3. The AI finds the most relevant parts of those documents.
4. It creates an answer using the information it found.
5. A good RAG tool also tells you which document the answer came from.

### A Simple Example

Suppose we give the AI Meridian Analytics' company-policy PDFs.

**Question:**

> What is the minimum password length?

**Answer based on the documents:**

> The minimum password length is 14 characters. The IT Security Policy also says that passwords must be changed every 90 days and multi-factor authentication is mandatory.

The AI is not making a general suggestion. It is finding the answer in the provided **IT Security Policy**.

### Why Is RAG Useful?

- It can answer questions using your organisation's own documents.
- It can find information spread across several files.
- It can use recent documents that were not part of the AI's original knowledge.
- It can show the source of an answer so that you can verify it.
- It reduces made-up answers, although it does not remove the risk completely.

### RAG Can Combine Information from Multiple Documents

Sometimes the full answer is not present in one file.

**Question:**

> I am a confirmed employee visiting a client in Pune. What is my hotel cap per night, and what should I wear?

To answer this, the AI must combine information from two documents:

- The **Travel and Expense Policy** says that Pune is a Tier 2 city, with a hotel limit of INR 4,500 per night.
- The **HR Policy FAQ** says that employees should wear formal clothing for client meetings.

This is where RAG becomes more useful than manually opening and searching every PDF.

### RAG Can Handle New and Old Information

Documents can sometimes disagree because one of them is newer.

**Question:**

> How many casual leaves does an employee get?

The Employee Benefits Handbook says **12 days**, while the newer leave-policy memo says **15 days** from January 1, 2026.

A good RAG answer should:

- mention that the two documents disagree;
- compare their dates;
- explain that the newer memo should be used; and
- cite both documents.

It should not silently choose one number without explaining why.

### RAG Should Also Say "I Don't Know"

RAG can only use the information available in the provided documents.

**Question:**

> What is Meridian Analytics' annual revenue?

**Good answer:**

> The annual revenue is not mentioned in the provided documents.

**Bad answer:**

> Meridian Analytics earns INR 50 crore per year.

The bad answer invents a number. A trustworthy RAG system should clearly say when the documents do not contain the answer.

### Writing Better Questions for RAG

**Bad prompt:**

> Tell me about leave.

This is too broad. The AI does not know whether you want casual leave, sick leave, maternity leave, or the latest policy changes.

**Better prompt:**

> Using only the provided company documents, summarize the current leave policy in 5 bullet points. Use the most recent policy when documents disagree, mention any conflicts, and tell me which document each answer comes from.

Another useful instruction to add is:

> If the answer is not available in the documents, say that it is not mentioned. Do not guess.

### Questions to Try with the Available PDFs

Start with a simple lookup:

> What is the maximum gift value an employee can accept without declaring it?

Then try a question that needs more than one document:

> A new hire is on day 30. Are they past probation, and are they eligible for the work-from-home internet allowance yet?

Test whether the AI notices newer information:

> Which document is more recent, and which casual-leave figure should I trust for 2026?

Finally, test whether it can honestly admit that information is missing:

> What is the step-by-step process to connect to the company VPN?

For a better classroom demonstration, add this sentence to a question:

> Tell me which document and section support your answer.

## Quick Checklist

Before submitting a prompt, ask:

- Is the **task** clear and specific?
- Have I included the necessary **context**?
- Would a **role** improve the response?
- Have I defined the desired **format**?
- Are the **constraints** clear?
- Would one or more **examples** remove ambiguity?
- Can the result be checked for accuracy?
