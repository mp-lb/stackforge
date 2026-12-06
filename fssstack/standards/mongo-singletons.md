# Mongo singletons

For app-wide state that changes at runtime (settings, flags, config that admins can edit), use singleton documents in a `global` collection. Each singleton's `_id` is a fixed slug, so the primary key guarantees there's only ever one copy. Don't use JSON files or env vars for state that changes while the app runs. Those are only for config that changes with a deploy.

```ts
{ _id: "<slug>", ...fields }
```

Split singletons by concern rather than putting everything in one `global` doc. Each singleton should have one schema and one owner. Keep data that's written often apart from data that's read often, and if something starts growing without limit (a list, history, per-user entries), move it into its own collection. Keep all slugs in one registry instead of writing them as strings throughout the code.

Reads should treat a missing doc as "all defaults": parse the result through the schema so defaults fill in any gaps, and new fields won't need migrations. Writes should be atomic upserts that `$set` only the fields being changed. Never read the whole doc, modify it, and write it back.

```ts
// read
const doc = await global.findOne({ _id: SLUGS.example });
const value = ExampleSchema.parse(doc ?? {});

// write
await global.updateOne(
  { _id: SLUGS.example },
  { $set: patch },
  { upsert: true },
);
```

