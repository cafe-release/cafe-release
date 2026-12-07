# Developer notebooks

Personal development notebooks should live in developer-owned repositories,
not in Cafe's source history. Stable public tutorials belong in `docs/tutorial/`.

## hzy example

Repository: https://github.com/Zhaoyang-Huang/cafe-notebook_dev-hzy

Cafe pins this repository as a Git submodule. A regular Cafe clone does not
download its notebooks. To fetch the pinned version, run from the Cafe root:

```bash
git submodule update --init -- notebook_dev/hzy
```

To work on notebooks, switch the submodule to its `main` branch first (the
initial update normally checks out a detached HEAD):

```bash
git -C notebook_dev/hzy switch main
git -C notebook_dev/hzy status
git -C notebook_dev/hzy add path/to/notebook.ipynb
git -C notebook_dev/hzy commit -m "Record experiment"
git -C notebook_dev/hzy push
```

Notebook commits do not update Cafe's pin automatically. To publish a new pin,
push the notebook commit first, then stage `notebook_dev/hzy` and commit it in
Cafe. Keep local datasets and outputs in place; do not force-update or deinit
the submodule when it contains local work you want to keep.

Other developers can use the same approach with their own repositories.
Existing `mhn` and `deprecated` notebooks are unchanged.

Do not version large datasets, execution caches, secrets or generated results.
Moving current files out of Cafe prevents future notebook growth but does not
remove their blobs from existing Cafe history. History cleanup requires a
separate coordinated migration and is not part of this change.
