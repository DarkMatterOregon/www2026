[Home](../Home.md) / [Blog](../Blog.md) / Scan Your Projects For Nuget Vulnerabilities <!-- wikidown:breadcrumb -->

# Scan Your Projects for NuGet Vulnerabilities on a Schedule

Most of the code in a typical .NET application is not code you wrote. It is packages, and the packages those packages pull in. When a CVE is published against one of them, your application has a known hole in it, whether you changed anything or not.

The good news is that nobody has to track this by hand. NuGet publishes the vulnerability data, the .NET SDK can scan your projects against it, and the whole check is easy enough to put on a schedule. I do this at work, and it is one of the simplest useful automations I run.

## The vulnerability data is already there

NuGet.org carries vulnerability information for packages, drawn from the GitHub Advisory Database, where CVEs affecting NuGet packages are published and maintained. When a package version is found to be vulnerable, that fact is attached to the package itself. Your tooling can check your projects against it any time.

## The scan is one command

From the root of a solution:

```
dotnet list package --vulnerable
```

That lists every direct package reference with a known vulnerability, the severity, and the advisory link. Add one flag and it goes deeper:

```
dotnet list package --include-transitive --vulnerable
```

Transitive packages are where most of the surprises live. They are the dependencies you never chose directly, sometimes several layers down, and they are exactly the ones nobody on the team feels ownership of. Modern SDKs also run NuGet Audit during restore, so a vulnerable reference shows up as a build warning (the NU1900 series) instead of passing silently.

The same scan works wherever your code lives:

- **Locally**, before a release or whenever you remember to ask the question.
- **In Azure DevOps**, as a step in a pipeline, so a build tells you when a new advisory lands against something you ship.
- **On GitHub**, where Dependabot watches your packages and opens the alert, and often the pull request, for you. Azure DevOps has no built-in equivalent, which is why the command-line scan in a pipeline matters there.

## Put a scheduled task on it

Running the command is easy. Remembering to run it across every repo, every week, is the part humans are bad at. That is a scheduled task's job.

I run this with Claude scheduled tasks at work. The task is written in plain language and says, in effect:

> Once a week, for each of my project repos: pull the latest code, run `dotnet list package --vulnerable --include-transitive` on each solution, and report only what is new or changed since last time, grouped by severity, with the advisory link for each finding. If nothing is new, say so in one line.

That is the whole setup. A few minutes to describe the job once, and from then on the report arrives on schedule. A clean week costs me one line of reading. A bad week shows up as a short list while it is still a maintenance task, not during an incident review.

A few things I have learned running it:

- **Report changes, not the full list.** A long report that repeats last week's findings gets ignored. New findings get fixed.
- **Severity first.** Critical and high get scheduled. Moderate and low go on the backlog with everything else.
- **Transitive findings need a decision.** Sometimes the fix is updating the direct package that pulls the vulnerable one in. Sometimes there is no fixed version yet, and the right answer is to note it and watch. The scan finds them; the judgment is still yours.

## Muse, Claude, and ChatGPT: what differs

The prompt above ports to any of the assistants, but this job has one hard requirement: something has to actually run the scan command against your real code. That is where the three differ.

- **Claude** is what I use at work. A scheduled task in Claude Code runs where your code is, on your workstation or against a repo it can pull, and it has shell access, so it runs `dotnet list package` itself. Because it is an agent and not just a reminder, it can also do the next step when you let it: bump the package version, run the build and the tests, and open a pull request for the fix.
- **Muse** works the same way for my own projects, and it is what keeps the Dark Matter repos scanned. The scheduled task pulls each repo, runs the scan, and the report lands in my chat on schedule. Same pattern, same prompt, different assistant.
- **ChatGPT** can schedule tasks too, but its tasks run as prompts in the cloud. It can remind you on schedule, and connected to GitHub it can discuss what is in a repo, but it cannot execute `dotnet list package` on your machine or in your pipeline. For this job, ChatGPT is the reminder layer. The scan still has to happen somewhere else, locally or in CI, and ChatGPT can only work with results something else produced.

The practical rule: pick the assistant that can run commands where your code lives, and let the others do the jobs they are good at. The wording of the task is the easy part, and it moves between all three unchanged.

## Why this matters

[NemesIIS](NemesIIS-Was-The-Wake-Up-Call.md) was a vulnerability in the .NET Framework platform itself, and patching the platform is only part of the exposure. Most weeks, the new risk in a .NET codebase arrives through a package. The teams that handle that well are not the ones with the most heroic incident response. They are the ones who hear about a vulnerable package on a quiet Tuesday, from a report they scheduled, and fix it on their own timetable.

## We are here to help

Dark Matter Consulting modernizes .NET applications for government agencies and for companies that have an investment in .NET. Keeping a modern codebase's packages current is part of that work, and it is a lot easier on modern .NET, where the audit tooling is built in, than it ever was on .NET Framework.

If you want a hand setting up scanning, or the scan is telling you it is time for a bigger conversation, look at [Legacy .NET Modernization](../Services/Legacy-Net-Modernization.md) or [get in touch](../Contact.md).
