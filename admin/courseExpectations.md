{% from "common/admin.njk" import show_admin_page with context %}
{% from "common/macros.njk" import embed_topic, show_faq with context %}

{% call show_admin_page("courseExpectations") %}
<div id="main">

<p class="lead">Here are some important things the course expects of you.</p>

<div id="use-of-ai-section">

## Use of AI

**This course aims to get you started on AI-assisted SE in a way that does not compromise (and possibly enhances) your learning of basic SE skills**.

<box type="info" seamless theme="primary">

**A non-trivial amount of AI use is expected**{.text-primary}. Aim to use AI at least 20% of the time when doing course-related work, on average.
</box>

**The level of AI use in coding tasks** can vary as follows -- based on how much manual work happens and at which point.

* **No AI** use. Hand-code everything. Use AI as a 'smart search engine' to ask general questions.<br>
  {{ icon_info }} Use this level when doing SE tasks that are very new to you.{texts="['AI-1', 'AI-2', 'AI-3', 'AI-4', 'AI-5', 'AI-6']" t-class="badge rounded-pill bg-primary fw-bold text-light m-1"}
* **Hand-code first, with AI's feedback:** You hand-code the first version as in level AI-1. Ask AI to review. Refine based on AI's feedback.<br>
  {{ icon_info }} Operating at this level (on average) is !!enough to meet the prescribed minimum requirement of AI use!!.
* **Hand-code to start, get AI to finish**: You hand-code a minimal version, just a proof-of-concept. Get AI to strengthen it to a full-fledged version e.g., handle edge cases, add tests.
* **'Think' and compare**: _Think_ of how you would do the task manually. Get AI to do it. Compare the solution you 'imagined' with the one AI produced.
* **AI codes, you review**: Get AI to do the task. Review it yourself fully, including the code, tests, behavior etc.
* **Full AI**: Get AI to do the task, fully, including the review. Only review the outcome (e.g., the feature behavior).<br>
  {{ icon_info }} Use this level sparingly, if at all. As you will be graded for code quality, it is not prudent not to review the AI-generated code at all.

**++Which level to use?++ Depends on the task, how well you can do the task manually, and your learning goals.**

* Hand-coding will teach you basic SE skills. Using AI more will save time and also teach you how to use AI for SE.
* **Recommended: First learn to do the task manually** (i.e., Levels AI-1, AI-2).<br>
  As you become more confident of your ability to do that task manually, move to higher levels of AI use (i.e., AI-3 and higher) to do the same task faster.
* #r#If you can't explain what AI did, your level of AI use is too high.##

<box type="info" seamless theme="primary" id="which-ai-tool-to-use">

**++Which AI tool to use?++ You may use any available AI tools.** The AI guidance we provide assumes you have access to at least one standard-tier AI tool, **such as the following ones that are free for SoC students**:

The [AI@SoC page](https://mysoc.nus.edu.sg/category/ai/) includes the following:

* ChatGPT:  First, sign up through https://nusitintranet.nus.edu.sg/gen-ai (accessible via NUS VPN if outside campus) -- This NUS-wide subscription does not come with Codex credits but SoC students will receive a monthly allocation of Codex credit through this account (paid by SoC).<br>
  Non-SoC students taking this course should onboard onto the NUS-wide ChatGPT account first and then file a ticket at https://rt.comp.nus.edu.sg/ requesting Codex credit.
* Gemini (and Antigravity).<br>
  Non-SoC students taking this course need an SoC account to access Gemini. They can create/re-enable their SoC account via https://mysoc.nus.edu.sg/~newacct<br>
  If you encounter any issues, file a ticket via https://rt.comp.nus.edu.sg directly.

The AI tool use required for CS2103/T course tasks is expected to be well within the usage limits of a single standard-tier subscription (i.e., the S$30/month tiers of ChatGPT and Claude) and the limits of the free subscriptions provided by SoC.
</box>

{{ show_faq("useAiCode") }}

### Overuse of AI{.text-danger}

Overuse of AI can be detrimental to your learning and can affect the learning experience of your classmates. 

****Overuse of AI affecting your own learning:****{.text-danger}

* **We provide guidance on how to use AI to enhance your learning rather than hinder it. But we do not police this aspect.** We assume you are mature enough to make the choice that is right for you. For example, if you use AI a bit more than the recommended level to save time for a course that is more important to you, that could still be the right choice for you.
* **Our assessments ensure that using AI without learning the fundamentals lowers your marks**. Irrespective of whether you use AI to do course tasks, you are still expected to know what AI is doing and understand the underlying fundamentals. Some of these fundamentals will be tested in the final exam. For example, if you did all project tasks using AI, you will not be able to answer a question about a scenario related to a project activity. 

****Overuse of AI affecting your classmates' learning:****{.text-danger}

**We aim to deter and penalize overuse of AI that affects your classmates' learning.** For example, dumping loads of AI-generated code into the project without reviewing it can cause your teammates to spend more time than necessary reviewing the code. Your lack of understanding of the fundamentals will also affect the team's ability to communicate and collaborate effectively.

Here are some ways we will detect and penalize this category of AI overuse:

* Students will rate team members on the extent to which their AI overuse hindered the project.
* Grading rubrics will include criteria to assess the level of AI slop in submitted work.
* We'll provide ways to report low-value AI-generated forum posts.

Also see:
{{ embed_topic("appendixD-help.md#using-ai-in-forum-posts", "Appendix D: Getting Help (extract) " + icon_embedding + " ==Guidance on Using AI in Forum Posts==", indent=1) }}

</div>

<div tags="m--cs2103">

## Prior Knowledge: Java and OOP

This course requires you to write Java code almost every week, starting from the very first week. Brush up on your Java skills if necessary. 

You are expected to be familiar with OOP basics, although we provide some review material (labeled as _prerequisite topics_ %%{{ prereq_no_stars }}%%) for you to refresh your knowledge.

</div>


## Workload

As {{ marks_ca }}% of this course is based on CA (see <trigger trigger="click" for="modal:expectations-gradeBreakdown">grade breakdown</trigger>), it can appear to be _heavy_. However, **it is not expected that you will spend more time on this course than its <tooltip content="e.g., if this course is core for you, it should not take more time than other core courses at the same level in your program">peer courses</tooltip>**.
* Note that the **course contains more things than a typical student can do**, so that even the strongest students have enough opportunities to learn as much as they wish to.
* This means it is ==perfectly OK if you don't have time to learn everything the course offers==. Control your workload based on the time you spend on the course in a week, e.g., 1-1.5 days per week.
* We have provided a _topic levels_ system (explained below) to guide you when prioritizing what to do.

<box type="important" seamless>

**Changes to the workload due to AI use**{.text-danger} 

The workload of this course has been reduced significantly (compared to pre-AI versions), although most of the work can now be done with AI in less time. Reasons:

* To make room for learning AI tools.
* To avoid overloading students who prefer to minimize AI use and do more manual work.
</box>

<modal large header="Grade breakdown" id="modal:expectations-gradeBreakdown">
  <pic eager src="gradeBreakdown.png" no-validation />
</modal>

<div id="topicLevels">

#### Topic Levels

<div class="indented">

<p class="lead"><md>We use a topic levels system to indicate the progression of course components. **Start with things that are rated level-1 and progress to topics at higher levels.** Things rated level-4 are optional.</md></p>

**Levels for lesson topics** (and textbook sections):

* **Level-1 topics** {{ one_star }} are essential to keep up with the course. We recommend that you ==learn these topics if you want to pass the course== (i.e., up to a **C** grade).
* **Level-2 topics** {{ two_stars }} can get you up to a **B+**.
* **Level-3 topics** {{ three_stars }} can get you up to an **A**.
* **Level-4 topics** {{ four_stars }} can push you beyond the limits of the course and help you reach a level above those who limit themselves to the course topics. They ==are not <popover content="_examinable_ here means _can affect the grade_ during evaluation of various components, not necessarily limited to the final exam (if any)">examinable</popover>==.

<span tags="m--cs2103 m--tic2002">

* Topics marked with two {{ icon_prereq }} icons e.g., {{ prereq_one_star }},{{ prereq_two_stars }},{{ prereq_three_stars }} are relevant topics you are expected to have learned in prerequisite courses. They are given for reference, but ==are examinable==. The number of {{ star }} indicates the progression of prerequisite topics, similar to the topic levels system above, i.e., level-1 prerequisite topics are the most basic and the most important. Level-4 prerequisite topics can be ignored without affecting GPA.
</span>

**Topic levels for other things**, e.g., admin info sections:

* The course uses a similar topic levels system to indicate the importance of other info in this website. i.e., information rated as level-1 is the most essential. ==Info rated level-4 is optional and can be ignored== without affecting your ability to follow the course.

</div>
<div tags="m--cs2103">

#### Rewards for exceeding expectations

This course deliberately avoids giving extra credit for exceeding expectations, in order to keep the workload manageable (of course, doing more will have its own rewards in terms of learning).
</div>
</div>

</div>

{% endcall %}
