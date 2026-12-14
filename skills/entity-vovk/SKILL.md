---
name: entity-vovk
description: Vovk.ts glue for an entity-based app. Procedures return entities built from generated Zod schemas, deletes return tombstones, and every answer of the generated client flows into the client registry through the fetcher. Load before adding a procedure that returns entities, setting up the fetcher, or loading the first data on the server.
---

# Entity procedures with Vovk.ts

Every entity has an `id` and an `entityType`. Procedures return entities with both fields. The client's fetcher feeds every answer into the registry of `entity-state`.

For where server code goes (segments, controllers, services, the generated client), see the vovk skills `base` and `procedure`.

## Procedures

Build every procedure from the generated schemas (`TaskSchema`, `UserSchema` from `@schemas/index`) and `BASE_FIELDS` (from `entity-prisma`). Return flat rows. Return a list as a plain array.

```ts
// src/modules/task/task-controller.ts
import { TaskSchema } from '@schemas/index';
import { del, get, post, prefix, procedure, put } from 'vovk';
import { z } from 'zod';
import { BASE_FIELDS } from '@/constants';
import TaskService from './task-service';

@prefix('tasks')
export default class TaskController {
  @get()
  static getTasks = procedure({
    output: TaskSchema.array(),
  }).handle(TaskService.getTasks);

  @post()
  static createTask = procedure({
    body: TaskSchema.omit(BASE_FIELDS),
    output: TaskSchema,
  }).handle(async ({ vovk }) => TaskService.createTask(await vovk.body()));

  @put('{id}')
  static updateTask = procedure({
    body: TaskSchema.omit(BASE_FIELDS).partial(),
    params: TaskSchema.pick({ id: true }),
    output: TaskSchema,
  }).handle(async ({ vovk }) =>
    TaskService.updateTask(vovk.params().id, await vovk.body()),
  );

  @del('{id}')
  static deleteTask = procedure({
    params: TaskSchema.pick({ id: true }),
    output: TaskSchema.partial().extend({
      __isDeleted: z.literal(true),
    }),
  }).handle(async ({ vovk }) => TaskService.deleteTask(vovk.params().id));
}
```

`realtime-kanban` also puts `@operation(...)` and `@sessionGuard()` on each procedure.

A delete returns a tombstone: `{ id, entityType, __isDeleted: true }`. The row is deleted, and the Prisma extension of `entity-prisma` adds the flag to the answer. `__isDeleted` is never a database field. It tells the front end that the entity is deleted, and the registry hides it. The output schema states the flag with `__isDeleted: z.literal(true)`. A delete that removes related rows returns their tombstones too, nested:

```ts
static deleteUser = procedure({
  params: UserSchema.pick({ id: true }),
  output: UserSchema.partial().extend({
    __isDeleted: z.literal(true),
    tasks: TaskSchema.partial()
      .extend({ __isDeleted: z.literal(true) })
      .array(),
  }),
}).handle(async ({ vovk }) => UserService.deleteUser(vovk.params().id));
```

- Read input only through `vovk.params()`, `vovk.query()` and `vovk.body()`. Then the procedure also works through `.fn()`, on the server, with no HTTP.
- Take a service's argument and return types from the controller:

```ts
// src/modules/task/task-service.ts
import type { TaskType } from '@schemas/index';
import type { VovkBody, VovkParams } from 'vovk';
import DatabaseService from '../database/database-service';
import type TaskController from './task-controller';

export default class TaskService {
  static createTask = async (
    data: VovkBody<typeof TaskController.createTask>,
  ) => {
    const task = await DatabaseService.prisma.task.create({ data });
    return task as TaskType;
  };

  static updateTask = async (
    id: VovkParams<typeof TaskController.updateTask>['id'],
    data: VovkBody<typeof TaskController.updateTask>,
  ) => {
    const task = await DatabaseService.prisma.task.update({
      where: { id },
      data,
    });
    return task as TaskType;
  };
}
```

A delete returns `VovkOutput<typeof TaskController.deleteTask>`. Its Prisma code is in `entity-prisma`.

## The fetcher

Every method of the generated client makes its request through the fetcher. Its `onSuccess` event is where answers go into the registry.

```ts
// src/lib/fetcher.ts
import { HttpStatus } from 'vovk';
import { createFetcher } from 'vovk/fetcher';

export const fetcher = createFetcher<{ bypassRegistry?: boolean }>({
  onError: (error) => {
    if (
      error.statusCode === HttpStatus.UNAUTHORIZED &&
      typeof document !== 'undefined'
    ) {
      document.location.href = '/login';
    }
  },
});
```

Set it in the config, so the generated client imports it:

```js
// vovk.config.mjs
outputConfig: {
  imports: {
    fetcher: './src/lib/fetcher.ts',
  },
},
```

The `bypassRegistry` type adds an option to every client call. One call can skip the registry: `await UserRPC.getUsers({ bypassRegistry: true })`.

## Feeding the registry

In `RegistryProvider` of `entity-state`, replace the line `// subscribe parse to every answer of your client here` with the `fetcher.onSuccess` block below, and import `fetcher` from `@/lib/fetcher`. This is the one place where every answer goes through `parse`:

```tsx
// src/hooks/use-registry.tsx, inside RegistryProvider
const storeRef = useRef<StoreApi<Registry> | null>(null);
if (!storeRef.current) {
  storeRef.current = createRegistryStore(initialData);
  const { parse } = storeRef.current.getState();

  fetcher.onSuccess((data, { bypassRegistry }) => {
    if (bypassRegistry) return;

    if (
      data &&
      typeof data === 'object' &&
      Symbol.asyncIterator in data &&
      'onIterate' in data &&
      typeof data.onIterate === 'function'
    ) {
      data.onIterate(parse);
    }

    parse(data);
  });
}
```

- A JSON answer goes to `parse`.
- A JSON Lines stream also gets `parse` as its `onIterate` callback, so each item goes into the registry as it arrives.
- A call with `bypassRegistry` is skipped.
- `fetcher.onSuccess` returns a function that removes the callback. `RegistryProvider` wraps the whole app and never unmounts, so it does not call it. Call it anywhere else you subscribe.

## First render

A server component loads the first data with `.fn()` and passes it to `RegistryProvider`. The page renders with data, then the client refreshes it.

```tsx
// src/app/page.tsx
export default async function Home() {
  const [users, tasks] = await Promise.all([
    UserController.getUsers.fn<UserType[]>(),
    TaskController.getTasks.fn<TaskType[]>(),
  ]);

  return (
    <RegistryProvider initialData={{ users, tasks }}>
      <UserList />
      <UserKanban />
    </RegistryProvider>
  );
}
```

## Calls in components

If `useQuery` is used, it only starts the load and the refetch. The component never reads its `data`. It reads the registry:

```tsx
useQuery({
  queryKey: UserRPC.getUsers.queryKey(),
  queryFn: () => UserRPC.getUsers(),
});
```

A write calls the client. The registry updates by itself. After a delete, the deleted task drops out of every list; no code removes it by hand:

```tsx
await TaskRPC.updateTask({ body, params: { id: taskId } });
await TaskRPC.deleteTask({ params: { id: task.id } });
```

## A new entity

1. `src/modules/<name>/<name>-controller.ts`: the procedures, built from the generated schema, with a tombstone output on delete.
2. `src/modules/<name>/<name>-service.ts`: the database calls, typed from the controller.
3. Load its first data in the page with `.fn()` and pass it to `RegistryProvider`.

Related skills: `entity-state` (the client registry), `entity-prisma` (the models, generated schemas and delete extension).
