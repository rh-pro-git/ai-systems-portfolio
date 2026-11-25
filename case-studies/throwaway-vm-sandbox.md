# A Sandbox the Agent Can Use but Not Escape

*Per-session virtual machines on an Apple Silicon workstation, driven by a
local LLM assistant, with every boundary structural — built in a day with a
coding agent, then debugged on evidence instead of inference.*

**Timeline:** October 2026 · **Stack:** Lima (Virtualization.framework), Debian, WireGuard, pf, Python, a local Qwen model · **Status:** running

## Context

A home AI infrastructure already had a pattern for page assistants: a small
chat panel on an operator web page, backed by a local 35B model on an Apple
Silicon workstation, with read-only tools and a rule that the model only
*proposes* — the page's buttons act. One of those assistants manages a personal
collection of large files. The next capability it needed was to retrieve
items on request: work that means pulling archives of untrusted origin from
an external service, unpacking and inspecting them with tools that have their
own history of parser CVEs, and handing only verified files to the collection.

That is exactly the work you do not want running on the host that holds the
collection, the model, and everything else.

## Problem

Three requirements pulled in different directions:

1. **Hostile content must run somewhere disposable.** Not a container sharing
   the host kernel; a VM that exists only for one job and is deleted after.
2. **The LLM must be able to drive it without being able to misuse it.** The
   assistant reads untrusted text from the external service (file names,
   descriptions), so prompt injection is assumed. Whatever limits the damage
   has to be what the tools can *reach*, not a rule in the prompt.
3. **Credentials for the external services must never touch the host the
   agent runs on**, and nothing may leave the VM except what was asked for,
   verified.

And a practical one: a coding agent (Claude Code) would build it, but could
not run anything as root on the workstation. Every privileged step had to be
handed to the operator as one script with value-asserting checks.

## Design

**One VM per session, cloned from a golden image.** Lima with Apple's
Virtualization framework. A broker clones the golden instance, boots it,
proves the network boundary from inside, runs the job, and deletes the clone.
Clone, boot and tunnel take under a minute. The golden image is never booted
writable after it is built.

**A dedicated service account, and a firewall keyed on it.** The broker and
the VM run as a system account with its own group that owns nothing but its
two volumes. The host firewall (pf) has a rule set for that user alone:

```
pass quick on lo0 proto tcp from any to 127.0.0.1 port <vm-control-port> user _worker keep state
pass in  quick proto tcp from <private-range> to <broker-address> port <broker-port> keep state
pass out quick proto udp to <tunnel-endpoint> port <tunnel-port> user _worker keep state
block drop out quick proto { tcp udp } user _worker
```

Everything the account sends is dropped except its control connection to the
VM and the one UDP endpoint of a WireGuard tunnel. Inside the guest the
fetcher lives in a network namespace whose only interface is the tunnel,
so there is no un-tunnelled route to leak through. If the tunnel is down,
nothing connects. The rule is generated from the tunnel config's `Endpoint`
line — the one line a script may read from a file that also holds a private
key.

**The model has no verb that acts.** The assistant's tool returns candidates;
the page renders them with a button; the button calls a separate service that
holds a bearer the assistant does not have. The broker's route table is the
allowlist, and bearers are split by route: the assistant's can only search;
the page's can enqueue, stop, and approve or discard a file that is being held
for review. No route exists to remove a file from the collection, to fetch a
URL, or to pass anything to the guest beyond fixed fields; a request for
something already in the collection is refused when it is queued.

**Secrets live only on the worker.** The external-service credentials and the
tunnel key are files owned by the service account on the workstation's
internal disk, entered by the operator through a prompt that never echoes.
The host running the agent holds its bearer tokens for the broker and none of
these credentials. The worst case for a compromised guest is those
credentials, which rotate; nothing else is reachable from inside.

**An exit gate that runs after the VM is gone.** The guest remuxes the result
into a fresh container (streams only, no attachments), then writes it to the
single shared directory. Only after the VM is deleted does the host look at
that directory, and it trusts nothing in it: names come from the confirmed
request, never from the guest; a request for a numbered set yields one file
per part, and for naming the only thing taken from the guest is which part
numbers exist, accepted as bounded integers; only plain files (no symlink, no
hard link, no FIFO) with the right magic bytes and a plausible size are copied
out, plus the job's small request record under its own format check; the rest
of the directory is wiped. Measured facts (real dimensions, duration,
decodability) are judged against what was asked for — a mislabelled file
fails; a single file whose duration differs from the expected one is held for
a human, and for a numbered set the difference is reported, not held.

**Fail closed on the host side too.** Before starting a session the broker
tries to open a connection to the internet from its own process. If that
succeeds, the firewall is not enforcing, and it refuses to start.

## What made it hard

**macOS privacy protection on external volumes.** The first live run died in
three seconds: `operation not permitted` creating a directory on the
external drive. Background services are blocked from removable volumes unless
their program has Full Disk Access, regardless of file permissions — and the
installer had not hit it because it ran from a terminal that already had the
grant. The fix was a ten-line launcher binary so the grant could go to one
dedicated program rather than to the system Python. The first grant then
landed on the staged copy of the launcher instead of the installed one; the
privacy database keys by path.

**The VM tool's gateway was a hole.** Lima's guest can reach the host's own
loopback through a gateway address. That traffic is the service account's,
on `lo0`, which the first rule set allowed wholesale. A leak test that runs
inside every session from outside the tunnel — try the internet, the private
network, the host's loopback services — caught it on the second run. The
loopback rule now passes exactly one port.

**Four fixes based on inference, all wrong.** When the first real retrieval
ended with "no output file in the finished job", the obvious causes were
tried one at a time: the file-type allowlist (which really was wrong — the
fetcher applies it to names *inside* the job and deletes unpacked files
before it restores scrambled names), then more container types, then
scrambled file names. Each needed a privileged reinstall and a full
retrieval. Eight failed runs later, the fix was to make the sandbox report on
itself: when a job yields nothing, it returns a title-free dump of what the
fetcher's history says, what is on disk, which tools exist and which
settings are active. The first such report showed the cause in one line: a
job that produces a single file reports *the file* as its storage path, not
the folder, and the collect step had searched "inside" the file. One line
fixed it; the next run landed.

**Privacy of the requests themselves.** The coding agent debugging the system
was reading job titles and chat lines into a cloud transcript. The operator
asked that requests and chat stay inside the house. Structurally that cannot
be enforced on a host where the agent runs as the operator, so it became a
redacting status tool (titles hashed, title words stripped from reasons),
title-free notifications, and a standing rule in the agent's memory. The
running system itself never calls a cloud model: the assistant, speech in and
out, and the metadata lookups are all local.

## Outcome

- First complete run: request → proposal → confirm → VM boot and tunnel
  (about 50 s) → fetch → remux → validation (dimensions and duration as
  expected, three decode spot-checks) → VM deleted → gate → the collection
  indexed the file → one-line notification.
- A 2.7 GB file end to end in a few minutes, most of it the fetch itself.
- Of fourteen failed attempts before it, twelve were the agent's own bugs and
  two were real (an incomplete source, one unattributed). None reached the
  collection.
- Offline tests that run without a VM or network: the gate against planted
  files (executable, symlink to a host secret, hard link, ZIP labelled as
  the expected format, nested directory, path traversal in a name), the broker against a
  fake VM tool, the parser against a hostile fixture.

## Lessons

- **Get evidence before the second fix.** One inference-based fix is
  reasonable; a second one without new evidence is a guess that costs a
  reinstall and a wasted run. Build the diagnostic first.
- **"What stops this?" must have a structural answer at every hop.** The VM,
  the service account, the user-keyed firewall, the namespace, the split
  bearers, the gate-after-deletion and the fail-closed canary each answer it
  without anyone having to remember to call anything.
- **An agent that cannot run privileged steps is a feature.** Every root
  change was one script the operator ran, with checks that assert values
  (this port connects, that one times out, this file has this owner and mode).
  The agent never had the ability to make a quiet change to the boundary.
- **A proposal model is enough.** A local 35B model that can only search,
  look things up and return candidates gives the operator all the convenience
  of an assistant with none of the authority of one.
