Your core is running, and a newer MiSTer2MEGA65 release contains fixes or
features you would like to use. This guide takes you from your working core
to a reviewed, tested framework update. It also covers the first update of a
repository created with GitHub's **Use this template** button, and cores
whose maintainers have made local changes to the framework.

The procedure applies to existing M2M releases; it does not depend on
V2.1.0. The version numbers in the examples are deliberately released
versions, **not a recommendation to upgrade to a particular version**.
Choose the release appropriate for your core.

## What belongs to the framework, and what belongs to you?

The directory structure introduced in [[2. First Steps]] is also the key
to updating a core:

| Location | How to handle it during an update |
| --- | --- |
| `M2M/` | Framework sources. Normally keep these identical to the selected upstream version. |
| `CORE/` | Your core, its configuration, firmware callbacks, and Vivado projects. Preserve your implementation while incorporating any required integration changes. |
| `M2M/QNICE/` | A separate Git repository, included as a submodule. Use the commit selected by the framework unless you maintain a documented exception. |
| Root files and `doc/` | Review individually. Your README, credits, release settings, and core instructions belong to your project; shared tools such as `make_release.py` can receive framework updates. |

**Treat `M2M/` as read-only when developing your core.** Prefer the
configuration and callback interfaces, wrappers in `CORE/`, and
core-specific constraints in `CORE/CORE.xdc`. This keeps an upgrade small
and makes it easier to benefit from fixes tested by other porters.

Sometimes a missing framework feature or a bug makes a local change
necessary. You can still update. Keep those changes in Git, explain them
in `doc/m2m/exceptions.md`, and use the section
[If you have modified M2M](#if-you-have-modified-m2m) below to decide which
ones are still needed. A generic fix is also a good candidate for a pull
request to MiSTer2MEGA65.

## Why the first update needs special attention

Git normally merges two branches by comparing both with their common
ancestor. That lets it distinguish your changes from upstream changes.

A repository created from a GitHub template starts with a new initial
commit. Its files can be identical to the template, but its history is
independent. Adding an `upstream` remote tells Git where to fetch M2M;
it does not connect those histories. An ordinary first merge can therefore
stop with `fatal: refusing to merge unrelated histories`.

When you can identify the original M2M commit used to create your core, we
can record that relationship once without changing your files. Later
updates then use ordinary merges. If you cannot identify it, there is a
[fallback procedure](#if-you-cannot-identify-the-original-m2m-commit) that
requires more manual review for the first update.

No existing commits need to be rewritten, and this procedure does not
require a force-push.

## Step 1 — Save a working starting point

Use a Bash-compatible terminal and Git 2.23 or newer (`git --version`).
Run the commands from the **root of your core repository**, the directory
containing `CORE/` and `M2M/`. Keep the same terminal open: later steps use
the shell variables set here. Run each step in order and investigate any
error before continuing.

Start on the branch on which you maintain your core:

```bash
git branch --show-current
git status
git submodule foreach --recursive 'git status --short'
git rev-parse --is-shallow-repository
```

The first command should print your branch name. If it prints nothing,
switch to your maintenance branch before continuing. The last command
should print `false`; if it prints `true`, obtain the complete history with
`git fetch --unshallow origin` before the next steps.

Commit your current work, including any files you added. If a submodule
contains edits, save them **inside that submodule first**, on a named
branch, then commit its updated pointer in the outer core repository.
A commit in the outer repository alone does not save uncommitted files
inside a submodule. Back up any important ignored files separately.
Continue when the repository and its submodules are clean.

Now create a backup reference and a branch for the update:

```bash
m2m_start_branch=$(git branch --show-current)
m2m_backup_branch=backup/before-m2m-update
m2m_update_branch=update/m2m-framework
git branch "$m2m_backup_branch"
git switch -c "$m2m_update_branch"
```

If either name already exists from an earlier update, choose a fresh name
in the corresponding assignment before running the commands. The backup
branch keeps your current committed sources available throughout the work.

## Step 2 — Fetch M2M and choose a specific target

Check whether First Steps already configured the remote:

```bash
git remote -v
```

If there is no `upstream` remote, add it:

```bash
git remote add upstream https://github.com/sy2002/MiSTer2MEGA65.git
```

In the commands below, `upstream` must refer to MiSTer2MEGA65. If that name
already belongs to a different repository, use another remote name and
substitute it consistently.

Fetch the branches and release tags:

```bash
git fetch --no-tags upstream \
  '+refs/heads/*:refs/remotes/upstream/*' \
  'refs/tags/*:refs/tags/m2m/*'
git tag --list 'm2m/*'
```

The tag mapping gives framework tags a local `m2m/` prefix. For example,
M2M's `V2.0.1` becomes `m2m/V2.0.1`, so it cannot be confused with a
`V2.0.1` release of your own core. `--no-tags` prevents Git from also
importing tags under their original names.

Select your target and resolve it to an exact commit:

```bash
m2m_target_ref=m2m/V2.0.1
m2m_target=$(git rev-parse --verify "${m2m_target_ref}^{commit}")
git show --no-patch --format=fuller "$m2m_target"
git show "${m2m_target}:VERSIONS.md"
```

Replace `m2m/V2.0.1` with the release you actually want. For deliberate
development testing you can instead select `upstream/develop`; recording
the resolved commit makes that choice reproducible even after the branch
moves. Read the release notes and any relevant migration instructions
before proceeding. A major-version migration can require changes to your
core interfaces and projects.

## Step 3 — Connect the histories, if necessary

Check for an existing common ancestor:

```bash
git merge-base HEAD "$m2m_target"
```

If this prints a commit ID, your histories are already connected. **Skip
the rest of this step and continue with Step 4.** This is the usual case
after a previous merge, or when your core retained the framework history
from a clone or fork.

If it prints nothing and exits with status 1, find the original upstream
snapshot from which your core was created. Your project notes may record
its commit ID or release tag. The version text in `VERSIONS.md` is a clue,
but does not prove an exact match: multiple commits can carry the same
version heading.

For example, if you believe the core started from M2M V2.0.0:

```bash
m2m_base_ref=m2m/V2.0.0
m2m_base=$(git rev-parse --verify "${m2m_base_ref}^{commit}")
git log --reverse --oneline
```

Find the initial template import in that log and assign its commit ID to
`m2m_initial`. Replace the placeholder before running this example:

```bash
m2m_initial=REPLACE_WITH_YOUR_INITIAL_IMPORT_COMMIT
git diff --stat "$m2m_base" "$m2m_initial"
git diff "$m2m_base" "$m2m_initial" -- M2M/ .gitmodules
```

An unchanged template import should match the upstream snapshot. If the
initial commit already contains your README, core changes, or extra
submodules, those differences need an explanation; check the framework
files and QNICE pointer especially carefully. If you have manually copied
updates into `M2M/` since then, treat them as local changes in Step 4.
Use a verified original baseline, not a guess at the newest version that
might have been partly copied.

Also check that this baseline belongs to the target's history:

```bash
git merge-base --is-ancestor "$m2m_base" "$m2m_target"
```

Success produces no output and has exit status 0. A nonzero result needs
investigation; do not establish a baseline from an unrelated release line.
If the original snapshot cannot be established, use the
[fallback](#if-you-cannot-identify-the-original-m2m-commit).

With the baseline verified, record it:

```bash
git merge --no-ff --allow-unrelated-histories -s ours "$m2m_base" \
  -m "Record original M2M baseline $m2m_base_ref"
git diff HEAD^ HEAD
git merge-base HEAD "$m2m_target"
```

The diff must be empty. This special merge records the old upstream commit
as an ancestor while keeping your current files exactly as they are.
The last command should now print a common ancestor.

**Use `-s ours` only for this verified original baseline.** It accepts no
file changes from the other history. Using it with the new target would
tell Git the update had been handled while silently omitting its changes.
It is also different from `-X ours`, which favors your side of conflicts
during an otherwise normal merge.

## Step 4 — Inspect and merge the update

Look at both sides before combining them:

```bash
m2m_merge_base=$(git merge-base HEAD "$m2m_target")
git diff --name-status "$m2m_merge_base" "$m2m_target"
git diff "$m2m_merge_base" HEAD -- M2M/
```

The first diff lists upstream changes since the common ancestor. The
second shows your framework differences since that ancestor; in a core
that keeps `M2M/` unchanged, it should be empty. Review any local changes
using the guidance below, including fixes you previously copied from a
newer M2M version.

Start the actual update:

```bash
git merge --no-ff --no-commit "$m2m_target"
git status
```

The merge deliberately stops before making a commit, even when it succeeds
without conflicts. This gives you a chance to review the result, update
dependencies, and build it. If Git reports conflicts, continue with Step 5.
If it reports `Already up to date`, no new upstream commits need merging;
you can still review local exceptions, but there is no pending merge to
commit.

## Step 5 — Review the result and resolve conflicts

List unresolved paths:

```bash
git diff --name-only --diff-filter=U
```

For an ordinary text conflict, open the file, combine the required changes,
remove the conflict markers, and stage the result with `git add` followed
by that file's path. Work through each path until the list is empty.

Use the ownership table at the start of this article when deciding what
to keep. A merge operates on the **whole repository**, so review files
that merged automatically too. In particular:

* Keep your core implementation, clocks, menu, ROM configuration, and
  firmware callbacks. Incorporate new framework integration requirements
  deliberately.
* Review changes to all `CORE/CORE-R*.xpr` projects you support. Added or
  removed framework sources may require corresponding source-list changes;
  replacing your projects with the demo projects would lose your own files.
* Preserve your own README, AUTHORS, release identity, and core-specific
  `AGENTS.md`/`CLAUDE.md`. The upstream versions describe the template or
  the framework. Review updates to shared root tools separately.
* Merge `.gitmodules` so it still describes both the framework dependencies
  and your core's own submodules. Do not replace the entire file just to
  update QNICE.

If a particular template file should stay exactly as it was before this
merge, you can restore it from `HEAD`. For example, after deciding that
none of the incoming changes to your menu configuration are needed:

```bash
git restore --source=HEAD --staged --worktree -- CORE/vhdl/config.vhd
```

That chooses the complete previous file, including for an unresolved
conflict. Use it only after reviewing what would be omitted; avoid applying
this choice indiscriminately to all of `CORE/`.

### If you have modified M2M

A normal merge can preserve nonconflicting local edits automatically. That
does not prove that the edits are still necessary, or still work with the
new framework. Review each exception:

| What happened to your local change? | What to do now |
| --- | --- |
| Upstream now supplies the fix or feature | Use the upstream implementation and remove the obsolete exception. |
| It is specific to your core | Move it into `CORE/` through configuration, callbacks, a wrapper, or core constraints where possible. |
| The core still needs a framework change that upstream lacks | Adapt and test the change against the new version, keep it small, and update `doc/m2m/exceptions.md`. Consider submitting the generic part upstream. |

To take the target's exact version of one framework file, use
`git restore --source="$m2m_target" --staged --worktree --` followed by
that file's path. Your backup branch retains the old committed version.

Once every local change has been moved, superseded, or deliberately retired,
you can return the **entire tracked framework tree** to stock:

```bash
git restore --source="$m2m_target" --staged --worktree -- M2M/
git diff --cached "$m2m_target" -- M2M/
```

This is optional: it intentionally replaces local framework edits and
removes tracked framework files absent from the target. Do it only after
accounting for each change. An empty diff confirms that the staged `M2M/`
tree matches the selected upstream version, including its submodule
pointer. Untracked and ignored files are not covered by that comparison.
Step 6 brings the actual submodule checkout into agreement.

If some exceptions must remain, review the same diff and make sure every
remaining difference is intentional and documented. You can reduce this
list further on the next update as more fixes reach upstream.

## Step 6 — Update submodules and rebuild the firmware

The outer repository records a commit ID for `M2M/QNICE`; the source inside
that directory lives in its own repository. A merge can update the recorded
ID without updating the files you currently have checked out there.

If the QNICE pointer itself conflicted, and you use stock QNICE, resolve it
to the framework target:

```bash
git ls-tree "$m2m_target" M2M/QNICE
git restore --source="$m2m_target" --staged --worktree -- M2M/QNICE
```

If you maintain a QNICE fork, first integrate the required upstream QNICE
commit and your saved patches in that repository. Pin the resulting
tested commit in the core and document the exception. Ensure that commit
is available from the submodule URL before publishing the core update.

After resolving `.gitmodules` and all submodule pointers:

```bash
git submodule sync --recursive
git submodule update --init --recursive --checkout
git submodule status --recursive
```

Use the pinned commits. Adding `--remote` would instead follow submodule
branches and could bring in versions that were never selected for this
framework release. A leading `+` in the status output means a checkout
still differs from the recorded pointer; a leading `-` means it is not
initialized. Investigate either before building.

Rebuild the QNICE toolchain when QNICE changed, or when setting up a fresh
checkout. Then rebuild your core's Shell firmware. From the repository
root, these subshells return you to the same directory afterwards:

```bash
(
  cd M2M/QNICE/tools || exit 1
  ./make-toolchain.sh
)
(
  cd CORE/m2m-rom || exit 1
  ./make_rom.sh
)
```

The prerequisites and toolchain prompts are described in [[2. First Steps]].
Read the build output for errors; a final success banner alone is not
sufficient. Generated files such as `globals.asm`, `shell_fhandles.asm`,
`shell_fh_ptrs.asm`, and the ROM are regenerated by the build, not merged
or edited by hand.

## Step 7 — Build and test your core

Open your own Vivado projects, incorporate the source-list and integration
changes identified earlier, and build the board revisions you support.
Review synthesis and implementation messages and check timing closure.

On hardware, check the behavior your core depends on: boot and reset,
HDMI/VGA and audio, keyboard and joystick input, opening and closing the
menu, settings persistence, ROM loading, and virtual-drive mounting and
write-back where applicable. Give particular attention to the subsystem
changed by this framework release and to any local exceptions you retained.

A successful Git merge proves that source changes could be combined. The
build and hardware checks establish that the updated combination works for
your core. Record any board or feature you could not test.

## Step 8 — Record, commit, and publish the update

Record the selected upstream tag and the exact value of `m2m_target` in
your project notes, for example `doc/m2m/framework-version.md`. Include the
verified original baseline when establishing it for the first time, the
checks performed, and a reference to any remaining entries in
`doc/m2m/exceptions.md`. This makes the next update much easier.

Stage the files you intentionally changed or added, then review:

```bash
git diff --name-only --diff-filter=U
git diff --check
git diff --cached --check
git diff --cached --stat
git diff --cached --submodule=log
git status
```

The unresolved-path list must be empty. Address any whitespace errors and
confirm that all intended changes, including new project notes, are staged.
When the pending merge and its validation are complete:

```bash
git commit -m "Update M2M to $m2m_target_ref"
git push -u origin "$m2m_update_branch"
```

You can now review the update in a pull request. **Preserve its merge
history when integrating it**: use a regular merge, not a squash or rebase
merge. The upstream parent is what lets Git recognize the framework
version you have already integrated. A squash would retain the files but
discard that relationship.

If you work alone and your original maintenance branch has not advanced,
you can instead integrate the tested branch locally:

```bash
git switch "$m2m_start_branch"
git merge --ff-only "$m2m_update_branch"
git push origin "$m2m_start_branch"
```

If the fast-forward is refused, the branches have diverged; review and
merge the concurrent work before publishing. Push your core branch rather
than using `git push --tags`, which would also publish the imported M2M tags.

## The next update

Start with Step 1 again, using fresh backup and update branch names. Fetch
the new release, choose its tag, and check the common ancestor. If you
preserved the merge history, Step 3 already finds one and requires no
baseline operation. Continue with the normal merge, review, build, and
test steps.

The baseline merge is a one-time connection. Do not repeat `-s ours` for
each new release.

## If you cannot identify the original M2M commit

Keep the clean starting point, backup branch, and target selected in
Steps 1 and 2. Instead of guessing a baseline in Step 3, perform an actual
first merge with unrelated histories allowed:

```bash
git merge --no-ff --no-commit --allow-unrelated-histories "$m2m_target"
git status
```

Then continue with Step 5. Expect more conflicts: Git has no original
snapshot with which to distinguish template files from your later edits.
Even a file changed on only one side since template creation can appear
as an `add/add` conflict. Files removed upstream can also remain in your
core because Git does not know that they used to be shared.

Compare the proposed framework tree with the target:

```bash
git diff --cached "$m2m_target" -- M2M/
```

After resolving conflicts, account for every remaining difference,
including obsolete files. The optional return-to-stock operation in
Step 5 is useful once you have preserved or relocated the local changes
your core needs. Review `CORE/`, `.gitmodules`, and project metadata as
carefully as in the normal procedure.

Complete Steps 6–8 and keep the merge commit. It connects the histories
for subsequent updates. The extra manual work is needed for this first
integration, not for every release.

## If you need to back out

While a merge is pending, you can abandon it with:

```bash
git merge --abort
git submodule sync --recursive
git submodule update --init --recursive --checkout
```

This returns tracked files to the state before that merge. A baseline
commit already made in Step 3 remains on the update branch. Review any
new untracked files you created yourself; aborting a merge is not a cleanup
of every file in the directory.

If you already committed the update, your original maintenance branch and
backup branch still contain the earlier state until you integrate the
update into them. With a clean working tree, switch to the backup branch
and update the submodules to inspect or build the previous version. Keep
the update branch while investigating. If the update has already been
published and others use it, coordinate a corrective commit rather than
rewriting their shared history.

## Background and further reading

* [GitHub: creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)
  explains the separate history created by the template button.
* [Git's merge documentation](https://git-scm.com/docs/git-merge) describes
  merge strategies, unrelated histories, conflict resolution, and aborting.
* [Git's submodule documentation](https://git-scm.com/docs/git-submodule)
  explains pinned commits and the distinction between `update` and
  `update --remote`.
* The discussions linked from [M2M issue #10](https://github.com/sy2002/MiSTer2MEGA65/issues/10)
  provide additional context:
  [pulling changes from a template](https://stackoverflow.com/questions/56577184/github-pull-changes-from-a-template-repository)
  and [unrelated histories](https://stackoverflow.com/questions/37937984/git-refusing-to-merge-unrelated-histories-on-rebase).
