# Delivery policy

Create a file called `docs/delivery-policy.md` , create the folder if it doesn't exist. If the file exists, confirm with the user that they want to reapply it.

Confirm whether the policy should be one of:

- Eager
- Local only

For Eager, the content should be:

```
# Delivery policy: Eager

If you are working on the base checkout on the main branch, commit changes eagerly and immediately push to the remote main branch. The goal is to keep local main and remote main from drifting.

If you are working on a worktree, you should have a branch already. Keep the local branch in sync with a remote copy in the same way. Don't touch main locally or remotely.

Make it clear every time you push by saying "**All changes synced with the remote `main` branch.**".
```

For Local only:

```
# Delivery policy: Local only

If you are working on the base checkout on the main branch, commit changes eagerly and only push to the remote main branch when asked to.

If you are working on a worktree, you should have a branch already. commit changes eagerly and only push to a remote copy of your branch when asked to. Don't touch main locally or remotely.
```

