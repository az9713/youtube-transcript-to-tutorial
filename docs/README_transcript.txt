https://www.youtube.com/watch?v=TmsH-RIHvas&t=3s

These ai coding workflows changed how we use ai coding tools and claude code forever. From vibe coding to advanced ai tools, stop making these mistakes.

Community with All Resources 📦: [ailabspro.io](http://ailabspro.io/)
Video code: V40

In this video, we break down the advanced claude code workflows our team uses daily for development, research, and production automation. These aren't basic vibe coding tips, this is structured ai coding at a professional level using the best ai tools available.

We cover Anthropic's new Insights command that analyzes your past sessions and generates improvement reports. You'll learn how to provide better context using AI-generated project documentation including PRDs, architecture files, and token-efficient feature tracking with JSON.

We show how to use hooks with exit code 2 to control ai agents and prevent unwanted behavior like modifying test files during test-driven development. We also demonstrate the experimental MCP CLI mode that eliminates context window bloat from connected tools.

For parallel development, we use Git worktrees to run multiple ai coding assistants on separate features simultaneously without conflicts. Combined with TypeScript strict mode, this catches bugs at compile time instead of runtime, critical since ai coding tools for developers can't detect client-side runtime errors on their own.

We also cover scenario-based testing with user stories, adversarial agent setups where one ai agent fact-checks another using Opus 4.6, and verification tools like Vercel's Agent Browser that uses accessibility trees instead of full DOM captures for context efficiency.

Finally, we explore reverse prompting — asking Claude to predict where your app could fail before it happens, catching issues that even multi-layer testing missed. Whether you're into aicoding workflows or looking for the best ai coding tools, these techniques are how you get the most out of coding with ai and build production-ready applications.



Transcript


0:00
Even though cloud code is one of the
0:01
most powerful tools for AI development,
0:03
why does it fall apart on certain tasks?
0:06
And between the features Anthropic has
0:08
been dropping recently and the workflows
0:10
we've been building around it, the way
0:11
you're supposed to use this thing looks
0:13
completely different from a few weeks
0:14
ago. Our team has been using Cloud Code
0:17
every day. And it's not just for
0:18
development, but also for research,
0:20
managing our production pipeline, and
0:22
automating tasks that have nothing to do
0:24
with code. So, let me just show you
0:26
everything that we've figured out.
0:27
Anthropic recently added the insights
0:29
command for claude code. It analyzes all
0:31
your past claude code sessions over a
0:33
certain time period and generates a
0:35
report. The report analyzes your working
0:37
style, roasts your working patterns,
0:39
highlights what you were doing right and
0:41
what you weren't, and tells you how to
0:42
improve. The main thing we were
0:44
interested in was identifying where
0:45
things went wrong because that's where
0:47
we can learn to improve ourselves. The
0:49
report highlighted the areas where we
0:50
had the most friction and also suggested
0:52
features we could add to make the
0:54
workflow better. For example, we
0:55
remember a session where the main agent
0:57
repeatedly pulled the task list for a
0:59
long time when we were using agent
1:01
teams. It caused the session to take too
1:03
long and we had to end it ourselves. To
1:04
prevent this from happening in the
1:06
future, we can copy this prompt into
1:07
claude.md so that whenever we're using
1:10
claude code with multi- aents, Claude
1:12
doesn't poll indefinitely and acts upon
1:14
it. We can import these tips into our
1:15
projects for future workflows so that
1:17
our experience with claude code gets
1:19
better over time. Our team has spent a
1:21
lot of time working with claude code and
1:23
the most important step is still how
1:24
well you give context to the agent. This
1:26
can be project requirements broken down
1:28
into subp parts or documentation of the
1:30
frameworks and libraries you're using
1:32
because when you give it the right
1:33
context, errors basically drop to zero
1:35
because it knows what to act upon. For
1:37
project documentation, we prefer using
1:38
Claude to write it rather than doing it
1:40
ourselves. We gave Claude a specific
1:42
prompt that contained all the
1:43
information needed to break down the
1:45
project's idea into the required
1:47
documents. We asked it to create four
1:48
documents each focused on the specific
1:50
aspect of the app. The most important
1:52
one is the PRD which contains
1:54
information about the project
1:55
requirements and scope. Then there's
1:56
architecture.md which has data
1:58
formatting, file structure, APIs and all
2:01
the architecture details written out.
2:03
Then decision.mmd which contains all the
2:05
decisions Claude made during the
2:07
creation of this project acting as a
2:08
reference for future use. And then the
2:10
most important one is feature.json which
2:12
contains all the features in a specific
2:14
JSON format. It has all the details
2:16
about each feature in a token efficient
2:18
way and contains criteria for what makes
2:20
a feature complete along with a passes
2:22
key for keeping track of what's been
2:24
implemented and what hasn't. Now that
2:25
your large task is split into smaller
2:27
sections, we need to provide
2:28
documentation on what tools it needs for
2:30
implementation through the context 7
2:32
MCP. It has documentation for all the
2:34
libraries and frameworks and gets
2:36
updated frequently so that agents can
2:38
pull the latest docs and fill the gap
2:40
between what the model knows and what
2:41
actually the current update. Setting up
2:43
the MCP only takes a few steps. Once
2:46
installed, it used the tools from
2:47
Context 7 and fetch the library
2:49
information directly. This lets it use
2:51
the latest documentation, prevent code
2:53
errors caused by dependency mismatches,
2:54
and get a more accurate implementation.
2:57
Now, hooks are another underutilized
2:59
feature. The hooks in Clawude Code are
3:01
shell commands that fire at specific
3:03
points in the life cycle. There are many
3:04
types that trigger at certain times,
3:06
like session start, before any tool is
3:08
used, or after a tool is used. But the
3:10
most important part is setting them up
3:12
with specific exit codes. The exit codes
3:14
tell Claude code whether to proceed,
3:16
block, or ignore an action. An exit code
3:18
of zero means success. And exit code 2
3:21
means a blocking error. So whenever
3:22
Claude tries to do something it
3:24
shouldn't, it hits exit code two, it
3:26
gets an error message back and can
3:27
correct itself. Any exit code other than
3:30
those two is non-blocking, shown in
3:32
verbose mode, and execution continues.
3:34
This exit code 2 is important because
3:36
using it, you can control the agents
3:38
behavior. If you've ever worked with
3:39
test-driven development using claude
3:41
code, you might have noticed that it
3:43
tends to modify the tests if it fails to
3:45
meet them. To prevent that, we set up a
3:47
custom hook that triggers on pre-tool
3:49
use. The hook protects the test scripts
3:50
from modification. If the path it's
3:52
trying to work on is a test directory or
3:54
contains the word test, it shows an
3:56
error message saying modifications to
3:58
test folders are not allowed and returns
4:00
exit code too. With this hook in place,
4:02
when we gave Claude a prompt to run the
4:04
tests and the tests failed, it tried to
4:06
modify the test files, but the script
4:08
blocked it and a blocked from
4:09
modification message appeared. This
4:11
stopped Claude from editing files it
4:13
shouldn't be editing. So, if you've
4:15
worked with MCPS, you know they bloat
4:17
the context window and when you're
4:18
working on a large scale project, the
4:20
number of connected MCPS increases. So,
4:22
all the MCP tools end up living in the
4:24
context window and it gets bloated. For
4:26
this exact purpose, Claude Code has an
4:28
experimental MCP CLI mode that solves
4:31
this. We set the experimental MCPLI flag
4:33
to true. Once we set it, all the MCPS
4:36
that were showing up in the context
4:37
disappeared and no context window was
4:39
taken up by the MCP tools. The question
4:41
was how to access the tools if they
4:43
don't exist in memory anymore. Instead
4:45
of loading all the tool schemas up
4:46
front, Cloud Code uses MCPLI info and
4:49
MCPLI calls, and it runs all the
4:51
connected MCPS through these tools via
4:53
bash. with the flag set. When we gave it
4:55
a prompt, instead of calling the MCP
4:57
tool directly, it called them via MCP
5:00
CLI tools and ran them as bash commands
5:02
rather than MCP tools. This way, it only
5:05
loaded the required tool on demand,
5:07
preventing the context bloat. Also, if
5:09
you are enjoying our content, consider
5:10
pressing the hype button because it
5:12
helps us create more content like this
5:14
and reach out to more people. Now, in
5:16
our previous videos, we have stressed
5:18
using Git to have all the agents work
5:20
tracked in version control. You can also
5:22
revert back if the agents don't
5:23
implement things correctly. We also
5:25
covered a video where we used Git to run
5:27
an agent on a long horizon task which
5:29
you can check out on the channel. We
5:30
used parallel agents to work on
5:32
different work trees so they could
5:33
create all of the projects features
5:35
while staying isolated from each other.
5:37
This way we could merge their output
5:39
together later without interference
5:40
because agents working on the same files
5:42
cause conflicts. Branches aren't
5:44
preferred because they cause conflicts.
5:46
Agents have difficulty checking out
5:47
different branches since branches share
5:49
the same working directory but work
5:51
trees don't. So we gave it a prompt
5:52
where we provided multiple features that
5:54
needed to be implemented and specified
5:56
that each agent should work on a
5:57
separate work tree. It used a separate
5:59
agent for each work tree and implemented
6:01
the features in isolation. Even though
6:03
their task descriptions overlapped at
6:05
certain points after Claude implemented
6:07
all the features correctly in separate
6:09
branches, we had it merge the output so
6:11
we could get all the features in a
6:12
single working directory. Now, strict
6:14
mode is essential for shifting the
6:16
burden of error checking to the agent.
6:18
This is something you should be setting
6:19
up for whatever language you're using
6:21
because it catches bugs when you build
6:22
instead of when users hit them at
6:24
runtime. Since our primary language is
6:26
TypeScript, we always set strict mode to
6:28
true in our projects. This turns on
6:30
checks for null values and implicit
6:31
types, enforces strict typing and null
6:33
checks, and overall means fewer runtime
6:36
errors. This matters for AI agents
6:37
because they don't have a built-in way
6:39
to catch runtime errors. Strict mode
6:41
minimizes the chance of runtime failures
6:43
and makes sure the compiler handles
6:45
these issues instead. Agents can rely on
6:47
error logs in the terminal to apply
6:48
known fixes. Instead of letting the
6:50
project be tested only by scripts,
6:52
there's an additional layer of testing
6:54
worth adding. You write user stories
6:56
that describe how the user interacts
6:57
with the system in order to guide the
6:59
testing process once the app is built.
7:01
We actually define the user stories
7:03
before implementing our projects because
7:05
this sets a standard that the
7:06
implementation should follow. Using a
7:08
prompt, Claude wrote multiple stories
7:10
inside a folder containing all the
7:12
possible ways a user can interact with
7:14
the system. Each story features a
7:16
specific aspect of the app, its priority
7:18
and the acceptance criteria for the
7:20
agent to test against. The user stories
7:22
covered all possible test scenarios,
7:24
including best case and edge cases.
7:26
These stories basically tell the agents
7:28
how to interact with the system we just
7:30
built. and with the right instructions
7:32
on how to interact with the system. Any
7:34
agent can apply the same principles to
7:35
the app it's building and meet user
7:37
expectations better. With the stories
7:39
documented, we asked Claude to implement
7:41
them one by one and prompted it to start
7:43
with the optimal path listed in each
7:45
story, making sure all edge cases were
7:48
covered. This way, the implementation
7:49
had fewer gaps and better user
7:51
satisfaction overall. Now, all the tips
7:53
we have been talking about are available
7:55
in the form of readytouse templates in
7:57
AIABS Pro. For those who don't know,
7:59
it's our recently launched community
8:01
where you get ready to use templates,
8:03
prompts, all the commands and skills
8:05
that you can plug directly into your
8:06
projects for this video and all previous
8:08
ones. If you found value in what we do
8:10
and want to support the channel, this is
8:12
the best way to do it. Links in the
8:14
description. So, we need to make use of
8:16
parallelization as much as we can
8:18
because this is how the agent speeds up
8:20
its workflow and implements things that
8:22
don't need to wait on each other. We
8:24
know Claude automatically detects
8:25
whether a task can run in parallel or
8:28
sequentially and decides on its own, but
8:29
it doesn't hurt to create agents
8:31
ourselves. We also covered these agent
8:33
capabilities in our previous video where
8:35
we talked about how you can use agents
8:36
to make your workflow faster. But this
8:38
speed comes at the cost of increased
8:40
token usage. Still, parallelization
8:42
effort is worth it. At one point, we
8:44
were working on research for the impact
8:45
of Opus 4.6's improvement using the same
8:48
model, and it kept hallucinating facts
8:50
even though we provided sources. It kept
8:52
writing incorrect information and we had
8:54
to correct it repeatedly. Making this
8:56
research felt pointless because we had
8:58
to keep fixing things ourselves. To
8:59
prevent this from happening again, we
9:01
used parallel agents. We set up a
9:03
research task where we wanted to compare
9:05
the agent swarm capabilities of Kimmy K
9:07
2.5 and Claude's agent swarm. We used
9:10
two agents, one to do the research and
9:12
another to fact check the research
9:13
agent. The key idea was to have both
9:15
agents communicate with each other to
9:17
make sure the findings were accurate so
9:19
we wouldn't have to do that ourselves.
9:21
In this setup, one agent does the task
9:23
while the other critically analyzes it,
9:25
giving them an adversarial way of
9:26
working. The research agent started
9:28
first and the fact checker was blocked
9:30
until the research agent produced the
9:32
first draft. Once the first draft was
9:33
done, the fact checker started verifying
9:35
it. It immediately identified many
9:37
inaccuracies in the data that the
9:39
research agent had listed, and we no
9:40
longer had to catch them manually. Both
9:42
agents kept communicating with each
9:44
other and kept the factchecking process
9:46
tight. One agent dedicated to calling
9:48
out the other on wrong information.
9:50
There are many tasks you can run in an
9:51
adversarial setup like this. Not just
9:53
research but development work too where
9:55
one agent implements a feature and
9:57
another reviews the implementation
9:59
against the plan. According to the words
10:01
of Claude codes creator, the agent works
10:03
better if it has some way to verify its
10:05
own work. The core idea here is giving
10:07
the agent eyes, meaning the ability to
10:09
check whether the implemented feature is
10:11
correct and meets expectations. Because
10:13
these agents are terminal based, they
10:15
can't identify issues that happen at
10:17
runtime, especially on the client side.
10:19
We use multiple ways to verify the
10:20
agents work. The first is the Claude
10:22
Chrome extension which provides browser
10:24
ccentric tools like DOM capturing,
10:26
console log checking, and more. Another
10:28
tool is the Puppeteer MCP. This one is
10:30
useful because it runs in a separate
10:32
browser that doesn't contain your
10:34
existing sessions unlike Claude's Chrome
10:36
extension. It's isolated and doesn't
10:37
interfere with any of your current
10:39
sessions, so you get an extra layer of
10:41
privacy. But our preferred option is
10:43
Versil's agent browser. This isn't an
10:44
MCP, but a CLI tool that gives agents
10:47
browser testing capabilities. It has
10:49
tools for navigation, capturing
10:51
screenshots, and more. Unlike the other
10:53
tools, it doesn't navigate based just on
10:55
screenshots. Instead, it uses the
10:57
accessibility tree where each element
10:58
has a unique reference. This compacts
11:00
the full DOM from thousands of tokens
11:02
down to around 200 to 400 tokens. So,
11:05
it's way more context efficient. That
11:07
was the main issue with the Clawed
11:08
Chrome extension, which the agent
11:10
browser solved. It loads the entire DOM
11:12
into the context window and exhausts it
11:14
quickly. We also added instructions in
11:15
claude.md to have Claude rely on agent
11:18
browser first before falling back to
11:20
MCPbased testing. So Claude uses agent
11:23
browser as the primary verification
11:25
method. But there's another angle here.
11:27
Testing is always important, but there's
11:28
a way to reduce errors that doesn't
11:30
involve tests or code reviews. We ask
11:32
Claude to predict things that haven't
11:34
happened yet. We ask Claude to check the
11:36
implementation and identify areas where
11:38
the app could fail. This works because
11:40
we're giving Claude a chance to predict
11:42
potential issues by pattern matching
11:44
against failures that already existed in
11:46
other apps, even if we haven't hit them
11:48
ourselves through testing yet. It pushes
11:50
Claude to look at the code from a
11:51
different angle than before. When we
11:53
asked it to do so, it identified
11:54
critical gaps that passed even our
11:56
multi-layer testing process and found 18
11:59
issues that could have been harmful in
12:00
production, but our testing processes
12:02
didn't catch them. They could only be
12:04
identified when we pushed Claude to look
12:06
at the project from another angle. That
12:07
brings us to the end of this video. If
12:09
you'd like to support the channel and
12:11
help us keep making videos like this,
12:13
you can do so by using the super thanks
12:15
button below. As always, thank you for
12:17
watching and I'll see you in the next
12:18
one.
