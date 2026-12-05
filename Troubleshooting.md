# Troubleshooting

**`make check` fails with "-race requires cgo".**
Install a C compiler (gcc) and make sure `CGO_ENABLED` is not `0`.

**`tests/arch` fails.**
Read the message, it names the rule. The usual ones: a module imported another module (move the combining code to `app`), a function has no comment or a comment over 2 lines, a library is used outside its allowed package, or a signal call sits outside an executor.

**Golden tests fail after an output change.**
Run `go test ./internal/cli -update` and read `git diff internal/cli/testdata`. Only commit changes you meant.

**`make vet` fails for an OS you don't use.**
A function exists in one `_<os>.go` file but not the others. Add it to every OS.

**A row says "Permission denied" and has no PID.**
The socket belongs to another user. Portly never runs sudo; it prints the command to run instead.

**`portly stop` refuses my dev server.**
That is usually right: the owner is shared, supervised, a forwarder, or evidence was incomplete. The message names the reason code and what to do next. See [Stop Safety](Stop-Safety).

**In WSL I don't see my Windows ports.**
The Linux build sees the WSL machine's ports. Use the Windows build for Windows ports.

**macOS says the downloaded binary can't be opened.**
Run `xattr -d com.apple.quarantine portly` once, or install with the curl command.

**`portly update` says "Only pre-releases are published".**
Expected before 1.0.0. Run the install command of the newer version.

Still stuck? Open an issue with the command, its `--json` output and your OS.
