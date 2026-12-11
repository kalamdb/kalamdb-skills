# Server Functions (example)

Schema-first `CREATE FUNCTION` + generated TypeScript. Rules: [server-functions.md](../references/server-functions.md). Types: [types.md](../references/types.md).

## schema.sql

```sql
CREATE TYPE chat.message_target AS ENUM ('room', 'direct');

CREATE TOPIC IF NOT EXISTS chat.ai_inbox;
ALTER TOPIC chat.ai_inbox ADD SOURCE chat.messages ON INSERT;
ALTER TOPIC chat.ai_inbox ADD SOURCE chat.direct_messages ON INSERT;

CREATE FUNCTION chat.send_message(
  target chat.message_target NOT NULL,
  target_id TEXT NOT NULL,
  content TEXT NOT NULL
)
RETURNS chat.ai_inbox
SECURITY INVOKER;

CREATE PROCEDURE chat.on_user_message(payload chat.ai_inbox NOT NULL)
SECURITY DEFINER;

GRANT EXECUTE ON FUNCTION chat.send_message TO user;
```

## Handler

```ts
import { procedure } from "../generated/contracts";

export const sendMessage = procedure.chat.sendMessage(async (ctx, input) => {
  const content = input.content.trim();
  if (!content) {
    throw new Error("content is required");
  }
  ctx.log.info("send_message", { target: input.target });
  // ctx.orm / ctx.db.query share the request transaction
  return result;
});
```

## Activate

```bash
kalam schema gen
kalam deploy --env dev
# or: kalam dev
SELECT chat.send_message('room', 'main', 'hello');
```

Do not hand-edit `functions/src/generated/`. Leave `.unimplemented()` only while scaffolding — the routine stays unimplemented until a real export is activated. `SELECT` runs functions. `CALL` runs procedures.
