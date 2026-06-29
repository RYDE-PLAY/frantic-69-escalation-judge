# Escalation Judge Delivery Report

## Package

- Package: `ryde-play/escalation-judge@0.1.0`
- Public URL: `https://runx.ai/x/ryde-play/escalation-judge@0.1.0`
- PR: `https://github.com/runxhq/runx/pull/168`
- Source commit: `23049441c054e77ab59ed1e3c3639ed51f811c90`
- Raw `X.yaml`: `https://raw.githubusercontent.com/RYDE-PLAY/runx/23049441c054e77ab59ed1e3c3639ed51f811c90/skills/escalation-judge/X.yaml`
- Raw `SKILL.md`: `https://raw.githubusercontent.com/RYDE-PLAY/runx/23049441c054e77ab59ed1e3c3639ed51f811c90/skills/escalation-judge/SKILL.md`

## What It Does

`escalation-judge` is a deterministic runx skill that decides whether a
triaged thread crosses declared escalation policy. It validates caller-owned
policy rules, reads the prior projection shape, emits an append-event shape for
`registry:runx/data-store@0.1.2`, and returns a typed escalation packet naming
the target rail.

The skill does not post, send, notify, or mutate a provider. If escalation is
warranted, it names `slack-notify` or `send-as` for a separate governed
downstream run.

## Verification

- `runx --version`: `runx-cli 0.6.14`
- Publisher: `ryde-play`
- Publish digest: `sha256:7d963234aa2b08990a63459a02874e628349ff1d3111979e92c73048a260eedb`
- Profile digest: `sha256:8db6bdf19cff5e83bca0e0d81496302852aa5b7c38b751acc85ce0f3f02878c6`
- Hosted registry read: success
- Clean install command: `runx add ryde-play/escalation-judge@0.1.0 --registry https://api.runx.ai`
- Hosted-installed harness: passed
- Harness cases:
  - `sealed-escalates-high-severity-and-appends-case`
  - `sealed-stops-no-threshold-no-change`
  - `refuses-missing-policy-rules`
- Dogfood command: `runx skill ryde-play/escalation-judge@0.1.0 --registry https://api.runx.ai`
- Dogfood result: sealed
- Receipt ref: `runx:receipt:sha256:5df1294ecad945c165efc2c80f0ec8d25e637cfb12d307b719732086165e7b1d`

## Dogfood Observation

The dogfood run matched policy `sev2_customer_impact`, returned
`decision.escalate: true`, selected lane `customer-risk-internal`, appended
case id `case_thread-gh-4821_0008` in the data-store append shape, and emitted
an escalation packet naming target rail `slack-notify`.

## Verify Note

`runx verify --receipt <dogfood receipt> --allow-local-development-signatures
--json` reports valid digest and valid content address for the dogfood receipt,
but marks the demo-signer signature invalid with `signature_malformed`. The
exact verdict is published as `verification.json` and `runx-verify.json`. The
registry package itself was published, read back from the hosted registry,
installed cleanly, and harness-tested from the installed copy.

## Artifacts

- `evidence.json`: full delivery evidence and observations.
- `verification.json`: compact verification result.
- `registry-read.json`: hosted registry read output.
- `registry-install.json`: hosted registry install output.
- `hosted-installed-harness.json`: harness output from the installed package.
- `registry-dogfood.json`: dogfood run output from the registry ref.
- `runx-add.json`: clean install output.
- `runx-verify.json`: runx verify verdict for the dogfood receipt.
