## Client-Side Executable

The client executable is just a standalone console program that does not require installation. This choice is just to keep platform specific programming to a minimum as Windows and Linux should be supported.

> **IMPORTANT**, No client-side Gui will be made as either the local console program or a website should be used to configure bots.

### Requirements
- Reads a configuration file once on startup.
  - Uses configuration data to connect to central intelligence.


## Server-Side Executable

The server executable manages groups of bots and the delegation of their jobs. It does not provide a website for viewing job status and `CRUD` operations, that will be the responsibility of a separate application.

### Requirements
-  Accepts connecting clients and adds them to their respective group.
-  Manages the queue of jobs for a given group.
-  `Job Delegation`, Delegates jobs to connected clients.
  - Can delegate multiple jobs to a single client using their local queue under [certain circumstances](https://github.com/Chase-William/MyWiki/wiki/Statutes#omi-0001).

### Rules

## Database

**Provide a diagram describing how jobs, accounts and machines all fit together in persistent storage.**

**We shouldn't lump an account/machine together as a bot, they should be separate and we should tie metrics to the hardware and account that were used when running a specific version of a job.**

## Jobs

Job functionality is defined in the C# language using standard utilities with an optional configuration `JSON` file. Client computers do not have jobs compiled in their binary, instead, they download the job as a package when necessary before running it. This decreases the need for client-side updates by allowing the server to provide updated jobs whenever necessary. For this to work properly, backing utilities the job depends on and the versioning of the job itself must be known.

### Requirements

- `Job Storage`, Jobs should be stored in a directory under the application like `cache/jobs` where each job has its own folder.
- `Job Versioning`, Jobs should have incremental versioning allowing client and server to decide if a download is necessary.
- `Dependency Versioning`, Jobs should clarify its dependencies and their versioning.
- `Occurrence`, Jobs should self describe how often they should run.
- There should be a way to `include` or `exclude` which bots are allowed to run a job as to prevent weaker computers from taking on tasks too demanding resulting in failure. Metrics regarding how well a computer performs a job should be saved to help identify possible improvements.

## Job Structure

**We need to separate this into what it looks like in database and what is send to the client in a package.**

Possible structure for a job could look like:
```json
{
  "Id": "550e8400-e29b-41d4-a716-446655440000",
  "Name": "Sap Taps",
  "Occurrence": {
    // Some kind of structure denoting a datetime pattern for the job
  },
  "Configuration": {
    // Some kind of custom flexible structure for the job for configuration
  }
}
```
