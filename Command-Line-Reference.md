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

## Force session refresh (`--session-refresh`)
In order to manage the session (login status) with the Bluesky server, information identifying the session is exchanged with the Bluesky server. This information is updated periodically for security reasons. Therefore, if you use the bsky command to connect to the Bluesky server using expired session identification information, an expired error will occur. The bsky command detects expiration errors and automatically updates session identification information.

If you are unable to connect to the Bluesky server for some reason due to session information, specifying this option will force an update, which may resolve the issue. However, please use it only when a problem occurs and do not specify it unnecessarily.

The format of the option part is as follows:

```--session-refresh```

## Version information display
Displays version information of the bsky command. If this option is specified, other options and commands are ignored.

The format of the option part is as follows:

```--version```

# Command
Below is a list of commands as of the time this document was created/updated. Please note that there may be differences from the actual situation due to maintenance reasons.

You can display help for each command by specifying help next to each command as shown below.

```bsky <command> help```

| Command name | Overview | Reference by command |
| --- | --- | --- |
| login | Establishes a session with the specified account (handle). | [](#) |
| logout | Discards the current session. | [](#) |
| timeline | Displays your own account's timeline. | [](#) |
| feed | Displays a custom feed (feed generator). | [](#) |
| author-feed | Displays the specified user's feed (posts). | [](#) |
| post | Posts a post (currently text only). | [](#) |
| reply | Reply to the specified post. | [](#) |
| repost | Repost (share to followers) the specified post. | [](#) |
| quote | Quoting the specified post and posting it (currently text only). | [](#) |
| like | Like the specified post. | [](#) |
| thread | Displays the thread (reply relationship) regarding the specified post. | [](#) |
| profile | Displays the specified user's profile. | [](#) |
| info | Displays information related to the bsky command. | [](#) |
| help | Display help information for a list of commands. | [](#) |
| version | Displays version information for the bsky command. | [](#) |

