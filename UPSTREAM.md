# Upstream

Ali Firas - `thesmartshadow`

Merged changes in the Linux kernel and externally maintained projects. The links lead to the actual commits or pull requests.

## Linux kernel

### Networking — VXLAN / Netlink

**[`599d0e97610f` - vxlan: vnifilter: validate the VXLAN_VNIFILTER_ENTRY nest](https://github.com/torvalds/linux/commit/599d0e97610f09162d84c4ede4164628c066921e)**  
`net-next` → mainline

Connects the nested VNI-filter attribute to its policy so entry validation precedes dispatch, preventing policy-invalid requests from leaving partial configuration changes.

**[`4d00df6019f8` - vxlan: vnifilter: reject VNIs outside the 24-bit space](https://git.kernel.org/netdev/net-next/c/4d00df6019f8)**  
`net-next`

Enforces the protocol's 24-bit VNI range and removes invalid endpoint arithmetic from the VNI-filter path.

**[`39508fb293a9` - vxlan: vnifilter: account per-VNI memory to memcg](https://git.kernel.org/netdev/net-next/c/39508fb293a9)**  
`net-next`

Charges per-VNI kernel allocations to the memory cgroup, bringing VNI-filter resource ownership under memcg accounting.

[Netdev merge record](https://lists.openwall.net/linux-kernel/2026/11/21/68)

Related VXLAN research covers request bounds, dump semantics, FDB lifetime, allocation context and networking selftests. These are separate from the merged commits listed above.

### Bluetooth — SCO

**[`b238288b7cfd` - Bluetooth: SCO: avoid deadlock in sco_conn_free()](https://git.kernel.org/bluetooth/bluetooth-next/c/b238288b7cfd)**  
`bluetooth-next`

Resolves an AB/BA deadlock in SCO connection teardown involving socket locking, workqueue synchronization and reference lifetime.

[Bluetooth merge record](https://lkml.rescloud.iu.edu/2612.0/20033.html)

## Accepted changes

### [RubyGems - #9493](https://github.com/ruby/rubygems/pull/9493)

Archive extraction could be redirected outside the destination by symlinks already present in the filesystem. Resolve and constrain the output path under `destination_dir` before writing, with regression coverage for the symlink case.

### [Google zx - #1349](https://github.com/google/zx/pull/1349)

`--prefer-local` cleanup followed an unsafe ownership assumption when dealing with external `node_modules` paths. Correct alias handling and symlink cleanup so the command does not remove targets outside its scope.

### [CEL-Go - #1302](https://github.com/cel-expr/cel-go/pull/1302)

Move the expression-size limit ahead of source-buffer construction. An oversized expression is rejected before the memory and parsing work that the limit was intended to bound.

### [Akamai CLI - #227](https://github.com/akamai/cli/pull/227)

Validate package command identifiers before they are used to construct output paths. Treat command metadata as untrusted path input.

### [Ruby JSON - #948](https://github.com/ruby/json/pull/948)

Reject negative generator depth at the native boundary instead of passing invalid state into the generator.

### [Google HumanIO - #4](https://github.com/google/humanio/pull/4)

Close accidental access to `/server.js` and replace a source-embedded service token with environment configuration.

### [httparse - #217](https://github.com/seanmonstar/httparse/pull/217)

Document the resource costs of retrying `Partial` on progressively growing buffers in streaming parser loops.

[Main profile](README.md) · [Research](RESEARCH.md)