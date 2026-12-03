<h1 align="center">Altova Flowforce Server - Job Scheduling and Automation Server on Windows 10/11</h1>

<p align="center"><i>Altova Flowforce Server is a job scheduling and automation server that runs recurring data tasks on a Windows machine without anyone watching. It is aimed at data integration teams who need file transfers, conversions, and scripted steps to happen on a timetable and in a fixed order.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Altova Flowforce Server on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://yevans03.github.io/altova-flowforce-server/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Altova Flowforce Server

Altova Flowforce Server is a job scheduling and automation server from Altova, the company behind XMLSpy, MapForce, and StyleVision. Unlike a plain Windows Task Scheduler entry that launches a single command, it treats each job as a chain of steps that can pass results forward, branch on conditions, and depend on other jobs finishing first. It also coordinates the Altova desktop tools directly, so a MapForce mapping or StyleVision report can be executed on a schedule without a person opening the application.

The product is built for Windows machines that sit between raw data sources and downstream systems. It watches folders for incoming files, pulls from and pushes to FTP and SFTP locations, sends email notifications, and runs command-line steps in sequence. On a typical machine it lives alongside Altova MapForce and StyleVision as the piece that decides when their work happens, while the desktop tools remain where the mappings and transforms are authored.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Localhost only | Network access for FTP, SFTP, and SMTP steps |
| Storage | 2 GB free for install and job logs | 10 GB free, with logs on a separate drive |
| License | Valid Flowforce Server license and activation | Same, plus a matching MapForce or StyleVision license for mapping jobs |

## What It Does

* Schedules jobs on cron-style timetables, fixed intervals, or single future times.
* Watches chosen folders and fires a job the moment a matching file appears.
* Transfers files to and from FTP, FTPS, and SFTP servers as part of a job.
* Executes Altova MapForce mappings and StyleVision transforms without opening the desktop tools.
* Sends email notifications with attached output or error details when a job finishes or fails.
* Chains jobs together so one step runs only after another job or step completes successfully.
* Records every run in a log with timestamps, step results, and error text for later review.

## Why It's Useful

Most data work on a Windows machine starts as something a person does by hand: copy a file from an FTP drop, run it through a mapping, email the result to a colleague. That works until the person is on holiday, or the file arrives at 2 a.m., or the same job needs to run forty times a day. Flowforce Server takes those routines off the desk and puts them on a schedule, so the file that used to sit untouched until Monday morning is processed within seconds of landing.

The harder problem is order. A mapping cannot run before its source file is fully downloaded, and a report cannot be mailed before the mapping finishes. Flowforce Server models that sequence explicitly, with each step depending on the previous one, and stops the chain cleanly when a step fails instead of letting half-finished output reach the next stage. For teams moving data between systems that do not talk to each other, that removes a whole class of silent corruption.

It also gives an audit trail. Every job run is logged with its start time, each step's outcome, and the error text when something breaks. When a downstream team asks why a file never arrived, the answer is a log entry rather than a guess, and the failed job can be re-run from the interface once the cause is fixed.

## Getting Started

1. Run the Flowforce Server installer, accept the license, choose the install folder, and let it register the Windows service.
2. Open the Flowforce Server web interface from the Start menu shortcut and sign in with the administrator account you set during setup.
3. Go to Configuration > Working Directory and point it at a folder on a drive with room for logs and job output.
4. Create a new job under Jobs, add a file system trigger or a time trigger, and attach a simple step such as a file copy to verify the pipeline.
5. Save the job, press Run Now, and confirm the entry appears in the job log with a success result.

## Common Tasks

**Process incoming files automatically.** Create a job with a file system trigger pointed at a drop folder, then add steps that move, rename, and transform each arriving file. The job fires as soon as a matching file lands, with no polling interval to tune.

**Run a MapForce mapping on a schedule.** Add an execution step for a saved MapForce mapping file, set the input and output paths, and attach a daily time trigger. The mapping runs under the server's service account, so the desktop application does not need to be open.

**Send a completion email.** Add an email step at the end of a job chain, configure the SMTP server under Configuration > Mail, and attach the generated output file. Recipients get the result whether the job succeeded or failed, depending on the step condition you set.

**Re-run a failed job.** Open the job log, select the failed run, and use the re-run action to execute the same job again with the original parameters. Correct the underlying cause first, then confirm the new run shows as successful.

## FAQ

### Can Flowforce Server run jobs when no user is logged in?

Yes. The server installs as a Windows service and runs under its own service account, so scheduled jobs continue while the machine sits at the login screen or is locked.

### Does it work with Altova MapForce mappings I already have?

Yes. Saved MapForce mapping files can be attached as execution steps in a job, and Flowforce Server runs them with the input and output parameters you define in the step.

### What happens when a step in the middle of a job fails?

The chain stops at the failed step, later steps do not run, and the log records the error text returned by that step. You can fix the cause and re-run the job from the beginning.

### Can two jobs share the same output folder?

Yes, but you should use distinct file names or separate subfolders per job. Flowforce Server does not lock output folders between jobs, so overlapping writes are your responsibility to avoid.

## Notes

Altova and Flowforce are trademarks of Altova GmbH. This page describes Flowforce Server for Windows and is not an official Altova publication. Feature availability and system requirements can differ between releases, so check the Altova documentation for the version you install.