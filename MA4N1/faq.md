#  FAQ

##  Asking questions

The [Mathlib Zulip chat](https://leanprover.zulipchat.com/) is an excellent place to ask questions about formalization of mathematics in Lean.
There is a very clear explanation of what constitutes a "good question".
This is the notion of a [minimal working example](https://leanprover-community.github.io/mwe.html), or [#mwe](https://leanprover-community.github.io/mwe.html), for short.

This is a very effective way of getting answers.
Please read the text at link above.
Formalizing mathematics is very explicit about making everything very precise.
The same precision is expected for questions!
The more you can isolate what your issue is and the more you provide all the surrounding context, the easier it will be to address your specific issue and get on with your project!

Please, take [#mwe](https://leanprover-community.github.io/mwe.html)s seriously!

Also, feel free to use the [Zulip chat](https://leanprover.zulipchat.com/) mentioned above.

##  What should I expect during the lectures

I am planning to use the 2 hours of lecture each week to
* show some interactive coding,
* highlight a variety of areas of maths,
* give some details of their current formalization in `Mathlib` (the mathematical library of `Lean`).

I am also planning to go over some project ideas and, based on the chosen project, adapt the content of the subsequent lectures.
This will make the content of the lectures more relevant to the actual projects.

##  Groups

I will try to have as little say as possible in the formation of groups.
I think that it is important that students who want to formalize the same result will naturally merge in a group.
What I am going to try to limit is the size of each group.
Ideally, groups should not contain more than 4-5 students.
At the same time, I can realistically support up to roughly 10 groups.
Of course, these two constraints may not be realisable simultaneously, but we will see how to adapt, if the need arises!

##  What is a "project"

A project is a target theorem that you want to formalise &ndash; most of the times!
The theorem could be some result from your lectures, from your second/third year essay, some fact that you like.
In some cases, even simply reaching the stage where you can *state* a formal version of a theorem is a great achievement!
Alternatives to theorems are possible: for instance, formalising a counterexample,
or writing a tactic (i.e. some meta-programming), are options as well.

Also, formalisation of a target theorem may certainly fall short of an actual full formalisation!
When formalising, it is *very* easy to over-estimate what you can achieve.
There is no problem in being ambitious in your choice, but do not stress out if you end up taking just a small step
towards your goal!

##  When should I figure out what my project is

Ideally, most students to be part of a group with a specific project relatively early, by Week 2 or 3.
The initial project may change scope, becoming more specific, if the initial plan was too ambitious,
or expand if the initial idea was easily achieved.

##  What happens in support classes

The support classes are probably going to be "coding sessions".
You should all interact and try to solve problems together.
The TA may not have expertise in Lean or formalisation (almost no one in the department currently has formalisation experience),
but will try to coordinate discussions, focus problems and also report back to me unanswered issues.

I will try to be virtually reachable during the support classes, though this depends on their actual timing.

Depending on how the lectures and projects proceed, I may suggest some targeted exercises for the support classes,
but I expect this to be less and less relevant, once the term progresses and you focus on your project.

I view the support classes as group learning and brainstorming sessions.

##  What should I write in the outline for the project

The outline is a written text that you upload to Moodle as a group (i.e. one submission per group).
I expect its length to be roughly 1-2 pages.
You can choose which format you prefer,
but producing a .pdf file using LaTeX is probably what is more flexible for writing formulas.

There are no set rules on the content,
but the outline should give me a clear idea of
* what the project is about,
* how you intend to formalise it,
* how you imagine that you will distribute the work among group members.

Possibly you may also want to comment on how much of what is already in `Mathlib` you expect to use.

Here is an itemised list of some questions that you may want to address in the outline.

* Explain what result you want to formalize.
  If it is a theorem, explain what proof you intend to formalise,
  either by writing it down or by referring to a resource that contains a detailed proof.
* Be fairly explicit about the first steps.
  Being more explicit, means committing in writing to what you intend to do,
  but does *not* mean that you will be expected to follow these steps literally.
  What you mention in the outline can be changed as you make progress and realise what is realistic and what is not.
* If you have already tried something and it failed or worked, mention successes/failures!
* If your result is already contained in `Mathlib` (I try to help with this, so do ask!),
  then think about where you want your formalisation to start.
  A good way of making this concrete is to give an estimate of what `Mathlib` files you want to import for your project.

  Keep in mind that `import Mathlib.Tactic` is already a fairly "large" import,
  so you may want to use smaller imports for your project.
* A rough splitting of the formalisation effort among group members.
  In particular, try to explain what are subproblems that you can work on independently,
  so that all group members can, potentially, be working on the project simultaneously
  without duplicating effort.

Finally, the outline is meant to be a plan of what you think that the project will look like **at the time of writing**.
In fact, the outline is marked shortly after you hand it in, and definitely *much earlier* than when you submit your final project.
If the actual development of the project requires major revisions of the outline,
that is neither a problem, nor something that will affect your final evaluation!

##  What is the video presentation

The video presentation is a short video of at most 4 minutes.

In the video, you should describe what you personally contributed to the formalisation project on which you are working.
Of course, everyone will probably contribute on several different aspects.
Your contribution will likely also change over time.
However, try to be specific, isolate where you feel that you really made a difference, and describe your contribution *at the time of submission*!

Due to the nature of formalisation, contributions come in many forms and the final result is a coherent mix of combined efforts.
Below are a few examples, but these are just some ideas!

* **Container infrastructure**: set up a working project, provide and manage tools for dealing with version control, planning, development and deployment.
* **Focus**: find a suitable topic, adjust to constraints and strengths of group members, re-orient if needed.
* **Mathematics**: lay out a careful mathematical proof to simplify the actual formalisation.
* **Exploration**: try out various possible approaches, before settling on "the one that works".
* **Divide-and-conquer**: produce a network of `sorry`ed out *statements* that, together, form the initial canvas for the formalisation.
* **Fill in `sorry`s**: writing proofs in Lean to prove statements, highlighting which ones came easily, which ones required more effort.
* **Formalisation infrastructure**: maintain and streamline existing proofs, develop ergonomical API lemmas, code review, speed-ups.

As I said, the list above is just a sample of possible contributions.
You may very well feel that you helped your group in a different way: the video presentation is your chance of explaining what it is that you did!

The final success of a project results from a mix of different types of contributions.
In assessing your contribution, make sure that you explain which specific questions you were facing and how your work addressed and (hopefully!) solved the issue.

Do mention how effective your solution has been and whether you expect it to require further "maintenance" or it settled completely the problem.
Be honest about it: being unsuccessful at solving a problem is a very common situation!
You will be assessed on your attempt, regardless of whether you completed it or not.
Partially failing at solving a difficult problem, may still count as a great success!

##  What is the project

The "project" is a GitHub repository with Lean code, most likely depending on `Mathlib`.
It contains the formal verification on which you and your group have worked during the first term and up until the deadline, typically sometime in mid Term 2.

The final version of the project may contain `sorry`s.
It should *not* however, contain errors.
Ideally, besides documenting each file with what its contents prove, also each `sorry` should come with an explanation for why the result was not formalized.
Possible reasons are: running out of time, particularly tricky formalization, not needed for the "main" part of the project, and so on.
If you end up using some `sorry`ed results, make *really* sure that they are true even in the most trivial of cases.

The previous warning also applies to any `def`inition that you may introduce:
make really sure that it is saying *exactly* what you have in mind.
Otherwise, you run the risk of formalizing a result that is not what you think it is!
In fact, checking that definitions are "correct" is something for which Lean cannot help you!

###  Some criteria that I use for assessing projects

Since projects are very heterogeneous, the list below is neither complete nor exclusive:
it is meant to give you an idea of what I look for in a project.
I may also use other criteria, if they suit your project better.

**Requirements.**

* Every `.lean` file in the repository builds without errors from a fresh clone, after running `lake exe cache get`.
  I build each file separately, so a file that is not imported anywhere still counts.
  Warnings and info messages are fine (although ideally absent).
* Once the `Mathlib` cache is downloaded, building takes at most 10 minutes on my computer
  (I expect 1 minute to be plenty for most projects).
* If there are errors, I may try to fix them, but they will affect the mark.
  If an error is inside a proof, I replace the proof with `sorry` and continue the assessment.
  If an error is in a statement or a definition, I remove it, together with everything that depends on it.
* There is never a reason to leave an error in.
  If you could not finish a proof, replace it with `sorry` and explain in a comment what you tried.
  If you could not get a definition or a statement to work, nothing can depend on it: remove it, and describe your attempt in a comment or in the README.
  Even better, ask me for help with it before the deadline!
* I assess the last commit on the default branch before the deadline.

**What I check.**

* Each definition corresponds to the intended informal notion.
* The main results correspond to their intended informal statements.
* The main results are not vacuous: their hypotheses can be satisfied, and the definitions behave as expected on small examples (if applicable).
* Every `sorry`ed statement is true.
  If I cannot prove it, I at least check that I cannot find a counterexample!
* No `sorry`ed statement is essentially a restatement of a result that you are trying to prove.
* The documentation and comments are relevant and informative (see below).
* The code is your own.
  You should be able to explain any part of your code, and I may ask you to.
  If you adapt code from elsewhere (other repositories, Zulip, ...), say where it comes from.
  It is perfectly acceptable for some isolated lemmas that you use to come from me, Zulip, or elsewhere, as long as you document them clearly.
  I also run some private checks for AI-generated code.

Code quality is not marked directly, but good projects tend to contain good code:
small lemmas, definitions unfolded only in the immediate vicinity of their introduction, names following a reasonable convention (not necessarily `Mathlib`'s conventions, but something useful).

### Simple checks that you can run to avoid some of the issues mentioned above

These checks are not required and do not guarantee a good project, but each of them catches common problems.

**The project builds.**

* Clone your repository into a new folder, run `lake exe cache get` and then build each `.lean` file with `lake build <module_name>`.
  The module name of a file is its path starting from the main folder of your project, with `/` replaced by `.` and without the `.lean` extension:
  for instance, the file `Folder/SubFolder/File.lean` is built with `lake build Folder.SubFolder.File`.
* Optionally, you can keep the file `<project>.lean` in your main folder containing `import X`, as `X` ranges through the module names of all the `.lean` files in your project.
  Then, a single `lake build` builds every file.
  Note that `lake build` alone only builds the files imported there.
* Make sure that your work is on the default branch of your repository on GitHub (usually `main` or `master`):
  work left on other branches is not assessed.

**The project builds quickly and quietly.**

* Replace each `exact?`, `apply?`, `rw?` and `hint` by the suggestion that it produces (click on the `Try this:` message).
  Otherwise, Lean repeats the search every time that it builds the file.
* Remove stray `#check`, `#print`, `#eval` and `#reduce` commands.
  If one of them is a useful check on a definition, then add a comment explaining what the command is doing.
* Address the unused-variable warnings.
  In a proof, an unused `have` can simply be deleted.
  An unused hypothesis in a statement can usually be removed, making the result more general.
  However, it may also be a sign that the statement does not say what you intended!
* If you had to increase `maxHeartbeats`, try to speed up that proof.

**Definitions and statements say what you mean.**

* Hover over each main statement and read it back in English, without looking at your informal version.
  Even better, ask a group member who did not write it to do this.
* Watch out for coercion arrows `↑` and for the conventions on division and subtraction:
  in `Mathlib`, `2 - 3 = 0` and `7 / 2 = 3` are both true identities, and `x / 0` is typically `0`.
* If you define a new property, try to show that there are situations where it does apply and situations where it does not.
* Degenerate cases are the main source of misformalisation: think about the empty set, `0`, `1`, the trivial group/ring/graph, ...
* If you can, check that a main result is not vacuous by writing an `example` that applies it to a specific object satisfying all its hypotheses.
* If you leave an `example` in, explain what it shows.
  Converting it to a `lemma` or `theorem` is also an option.

**The `sorry`s serve a documented purpose.**

* Search the project for `sorry` and make sure that each one comes with a comment explaining why it is there.
* For statements about concrete types, such as `ℕ`, `ℤ` or lists, the `plausible` tactic looks for counterexamples.
* For each `sorry`ed statement, ask yourself: if this were proved, how much of the project would be left to do?
* If you want to make sure that your final results do not depend on `sorry`ed statements, you can use `#print axioms <theorem_name>` on each main result: it should list only axioms among `propext`, `Classical.choice` and `Quot.sound`.
  If the result depends on a `sorry`, then `sorryAx` appears in the list.
  An `axiom` that you introduce counts as a `sorry`.
  Remove the `#print axioms` lines once you are done!

**The project is documented.**

* List the main definitions and statements in the README, with their Lean name, their file and their informal statement.
* Start each file with a module docstring `/-! ... -/` explaining what the file contains.
* Give each definition and each main result a docstring `/-- ... -/`.
* If you adapted code from somewhere else, add a comment saying where it comes from.

**The code is readable.**

* Delete commented-out code and abandoned attempts (a short description of what you tried is fine): git keeps them in the history, if you ever need them again.
* If you `unfold` a definition far from where it is introduced, a lemma about that definition is probably missing.
* If a proof is very long, almost surely you can extract some self-contained lemma that can then be used to shorten part of the proof.
  For instance, `have`s with long derivations are good candidates for separate lemmas.

---

[Back to the `Theorem Proving with Lean` webpage](https://adomani.github.io/Syllabus/MA4N1/toc)

[Back to the Mathlib project for the module](https://github.com/adomani/MA4N1_Theorem_proving_with_Lean)

[Back to Moodle](https://moodle.warwick.ac.uk/course/view.php?id=77348#section-0)
