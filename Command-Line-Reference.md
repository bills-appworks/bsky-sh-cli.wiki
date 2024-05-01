# Format of this document
The part enclosed in `<>` means to specify the corresponding string. For example, `<password>` is intended to be used to enter a password string in its place.

Parts enclosed in `[]` mean they can be omitted. For example, `[--password <password>]` is intended to mean that the `--password` option and entering the password string are optional.

# General format

```bsky [<global options>] <command> [<parameters>]```

`<global options>` are options that control the general behavior of the bsky command. See [Global options](#global-options) for details.

`<command>` specifies the function that the bsky command performs. See the [Command-specific reference](#Command-specific reference) for details. Currently, most commands require a session to be established using the login command.

`<parameters>` are options that controls the behavior of `<command>`. For details, see [Command-specific reference](#Command-specific reference).

# Global options
## Specifying the profile (`-P`, `--profile`)
Specify the profile targeted by the bsky command (= the name that identifies the account for which the command is executed). It can be used even if it is not specified. If you specify a profile, the account that logged in with that profile specified will be targeted.

> [!TIP]
> ```
> bsky login --handle A
> bsky --profile B login --handle B
> bsky --profile C login --handle C
> bsky timeline  # <- Display the timeline of account (handle) A
> bsky --profile B timeline  # <- Display the timeline of account (handle) B
> bsky --profile C timeline  # <- Display the timeline of account (handle) C
> ```

The format of the option part is as follows:

```-P <profile name>```

or

```--profile <profile name>```

`<profile name>` specifies any character string that meets the following conditions. Can be the same as or different from the handle name.

- The first character is alphanumeric character.
- The second and subsequent characters are alphanumeric characters, . (period), _ (underscore), - (hyphen).

