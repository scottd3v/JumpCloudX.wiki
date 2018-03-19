<!---
Page 7
-->


## What can the JumpCloud agent do?

| The JumpCloud agent can| The JumpCloud agent interacts with local system user accounts and can|
| ------------- |-------------|
| Create new local system user accounts    | Update local user account passwords|
| Takeover existing local system user accounts| Enable local user accounts |   
| Deploy JumpCloud commands and enforce JumpCloud system policies | Disable local user accounts      |   

The JumpCloud agent **does not** delete local user accounts when system permissions are removed from a JumpCloud managed user on a JumpCloud system.

* When a user who is bound to a system through JumpCloud is deleted or removed from the system the local account that was previously managed by JumpCloud will be put into a disabled state.

#### Expert Advice:

If you wish to use the JumpCloud agent to delete local user accounts this *can* be done using a JumpCloud command.

Be very careful and fully test any JumpCloud commands that have the ability to cause major system impact in a sandbox test environment before deploying to your production systems.

|Percent Complete|60%|
|-------------| -------------  |
|[Previous Page](https://github.com/scottd3v/JumpCloudX/wiki/What-You-Need-to-Know:-The-JumpCloud-Agent)|[Next Page](https://github.com/scottd3v/JumpCloudX/wiki/Installing-the-JumpCloud-Agent)|
