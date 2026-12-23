I find security bugs, mostly by reading source code, reproduce each one locally and
report it privately to the maintainers, usually with a proposed patch. Desktop apps,
native code in C and C++, and agent and LLM tooling. Mostly Python and Swift, lately a
lot of Claude Code.

### What I work on

- **Source code audits.** Desktop apps and the frameworks under them (Electron, Avalonia),
  native tools in C and C++, and agent and LLM tooling such as MCP servers, coding agent
  plugins and local model servers.
- **Patch diffing and variant analysis.** Reading a published fix against the code around
  it and looking for the inputs it did not cover. Several of the advisories below are
  bypasses of an earlier fix in the same project.
- **Fuzzing** parsers and file formats with AFL++ and libFuzzer.
- **Bug bounty** on Intigriti and YesWeHack, and reports to MSRC.

### Selected published work

- [Electron](https://github.com/electron/electron): ASAR integrity validation could be bypassed on macOS, so an app that enables the `EnableEmbeddedAsarIntegrityValidation` fuse could run code that had not passed validation. Fixed in 45.1.0, 44.10.0 and 43.8.4 ([GHSA-296p-m29w-w257](https://github.com/electron/electron/security/advisories/GHSA-296p-m29w-w257), CVE-2026-154811).
- Two heap buffer overflows in [Rufus](https://github.com/pbatard/rufus), one from a short md5sum.txt line in an ISO and one from a downloaded sbat_level.txt with CR line endings. Fixed for 4.16 ([GHSA-877g-r8h5-fq8p](https://github.com/pbatard/rufus/security/advisories/GHSA-877g-r8h5-fq8p), [GHSA-hcpc-vq8c-923h](https://github.com/pbatard/rufus/security/advisories/GHSA-hcpc-vq8c-923h)).
- Two in [Avalonia](https://github.com/AvaloniaUI/Avalonia). An out-of-bounds read when a CF_DIB bitmap comes from the Windows clipboard or a drop ([GHSA-x3fw-83fm-ggpp](https://github.com/AvaloniaUI/Avalonia/security/advisories/GHSA-x3fw-83fm-ggpp)), and on the browser backend a `javascript:` link opened through the launcher ran as script in the app's origin, fixed in 12.2.2 ([GHSA-mw7g-69rw-4282](https://github.com/AvaloniaUI/Avalonia/security/advisories/GHSA-mw7g-69rw-4282)).
- [oMLX](https://github.com/jundot/omlx): with the default settings any web page the user opened could set the first admin API key of the local server and then use the admin API. Fixed in 0.8.6 ([GHSA-fg8r-qhxx-w47c](https://github.com/jundot/omlx/security/advisories/GHSA-fg8r-qhxx-w47c)).
- The emailed sign in link in [Magic](https://github.com/polterguy/magic) took its domain from the Origin header, so a root session token could go to an attacker's site. Fixed in v24.4.23 ([GHSA-5rxf-pwv4-5fm9](https://github.com/polterguy/magic/security/advisories/GHSA-5rxf-pwv4-5fm9)).
- Eight advisories in [lean-ctx](https://github.com/yvgude/lean-ctx), from workspace trust gaps to symlinks in a cloned repository that carry writes out of the project. Two of them cover paths an earlier fix in the same series missed.
- [hashcat](https://github.com/hashcat/hashcat): two advisories fixed in 8.1.0, the `--restore` command line breaking out of its quoting in fish and PowerShell after an earlier fix ([GHSA-26fr-2x73-c3wr](https://github.com/hashcat/hashcat/security/advisories/GHSA-26fr-2x73-c3wr)) and an empty rule leaking stack memory into the debug file ([GHSA-5jmc-75x6-p4g2](https://github.com/hashcat/hashcat/security/advisories/GHSA-5jmc-75x6-p4g2)). Two more fixes merged, a heap use-after-free in the brain server ([#5085](https://github.com/hashcat/hashcat/pull/5085)) and a wrong plain written for 32 to 39 byte passwords on slow hashes with rules and `-O` ([#5087](https://github.com/hashcat/hashcat/pull/5087)).

Each bug class I report also becomes Semgrep rules with positive and negative tests in
[semgrep-rules](https://github.com/kasparovabi/semgrep-rules). The loopback server rules
are open upstream as [semgrep/semgrep-rules#4125](https://github.com/semgrep/semgrep-rules/pull/4125).

Outside security work, I send fixes to projects that still import modules removed from
the standard library in Python 3.12 and 3.13 (cgi, pipes, telnetlib, uu and a few more),
and from August to October I replaced retired Claude model ids in skills and plugins,
where a retired id returns an API error instead of falling back.

<!-- OZET:BASLA -->
**Open source record.** 30 published security advisories with reporter credit (2 with a CVE ID) and 53 fixes merged into other projects. Full list with links in [security-research](https://github.com/kasparovabi/security-research).
<!-- OZET:BITIR -->

### Selected work

| Repository | What it is |
|---|---|
| [security-research](https://github.com/kasparovabi/security-research) | Coordinated disclosures, published advisories and the fixes merged upstream |
| [semgrep-rules](https://github.com/kasparovabi/semgrep-rules) | Detection rules derived from these advisories, with tests and a guide per bug class |
| [claude-audit-20](https://github.com/kasparovabi/claude-audit-20) | Twenty failure classes as write-time coding rules, then a twenty-pass audit with a false-positive filter as the last pass |
| [drama-3-tr](https://github.com/kasparovabi/drama-3-tr) | Fish Audio Drama 3 in Turkish on one 16 GB GPU, with a distilled 32-expert speaker |
| [dsh-studio](https://github.com/kasparovabi/dsh-studio) | Unofficial native macOS client for dsh, the DeepSeek agent harness |
| [busted](https://github.com/kasparovabi/busted) | Mac desk guard that catches snoops |

### How I work with agents

Verify before reporting. Agents get the confidence wrong more often than the code.
Every claim in the work above has to survive a check that tries to refute it, and every
past false positive becomes a permanent test case so the same mistake cannot ship twice.

You can reach me at kasparovabi@gmail.com.
