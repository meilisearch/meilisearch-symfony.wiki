Every command the bundle ships is listed by `php bin/console list meilisearch`. The ones below are the
operational half - the indexing commands live with the pages that explain indexing.

## Is the server there?

```sh
php bin/console meilisearch:health
```

The one command to reach for first when something fails: it checks that the configured server answers,
which separates "the bundle is misconfigured" from "the engine is down".

## Resetting settings

```sh
php bin/console meilisearch:reset-settings
php bin/console meilisearch:reset-settings -i posts,comments
php bin/console meilisearch:reset-settings --setting=stopWords --setting=synonyms
```

Resets index settings to the engine's defaults, which is not the same as `meilisearch:update-settings` -
that one pushes what your configuration says, this one throws the configured values away.

- `--indices` / `-i` takes a comma-separated list; without it, every configured index is reset.
- `--setting` resets one named setting and is repeatable; without it, every setting is reset at once. An
  unknown name is rejected, and the error lists the settings that can be reset.
- `--response-timeout` / `-t` is in milliseconds.

## Dumps and snapshots

```sh
php bin/console meilisearch:dump:create
php bin/console meilisearch:snapshot:create -t 60000
```

Both ask the engine to produce the artefact; neither is a client-side export, so the file lands where the
**server** is configured to put it, not in your project.

`--response-timeout` / `-t` matters here more than anywhere else: a real dump often takes longer than the
5000ms default, and a timeout is the client giving up waiting, not the engine stopping.

## API keys

```sh
php bin/console meilisearch:key:list
php bin/console meilisearch:key:create -a search -i posts,comments --name='Front-end search'
php bin/console meilisearch:key:update <uid-or-key> --description='Rotated 2026-12'
php bin/console meilisearch:key:delete <uid-or-key>
```

- `create` needs `--actions`/`-a` and `--indices`/`-i`, each a comma-separated list or `*`. `--name`,
  `--description` and `--expires-at` are optional; without `--expires-at` the key never expires, and the
  value is anything `DateTimeImmutable` accepts.
- `update` changes only the name and the description - a key's permissions are not editable, so a
  permission change means creating a new key and deleting the old one.
- `update` and `delete` take the uid **or** the key itself as their argument.

These talk to the engine with whatever API key the bundle is configured with, so it has to be one allowed
to manage keys - the master key, in practice.

## Every command has a `meili:` alias

`meili:health`, `meili:reset-settings`, `meili:dump:create`, `meili:snapshot:create`, `meili:key:list` and
the rest all work. The one exception is `meilisearch:update-settings`, which declares no alias.
