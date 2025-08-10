## Client-Side Executable

The client executable is just a standalone console program that does not require installation. This choice is just to keep platform specific programming to a minimum as Windows and Linux should be supported.

> **IMPORTANT**, No client-side Gui will be made as either the local console program or a website should be used to configure bots.

## Server-Side Executable

The server executable manages groups of bots and the delegation of their jobs. It does not provide a website for viewing job status and `CRUD` operations, that will be the responsibility of a separate application.

## Jobs

Job functionality is defined in the C# language using standard utilities with an optional configuration `JSON` file. Client computers do not have jobs compiled in their binary, instead, they download the job as a package when necessary before running it. This decreases the need for client-side updates by allowing the server to provide updated jobs whenever necessary. For this to work properly, backing utilities the job depends on and the versioning of the job itself must be known.

### Job Storage

Jobs should be stored in a directory under the application like `cache/jobs` where each job has its own container.

## Requirements

- ~~A bot running in an isolated mode handles when/how to run jobs all by itself.~~
- A bot running in shared mode communicates with central intelligence to know when/how to run jobs.
