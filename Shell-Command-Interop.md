# Shell Command Interop
This is a standard that would allow developers to provide more in-depth configuration of shell commands, while still maintaining a structured approach. This standard is compatible with [shell-interop](https://github.com/dhii/shell-interop).

This standard is intended to provide a way to configure a shell command in 2 ways, while allowing flexibility in the detail of configurability, and to separate the specification of the command from the specification of the shell.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## 1. Vocabulary
A **shell command** is an instruction that is intended to be executed by a CLI shell.  
A **main command** is the global name of a command or alias, or its relative or absolute path, such as `composer` or `/usr/local/bin/composer`.  
A **sub command** is a command that is passed to the main command that indicates the more specific action to perform, such as `install` in `composer install`.  
A **command argument** is a human-readable variable passed to a command that gives it some value, or indicates the presence of some condition (i.e. "boolean"), often longer than 1 character in length, and is prefixed with `--` (two dashes), such as the `name` in `composer init --name "example/project"`. It may or may not have a value, such as `"example/project"` in the previous example.  
A **command flag** is a 1-character variable prefixed with `-` (one dash), and may represent the presence of some condition (i.e. "boolean"), or have a value following it. An example could be the `N` in `composer search -N monolog`.  
A **command parameter** is the main variable passed to a command, often representing something that the command will act *upon*. It appears at the end of the command text, and is not the value of an argument or flag. An example could be the `monolog` in `composer search -N monolog`.  

## 2. Specification
To make use of this standard, the `ConfigurableCommandInterface` MUST be implemented. Additionally, `MutableCommandInterface` MAY also be implemented.

### 2.1. ConfigurableCommandInterface
This standard allows configuring shell commands for use with shells that are compatible with [shell-interop](https://github.com/dhii/shell-interop), while still being implementation-independent. Therefore, an implementing class must adhere to the below rules:
* It MUST allow the configuration of the directory, in which the command is to be executed, via the `setWorkingDirectory()` method, which MUST accept the absolute or relative path as the 1st parameter.  
If the path is relative, the implementation is free to imply any sane base path.
* It MUST allow the configuration of the environment variables, which will be accessible to the process, via the `setEnvironment()` method, which MUST accept an array as the 1st parameter. This array will be treated as a map of environment variables to their values.  
This method MUST also allow a `null` value to be explicitly passed and stored.
* It MUST allow the configuration of additional options for the command via the `setOptions()` method, which MUST accept an array as the first parameter. This array MUST be a map of option names to their values.  
**NOTE**: Currently, all options are specific to the Windows platform, and are described as part of the specification of the `other_options` parameter to [`proc_open()`](http://php.net/manual/en/function.proc-open.php).

### 2.2. MutableCommandInterface
This standard is aimed to allow a more structured approach to configuring the text of the command itself. Implementation of this standard is OPTIONAL. However, if implemented, it must adhere to the below rules:
* It MUST accept the **main command** as the first parameter to the public constructor. This command can be a `string`, or something that, when cast to a string, will represent the text of the main command.
* It MUST accept additional **sub commands** via the 1st parameter of the `addSubCommand()` method. The sub command may be a string, or something that, when cast to string, represents a sub command. This method MUST be callable several times, and each time it SHOULD add the sub command to the end of the sub command list.
* It MUST accept **parameters** as the first argument to the `addParameter()` method. The parameter may be a string, or something that, when cast to string, represents a command parameter. This method MUST be callable several times, and each time it SHOULD add the parameter to the end of the command parameter list.
* It MUST accept **arguments** as the first parameter to the `addArgument()` method. The argument may be a string, or something that, when cast to string, represents a command argument. This method MUST be callable several times, and each time it SHOULD add the argument to the end of the command arguments list.
* It MUST accept **flags** as the first parameter to the `addFlag()` method. The flag may be a string, or something that, when cast to string, represents a command flag. This method MUST be callable several times, and each time it SHOULD add the flag to the end of the command flags list.
[//]: # (* It MUST have a `__toString()` method, which MUST return a string that reflects the main command, sub commands, arguments, flags, and parameters in the correct order, as passed to the constructor, and the `addSubCommand()`, `addArgument()`, `addFlag()` and `addParameter()` methods respectively. The resulting command string MUST have all potentially dangerous values properly escaped and quoted, where applicable.)
