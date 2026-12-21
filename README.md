# llm-cli - talk to OpenAI-compatible LLM endpoints from the terminal

`llm-cli` is a thin CLI over any OpenAI-compatible chat completions
endpoint. Endpoints are configured once as named targets, and every command
picks one with `--llm`.

The response text is the only thing written to stdout, so the tool composes:

```bash
llm-cli chat --llm ds "summarise this file" > answer.md
```

Progress messages, prompts, warnings and errors all go to stderr.

## Quick Start

```bash
go build -o llm-cli .

# DeepSeek, key read from an environment variable
./llm-cli auth setup --llm deepseek --alias ds \
  --base-url https://api.deepseek.com --model deepseek-flash \
  --key-env DEEPSEEK_API_KEY

# A local server that needs no credentials
./llm-cli auth setup --llm local --alias l \
  --base-url http://127.0.0.1:6203/v1 --model qwen3.6-35b-a3b-Q4_K_M.gguf

./llm-cli auth show
```

## Installation

```bash
git clone git@github.com:bhargavakumark/llm-cli.git
cd llm-cli
go build -o llm-cli .
cp llm-cli /usr/local/bin/    # or anywhere on PATH
```

Requires Go 1.27.0 or later.

## Authentication

Configuration lives in `~/.config/llm-cli/config.json`, written `0600`
inside a `0700` directory.

### `auth setup`

Creates or updates one target. When any target-setting flag is set, the
command is non-interactive. With no such flags it prompts for the base URL,
model and credentials, keeping the current value when you press ENTER.
`--verify` alone still prompts.

| Flag | Meaning |
|---|---|
| `--llm` | Target name (required) |
| `--alias` | Alias for the target; repeatable, and replaces the existing alias list |
| `--base-url` | OpenAI-compatible base URL, stored exactly as given |
| `--model` | Model id |
| `--key` | Literal API key; an empty string clears it |
| `--key-env` | Name of an environment variable holding the key; an empty string clears it |
| `--include-usage` | Ask the endpoint for token usage during a streamed reply; off by default |
| `--bind-interface` | Bind outbound connections to this interface's IPv4 address; an empty string clears it |
| `--verify` | Call `GET /models` before saving; on failure nothing is written |

Credentials are a literal key or an env var name, never both. Passing both
is an error. An empty value clears the field it names:

```bash
llm-cli auth setup --llm deepseek --key ''        # drop the literal key
llm-cli auth setup --llm deepseek --key-env ''    # drop the env var reference
```

The base URL is never rewritten, so no `/v1` is appended. If an endpoint
rejects the path, the error shows the full URL that was used.

`--include-usage` sets the target's `include_usage` field, which adds
`stream_options: {"include_usage": true}` to streamed requests. Both DeepSeek
and the Salesforce gateway accept it and answer with a final chunk carrying
`prompt_tokens`, `completion_tokens`, `total_tokens` and, when they apply,
cached and reasoning counts. It stays off by default because an endpoint that
rejects the field would fail every request.

```bash
llm-cli auth setup --llm ds --include-usage
llm-cli auth setup --llm ds --include-usage=false   # turn it back off
```

`--bind-interface` makes the target's connections leave through a named
interface instead of following the routing table. The address is resolved
from the interface on every connection, so a DHCP change or a machine that
moves between networks is picked up without editing the config. It is set per
target because a destination reachable only through a tunnel stops working
when it is bound to the physical interface.

```bash
llm-cli auth setup --llm deepseek --bind-interface en0
llm-cli auth setup --llm deepseek --bind-interface ''   # follow the routing table again
```

The interface has to exist when it is saved, and it has to hold an IPv4
address when a request is made. Either failure is an error naming the
interface, never a quiet fall back to the routing table.

Names are resolved with the Go resolver rather than the system resolver,
because on the managed machine this tool was built on the system resolver adds
five seconds to every public name, against 0.17 s without it. Both answer from
the same name servers. See
[ADR 1](docs/adr/0001-bind-outbound-connections-to-en0.md) for how DeepSeek
requests are routed off the tunnel.

### `auth show`

Lists every target with its aliases, the default marker, base URL, model,
the literal key masked, and the env var name together with whether that
variable is currently set. Two conditions are called out as warnings,
because both result in a request with no `Authorization` header:

- a target with neither `api_key` nor `api_key_env`
- a target whose `api_key_env` variable is not set

`auth show --llm <name>` prints one target in detail.

### `auth default`

```bash
llm-cli auth default --llm ds    # accepts a name or an alias
```

Sets the target used when `--llm` is omitted. The first target created by
`auth setup` becomes the default automatically.

## Commands

### `chat`

Sends a prompt to the selected target and prints the reply. Streaming is on
by default, so text appears as the model produces it; stdout contains the
answer and nothing else.

```bash
llm-cli chat --llm ds "explain this error"
llm-cli chat --llm ds --no-stream "wait for the whole reply"
llm-cli chat --llm ds -s "answer in one sentence" "what is a worktree"
cat notes.md | llm-cli chat --llm ds "summarise this"
llm-cli chat --llm ds -f prompt.md
```

The prompt is taken from the arguments, else from `--file`, else from stdin.
When a prompt and a pipe are both present, the piped contents are appended to
the prompt on a new line, so `cat notes.md | llm-cli chat ds "summarise"` sends
the instruction followed by the notes. An empty prompt is an error, so a
mistyped pipe fails instead of sending an empty message.

| Flag | Meaning |
|---|---|
| `--system`, `-s` | Extra system context, sent before the built-in style instruction |
| `--file`, `-f` | Read the prompt from a file |
| `--no-stream` | Wait for the complete response instead of streaming |
| `--show-reasoning` | Print reasoning deltas to stderr, in grey |

Every chat request carries a built-in style instruction in the system
message: be crisp and concise, no filler, no restating the question, and do
not overuse bold or other emphasis markup. There is no flag to turn it off. A
`--system` value is kept and the style instruction is appended after it, so
extra context is added without losing the style request.

After the answer, chat reports the target, model, chunk count and elapsed time
on stderr in grey. When the endpoint reports token usage, either because the
target sets `include_usage` or because a non-streamed reply always carries it,
a token line follows on stderr. Neither line touches stdout.

The request carries only `model`, `messages` and `stream`. No temperature, no
`stream_options`, no tools, and nothing else is added to it.

If a stream finishes with no content at all, that is an error rather than an
empty success. When an endpoint ignores `stream=true` and answers with a plain
JSON body, the error says so and suggests `--no-stream`.

### `code`

Asks for code and prints only the code. It is `chat` with an instruction added
to the system message: answer with code, no explanation, no prose, no markdown
fences. Streaming, `--file`, stdin and the stderr summary lines all behave as
for `chat`, and stdout still contains the answer and nothing else.

```bash
llm-cli code --llm ds "binary search in go"
llm-cli code --llm ds -s "python 3.12, stdlib only" "parse a csv"
cat schema.sql | llm-cli code --llm ds "write a query for monthly totals"
```

A `--system` value is kept and the raw-code instruction is appended after it,
so extra context does not override the instruction. If the model fences the
answer anyway, one wrapping fence is removed; an answer with prose around the
code is left untouched, because stripping it would change the model's meaning.

| Flag | Meaning |
|---|---|
| `--system`, `-s` | Extra system context, sent before the raw-code instruction |
| `--file`, `-f` | Read the prompt from a file |
| `--no-stream` | Wait for the complete response instead of streaming |
| `--show-reasoning` | Print reasoning deltas to stderr, in grey |

### `models`

Asks the selected target what it advertises and prints the ids, one per line,
in the order the endpoint returned them. The target's credential is used when
it has one and nothing is written to the config file.

```bash
llm-cli models --llm ds
llm-cli models --llm ds | grep flash     # stdout is just the ids
```

```
deepseek-flash
deepseek-v4-pro
```

The list is what the endpoint advertises, not a complete contract. Endpoints
accept ids they do not list: the DeepSeek target above serves
`deepseek-chat` as well, even though it never appears here. So a missing id
may still work, and a listed id is no promise either.

### `auth`

```bash
llm-cli auth show
llm-cli auth default --llm luna
```

Global flags:

| Flag | Meaning |
|---|---|
| `--llm` | Target name or alias; falls back to the configured default |
| `--quiet`, `-q` | Suppress progress messages on stderr |
| `--log-requests` | Print each outgoing request body to stderr in grey |

Every command above also prints a grey summary line on stderr naming the
target and endpoint it used; `--quiet` removes it.

Exit codes: `0` on success, `1` on error, `130` when interrupted, with the
partial answer already on stdout.

## Shell Completion

`--llm` completes target names and aliases, with the model and endpoint shown
as the description and the default target marked. Pressing TAB on a bare
`--llm` also works for the commands added later, since the flag is persistent
to the root command.

```bash
# bash
source <(llm-cli completion bash)
# or, to load it in every shell
echo 'source <(llm-cli completion bash)' >> ~/.bashrc

# zsh
llm-cli completion zsh > "${fpath[1]}/_llm-cli"

# fish
llm-cli completion fish > ~/.config/fish/completions/llm-cli.fish
```

If the config file is missing or fails validation, completion returns the error
directive: suggestions stop rather than an error message being printed into
the shell, and the reason surfaces the next time a command actually runs.

## Configuration

```json
{
  "default_llm": "deepseek",
  "llms": {
    "deepseek": {
      "aliases": ["ds"],
      "base_url": "http://127.0.0.1:9905",
      "model": "deepseek-flash",
      "api_key": "",
      "api_key_env": "DEEPSEEK_API_KEY",
      "include_usage": true
    },
    "local": {
      "aliases": ["l"],
      "base_url": "http://127.0.0.1:6203/v1",
      "model": "qwen3.6-35b-a3b-Q4_K_M.gguf",
      "api_key": "",
      "api_key_env": ""
    }
  }
}
```

Aliases must be unique across every target name and alias. A collision found
while loading the file is a hard error naming both targets, so resolution
never has to pick a winner. An exact target name wins over an alias.

A base URL may point at a local bridge instead of the endpoint directly. The
`deepseek` target above points at `http://127.0.0.1:9905`, a local proxy that
reads the current Wi-Fi name on every request and picks between the direct
path and a SOCKS tunnel. That target sets no `bind_interface`, because the
request to the bridge is loopback and binding it to a physical interface
would make it fail; the bridge does the binding for the direct path itself.
Keeping the network decision in the bridge means the tool needs no Wi-Fi
handling of its own.

There are no credential environment variables of the form `LLM_*`. The only
env indirection is a target's own `api_key_env`.

## Design decisions

Decisions that are not obvious from the code, and the measurements behind
them, are recorded as ADRs in [`docs/adr/`](docs/adr/).

| ADR | Decision | Status |
|---|---|---|
| [1](docs/adr/0001-bind-outbound-connections-to-en0.md) | Route DeepSeek through a network-aware local bridge | accepted, implemented |

An ADR marked not implemented describes a decision that has been taken but is
not yet in the code, so the behaviour it describes is not in the binary today.

## Development

```bash
go build -o llm-cli .
go test ./...
go vet ./...
gofmt -l .
```

Tests never touch the real config: they point `HOME` at a temporary directory,
and the HTTP tests run against `httptest` servers rather than a live endpoint.

Layout follows the conventions in
[`go-cli-lib/CLI-GUIDELINES.md`](https://github.com/bhargavakumark/go-cli-lib):

```
main.go              thin entry point
cmd/                 cobra commands (root, auth, chat, code, models, completion)
pkg/config/          config load, save, validation, target resolution
pkg/domain/          chat message, chunk and result types
pkg/api/             low-level OpenAI-compatible client
pkg/formatter/       stdout writers for streamed, complete and raw-code answers
```
