[Home](../Home.md) / [Blog](../Blog.md) / NemesIIS Was The Wake Up Call <!-- wikidown:breadcrumb -->

# NemesIIS Was the Wake-Up Call: Get Off .NET Framework

Last week, Microsoft published what every team still running ASP.NET on .NET Framework needed to hear, and nobody wanted to.

On December 8, 2026, Microsoft released a patch for CVE-2026-142748, tracked as **NemesIIS**: a remote code execution vulnerability in the ASP.NET runtime compilation pipeline in .NET Framework 3.5 and 4.x. It needs no login and no user interaction. Microsoft is tracking **active exploitation**, including an agentic attack framework that scans for vulnerable servers, exploits them, and hunts for ASP.NET machine keys and configuration secrets afterwards. A second critical flaw, CVE-2026-105519 in IIS itself, got an out-of-band patch on December 10.

If you run a .NET Framework application, here is the short version.

## Do these three things now

1. **Patch both vulnerabilities.** The December 8 .NET Framework update covers NemesIIS; the December 10 out-of-band Windows update covers the IIS flaw. One does not fix the other.
2. **Reboot the servers.** Restarting IIS or recycling the app pool is not enough. Both updates need a full server reboot to take effect.
3. **Investigate before you relax.** Any server that runs ASP.NET on IIS with .NET Framework 3.5 or 4.x can be exposed, including servers running Exchange, SharePoint, or third-party ASP.NET applications. Check internet-facing servers for web shells and suspicious activity from the IIS worker process, and replace your ASP.NET machine keys if you suspect compromise. Patching does not take back access an attacker already got with stolen keys.

Microsoft's own write-up is the source here: [Critical ASP.NET and IIS vulnerabilities: exploitation, mitigation, and Microsoft guidance](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/).

## Then have the real conversation

Patching fixes this month. It does not change the direction.

.NET Framework is in maintenance. It gets security fixes and nothing else, while the platform underneath it keeps aging. NemesIIS lives in the runtime compilation pipeline, a piece of the old platform that modern ASP.NET Core simply does not have. Every one of these events is the same argument, made louder: the cost of staying is going up, and it is being set by other people, on their schedule, not yours.

Modernizing does not have to be a big-bang rewrite, and it does not have to wait for a budget year. It can go in stages, with the old system running until the new one earns trust. That is the work we do every day, and we wrote up our order of operations in [Migrating from .NET Framework to Modern .NET](Migrating-From-Dotnet-Framework-To-Modern-Dotnet.md).

## We are here to help

Dark Matter Consulting modernizes .NET applications for government agencies and for companies that have an investment in .NET and need off the old platform. We can show you ways to modernize quickly, because this is not a sideline for us. It is the day job.

Start with [Legacy .NET Modernization](../Services/Legacy-Net-Modernization.md), or [get in touch](../Contact.md) and tell us what you are running. The first conversation is just an inventory: what you have, what is exposed, and what moving it would actually take.
