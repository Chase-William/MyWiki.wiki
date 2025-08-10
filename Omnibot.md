## How Jobs Work

Job functionality is defined in the C# language using standard utilities with an optional configuration `JSON` file. Client computers do not have jobs compiled in their binary, instead, they download the job as a package when necessary before running it. This decreases the need for client-side updates by allowing the server to provide updated jobs whenever necessary. For this to working properly, backing utilities the job depends on and the versioning of the job itself must be known.

## Requirements

- ~~A bot running in an isolated mode handles when/how to run jobs all by itself.~~
- A bot running in shared mode communicates with central intelligence to know when/how to run jobs.

### Job Requirements

