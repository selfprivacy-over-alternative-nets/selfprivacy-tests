# Requirements — the tests

Numbered across the three repos since the repo split of 2026-12-17 (req 230): a number is never used twice, and a new requirement takes the highest number in all three + 1. Here: 1–18, 30–51, 65–66, 77–92, 98–116, 159, 189, 191, 204, 219, 221, 223–224, 226–227. The others:
- selfprivacy-installer/requirements.md: 19–29, 70–73, 117–158, 160–164, 167, 190, 192–199, 201–203, 205–218, 220, 225, 228, 231–232
- dev-dashboard/requirements.md: 52–64, 67–69, 74–76, 93–97, 165–166, 168–188, 200, 222, 229–230
- dev-dashboard/flow_requirements.md: the setup diagram's (FR#)

A requirement is in the repo whose purpose it serves; the code of the engine every run goes through (the gates, a run's record) is the installer's dash, which the tests load as their engine.

## Commands & reproducibility
1. Every command (in docs and chat) must be written in full, with all arguments explicit.
2. All CLI arguments are required — no implicit defaults that silently change behaviour.
3. Commands must fail fast, stating exactly which argument to set, when one is missing.
4. The goal is that a random person on a random network/device can run the tests from the written commands alone.
5. The test commands are run manually by the human, not by an AI that can resolve intermediate issues.
6. An argument must be required only if silently defaulting it could make the run test the wrong thing or hit the wrong target unnoticed; values that are purely derived from a required argument (e.g. EXTRA from FLAKE) or are mere timeouts may keep defaults.

## Test matrix & scope
7. Provide integration tests covering the whole UI / Flutter app.
8. Every test has an accompanying recording, and the recording must correspond to what the test actually tests.
9. Determine which tests can run on a single deployment and which interfere (require a fresh deployment).
10. A test requires a fresh deployment when it changes settings/state that another test relies on relative to the clean/initial deployment.
11. Group tests by whether they can share one deployment vs. must be isolated.
12. Each test declares the repos it depends on; this scopes both its state identity and its clean-state gate.
13. Structure: test group (A) with a command to run the whole group; tests within a group (A.1) each with a command to run just that test.
14. Keep `N/A` for entries/combinations that are not available.

## Networks
15. Supported networks (the transport the app speaks, `--net`): Tor, Chutney (harness: private Tor test network), Https; roadmap: Yggdrasil, Hyphanet. Since the setup-diagram alignment (req 168) the matrix rows are **reach rows** — the diagram's Reach × Name views + the harness-only rows — each tied to one of these transports. The former Tor+https / Chutney+https placeholder rows (no test, no diagram view) are kept as **greyed-out**
    rows (req 184).
16. Per test, record which network SelfPrivacy uses.
17. Per network, record in which network setup the test was run.
18. Per network setup, record whether it was run Locally or on CI.

## Stamping & deployment identity
30. Tests must only ever run against the most recent / desired code state.
31. The system must be able to determine whether a deployed box corresponds to a given code state.
32. The target is stamped at deployment with the identity of what was deployed.
33. The stamp is based (hash-wise) on the list of repos, branches and commits used for the deployment.
34. Dirty deployments are not permitted; if dirty, that must be indicated with a hashsum of the dirtiness.
35. A test that uses the target retrieves the stamp from the device and links it to the code states it knows (locally or in committed history).
36. A test that uses the target verifies the stamp first and refuses to run if it is not the desired state.
37. This applies to every install method, including USB.
38. A manual/USB test is one uninterrupted chain: prompt to insert the USB and confirm "did you install it on the target?", then continue into the test.
39. When the box cannot be verified, distinguish "reachable but not stamped" from "unreachable".
40. Tests error if the flake.lock does not correspond to the selfprivacy-api checkout (rev differs or checkout dirty).
41. The dashboard shows an additional warning when the api checkout ≠ the deployed flake.lock pin (similar to the dirty warning).

## Dirty / clean state & integrity
42. At the start of a test, verify the code state is not dirty; if code changed, ask to commit the current state before running, so all tests run on the same code.
43. The clean-state gate checks all repos a test uses, not just one.
44. A submodule's working checkout must match the superproject's recorded pointer (no drift); otherwise refuse.
45. Test-result data must not be a factor in the clean-state check (so multiple tests can run back-to-back without each run dirtying/altering the code state).

## Results storage
46. Commit all test-result data except videos.
47. Videos are local-only artifacts; never committed.
48. Store results in a separate repo (testresults) so recording results never dirties or changes the code commit.
   *Changed since (2026-12-17):* req 226 — testresults is public: `./dash publish` pushes only `results.jsonl` and `logs/`, with
   the stand-ins put in and scanned first; screenshots and the CLI's media stay on this computer; its history was rewritten.
49. Results are keyed by the code state, so recording a result does not change that state.
50. Easily see which commands were already run and what their output was, per commit/state.
51. Be able to correct what is recorded for which test.

## CI vs local
65. Record, per run, whether it was executed Locally or on CI.
66. In CI, the recorded repo/branch/commit is whatever CI checked out (the committed refs from the git server).

## Integrity — a result must reflect the committed code (no silent green)
77. A pass must mean the committed code of the recorded state actually ran; any divergence between what runs and the intended code must be detected — refuse or fail, never a silent pass.
78. Pins recorded for a run, and the pin gate, are read from the flake.lock that actually governs that run's build: a self-contained test uses its OWN flake.lock, not the backend's.
79. The pin gate checks every input the governing lock pins (e.g. selfprivacy-api AND manager), not only the api.
80. A nix build that reused an existing output (nothing built; no VM ran) is flagged (from_cache), not shown as a fresh run.
81. An output fetched from a binary cache (substituted — built elsewhere, not run here) is flagged.
82. A self-contained test's nixpkgs matches the deployed backend's nixpkgs (test ↔ production parity).
83. L3 drives the app with a pinned toolchain (the app flake's flutter) and resolves deps with the lockfile enforced; a toolchain/dep mismatch fails loud instead of silently regenerating the lockfile.
84. The box-identity check measures the box's actual running system (/run/current-system vs a baseline recorded at install), not only the install-time stamp.
85. A run forced past a gate (--allow-dirty) is recorded and shown as forced — never indistinguishable from a clean pass.
86. Manually-reported (click-through/video) results are marked manual/self-attested, distinct from automated runs.
87. A transient/flaky retry attempt is retained (marked flaky), not deleted, so intermittent failures are not hidden.
88. A checkout behind its tracked upstream blocks the run (after refreshing the remote ref); bypass only with --allow-dirty (then recorded as forced).
89. A live target address (e.g. the backend .onion) is read live from the backend, not from stale local state.

## Integrity — to implement (Track 2)
90. L3 real-data assertions run against a known-clean backend baseline: mutable state (userdata, enabled services, users, DB) is snapshot/restored (or reset) per flow so a result reflects the code, not leftover state; what the reset cannot cover is logged.
91. The clean-state check also catches build-affecting inputs invisible to `git status`: gitignored files (e.g. users.nix, .env) and a non-hermetic nix config (sandbox disabled / --impure).
92. The recorded state identity is the exact build closure (derivation path/hash), not only the three input pins.

## Integrity — L3 backend targeting (Track 2, item 1a)
98. L3 desktop flows run against the backend named by the test args (`--on <setup>`): `vm` → the local VirtualBox VM; `cable-0a/0b/0d/0c` / `wifi-0a/0d` / `usb-0a/0d/0c` → a deployed physical box reached over the LAN. The backend is never hardcoded to the VM.
99. Running an L3 flow against a box requires `--ip`, `--key`, and `--token`; the box's API token is per-box and secret, so it is never defaulted (reproducibility reqs 1–6). Missing args fail fast, naming what to set.
    *Changed since (2026-12-17, verify item 55 — the user: "Fix that" on round0 R1's token in the shell's history):* `--token` is no
    longer written on an L3 line. Left out, dash reads the server's API token from `--keepass <FILE.kdbx>` (the newest entry
    *SelfPrivacy API token (install of …)*, req 220) or asks it hidden (`box_api_token`); the server's own copy, read over SSH with
    `--key`, only checks the answer (as req 217 checks the token typed back) — it never stands in for it (req 2: no value the
    command does not show). `--token` still works, for automation without a terminal. The matrix's lines (`setup_map.box_args`), the
    step commands, test_matrix.md and the catalog's `run` texts carry no token.
100. For a box the dialed address is read LIVE from the box (req 89), never from stale local state: the onion from `/var/lib/tor/hidden_service/hostname`, the https host as `api.<domain>` where `domain` comes from the box's `/etc/nixos/userdata.json`.
101. `chutney` is a laptop-local private Tor network, valid for `vm` only; a box is reached over `tor` (real onion) or `https` (public domain, system-trust LE cert — no tunnel/mkcert CA). An unsupported network×setup combination is rejected fast.
102. An L3 run records the real setup as its `method` so the result lands in the correct matrix column; for a box, the deployment provenance the box-identity gate computed (stamp, measured running-system, box repos+pins) is recorded on the run.
103. The clean-state, pin, and behind-upstream gates apply to every gated run — a test (identified by its `level`) as well as an install — not only installs. The L3 inner recorder does not re-gate a run whose outer run_entry already gated it.

## Integrity — clean per-L3 backend-state baseline (Track 2, item 1b, req 90)
104. Around each L3 flow the backend's mutable SP state (`/etc/nixos/userdata.json`: enabled services = `modules.*.enable`, users, dns/server/provider config) is snapshotted before the flow and restored after, so a real-data assertion reflects the code, not leftover state. Target-aware (the VM or the box the run used).
105. The pre-flow state is compared to a captured known-clean golden baseline (keyed by the deployed backend's state identity + setup); drift is recorded (`l3_baseline_match`/`l3_baseline_drift`) and surfaced, not silently absorbed into the result.
106. The golden baseline is blessed right after a fresh install — explicitly via `dash l3-baseline capture --on <setup> …`, or auto-captured from the first flow's pre-state with a loud note that it assumes a fresh install. It stores only a state hash + the module/user summary — never secrets.
107. Restore is hybrid: service-enable changes are reverted via the `enable/disableService` mutation (which triggers the real rebuild), and any remaining `userdata.json` fields are file-restored; the restore reads the backend's `.onion` live.
108. What snapshot/restore cannot cover is listed on the run (`l3_state_uncovered`) and logged — service DB/app content, a created user's home dir + password hash until the next rebuild, backups already pushed to a provider, DNS records created at a provider, and a disabled service's torn-down unit when no Tor mutation channel was available. No silent caps.
109. Per-deploy local state (keepass secret DBs, L3 golden baselines) is git-ignored; the raw `userdata.json` is used only in-memory for restore and is never recorded or persisted.

## Integrity — hidden build inputs (Track 2, item 2, req 91)
110. The clean-state check also catches build-affecting files that `git status` cannot see: a catalog `guard_paths` file (e.g. users.nix, .env, .envrc, flake.local.nix, local.nix, secrets.nix) that is gitignored AND present in a repo under test is recorded (`guard_files`, with a content sha) and warned. A tracked guard file is already in the committed state, and an untracked one already trips the dirty gate — so only the gitignored+present (truly invisible) case is surfaced.
111. A self-contained nixosTest VM build must be hermetic: if the host nix `sandbox` is not `true`, or the build command passes `--impure`, the run is refused (recorded `hermetic`/`hermetic_problems`, with `nix_sandbox`/`impure`). Bypass only with `--allow-dirty` (then recorded as forced). This catches host state leaking into a build that is supposed to reflect only the committed code.

## Integrity — full build-closure identity (Track 2, item 3, req 92)
112. The recorded state identity is the exact build closure, not only the three input pins (api/nixpkgs/manager). A self-contained test (L1/L2) records its derivation path (`drv`/`closure`, via `nix eval <attr>.drvPath` — which captures every transitive input); a box run records the box's running-system store path (`closure`). A short hash of the closure is folded into `state_id` so two builds that differ only in a transitive input cannot collide on one identity.
113. The matrix surfaces the closure per run (in the run-history drawer) and flags closure divergence: more than one distinct build closure across runs on the same code-state key means a transitive input changed (same commits, different actual build). The sidebar grouping stays by repo-commits so a code state still shows all its tests together.

## Harness UX — fail fast before I/O
114. Args-only preconditions are rejected before any git fetch / lock read / SSH: a no-op entry (@todo/@manual) or an L3 run whose args can't work (no --on; a box setup missing --ip/--key/--token; chutney on a box; an android client not yet supported) fails in milliseconds, instead of paying per-entry base-building (notably `repos_behind_upstream(fetch=True)`'s `git fetch`). The authoritative box checks (reachability, live onion/domain, stamp identity) still run for valid args.

## Reproducibility — retargeting the rig to new hardware
115. Pointing the netboot + deploy rig at a different target device is a single scripted, explicit-args operation — not a hand-edit and not an AI task. `dev-dashboard/tools/retarget_device.sh` discovers the new target's NIC MAC and disks from the running netboot installer over SSH, then rewrites the two hardware-specific files (the `dnsmasq.conf` MAC→pinned-IP reservation and the `disko.nix` disk layout, by stable by-id), with backups, a confirm before wiping, and single- or dual-disk support.

## Integrity — install-method must match the claimed column
116. The deployment stamp records the install method, and a test that runs against a box verifies it: a result only lands in an install-method column (usb vs lan/netboot vs vm) if the box was actually installed that way — matched by family, since the fine `a/b/c/d` variants share one install. Otherwise the run is refused (bypass `--allow-dirty`, recorded as a method mismatch), so e.g. a `usb-*` cell can't go green against a lan-installed box.

## ⛔ CARDINAL TESTING RULE — ONLY FULL, FROM-SCRATCH, NEW-USER RUNS COUNT
159. **A VALID TEST IS A COMPLETE RUN OF THE WHOLE FLOW FROM SCRATCH, AS A BRAND-NEW USER — NEVER A
   RESUMED, "FINISHED", OR HAND-PATCHED BOX.** The entire point is to prove a non-technical new user can
   complete `find-target → install → finish → public-access` end-to-end with ZERO hand-fixing (req 149).
   Therefore: ONCE A RUN HAS BEEN MUDDLED WITH — a mid-flow patch, a developer/AI intervention, a half-done
   state, or a bug worked around by hand — THAT RUN IS DEAD AND PROVES NOTHING. Do NOT offer to "just finish
   the box", resume the apply, or continue from the broken intermediate state; a box reached by any path
   other than the one-shot new-user flow is NOT evidence the flow works. AFTER ANY FIX TO A SCRIPT, THE ONLY
   VALID NEXT STEP IS TO RE-RUN THE ENTIRE FLOW FROM THE VERY BEGINNING (A FRESH REINSTALL). (Reinforces
   reqs 5, 10, 42, 149 — tests run on a clean state, from the written commands alone.)

## Test matrix layout — one view at a time, like the diagram (2026-11-04)
189. **An onion L3 flow runs only when its transport is really up; a transport outage is refused, not recorded as an
   app failure.** Host Tor counts as up only when it CARRIES traffic through SOCKS 9050 (`_tor_socks_works`: a fetch through
   the proxy, two independent targets), not when the port merely listens. On 2026-11-04 the network blocked Tor: the
   dash-started tor sat at bootstrap 5% for 12 h with 9050 open, the app's `main()` blocked in
   `ApiConnectionRepository.init()` before `runApp` (the recording shows only "Test starting…"), and all 7 Tor flows were
   recorded as false "could not connect" fails. Now `_ensure_tor` waits for traffic (≤150 s) and, before an onion flow,
   `run_l3_flutter` requires the backend's .onion to answer over SOCKS; otherwise it refuses with the cause — host Tor not
   running / listening but not bootstrapped (the network blocks Tor) / hidden-service descriptor not published / the
   chutney backend not up — and, like the mkcert-CA and pub-get refusals, injects and records nothing. The test
   assertions are unchanged. Test without a VM: `python3 tools/test_l3_transport_gate.py ./dash`.

191. **The setup diagram's VPN toggle is a matrix axis — four levels — and `dash` checks a run's level against what it can see.**
   (User: *I want to add an option for "use vpn" … show the options No / Yes (IPv6 & port forwarding) / Yes (IPv6 only) / Yes (port forwarding
   only)* — the diagram side is `flow_requirements.md` FR153.) A level says what a VPN gives the setup: `off` nothing; `v6` IPv6 where it is
   missing — the visitor's device through a VPN with an IPv6 exit (in a run: Mullvad on the test computer) and/or the box through a tunnel
   that lets IPv6 in; `pf` the box has a tunnel to a VPN that gives it a public IPv4 of its own with inbound 443; `v6pf` both from one tunnel.
   **Catalog:** `setup_map.vpns` (the four, labelled as the diagram's toggle) mirrors the toggle; `reaches[].vpns` and `methods[].vpns` mirror
   its two `optionsWhen` lists (a view has the choice where both list it: Direct IPv6 all four, Port-forward `off|pf|v6pf`, the cable / wifi /
   USB installs); `vpn_arg` = `--vpn`. The alignment check (`./dash setups --check`, the gate of every run, the page banner) compares the
   values, labels, the default (= the catalog's first entry) and both lists.
   **`--vpn off|v6|pf|v6pf`** on `run` / `wrap` / `report` is taken only for such a view and refused elsewhere with the reason (another reach,
   `v6` on the port-forward route, the VM, a test without a visitor, a make-reachable step). For a `run` it may be left out: dash then derives
   what it can see — `v6` when the Mullvad app on this computer is connected, else `off` — prints it and writes the flag into the recorded
   command (`cmd_full`), so the record stays the whole truth (req 190); a WireGuard tunnel up on the box could be any of three levels, so then
   the flag is required. Given, it is **checked before the app runs**: `off` while the Mullvad app here is connected, or while the box has a
   tunnel up, is refused; `v6` needs a VPN in play (Mullvad connected here, or the box's tunnel) and Mullvad's exit to be Mullvad's; `pf` /
   `v6pf` need a WireGuard interface up on the box (`ip -o link show type wireguard`, over SSH; unreadable = refused). On Direct IPv6, `off`
   and `v6` also need an IPv6 way out of this computer (a connection attempt to `api.<domain>:443` over IPv6): none — *Network is unreachable*
   — means this computer is the diagram's friend on the IPv4-only phone and the run is refused with the way out, in full (`mullvad tunnel set
   ipv6 on && mullvad connect`, then the same command, filed under `--vpn v6`; or a network with IPv6); `pf` / `v6pf` need none — the app
   dials the VPN's IPv4. The route check (req 181) knows the level: with `pf` / `v6pf` the A record is the VPN's public address, not what the
   box sees as its own, so it must be public (and on Direct IPv6 present at all). A refusal injects and records nothing, like the Tor outage of
   req 189: it is the visitor's or the box's network, not an app or route failure; a way out that exists while the box does not answer is the
   route's own trouble — the app runs and its result is recorded with the evidence. A `wrap` (no app run to check against) records the level
   as given, refusing only `off` while Mullvad is connected; a manual `report` must say the level (dash did not drive the app).
   **Recorded:** `vpn`, `vpn_evidence` (the Mullvad app's state here, whether the exit it sees is Mullvad's and has IPv6, the server's public
   name, the box's tunnel, the IPv6 attempt's outcome, and whether the level was derived) and `diagram_view` ending in `;vpn=…`. NEVER an
   address: the Mullvad app prints this computer's public IP and place, and they stay out of every record (results are published).
   **The matrix page:** a *vpn* group in the toolbar with the levels the reach offers (*— n/a* elsewhere), `vpn` in the URL after `scenario`,
   carried by ◧ and ▦ both ways. An app-flow cell that has the choice ends its command in `--vpn <level>` and shows that level's runs only — a
   run that recorded none went without a VPN; the VM's cells, the install row and the make-reachable row are the same for every level (no dash
   step sets a tunnel up yet). A run's detail says its level and the evidence.
   Tests without a box, a VPN account or IPv6: `python3 tools/test_vpn_gate.py ./dash` (101 checks: the alignment, where `--vpn` is taken,
   the Mullvad app's answers, every errno of the IPv6 attempt, the box's tunnel, every decision of the level check, the route check per
   level, no address in the evidence, the refusal before the app runs, the level on the record, a wrapped command, `report`) and `python3
   checks/ui_vpn.py` (the matrix page). The test's last part prints what the computer it runs on really answers (and asserts nothing about
   its network): on an IPv4-only network with the Mullvad app disconnected that is *disconnected* and *no-route* — a Direct IPv6 run from
   there is refused with the instruction to connect.
   NOT verified: a real L3 run at any level (the cardinal rule; `v6` needs a box on a network with IPv6 — or a box with a ROUTE64 tunnel — and
   the LAN-cable / wifi / VM backend's web server listens on IPv4 only — a stick-installed server, upstream's layout, listens on IPv6 too:
   nginx's default `0.0.0.0` + `[::0]`, checked 2026-12-17 by `nix eval` of `sp-server-example` —, `docs/diagrams/network_explanations.md`
   § ipv6-duckdns; `pf` / `v6pf` need a box with a
   provider's WireGuard tunnel, which no dash step sets up yet), and the Mullvad app's JSON while CONNECTED (its shape was read only while
   disconnected; the connected answer is searched for the same fields wherever they sit, and an app without `--json` is read by the first
   word of `mullvad status`).
   *Changed since:* in the editor the diagram's VPN toggle is a dropdown of PROVIDERS under the four levels (FR156: `vpn=pf-ovpn`,
   `vpn=v6-route64`, …); the matrix and dash stay per level — ◧ maps a provider to its level, the alignment check compares the catalog's
   `vpns` with the toggle's `groups` (`./dash setups --check`, `app.js`), and `--vpn` takes the levels only (a provider is what you bought,
   the level is what the run checks).

204. **Upstream's whole API test suite is an L1 entry: `./dash run L1.api-suite` runs what SelfPrivacy's own CI runs on the API.**
   - **Asked 2026-12-10**, after "Why is that not included in our setup?" about upstream's test suite: "Oke, add the full suite as
     an L1 entry in dash." Until then L1 was only our own file, `tests/test_onion_routing.py` (`L1.onion-routing`), and the API
     fork had no CI: nothing ran upstream's 1000+ tests or its other checks on our code. The first run of those checks found
     two things at once: upstream's black check failed on the fork's own `utils/huey.py` (fixed, API `c22126cb`), and one
     upstream test failed every time on this machine (`test_uvicorn_ws_works_in_prod`: a fixed 2 s wait for a server that
     needs 2.24 s to start in the test VM here — fixed in the fork, test-only, API `66293b16`).
   - **Built.** `catalog.json` `L1.api-suite` (level L1, repo `../selfprivacy-api`), the steps of upstream's
     `.forgejo/workflows/ci.yml` that check the Python API, in one command: `nix build` of `checks.x86_64-linux.default` (every
     Python test with coverage, in a throwaway NixOS VM with Redis and two test disks), `fmt-check` (black), `i18n-integrity`
     (the translation files), `pam-email-selfprivacy-vm-integration` (the PAM e-mail module in a VM), then Bandit
     (`nix develop .#ci-bandit`). Its first `#` attribute is the suite itself, so the recorded identity (req 112) is the
     suite's derivation. Left out: upstream's Rust coverage and Clippy report for its PAM module (a report for their Sonar,
     not a pass/fail check of ours). The L1 level's description says minutes for the suite; README and test_matrix list it.
   - **Verified 2026-12-10** on the merged API (`66293b16`, nixos-26.05): the command passed in 617 s (1015 Python tests, black,
     i18n, PAM VM, Bandit) — `budget_s` 1200. Before the two fixes: black failed, and 1014 passed / 1 failed.
   - Nix keeps a passed check: the same commit run again finishes at once (the same code gives the same result). It needs
     KVM (VirtualBox must be stopped meanwhile, as for every L1/L2 entry). `./dash here` keeps running only `L1.onion-routing`
     (seconds); the suite is run by name.

219. **The recordings: the install line and the server's screen, and the app, filmed by one command — and made again whenever the code changes.**
   - **Asked 2026-12-12:** *"ensure the 2 gifs (of host and server) of the CLI are recorded automatically for the various options in the
     website, e.g. tailscale, or cloudflare or tor only etc. (For users and for the devs on what I actually built and how it all works
     together)"*, *"show how the Flutter app is used (for the devs that need to see what changed)"*, *"If the code is changed, I want the videos
     … to be automatically re-recordable so that the changes are always inspectable by just watching the videos … I will just run a manual
     command to regen them all for the current commit"*, and: *"I don't want you to hallucinate or fake data, just use the CLI and flutter app
     output as is, except for which data is used, don't use my private data for it, use dummy data. Set up virtual stuff/networks etc. if
     you have to."* Where they show: flow_requirements.md FR170.
   - **One command:** `./dash record all` (`tools/record.py`; `list` — what there is and which are made, `status` — which are older than
     GitHub's `main`, `index`, `<id> …`, `--keep-vm`). The list is `docs/recordings/scenarios.json`. Each recording is of the code **as it is
     on GitHub now**: dev-dashboard, the backend repo and the API are cloned side by side into `~/.cache/sp-rec/ws` at `origin/main`
     (the install line itself insists on that: its step 2) — a change is in the videos once it is pushed. The app is cloned beside
     them, never into the backend clone's submodule folder, and every clone is put back as a fresh one before each recording, its
     submodule folders emptied (the second `./dash record all` ended at step 2 — *Manager ✗ 1 file changed* — while the app's
     checkout, with its packages and build, still sat inside the backend clone).
   - **An install line's recording** (`kind: install`): the line is typed, letter by letter, into a real bash in a pty
     (`tools/rec_term.py` — an asciicast v2 file; a command's end and exit status come from a mark in the prompt that never reaches the
     file), with the answers a person gives (the KeePass database's folder, tag and password — the password made for this recording,
     typed where nothing echoes, in no file of the recording —, `ERASE`, *n* to the guided finish, which sets a real domain's DNS records)
     and one thing done by hand, listed as that: the stick taken out of the server when the installer says so. The **server** is a
     VirtualBox VM (`tools/rec_vm.sh`, the VM of `tools/test_usb_vm.sh`), switched on by the chain's own hook once the stick's image is
     written (`SP_STICK_FILE`, `SP_STICK_READY`); its screen is filmed by VirtualBox's screenshot about twice a second from the moment it is
     switched on (VirtualBox's own recording is black once Linux has the screen — seen, and kept out). No product code is changed for a
     recording, and no line on either screen is the recorder's.
   - **The app's recording** (`kind: app`, on the server the recording before it installed, which stays on for it): the app the backend
     repo pins, cloned from GitHub, built as `./dash app` builds it for one server (`HTTPS_DOMAIN`, `API_TOKEN` — the token read from the
     server over SSH with the install's key, handed to Flutter in a file only this user reads, removed afterwards), on an Xvfb screen of
     its own that ffmpeg films, used by the project's integration tests (`flutter/<flow>_flow_test.dart`: connect, login, services,
     nextcloud, menus). The video is each flow from the moment the app's window is on the screen until it closes; the minutes
     between two flows (the next one being built) are left out, and the page says so. The app keeps its data in a folder of the
     recording's (`XDG_DATA_HOME`), never this user's own app's. A flow goes on the moment its check holds — too fast to watch: while
     it is filmed (`SHOT_HOLD_MS=1500`, read by every flow's `shot`; not set in dash's L3 runs) it waits that long on each screen it
     has a check for. What the first recordings showed (2026-12-12): **connect** waited for *General information*, which a server with
     its monitoring on (req 218) has below five usage charts, in a list that builds no widget for what is far below the window — the
     flow now turns the mouse wheel to it (it failed after 90 s before; the app itself was connected); **users** waits for the
     account `admin` the test VM is seeded with — a server just installed says *Nobody here*, so that flow is not part of this
     recording (the menus flow shows the page).
   - **Made up, and only this:** the domain `example.org`; the USB stick (a file; the recorded terminal's `lsblk -J` shows a *Generic
     Flash Disk* at `/dev/sda` — every other question to lsblk gets the real answer); the home folder the line runs in
     (`~/.cache/sp-rec/home`, new for every recording: its KeePass database, its SSH key, its installer image); the server (a VM with one
     fixed MAC and, from VirtualBox's own DHCP server for as long as the VM exists, one fixed address on the host-only network); and, for
     the app only, a forwarder on 127.0.0.1 (`tools/rec_forward.py`, `https_proxy` in front of the app's command) that takes a
     connection asked for `example.org` or a name under it to the virtual server, the bytes as they are — nothing on this computer
     changes, no root, and no user namespace (Ubuntu's AppArmor refuses one outside VS Code: the first app recording ended there,
     "write failed /proc/self/uid_map"). Never the real install, a real domain or a real account: a route that needs a company's account
     (Cloudflare, Tailscale) has no recording until it can run against something made up, and says so in the list.
   - **Nothing re-timed:** the terminal's video has every pause as long as it was (`agg --idle-time-limit` far above any wait; the
     renderer refuses a video whose length is not the recording's), the server's shows each picture from its moment to the next one's.
     Only the small previews in the diagram are sped up, and say by how much. The player's speed is the browser's.
   - **What is kept** (`tools/rec_render.py`): `media/recordings/<id>/` — `host.mp4`, `server.mp4` / `app.mp4` (H.264, a keyframe every
     2 s), their `.preview.gif` and `.poster.png`, `host.cast` (the terminal as text), `recording.json` (the command, the commits, when,
     how the line ended, what was typed and when each heading came, what is made up) — and `media/recordings/index.json` for the site.
     **Never in git** (`media/` is ignored; the user: *I don't care if you can push the videos to github or not. I want them at least
     locally*): on GitHub Pages and in a fresh clone the list says how to make them. A terminal's recording is text, so `record.py` looks
     through `host.cast` with `scan_sensitive.py` and the private map and writes what it found into `recording.json`.
   - **A recording that cannot be honest here is left out, not faked and not failed:** `needs: ["tor"]` (the default install line checks
     the server's onion address through Tor on this computer) is made only where a page comes back through 127.0.0.1:9050; elsewhere
     `./dash record all` says *left out*, why, and the command to make it later.
   - **Memory** (an out-of-memory kill takes VS Code with it): the VM runs in a systemd scope of its own (its 4 GB + 3 GB, no swap),
     the recorded terminal in one of 4 GB, the app's build in one of 8 GB; one VM at a time — refused while another VirtualBox VM or a
     KVM guest runs. (2026-12-12: a second VM started inside the terminal's 4 GB scope got that scope killed, VirtualBox's service with
     it. The VM has had its own scope since.) Run it as a unit: `systemd-run --user --unit sp-rec --working-directory="$PWD" ./dash
     record all`.
   - **Checks:** `python3 tools/test_recordings.py` (no VM, no app, no internet): the terminal recorder (typed, hidden — nowhere in the
     file —, a heading, by hand, exit statuses, a waiting question readable at once, asked too often → stops), `frames` (pictures of two
     sizes, each at its own time), `parts`, `term`, an app's dark window is not the empty screen, the made-up stick, the index, which
     server stays on, Tor not there → left out, the scenarios against the setup diagram's toggles and nodes, `rec_vm.sh`'s refusals,
     the forwarder (the name and names under it → the address given, others as asked, bytes unread, only CONNECT, its log holds no
     address); `python3 tools/test_range_http.py`;
     `checks/ui_recordings.py` (FR170).
   - **Changed since (2026-12-16)** (the user: *I think the CLI gifs are not complete for all options, tailscale, portforward ipv6 onion,
     tailscale+tor, cloudlfare+tor, and that the ui gifs for the selfprivacy app are not all generated for those options. Can you
     ensure they are?*): the list has nine recordings — the plain line with and without Tor (`usb-https` / `usb-tor`, the
     install line of the Direct IPv6 and Port-forward routes, whose names are set by hand; the Tailscale and Cloudflare-with-your-own-domain
     views play `usb-https` as a stand-in: their lines need an account at that company), Tor the only way in (`usb-onion`, `--reach onion`),
     Cloudflare's free quick tunnel with and without Tor (`usb-trycf-https` / `usb-trycf-tor`, `--reach cloudflare --name trycf`: no
     account, no domain — the server gets a random public name from Cloudflare), and the app on each kind of server (`app-https`, `app-tor`,
     `app-trycf`, `app-onion`). An app recording is built for the address the install line named at its end (`record.py app_address`:
     the quick tunnel's name at the name itself, `--apex`; the onion address, through Tor — no forwarder for those: only the made-up
     example.org needs one). A line that names the server with the placeholder (`--domain selfprivacy.box`) names its KeePass database
     after it. What needs Tor on this computer (`needs: ["tor"]`: the onion, every Tor-on line and the app on such a server) is left out
     where Tor does not get into the Tor network. Not recordable at all under this requirement: the Tailscale route and Cloudflare with
     a bought domain — both need your account and show its names (the tailnet, the domain).
     **Made on this computer by 2026-12-16:** `usb-https` and `usb-trycf-https` (both again after FR196) and `app-https` (2026-12-12, on an
     earlier server). **Not made:** the five that need Tor (Tor does not get into the Tor network here) and `app-trycf` (twice the quick
     tunnel's name stopped resolving before the app's flows ran; `record.py` does not wait for the name). `./dash record all --wait-tor
     <hours>` looks every 10 minutes whether Tor here gets in (`record.py tor_here`) and makes the five Tor recordings the moment it does;
     without the flag they are left out as before.
   - **Changed since (2026-12-16, flow_requirements.md FR196):** the recording's VM has a VBoxSVGA screen of 880 × 560 (110 × 35
     characters: the install line's columns), not VMSVGA's 1280 × 800, so the server's letters are as big as the install line's;
     `rec_vm.sh` keeps NetworkManager off the host-only network while it records (`guard_net`).
   - **Not built** (asked 2026-12-12 as optional): *C* — *how one can make an account for a Nextcloud user, and then another account for
     a phone so you can share an open source movie* (*would be nice but is not required for now*); *D* — *how the flutter app is built
     and launched and android app is built and installed* (*Optionally*) — the app's video leaves the build minutes out.
   - **Changed since (2026-12-17, req 227):** the app's recordings show what our fork changed in the app — the `tor` flow, after
     `connect`: the globe top right and its sheet, Tor chosen and back, Server ▸ Settings ▸ *Onion service (Tor)* —; on a server with a
     name and Tor the app is built for the name, not the onion address the line ends with; `app-trycf-tor` added (ten recordings);
     the quick tunnel's name is asked at its own nameservers and given to the app through the forwarder.

221. **Every run leaves a recording of its own screen — the matrix shows it with the run.** (Asked 2026-12-16, on
   `index.html#method=usb;net=0d;reach=ipv6;name=buy;scenario=first;vpn=off`: *"ensure all tests that can be ran locally are ran and
   filled with the appropriate (CLI) gifs"*.)
   - **What is recorded:** everything dash writes to the screen while a run goes — its own lines, the relayed ones, the progress bars, the
     result line — with the moment each piece came, as an asciicast v2 file (`TermCast` in dash: stands in for `sys.stdout` for the run's
     time, writes through; the same file format as a terminal recording of `tools/rec_term.py`). The first line is the dash command as
     recorded with the run (`cmd_full`, redacted); the relayed lines are the redacted ones the screen got. Nothing is added, left out or
     re-timed. A run inside a run (an install line's route, req 192) gets a file of its own, as it gets a record of its own.
   - **Drawn:** at the run's end `tools/rec_render.py term` makes the video at the run's own speed, a small preview GIF sped up to about
     30 s, and a poster — in a memory-capped scope, ten minutes at most; when that fails the cast is still filed and `cli_note` says why.
   - **Filed** with the run (`artifacts`): `cli_cast`, `cli_gif`, `cli_mp4`, `cli_poster`, `cli_seconds`, `cli_speedup` — under
     `testresults/media/<run id>.cli.cast` and `<run id>.cli/`, local only (never on Pages). The record is written once the result line
     is on the screen, so the recording ends with it.
   - **Shown:** a run chip with a recording carries ⌨; the pointer over it shows the moving preview (`#clipop`), the cell's details show
     the preview, ▶ the video and the recording as text. On Pages the mark says *run locally to view*.
   - **Off:** `SP_CLI_CAST=0`. **Check:** `tools/test_short_end.py` and `tools/test_app_at_end.py` go through `run_entry` as before (a
     record carries the recording's files); the recorder's own parts are tested by `tools/test_recordings.py` (`rec_render.py term`).
   - **Run on 2026-12-16** for that view, each with its ⌨: L1.onion-routing (pass), L1.api-suite (fail: *i18n files are stale* — the
     API's fix, its catalogues re-extracted, is merged since: API `tor-support` 6795d47), L2.server (pass), L2.backend over Tor and
     over https (pass — run with tor-tests' re-pin, merged since: tor-tests 99ea5f7). Not run here: `reach.ipv6-buy` and the L3 rows over IPv6 / port
     forwarding (they need a public IPv6 address or a forwarded port). The `./dash record` recordings (req 219) show in the matrix
     since req 222.

223. **Every `./dash run` caps the memory of the test it runs (req 223, 2026-12-16).** The test's command runs in a systemd
     scope of its own (`capped` in dash: `systemd-run --user --scope -p MemoryMax=$SP_RUN_MEMMAX -p MemorySwapMax=0 sh -c …`, default
     **4G**), so a build or a VM that runs away is killed by the kernel inside that scope and never takes the desktop — VS Code and every
     chat in it — down with it (it happened twice on 2026-12-10 at 26 GB). `SP_RUN_MEMMAX=6G` widens it, `0` turns it off; without
     systemd-run the command runs as before. The run's log says the cap on its header line. Nested scopes are fine: a run started under
     `systemd-run --scope` of its own keeps both limits. **Check:** `python3 tools/test_short_end.py ./dash` goes through `run_entry` as
     before; `d.capped("…")` run as a command shows its scope's `memory.max`.

224. **`./dash here` runs every row this computer can run on its own, and never stops a VM that is not its own (2026-12-16).**
     Its KVM part is now all four local rows — `L1.onion-routing`, `L1.api-suite`, `L2.backend` (tor, https), `L2.server` — one after the
     other (`--fast` keeps only the first); each is a `run_entry`, so each leaves its record, its log and its screen recording (req 221)
     in the matrix. Before them it looks at VirtualBox: a running VM that is not the harness's own (`_other_vbox_vms`: a recording's
     `sp-rec-*`, one you started) stops the command with its name — KVM and VirtualBox cannot share VT-x, and a guest started beside the
     other dies ("KVM: entry failed, hardware error") — where it used to power the harness's VM off hard; only that VM is still powered
     off. **Check:** `./dash here --help`; `_other_vbox_vms()` against `VBoxManage list runningvms`.

226. **testresults is public: what it publishes holds no real value, and its history holds none.** (Asked 2026-12-17, verify item
     55: *"testresults has not been published since 2026-10-10. Fix that."*, with the answer *Rewrite + safe publish*; it continues
     req 200's *"Remove all that data from public record."*, which had left this repo out.)
   - **The history** (`selfprivacy-over-alternative-nets/testresults`, one branch, no forks, no pull requests, no Actions runs) was
     rewritten on 2026-12-17 with req 200's stand-ins, plus any `.onion` address → `redacted-onion-address` and a printed password →
     `REDACTED-password`; the app's 400 screenshots of 2026-08/09 (`media/*.png`) were taken out of every commit — a picture cannot be
     looked through. `0f6bef9` → `f1f7ad3`, force-pushed; every file version and message of the new history scanned: nothing but the
     stand-ins. The rules, the old mirror and a bundle of the local checkout before: `~/selfprivacy-private/history-rewrite-2026-12-17-testresults/`
     and `…/history-backup-2026-12-17-testresults/`. GitHub keeps the old commits reachable by their IDs until GitHub Support purges
     them (the repo owner asks).
   - **`./dash publish`** pushes only `results.jsonl` and `logs/` (`PUBLISH_PATHS`). It first rewrites each waiting file IN PLACE
     (`publish_redact`: what is in testresults is what is public) — every value of the private deny list → req 200's stand-in for its
     placeholder (`PUBLISH_STANDINS`, `publish_standin`; VirtualBox's two addresses kept, as req 200 kept them), any `.onion` address
     (also a bare 56-letter one), a printed password (also a JSON `"password": …`), a `*_TOKEN=` value and a 64-hex secret → a
     stand-in — then scans them with `scan_sensitive.py`'s own patterns and the deny list (`publish_findings`; a test's verdict
     `✓ Pass: …` / `PASS: …` and the stand-ins are not findings). Anything found (the file named, the value masked), a `dash run`,
     `record`, `here`, `rerecord` or `wrap` still going whose dash has this testresults beside it (`other_dash_runs`; a worktree's
     dash writes into its own `data/`), no scanner or deny list on this computer, or no testresults repo
     = nothing committed, exit 1. The fallback that committed `data/`, `logs/` and `catalog.json` into dev-dashboard is gone.
     `dash here` says *results published* only when they were.
   - **`media/` never leaves this computer** (testresults' `.gitignore`: everything but `.gitkeep`) — the app's screenshots, the
     CLI's casts, GIFs and videos (req 221 said "local only"; the old `.gitignore` held only the videos).
   - Test: `python3 tools/test_publish.py ./dash` (a stand-in remote, a made-up deny list).

227. **The app's recordings show what this fork changed — the second way in, as the app has it — and the app is on the server's name;
   the quick tunnel's recording no longer depends on a resolver here.** (Asked 2026-12-17, verify items 29 and 30.)
   - **Asked:** of *"Now: only `app-https` exists. `app-trycf` failed because the quick tunnel's name stopped resolving"*: *"Can you fix
     this?"*; of *"Now: the project's generic flows (connect, login, services, nextcloud, menus), not our Tor switch or onion
     checkbox"*: *"Yes that is essential that click to the top right etc. Also it looked like the default tailscale/https gif on the
     flutter app in the phone displayed an onion adress instead of a normal domain name by default, that should be https normal domain
     even if tor is alternative, and only onion if user clicked world icon in top right and selected onion, or if the setup uses only
     tor."*
   - **Why the phone showed an onion address:** `app-tor` (the phone's video in every view with Tor on — Tailscale's too, until its own
     exists) was built for the onion address, because the install line without a route ends with *Build & run the app … over Tor*: the
     only way in that works before the name is set up. The app itself starts on the internet (`ForkRoutes`: Tor only once chosen).
     **Now** (`record.py` `tor_ways`, `app_target`): the server's ways in are read from its install line — `only` (`--reach onion`),
     `off` (`--no-tor`), else `both` —, and on a server with both the app is built for the server's NAME (the made-up example.org through
     the forwarder, or the name the route gave: the quick tunnel's); the onion address only where Tor is the one way in.
   - **The `tor` flow** (`flutter/tor_flow_test.dart`), second in every app recording, right after `connect`; `TOR_WAYS` is set by
     the recorder. *both*: the globe top right once the app has learnt the onion address from the server (hovered: *This server is
     reached over the internet*), its sheet (*Reach this server over*: Internet `api.<name>` · Tor `<onion>`, *Tor is running on this
     device*), Tor chosen → the lock; over Tor: Services ▸ Nextcloud shows its own onion link, the server's details load, Server ▸
     Settings ▸ *Onion service (Tor)* is on with its address; switching it off asks first (*Switch Tor off?*) and is answered **Cancel**
     — nothing is changed on the server —; back to Internet (the choice is kept, so the flows after it go over the internet). *only*: no
     globe (there is no second way), the switch on and *Tor is this server's only way in: it stays on.* *off*: no globe, the switch there
     and off. An app recording whose `tor` flow goes over Tor needs Tor here as its server's line does (`app_over_tor`).
   - **A new recording, `app-trycf-tor`** (the app on `usb-trycf-tor`'s server): the quick tunnel with Tor on is a view of its own, and its
     phone showed the https-only one. `app-trycf` is now for Tor off only.
   - **The quick tunnel's name** (`wait_name`): asked at its own zone's nameservers (trycloudflare.com's, Cloudflare's — from the root
     down, `tools/dns_wire.py`), three answers in a row, and the app is given the address they name for that one name through the
     forwarder (`tools/rec_forward.py`; `no_proxy` keeps every `.onion` out of it — the app dials those through Tor itself, and a proxy
     in between would get a CONNECT inside the TLS it already opened). Before, it waited for this computer's resolver: three good looks
     and then an NXDOMAIN in the middle of the flows (2026-12-16) — a public resolver that asked before the tunnel was made keeps its
     *no such name* for minutes. The bytes still go to Cloudflare's edge with Cloudflare's certificate, as anyone's do.
     Where the zone's own nameservers cannot be asked from this network (`name_look`) — behind a VPN that lets DNS go to its own
     resolver only (Mullvad, 2026-12-17: every nameserver of '.' refused) — the same three looks go to this computer's resolver
     (`at_resolver_here`), and the recording says so; the app is still given the address found, so the name coming and going there
     later does not reach it.
   - **Tor here** (item 28): this network drops every packet from most of Tor's relays at times (2026-12-17 00:55: 7 of 8 directory
     authorities unanswered — TCP and ping — while other sites answer; open 22:01–23:03 the evening before). `./dash record … --wait-tor
     HOURS` waits for it; nothing in the code can make the virtual server's own Tor (which publishes its onion address) get past it.
     A VPN on this computer does (2026-12-17 10:11, the user's Mullvad: Tor in at once; the virtual server's traffic goes out through
     this computer too) — with *Local network sharing* allowed (`mullvad lan set allow`), or this computer cannot reach the virtual
     server on VirtualBox's host-only network. But no quick tunnel gets through Mullvad: Cloudflare's tunnel edge (`region1`/`region2
     .v2.argotunnel.com`, ports 7844 and 443) answers from none of its exits (2026-12-17: se ch de dk no fi at be tried) and does
     outside it (`mullvad-exclude`). The line's cloudflared then never connects, and its public address answers 530 for the 10 minutes
     the line waits. The virtual server's cloudflared and its Tor leave through one VirtualBox process, so Mullvad's split tunnelling
     (per program) cannot part them — but its marks can, per address: an nftables rule the user loads (`sudo nft -f …`; gone at the
     next reboot, or `sudo nft delete table inet sp_cf_exclude`) sends only Cloudflare's tunnel edge around the VPN:
     ```
     table inet sp_cf_exclude {
       chain out {
         type route hook output priority 0; policy accept;
         ip daddr { 198.41.192.0/24, 198.41.200.0/24 } ct mark set 0x00000f41 meta mark set 0x6d6f6c65;
       }
     }
     ```
     With it, Mullvad on and its *Local network sharing* allowed, Tor and the quick tunnel both get through: `usb-trycf-tor` and
     `app-trycf-tor` were made so (2026-12-17 14:35–15:03) — all 10 recordings that day.
   - **A server with a name AND Tor** (2026-12-17): the install's end names the app twice — `./selfprivacy app --domain <name>` in
     *Commands for this server*, then the onion one in *Second way in: Tor*. `app_address` takes the last NAME it gave, the onion address
     only where it gave none (it took the last line, the onion: `app-trycf-tor` was built for the stick's placeholder).
   - Tests: `python3 tools/test_recordings.py` (the ways from each line, the app's address, the wait for the name, every app recording
     with the `tor` flow, every flow with the pointer route). The flows themselves only for real: `./dash record <server> <app>`.
