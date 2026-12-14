---
name: entity-state
description: Front-end architecture for a React app whose data updates by itself. One client store, the registry, takes in every answer of the server, finds the entities in it by `id` and `entityType`, and every component reads from it. Load before adding client state, a component that shows server data, a new kind of entity, or any code that calls the server from the browser.
---

# Entity state

All server data on the client lives in one store, the registry. Every answer of the server flows into it. Components read from it and update by themselves when an entity changes.

The server side can be anything that meets the contract below. Prisma and Vovk.ts have their own skills (`entity-prisma`, `entity-vovk`). Drizzle, tRPC or plain `fetch` work too.

## The one rule

Every entity has an `id` and an `entityType`.

- Name an entity type in the singular. Use camelCase (`user`, `task`, `blogPost`) unless the project needs another style, for example `blog_post` when the back end is in Python.
- Brand every id with its entity type. Then a user id can't go where a task id is expected.
- Brand a foreign key with the type of the entity it points to. `task.userId` is a user id.

Write the types by hand, or take them from generated code (a Prisma client, a Zod generator):

```ts
// src/types.ts
export enum EntityType {
  user = 'user',
  task = 'task',
}

export interface BaseEntity {
  id: string;
  entityType: EntityType;
}
```

Brand ids with Zod:

```ts
import { z } from 'zod';

const UserIdSchema = z.string().brand<'user'>();
const TaskIdSchema = z.string().brand<'task'>();

type UserId = z.infer<typeof UserIdSchema>;   // string & { __brand: 'user' }
type TaskId = z.infer<typeof TaskIdSchema>;   // string & { __brand: 'task' }
```

Or without Zod:

```ts
type BrandedId<T extends string> = string & { readonly __brand: T };

type UserId = BrandedId<'user'>;
type TaskId = BrandedId<'task'>;
```

Each entity type extends `BaseEntity` and uses its branded id for `id`.

## What the server must send

- Every entity in an answer carries `id` and `entityType`.
- An entity can sit at any depth. A nested entity is found too.
- A list is a plain array, with no wrapper object.

A list:

```json
[
  { "id": "task-1", "entityType": "task", "title": "Task 1", "userId": "user-1" },
  { "id": "task-2", "entityType": "task", "title": "Task 2", "userId": "user-2" }
]
```

Entities can be nested. See "Nested data" below.

A partial entity is fine. The registry merges it over the stored one.

## Nested data

The server may send entities inside other entities. Here a task holds its user, and the user holds its team:

```json
{
  "id": "task-1",
  "entityType": "task",
  "title": "Task 1",
  "userId": "user-1",
  "user": {
    "id": "user-1",
    "entityType": "user",
    "fullName": "John Doe",
    "teamId": "team-1",
    "team": { "id": "team-1", "entityType": "team", "name": "Design" }
  }
}
```

After `parse`, each entity sits under its type and id. The parent is stored as it came, nested copies included:

```jsonc
{
  "task": { "task-1": { "id": "task-1", "entityType": "task", "title": "Task 1", "userId": "user-1", "user": { /* as it came */ } } },
  "user": { "user-1": { "id": "user-1", "entityType": "user", "fullName": "John Doe", "teamId": "team-1", "team": { /* as it came */ } } },
  "team": { "team-1": { "id": "team-1", "entityType": "team", "name": "Design" } }
}
```

- Never read a nested object in a component (`task.user`, `task.user.team`).
- Read each entity from the registry by its type and id, through the foreign key.
- Pass ids to child components as props.

The nested copy is a snapshot of one answer. The registry entry is the one that updates.

`team` stands for a third entity type. It needs its own map in the registry, like any new entity (see "A new entity").

```tsx
function TaskCard({ taskId }: { taskId: TaskType['id'] }) {
  const task = useRegistry(useShallow((s) => s.task[taskId]));
  return <UserBadge userId={task.userId} />;
}

function UserBadge({ userId }: { userId: UserType['id'] }) {
  const user = useRegistry(useShallow((s) => s.user[userId]));
  const team = useRegistry(useShallow((s) => s.team[user.teamId]));
  return <span>{user.fullName}, {team.name}</span>;
}
```

## Soft deletion

`__isDeleted` is never a database field. It is a flag in the server's answer that tells the front end the entity is deleted. The server deletes the thing and answers with:

```json
{ "id": "task-1", "entityType": "task", "__isDeleted": true }
```

- Nobody removes the entity from the state by hand.
- The registry hook hides the entity. `parse` stores it as a non-enumerable property.
- Lists skip it: `Object.values`, `Object.keys` and `{ ...spread }` don't see it.
- It can still be read by id, so a component that still holds the id does not crash.
- Several deleted entities can come in one answer, nested like any other entity.

## The registry

The store is Zustand's vanilla `createStore`, behind a React context. It needs `zustand` and `fast-deep-equal`.

```tsx
// src/hooks/use-registry.tsx
'use client';
import { EntityType } from '@prisma/client';
import type { TaskType } from '@schemas/models/Task.schema';
import type { UserType } from '@schemas/models/User.schema';
import fastDeepEqual from 'fast-deep-equal';
import { type ReactNode, createContext, useContext, useRef } from 'react';
import { type StoreApi, createStore, useStore } from 'zustand';
import type { BaseEntity } from '../types';

interface Registry {
  [EntityType.user]: Record<UserType['id'], UserType>;
  [EntityType.task]: Record<TaskType['id'], TaskType>;
  parse: (data: unknown) => void;
}

const MAX_DEPTH = 10;

export function getEntitiesFromData(
  data: unknown,
  entities: Partial<{
    [key in EntityType]: Record<BaseEntity['id'], BaseEntity>;
  }> = {},
  depth = 0,
) {
  if (depth > MAX_DEPTH) return entities as Partial<Omit<Registry, 'parse'>>;

  if (Array.isArray(data)) {
    data.forEach((item) => {
      getEntitiesFromData(item, entities, depth + 1);
    });
  } else if (typeof data === 'object' && data !== null) {
    Object.values(data).forEach((value) => {
      getEntitiesFromData(value, entities, depth + 1);
    });
    if ('entityType' in data && 'id' in data) {
      const entityType = data.entityType as EntityType;
      const id = (data as BaseEntity).id;
      entities[entityType] ??= {};
      entities[entityType][id] = data as BaseEntity;
    }
  }
  return entities as Partial<Omit<Registry, 'parse'>>;
}

function createRegistryStore(initialData: {
  users?: UserType[];
  tasks?: TaskType[];
}) {
  const initialEntities = getEntitiesFromData(initialData);

  return createStore<Registry>((set) => ({
    [EntityType.user]: (initialEntities.user ?? {}) as Record<
      UserType['id'],
      UserType
    >,
    [EntityType.task]: (initialEntities.task ?? {}) as Record<
      TaskType['id'],
      TaskType
    >,
    parse: (data) => {
      const entities = getEntitiesFromData(data);
      set((state) => {
        const newState: Record<string, unknown> = {};
        let isChanged = false;
        Object.entries(entities).forEach(([entityType, entityMap]) => {
          const type = entityType as EntityType;
          const descriptors = Object.getOwnPropertyDescriptors(
            state[type] ?? {},
          );
          let areDescriptorsChanged = false;
          Object.values(entityMap).forEach((entity) => {
            const descriptorValue = descriptors[entity.id]?.value;
            const value = { ...descriptorValue, ...entity };
            const isCurrentChanged = !fastDeepEqual(descriptorValue, value);
            descriptors[entity.id] = isCurrentChanged
              ? ({
                  value,
                  configurable: true,
                  writable: false,
                  enumerable: !('__isDeleted' in entity),
                } satisfies PropertyDescriptor)
              : descriptors[entity.id];
            areDescriptorsChanged ||= isCurrentChanged;
          });
          newState[type] = areDescriptorsChanged
            ? Object.defineProperties({}, descriptors)
            : state[type];
          isChanged ||= areDescriptorsChanged;
        });
        return isChanged ? { ...state, ...newState } : state;
      });
    },
  }));
}

const RegistryContext = createContext<StoreApi<Registry> | null>(null);

export function RegistryProvider({
  initialData,
  children,
}: {
  initialData: { users?: UserType[]; tasks?: TaskType[] };
  children: ReactNode;
}) {
  const storeRef = useRef<StoreApi<Registry> | null>(null);
  if (!storeRef.current) {
    storeRef.current = createRegistryStore(initialData);
    const { parse } = storeRef.current.getState();

    // subscribe parse to every answer of your client here
  }

  return (
    <RegistryContext.Provider value={storeRef.current}>
      {children}
    </RegistryContext.Provider>
  );
}

export function useRegistryStore() {
  const store = useContext(RegistryContext);
  if (!store)
    throw new Error('useRegistry must be used within RegistryProvider');
  return store;
}

export function useRegistry<T>(selector: (state: Registry) => T): T {
  return useStore(useRegistryStore(), selector);
}
```

The imports are those of `realtime-kanban`, where `EntityType` and the entity types are generated (see `entity-prisma`). With handwritten types, import them from `src/types.ts`.

How it behaves:

- `getEntitiesFromData` walks any answer down to depth 10. It collects every object that has `id` and `entityType`, nested ones too. It does not change the objects.
- `parse` merges an incoming entity over the stored one, so a partial answer keeps the old fields.
- `parse` compares the merged entity with the stored one by deep equality. An unchanged entity keeps its reference. A type map gets a new reference only when one of its entities changed. If nothing changed, the state stays the same object and nothing renders again.
- A stored entity is read-only (`writable: false`). Change it by sending a new answer through `parse`.

## Every answer goes through `parse`

Every answer of the server is passed to `parse`, whatever the client: a fetch wrapper, an RPC client, a stream, a tool's output. This happens in one place, the hook-up line in `RegistryProvider`. No component calls `parse` for its own request.

With Vovk.ts that one place is `fetcher.onSuccess` (see `entity-vovk`). With another client, use its own success hook.

For data that does not pass through the client, call `parse` on the store itself, for example from an effect:

```ts
const store = useRegistryStore();
store.getState().parse(data);
```

## First data

- Pass the first data as `initialData`. In a server-rendered app, load it on the server and render `<RegistryProvider initialData={{ users, tasks }}>`.
- The first data goes inline to `createStore`. Do not create an empty store and call `parse` after it. Server rendering reads the state from the moment the store was made, so an empty store renders empty HTML.
- Make the store and the subscription in the `useRef` init, not in `useEffect`. Client fetches start after mount, so the subscription is always in place before the first answer comes.

## Reading in components

Wrap every selector in `useShallow` from `zustand/shallow`.

```tsx
// a list
const tasks = useRegistry(useShallow((state) => Object.values(state.task)));

// one entity, by id (pick is from lodash)
const task = useRegistry(
  useShallow((state) =>
    taskId
      ? pick(state.task[taskId], ['title', 'description', 'status', 'userId'])
      : null,
  ),
);

// a related entity, through a branded foreign key (see "Nested data")
const assignee = useRegistry(
  useShallow((state) =>
    pick(state.user[task.userId], ['email', 'fullName', 'imageUrl']),
  ),
);

// ids to objects; the spread copy has no deleted entities, so `in` drops them
const users = useRegistry(
  useShallow(({ user: { ...userReg } }) => userIds.filter((id) => id in userReg).map((id) => userReg[id])),
);
```

- A component takes ids as props (`taskId: TaskType['id'] | null`) and reads the entity itself.
- Read from the registry. Never read from the answer of a call.
- Any client works, as long as its answers go through `parse`.

### With `useQuery`

If the app uses `useQuery` (TanStack Query), let it only start the load and the refetch. Never read its `data`. Read the registry instead. From the kanban board, with a Vovk.ts client:

```tsx
const tasks = useRegistry(useShallow((state) => Object.values(state.task)));

useQuery({
  queryKey: TaskRPC.getTasks.queryKey(),
  queryFn: () => TaskRPC.getTasks(),
});
```

### Writes

A write calls the client. The registry updates by itself, and every component that shows the entity renders again:

```tsx
await TaskRPC.updateTask({ body, params: { id: taskId } });
```

### Optimistic changes

Keep an optimistic change in local state, over the registry data. Drop it when the write ends. The registry then holds the real value.

```tsx
const tasks = useRegistry(useShallow((state) => Object.values(state.task)));
const [optimisticStatus, setOptimisticStatus] = useState<
  Record<string, TaskStatus>
>({});

// on drop
setOptimisticStatus((prev) => ({ ...prev, [taskId]: targetStatus }));

TaskRPC.updateTask({
  body: { status: targetStatus },
  params: { id: taskId },
})
  .then(() => {
    // remove override after success (registry will sync real status)
    setOptimisticStatus((prev) => {
      const copy = { ...prev };
      delete copy[taskId];
      return copy;
    });
  })
  .catch((error) => {
    console.error('Error updating task:', error);
    // revert optimistic change
    setOptimisticStatus((prev) => ({ ...prev, [taskId]: previousStatus }));
  });

// when rendering
const effectiveStatus = optimisticStatus[task.id] ?? task.status;
```

## A new entity

1. Its value in `EntityType` and its type, with a branded `id`: handwritten in `src/types.ts`, or generated (see `entity-prisma`).
2. `src/hooks/use-registry.tsx`: its map in the `Registry` interface.
3. The same file: its first state in `createRegistryStore`, as `[EntityType.blogPost]: (initialEntities.blogPost ?? {}) as Record<...>`.
4. The same file: its key in the `initialData` type, in `createRegistryStore` and in `RegistryProvider`.

## Limits

- The walker stops at depth 10. An entity deeper than that is not found.
- A deleted entity stays in memory, non-enumerable.

## Other store libraries

`getEntitiesFromData` and the `parse` logic work with any store library, for example Jotai or Valtio. Only the store creation and the subscription code change.

Related skills: `entity-prisma` (the database side with Prisma), `entity-vovk` (the server and client glue with Vovk.ts).
