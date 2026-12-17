# selfprivacy-tor-tests — notes for Claude

The integration tests of SelfPrivacy-over-Tor and SelfPrivacy-HTTPS, by level (see the Levels table in `README.md`).
Their results feed the test matrix the `dev-dashboard` site shows; the runner (`./dash`) is here since 2026-12-17.

- ⛔ Only full, from-scratch, new-user runs count as a test result (the cardinal testing rule).
- Commands are written in full, with every argument explicit — no hidden defaults that change what is tested.
- The `manager` flake input pins the `Manager-Ubuntu-SelfPrivacy-Over-Tor` repo; bump it with `nix flake update` when
  that repo changes.

The work's context — handovers, decisions, Claude's memory — is in the private repo `selfprivacy-context`, cloned next to
this one. This repo is **public**: never commit IP addresses, onion addresses, tokens, passwords or your domain; check
with `python3 ../selfprivacy-context/tools/scan_sensitive.py --deny /home/a/selfprivacy-private/redaction-map.txt <files>`.

## The tests' runner: `./dash` (moved here from dev-dashboard on 2026-12-17, req 230)
- **What it is.** `dash` here runs, times and records the tests: `./dash run L1.* | L2.* | L3.* …`, `wrap`, `report`, `record`,
  `publish`, `here`, `rerecord`, `l3-baseline`, `vm-reset`, `vm-up`, `list`, `spec`. Its catalog: `catalog.json` here (levels,
  tests, flows, networks, its own setups); the installer's entries come from the installer's catalog.
- **Its engine is the installer's dash.** This `dash` loads `../Manager-Ubuntu-SelfPrivacy-Over-Tor/dash` (SP_INSTALLER_DIR:
  elsewhere) into its own namespace and adds what only the tests use; tests that patch `d.X` patch both. `ROOT` = this folder,
  `ENGINE_ROOT` = the installer's. An install run from here runs the installer's chain from the installer's folder.
- **Results.** `testresults/` here (a clone of the public testresults repo; `./dash publish` pushes it, req 226), else
  `data/results.jsonl`. The recordings: `media/recordings/` here, never in git. The site (dev-dashboard, `./dash serve` there)
  shows both from this clone.
- **The contract.** `tests-spec.json` = the catalog, the commands and the recordings' list (`docs/recordings/scenarios.json`),
  written by `./dash spec`, checked by `./dash spec --check`. The site keeps a copy in `contracts/`. CI
  (`.github/workflows/checks.yml`): the spec, these tests on the installer's main, and the site's checks against this commit.
- **Rules from dev-dashboard that hold here too:** full fresh runs only (req 159); every argument explicit; no real value in this
  public repo (scan before committing; `git config core.hooksPath .githooks` turns on the pre-push guard); run tests in
  `systemd-run --user --scope -p MemoryMax=3G`; one VM at a time (`~/.cache/sp-vm.lock`); never a KVM VM while a VirtualBox VM
  runs; `testresults/` is public: only `./dash publish` pushes it — `results.jsonl` and `logs/` only, each file rewritten with
  req 200's stand-ins, then scanned; `media/` never leaves this computer (test: `python3 tools/test_publish.py ./dash`).

## The recordings (req 219, FR170)
`./dash record all` makes them again, for the code that is on GitHub's `main` now (`./dash record list | status | index | <id> …`;
the list: `docs/recordings/scenarios.json`). One recording = the real install line typed into a real terminal (`tools/rec_term.py`, a
pty; the answers a person types are in the scenario's plan, the hidden one never reaches the file) against a VirtualBox VM as the
server (`tools/rec_vm.sh`; the stick is a file — the chain's own `SP_STICK_FILE` / `SP_STICK_READY`), whose screen is filmed by
screenshots twice a second — a VBoxSVGA screen told 880 × 560 (FR196: 110 columns of the console's font, the terminal's, so both show
letters of one size; VMSVGA cannot go below 1280 × 800; the video pads, never scales, a console picture) — and `guard_net` keeps
vboxnet0 VirtualBox's while it runs (NetworkManager once put a device-less wired profile on it mid-install); then the app (`kind: app`): the real debug build driven by `flutter/<flow>_flow_test.dart` on an Xvfb
screen, against that same server (`tools/rec_forward.py` names the made-up domain for the app only — no hosts file, no namespace). `tools/rec_render.py` makes the videos, the small previews and the posters into
`media/recordings/<id>/` — **never in git** (`media/` is ignored): a recording is of this computer's run. The site shows them in
`recordings.html` and on the screens of the setup diagram — the two laptops the install line and the server's screen, your phone
(`myphone`) the app (FR197) — (`rec_flow.js`; which view shows which recording is the scenario's `show.when`, on which box's screen its
`show.screens`: picked per box), a click opens the player (`rec_player.js`: both videos side by side, on one clock).
- **Made up, and only this:** the domain (`example.org`), the stick (lsblk's `-J` overview, a shim on the recorded terminal's PATH),
  the home folder the line runs in (`~/.cache/sp-rec/home`, new for every recording), the server (a VM with one fixed MAC and one
  fixed address on VirtualBox's host-only network). Nothing printed is written by the recorder; nothing is cut or re-timed (the app's
  video leaves out the minutes between two flows, and says so). A terminal's recording is text: `record.py` looks through it with
  `scan_sensitive.py` and the private map, and says what it found.
- **Never record the real install**, a real domain, a real account. A route that needs a company's account (Cloudflare, Tailscale)
  has no recording until it can run against something made up.
- **Memory:** the VM runs in a systemd scope of its own (its memory + 3 GB), the terminal and the app's build in theirs; one VM at
  a time (`rec_vm.sh` refuses while another VirtualBox VM or a KVM guest runs; `record.py` first waits up to an hour for a KVM
  guest — another chat's NixOS VM test — to end: `wait_kvm`, `SP_REC_KVM_WAIT_MIN`; and holds `~/.cache/sp-vm.lock` (flock) from
  before the stick's image is built until its server is removed: a VM test run as `flock ~/.cache/sp-vm.lock <test>` never starts in between). Run it as a unit, so a VS Code reload does not end it:
  `systemd-run --user --unit sp-rec --working-directory="$PWD" ./dash record all`.
- **The app's flows when filmed:** every `flutter/*_flow_test.dart` waits `SHOT_HOLD_MS` on each screen it calls `shot` for (the
  recorder sets 1500; dash's L3 runs do not set it). A flow for a recording must hold on the server the stick installs — no user
  yet, monitoring on (long pages: scroll to what is checked) — not only on the test VM. The flows' taps move no mouse on the filmed
  screen, so with `SP_REC_POINTER=1` (the recorder sets it) each flow prints its pointer events (`@@pointer <time> <kind> <x> <y>`, a
  global pointer route set up in its `main`) and `rec_render.py parts --pointer` draws the pointer from them — a white arrow in a yellow
  ring that glides there and flashes at each click (FR198; a new flow file needs the same route). A Tor recording needs a Tor
  listening on 127.0.0.1:9050 while `./dash record` runs (`tor_here` looks only there; this computer's own Tor is masked).
- A new recording: an entry in `scenarios.json` (`line`, `answers` for questions only that line asks, `show`), then
  `python3 tools/test_recordings.py` (the scenarios are checked against the diagram's toggles) and `./dash record <id>`.
- **The ten recordings (req 219, 2026-12-16; req 227):** `usb-https` / `usb-tor` (the plain line, `--no-tor` or not: the Direct IPv6 and
  Port-forward routes' line; the Tailscale and Cloudflare-with-a-bought-domain views play `usb-https` as a stand-in — their own lines
  need an account), `usb-onion` (`--reach onion`), `usb-trycf-https` / `usb-trycf-tor` (`--reach cloudflare --name trycf`: no account, no
  domain), and the app on each (`app-https`, `app-tor`, `app-trycf`, `app-trycf-tor`, `app-onion`). The server's ways in come from its
  line (`tor_ways`: `only` = `--reach onion`, `off` = `--no-tor`, else `both`); an app is built for the server's NAME — the name the line
  named at its end (`app_address`: the quick tunnel's, `--apex`) or the made-up example.org through the forwarder — and for the onion
  address only where Tor is the one way in (`app_target`: a line without a route ends with the app over Tor, but the phone must show the
  name — verify item 30). The quick tunnel's name is asked at its own nameservers (`wait_name`, `tools/dns_wire.py`; at this computer's resolver
  where those cannot be asked — a VPN's DNS only: `name_look`) and given to the app through the forwarder (`no_proxy` keeps `.onion` out of it). Every app recording has the `tor` flow second
  (`flutter/tor_flow_test.dart`, `TOR_WAYS` from the recorder): the globe top right, Tor chosen and back, Server ▸ Settings ▸ Onion
  service — the one switch it touches is answered Cancel; with `both` it needs Tor here (`app_over_tor`). `needs: ["tor"]` recordings are left out while Tor does not get into the Tor network here (it stays at "Bootstrapped 5%"
  on this network at times — `tor_here()` looks before each `./dash record`).
- **Every `./dash run` records its own screen (req 221):** `TermCast` in dash writes an asciicast of what the run showed, `rec_render.py
  term` draws it, and the record's `artifacts` carry `cli_cast` / `cli_gif` / `cli_mp4` / `cli_poster` (`testresults/media/<run id>.cli*`,
  local only); the matrix's run chip shows ⌨ (hover: the preview — FR193: the cast drawn as text by `cast_view.js`, sharp, as the diagram's
  "Your computer" screen does; the cell's details: the video and the text). `SP_CLI_CAST=0` turns it
  off (a test that runs `run_entry` many times).
- **Every `./dash run` caps its test's memory (req 223):** `capped` runs the test's command in a systemd scope with `MemoryMax=$SP_RUN_MEMMAX`
  (default 4G, no swap; `0` = off, no systemd-run = as before) — a runaway build dies in its scope, the desktop stays up.
