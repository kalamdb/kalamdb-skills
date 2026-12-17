# Dart Sync Example

Start a private Saved Messages thread. Install the matching CLI and Sync SDK supporting `kalamSchema.open`. Verify the generated file before using the queue API.

```bash
mkdir chat && cd chat
kalam init --yes --name chat --languages dart,typescript
kalam dev
```

Start an Android emulator or an Apple Silicon iPhone simulator before running these commands. Check `flutter devices`. On macOS, install an iOS runtime from Xcode Settings → Components and open Simulator with `open -a Simulator`. The iOS plugin supports Swift Package Manager and CocoaPods. Both load the same static library from the app process. Run `flutter clean` once after upgrading an existing project if Xcode has cached the old package layout. Use Flutter 3.38+, Node.js 22+ with npm and a CLI listing `saved-messages`. Have the user sign in locally. Never read or print credentials.

The starter already includes this `schema.sql`.

```sql
CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  body TEXT NOT NULL
) WITH (TYPE='USER');

CREATE PROCEDURE chat.send_message(
  message_id TEXT NOT NULL,
  content TEXT NOT NULL
);

CREATE FUNCTION chat.count_messages() RETURNS BIGINT;
```

The TypeScript handlers in `functions/src/chat/` implement both declarations. Send uses the message ID as a primary key with `ON CONFLICT (id) DO NOTHING` for retries. After schema edits, run `kalam schema gen --languages dart,typescript`. The generated `lib/generated/kalam.dart` installs the action registry on each open.

The starter implements this local mutation in `lib/kalam_local/chat/send_message.dart`.

```dart
KalamOptimisticMutation applyLocal(
  KalamLocalContext local,
  SendMessageRequest input,
) {
  if (input.content.trim().isEmpty) {
    throw ArgumentError('A message cannot be empty');
  }
  // Describe the pending bubble. The generated caller queues the API request.
  return local.messages.insert(
    Messages(id: input.messageId, body: input.content),
  );
}
```

In your app, call `db.local`. Preserve editable stubs on regeneration and run `flutter analyze` when a schema signature changes.

```dart
import 'package:kalam_sync/kalam_sync.dart';
import 'generated/kalam.dart';

Future<KalamActionRecord> send(Kalam db, String text) {
  final id = Kalam.id();
  // One tap, one pending row and one durable backend request.
  return db.local.chat.sendMessage(
    SendMessageRequest(messageId: id, content: text),
    actionId: id,
  );
}
```

```dart
final db = await kalamSchema.open(
  url: serverUrl,
  namespace: 'chat',
  subject: userId, // Stable account ID, even when the token rotates.
  authProvider: loadAuth, // Your callback returns fresh credentials.
  syncTables: [KalamTables.messages],
);
final messages = db.table(KalamTables.messages);
final rows = messages.watchWithSyncState(); // Read SQLite, even offline.
final receipt = await send(db, 'Hi');
final Messages? saved = await messages.getById(receipt.id);
```

The local Dart handler commits a pending row and one procedure request. Avoid a second `messages.insert`. The procedure runs on the backend when online. Deduplicate using the same ID in the server payload even if a response is lost. Use `await KalamFunctions(await db.client).chat.countMessages()` for a direct online result. Do not infer recipient delivery from a synced row. Verify restart, reconnect, failed sends and account isolation.

## Earlier SDKs

For 0.9.0, explicitly subscribe to the generated users table and dispose the handle before the session. The app supplies a fresh JWT.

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
