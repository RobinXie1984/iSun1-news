# Before the Answer Comes a Choice, and One AI System's Average Test Accuracy Nearly Doubled

Ask a chatbot to arrange a busy morning, and it may return a tidy-looking timetable. The program behind that reply is a language model, software trained on enormous amounts of text so it can predict and write sentences. Writing sentences is one way to solve a problem. Other ways include writing a small computer program, listing exact rules for a logic engine, laying out a sequence of steps, or searching for the best possible option. In a paper posted on 2 November 2026, Yilun Hao and colleagues from MIT, Harvard and the MIT-IBM Computing Research Lab describe a system that helps a language model choose among such approaches before it answers. MIT News featured the work on 10 December.

To see why that choice matters, it helps to look at each way of working. A language model can think out loud in words, which suits questions of explanation and judgment. It can also write a short program, a set of instructions that a computer then follows exactly, checking every possibility one by one. It can translate a request into symbolic constraints, which are precise rules such as "task B starts after task A ends." It then hands those rules to a solver, a program built to find answers that satisfy every rule at once. It can draft a plan, where order matters because each step depends on earlier ones. It can also pass a problem to an optimizer, a tool that searches among acceptable answers for the best one by a stated measure, such as the earliest finishing time or the lowest cost.

Each method suits certain jobs. A question about a country's capital calls for a sentence. A timetable with a dozen tasks and three deadlines rewards an exact check, because one overlooked clash spoils the whole arrangement. Building a formal search for a one-line question spends effort for little gain. Trusting a smooth paragraph to settle a tangled timetable invites a quiet mistake. Choosing well depends on recognizing what kind of problem you face, and that recognition depends on reading the whole problem.

## A timetable that looks right

Here is a small puzzle invented for this article to show how these pieces fit together. It comes from outside the research and serves purely as illustration.

One meeting room is free from 9:00 to 11:00, a window of 120 minutes. Three tasks need the room, and each task needs it alone. Task A takes 30 minutes. Task B takes 45 minutes. Task C takes 30 minutes. B must happen after A. C must finish by 10:00.

A quick plan comes easily: A from 9:00 to 9:30, B from 9:30 to 10:15, then C from 10:15 to 10:45. The arithmetic looks fine. The three tasks take 105 minutes in total, which fits inside the 120-minute window. Each task gets exactly its stated length. B begins the moment A ends, so the ordering rule holds.

Then look at C. It ends at 10:45, which is 45 minutes past its 10:00 deadline. The plan fails.

The striking part of this failure is that every sum was correct. Somewhere along the way, the deadline dropped out of view. One possible place is the description of the task, a step that comes before any calculation. The slip could also have happened while the timetable was being built, or during a final check that missed it. The puzzle shows the outcome and leaves the exact point of failure open. Either way, a confident paragraph describing this timetable would read smoothly and still be wrong.

A valid plan puts C first: C from 9:00 to 9:30, A from 9:30 to 10:00, and B from 10:00 to 10:45. Now check each condition against the original request. C lasts 30 minutes, A lasts 30 and B lasts 45, as required. Each task starts exactly when the previous one ends, so the room holds one task at a time. B follows A. C ends at 9:30, half an hour ahead of its deadline. Every rule holds.

That plan is one of several valid ones. Another schedule also passes every check: C from 9:00 to 9:30, a 15-minute pause, A from 9:45 to 10:15, then B from 10:15 to 11:00. It finishes exactly as the room closes. A third order works too, and a careful checker would find it by trying each arrangement in turn: A from 9:00 to 9:30, C from 9:30 to 10:00, and B from 10:00 to 10:45. Here C ends exactly at 10:00 and meets its deadline at the last allowed moment.

Now add a goal to the request: finish all the work as early as possible. This turns a question about acceptable plans into a question about the best plan. Together, the three tasks need 105 minutes of room time. The room opens at 9:00, so the earliest any schedule can finish is 10:45. The C–A–B plan and the A–C–B plan both finish at 10:45. Both reach that limit, so both are optimal, which means best under the stated goal. The plan with the 15-minute pause finishes at 11:00. It obeys every rule and still ranks lower under the new goal. Finding any valid schedule and finding the earliest-finishing schedule are two separate tasks, and they call for different kinds of search.

Finally, delete one sentence from the request: the rule that C must finish by 10:00. The original quick plan, A then B then C, becomes valid. It also finishes at 10:45, the earliest possible time, so it becomes optimal too. The arithmetic stayed the same from start to finish. Only the statement of the problem changed, and that one change turned the same timetable from a failure into a best answer.

## Four jobs inside one answer

The puzzle separates four kinds of work that usually blur together when one reply appears on a screen.

The first job is formulation, which means stating the problem completely. Here that means recording the room's hours, the three durations, the rule that B follows A, the deadline for C, and the goal of finishing early whenever the request includes it. Formulation is one possible point where the failed plan went wrong: a problem statement that lacks the deadline would produce exactly that timetable.

The second job is method choice, which means deciding how to tackle the problem once it is stated. For three tasks, reasoning in words or listing every order by hand works well, because three tasks allow only six possible orders. For thirty tasks bound by many deadlines, the number of possible orders grows astronomically large. At that size, a constraint solver or an optimizer becomes worth its setup effort.

The third job is execution, which means actually producing a timetable with the chosen method. A planner who held the deadline in mind and still slotted C last would have failed at this stage.

The fourth job is independent checking. The checker compares the proposed timetable with the original request, one time slot at a time, and confirms each duration, the one-task-at-a-time rule, the ordering rule and the deadline. The check works best when it rereads the original request. A checker that inherits a faulty description of the problem would approve a faulty plan.

An everyday comparison helps here, offered purely as illustration. Think of packing for a trip abroad. Different worries call for different tools. Remembering a passport calls for a checklist. Staying under an airline's luggage limit calls for a quick weight calculation. Catching a connecting flight calls for a route plan with timings. Picking the right tool for each worry is method choice. Every tool, however, depends on the trip details written into it. Someone can follow a checklist that leaves out the passport perfectly, item by item, and still end up stranded at the check-in desk. That is a formulation error, and even the most careful execution leaves it in place.

## The reported result

The researchers report that their system can work in plain text, by running a program, with symbolic constraints, by planning or by optimization, and that a selector can request structured help formulating the task before the final run. In their same-model comparison built on Qwen3-8B, across 13 benchmarks spanning 66 domains, the whole system's average accuracy rose from 38.4% to 72.9%, a gain of 34.5 percentage points. These figures come from the paper's summary and first figure, which the December feature retells. At that level of detail, the baseline setup, question counts, averaging rules, per-benchmark and individual-part results, and costs remain unresolved, and reproduction by an outside team remains an open matter.

A benchmark is a standard collection of test questions, and a domain is a broad subject area. A percentage point is the simple difference between two percentages.

A combined score of this kind belongs to a system with several moving parts, and the timetable shows how many places an improvement could come from. Help with formulation could catch a dropped deadline like C's. Method choice could send a tangled schedule to a solver that tests every rule exactly. Execution becomes more precise once a solver does the arithmetic. The stages may also strengthen one another, since a solver given a complete description is far more useful than either a complete description or a solver alone. One combined score shows the total improvement and hides each part's share.

An average also hides detail. A broad spread of test sets shows the range of an evaluation. It leaves open how the questions divide among the sets, how much each set counts toward the average, and whether a gain spreads evenly or gathers in a few areas where exact checking pays off most. A class average can rise sharply because a few students leapt ahead while others stayed level. A single average fits either pattern.

Accuracy is also one measure among several that matter in practice. A system that drafts a formulation, picks a method, writes code and runs a solver performs more steps than a model that simply writes a reply, and each step may add time and computing expense. Speed, computing cost, recovery from failures and safety in everyday use are worth measuring side by side with the score.

## What a fuller trial could measure

The timetable suggests what a future trial could examine. What follows is analysis based on the puzzle: tests that this article proposes. Some may already appear in the full paper.

A first step would record time and computing cost next to accuracy. Readers could then weigh a higher score against a slower or more expensive route. A ten-second wait for a correct timetable may suit one user well, while a heavy computing bill for an easy question may suit nobody.

A second step would collect the failures and sort them by stage. The sorting would show whether a condition dropped out during formulation, whether the system chose a poor method, whether execution slipped, or whether the final check missed an error. A missed deadline like C's is exactly the kind of quiet slip such sorting would trace to its stage, and the sorting would show how often the formulation help caught omissions of this kind.

A third step would test the system on kinds of problems it has met rarely or never, such as a new style of scheduling request or an unusual set of rules. That would show whether the habit of choosing well carries over to new ground or stays tied to familiar tests.

A fourth step would pass every answer through an independent validator that rereads the original request. That is how the C–A–B plan was checked above: slot by slot against the room's hours, the durations, the order and the deadline. A validator of this kind confirms that a schedule is valid, meaning every rule holds. Proving a schedule optimal is a separate job. In the room puzzle, the 105 minutes of required work set a floor of 10:45, so any valid plan that finishes then is provably the best. Larger problems rarely offer such a tidy floor, and a claim of optimality there calls for its own proof, such as a bound worked out by an optimizer, alongside the rule check.

For three tasks in one room, every share of the work fits on a single page. A reader can watch the deadline slip, see the arithmetic stay correct, and find the exact sentence that changed the verdict. A system handling thousands of varied requests spreads those same stages across many hidden steps. The puzzle at the start points to the question that remains: when an answer gets better, how much credit belongs to choosing the method, how much to stating the problem correctly, and how much to doing the work and checking it?

## Sources

- Yilun Hao and colleagues, *AlgoPilot*, version 1, posted 2 November 2026 (abstract and Figure 1): https://arxiv.org/pdf/2611.04079
- MIT News, feature on the research, 10 December 2026: https://news.mit.edu/2026/reasoning-system-guides-llms-choose-best-problem-solving-strategy-1210