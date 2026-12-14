# Proofed

[English](https://github.com/liangfeng-hu/proofed/blob/main/README.md) | [简体中文](https://github.com/liangfeng-hu/proofed/blob/main/README.zh-CN.md)

[![Proofed CI](https://github.com/liangfeng-hu/proofed/actions/workflows/ci.yml/badge.svg)](https://github.com/liangfeng-hu/proofed/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/liangfeng-hu/proofed?include_prereleases)](https://github.com/liangfeng-hu/proofed/releases) [![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/liangfeng-hu/proofed/blob/main/LICENSE)

### Ask the code—not the agent—whether the work is done.

Coding agents can claim “done” without evidence. Proofed refuses `PASSED` until the **current code** has the evidence your repository requires, then writes a portable completion receipt.

[![Real Proofed run: REJECT, PASSED, independent verification, then STALE_SUBJECT](https://raw.githubusercontent.com/liangfeng-hu/proofed/main/assets/proofed-red-green.gif)](https://github.com/liangfeng-hu/proofed/blob/main/assets/proofed-red-green.mp4)

## Add the completion-gate Skill

```bash
npx skills add liangfeng-hu/proofed --skill proofed-verify
```

The Skill works with existing coding agents; it does not replace them. Install or upgrade from PyPI, then check the version with `proofed --version`:

```bash
python -m pip install --upgrade --pre proofed-agent
```

## Watch false completion fail

```console
$ proofed init
$ proofed run .
$ proofed verify
REJECT: missing tests_passed
$ proofed verify --run-tests
PASSED: current code has all required evidence
$ proofed check-receipt RECEIPT --current .
VALID: completion receipt passed independent checks
```

Change one byte after verification and the old receipt is rejected as `STALE_SUBJECT`. [Run the complete demo](https://github.com/liangfeng-hu/proofed/tree/main/examples/false-completion) in about 30 seconds. The recording shows Alpha.3; Alpha.4 corrects the producer version in receipts.

## Why the receipt is different

- **Portable:** Python and JavaScript verifiers can read it without the Proofed kernel, its state database, or a machine-local secret.
- **Current-subject bound:** a code change makes an old receipt stale.
- **CI distrusts committed PASS files:** the Action re-runs configured checks against the current checkout.

## Use it in a repository

```bash
proofed init
proofed run . --intent "finish the current repository task"
proofed status
proofed verify --run-tests
```

`proofed init` opts in once. Review the detected `pytest`, `unittest` or `npm test` command in `.proofed.yml` before starting a run. Replace `RECEIPT` with the printed path.

Make the gate a PR check (Alpha.4; see the [producer version note](https://github.com/liangfeng-hu/proofed/blob/main/spec/srr-0.1.md#bundle)):

```yaml
- uses: liangfeng-hu/proofed@v0.1.0-alpha.4
```

## Go deeper

- [`spec/srr-0.1.md`](https://github.com/liangfeng-hu/proofed/blob/main/spec/srr-0.1.md) — receipt format, subject binding, and L0/L1/L2 trust model
- [`spec/invariants.md`](https://github.com/liangfeng-hu/proofed/blob/main/spec/invariants.md) — normative invariants and exact v0.1 coverage
- [`skills/proofed-verify/SKILL.md`](https://github.com/liangfeng-hu/proofed/blob/main/skills/proofed-verify/SKILL.md) — Agent Skill entry point
- [`CONTRIBUTING.md`](https://github.com/liangfeng-hu/proofed/blob/main/CONTRIBUTING.md) — add a collector, false-completion case, or independent implementation

**Alpha boundary:** Proofed v0.1-alpha enforces evidence-gated completion and stale-subject rejection. It does **not** claim production closure, universal exactly-once effects, an unbypassable host hook, or that passing tests proves correct software. CI is the stronger enforcement surface.
