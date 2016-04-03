# Shell Command Interop
This is a standard that would allow developers to provide more in-depth configuration of shell commands, while still maintaining a structured approach. This standard is compatible with [shell-interop](https://github.com/dhii/shell-interop).

This standard is intended to provide a way to configure a shell command in 2 ways, while allowing flexibility in the detail of configurability, and to separate the specification of the command from the specification of the shell.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## 1. Vocabulary
A **shell command** is an instruction that is intended to be executed by a CLI shell.

## 2. Specification
To make use of this standard, the `ConfigurableCommandInterface` MUST be implemented. Additionally, `MutableCommandInterface` MAY also be implemented.

### 2.1. ConfigurableCommandInterface
This standard allows configuring shell commands for use with shells that are compatible with [shell-interop](https://github.com/dhii/shell-interop), while still being implementation-independent. Therefore, an implementing class must adhere to the below rules:
* It MUST allow the configuration of the directory, in which the command is to be executed, via the `setWorkingDirectory()` method, which MUST accept the absolute or relative path as the 1st parameter.  
If the path is relative, the implementation is free to imply its base in any sane way.
* It MUST allow the configuration of the environment variables, which will be accessible to the process, via the `setEnvironment()` method, which MUST accept an array as the 1st parameter. This array will be treated as a map of environment variables to their values.
* It MUST allow the configuration of additional options for the command via the `setOptions()` method, which MUST accept an array as the first parameter. This array MUST be a map of option names to their values.  
**NOTE**: Currently, all options are specific to the Windows platform, and are described as part of the specification of the `other_options` parameter to [`proc_open()`](http://php.net/manual/en/function.proc-open.php).

### 2.2. MutableCommandInterface
This standard is aimed to allow a more structured approach to configuring the text of the command itself. Implementation of this standard is OPTIONAL. However, if implemented, it must adhere to the below rules:
* It MUST accept the main command as the first parameter to the public constructor. This command can be a `string`, or something that, when cast to a string, will represent the text of the main command.
