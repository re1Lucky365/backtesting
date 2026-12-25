47501Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3.
.. image:: http://pmorissette.github.io/bt/_static/logo.png

.. image:: https://travis-ci.org/pmorissette/bt.svg?branch=master
    :target: https://travis-ci.org/pmorissette/bt

.. image:: https://codecov.io/gh/pmorissette/bt/branch/master/graph/badge.svg
    :target: https://codecov.io/pmorissette/bt

bt - Flexible Backtesting for Python 
====================================

bt is currently in alpha stage - if you find a bug, please submit an issue.

Read the docs here: http://pmorissette.github.io/bt.

What is bt?
-----------

**bt** is a flexible backtesting framework for Python used to test quantitative
trading strategies. **Backtesting** is the process of testing a strategy over a given 
data set. This framework allows you to easily create strategies that mix and match 
different `Algos <http://pmorissette.github.io/bt/bt.html#bt.core.Algo>`_. It aims to foster the creation of easily testable, re-usable and 
flexible blocks of strategy logic to facilitate the rapid development of complex 
trading strategies. 

The goal: to save **quants** from re-inventing the wheel and let them focus on the 
important part of the job - strategy development.

**bt** is coded in **Python** and joins a vibrant and rich ecosystem for data analysis. 
Numerous libraries exist for machine learning, signal processing and statistics and can be leveraged to avoid
re-inventing the wheel - something that happens all too often when using other
languages that don't have the same wealth of high-quality, open-source projects.

bt is built atop `ffn <https://github.com/pmorissette/ffn>`_ - a financial function library for Python. Check it out!

Features
---------

* **Tree Structure**
    `The tree structure <http://pmorissette.github.io/bt/tree.html>`_ facilitates the construction and composition of complex algorithmic trading 
    strategies that are modular and re-usable. Furthermore, each tree `Node
    <http://pmorissette.github.io/bt/bt.html#bt.core.Node>`_
    has its own price index that can be
    used by Algos to determine a Node's allocation. 

* **Algorithm Stacks**
    `Algos <http://pmorissette.github.io/bt/bt.html#bt.core.Algo>`_ and `AlgoStacks <http://pmorissette.github.io/bt/bt.html#bt.core.AlgoStack>`_ are
    another core feature that facilitate the creation of modular and re-usable strategy
    logic. Due to their modularity, these logic blocks are also easier to test -
    an important step in building robust financial solutions.

* **Charting and Reporting**
    bt also provides many useful charting functions that help visualize backtest
    results. We also plan to add more charts, tables and report formats in the future, 
    such as automatically generated PDF reports.

* **Detailed Statistics**
    Furthermore, bt calculates a bunch of stats relating to a backtest and offers a quick way to compare
    these various statistics across many different backtests via `Results'
    <http://pmorissette.github.io/bt/bt.html#bt.backtest.Result>`_ display methods.


Roadmap
--------

Future development efforts will focus on:

* **Speed**
    Due to the flexible nature of bt, a trade-off had to be made between
    usability and performance. Usability will always be the priority, but we do
    wish to enhance the performance as much as possible.

* **Algos**
    We will also be developing more algorithms as time goes on. We also
    encourage anyone to contribute their own algos as well.

* **Charting and Reporting**
    This is another area we wish to constantly improve on
    as reporting is an important aspect of the job. Charting and reporting also
    facilitate finding bugs in strategy logic.

Installing bt
-------------

The easiest way to install ``bt`` is from the `Python Package Index <https://pypi.python.org/pypi/bt/>`_
using ``pip`` or ``easy_insatll``:

.. code-block:: bash

    $ pip install bt 

Since bt has many dependencies, we strongly recommend installing the `Anaconda Scientific Python
Distribution <https://store.continuum.io/cshop/anaconda/>`_, especially on Windows. This distribution 
comes with many of the required packages pre-installed, including pip. Once Anaconda is installed, the above 
command should complete the installation. 

bt should be compatible with Python 2.7 and Python 3 thanks to the contributions
made by fellow users.

Recommended Setup
-----------------

We believe the best environment to develop with bt is the `IPython Notebook
<http://ipython.org/notebook.html>`__. From their homepage, the IPython Notebook
is:

    "[...] a web-based interactive computational environment
    where you can combine code execution, text, mathematics, plots and rich
    media into a single document [...]"

This environment allows you to plot your charts in-line and also allows you to
easily add surrounding text with Markdown. You can easily create Notebooks that
you can share with colleagues and you can also save them as PDFs. If you are not
yet convinced, head over to their website.

Special Thanks
--------------

A special thanks to the following contributors for their involvement with the project:

* Vladimir Filimonov `@vfilimonov <https://github.com/vfilimonov>`_ 
* Jordan Platts `@JordanPlatts <https://github.com/JordanPlatts>`_ 


License
-------

MIT
