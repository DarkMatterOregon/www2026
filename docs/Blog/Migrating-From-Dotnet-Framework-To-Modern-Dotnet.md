[Home](../Home.md) / [Blog](../Blog.md) / Migrating From Dotnet Framework To Modern Dotnet <!-- wikidown:breadcrumb -->

# Migrating from .NET Framework to Modern .NET


.NET Framework is in maintenance. It still gets security fixes, but it will never get another feature, and every year the tooling, libraries, and hiring pool move further toward modern .NET. If your agency runs a Framework application that people depend on, the question is not whether to move. It is how to move without breaking the thing everyone depends on.

This is the order we do it in.

## 1. Inventory before you touch anything

List what you actually have: the applications, the databases they share, the scheduled jobs and integrations nobody remembers setting up, and the third-party libraries that only exist for Framework. The surprises in a migration are almost never in the main application. They are in the report that emails itself at midnight and the library that has no modern equivalent.

## 2. Separate the business logic from the framework

Framework applications tend to mix business rules with Web Forms, WCF, and other framework-only plumbing. Before moving, pull the rules into plain classes that do not depend on the plumbing. Target .NET Standard 2.0 for shared code where you can: it runs on both Framework and modern .NET, which is what makes a staged move possible.

## 3. Move in stages, not in a big bang

Run the old and new systems side by side. Move one slice at a time, a module, a workflow, a set of screens, and prove each slice against the old system with the same inputs. A big-bang rewrite asks the agency to bet the service on a date. A staged move lets you stop, roll back a slice, or reprioritize without losing what is already done.

## 4. Watch the usual traps

- **WCF and Web Forms have no direct modern equivalent.** They need a replacement (Blazor, MVC, or minimal APIs), not a port. Budget for that honestly.
- **Configuration moves.** `web.config` transforms become environment-based configuration and a secrets store. Do it deliberately, not as an afterthought.
- **Library gaps.** Check every package for a modern .NET version early. One abandoned library can change the whole plan for a module.
- **Behavior differences.** Date handling, globalization, and some cryptography defaults differ. Test the edges, not just the happy path.

## 5. Keep the old system running until the new one earns trust

The old system is the specification. Keep it available, in read-only form if necessary, until the new system has handled a full real cycle of the work: a month-end, a quarter-end, whatever the real rhythm of the agency is. Then turn it off.

That is the work we do under [Legacy .NET Modernization](../Services/Legacy-Net-Modernization.md). If you have a Framework application and a deadline, or just a worry, [talk to us](../Contact.md).
