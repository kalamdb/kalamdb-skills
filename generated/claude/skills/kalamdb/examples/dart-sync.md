# Dart Sync Example

Starter: `kalam init --yes --languages dart --template simple-live` then `kalam schema gen --languages dart`.

For the updated starter, use the generated users table. Keep a single account session and dispose the returned subscription before the session. The app supplies a fresh JWT.

```dart
import 'package:kalam_sync/kalam_sync.dart';
import 'generated/kalam.dart';

Future<KalamSyncSubscription> attach(Kalam db) {
  final users = db.table(KalamTables.users);
  return db.subscribe(users.consumer());
}

Stream<List<KalamSyncedRow<Users>>> watchUsers(Kalam db) =>
    db.table(KalamTables.users).watchWithSyncState();

Future<KalamActionRecord> addUser(
  Kalam db, int id, String email, String requestId,
) => db.table(KalamTables.users).insert(
  Users(id: id, email: email, createdAt: DateTime.now().toUtc()),
  actionId: requestId,
);
```

Notes:

- Generate `KalamTables.users` with `kalam schema gen --languages dart`.
- Live SQL: `SELECT ... FROM ... WHERE ...` only.
- For `replicaOnly` tables, enqueue a generated action with `optimisticInsert` instead of `insert`.
- SQLite file is per `(url, namespace, subject)`. Do not share one `Kalam` across users.
- Internals use Drift (`KalamSyncDatabase`). Do not declare app tables as Drift tables.
- Shared-table rows still need `CREATE POLICY` on the server; the local cache only mirrors what live SQL returned.
- Use `kalam_sync` for offline lists, local-first chat, and queued writes. Use `kalam_link` when you do not want SQLite.

## Shared conversation (server RLS + local cache)

For a single fixed projection subscribe with params. For multiple conversations use separate projection identities and storage. Policies on `app.messages` decide which rows land in Drift:

```dart
kalam.subscribe(
  messages.consumer(
    sql: r'SELECT * FROM app.messages WHERE conversation_id = $1',
    params: [conversationId],
  ),
);
```

## Tests / custom SQLite

```dart
import 'package:drift/native.dart';
import 'package:kalam_sync/drift.dart';
import 'package:kalam_sync/kalam_sync.dart';

final class MemoryFactory implements KalamDatabaseFactory {
  @override
  Future<KalamSyncDatabase> open(KalamAccountIdentity identity) {
    return Future.value(KalamSyncDatabase(NativeDatabase.memory()));
  }
}

final kalam = await Kalam.open(
  url: 'http://localhost:2900',
  subject: 'alice',
  databaseFactory: MemoryFactory(),
);
```

Production Flutter uses `KalamFlutterDatabaseFactory` → `drift_flutter` automatically. Do not declare app tables on `KalamSyncDatabase`.
