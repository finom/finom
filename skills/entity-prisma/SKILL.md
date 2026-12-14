---
name: entity-prisma
description: The database side of an entity-based app with Prisma and prisma-zod-generator. Every model carries `id` and `entityType`, ids are branded, Zod schemas are generated, and a delete answers with `__isDeleted`. Load before adding or changing a Prisma model, the Prisma client setup, or a service that reads or deletes rows.
---

# Entity database with Prisma

Every entity has an `id` and an `entityType`. This skill makes every Prisma model and every row it returns follow that rule.

## Files

```
prisma/schema.prisma                        models, the EntityType enum, /// @zod comments
prisma/zod-generator.config.json
prisma/generated/                           gitignored: client/ and schemas/
src/types.ts                                BaseEntity, Tombstone
src/constants.ts                            BASE_FIELDS, BASE_KEYS
src/lib/prisma.ts                           the Prisma client and its extensions
```

## Models

Every model starts with the same four fields, in this order: `id`, `entityType`, `createdAt`, `updatedAt`.

```prisma
model Task {
  /// @zod.brand<'task'>()
  id         String     @id @default(uuid())
  /// @zod.custom.use(z.literal('task'))
  entityType EntityType @default(task)
  /// @zod.meta({ description: "Timestamp when the task was created", examples: ["2023-01-01T00:00:00.000Z"] })
  createdAt  DateTime   @default(now())
  /// @zod.meta({ description: "Timestamp when the task was last updated", examples: ["2023-01-01T00:00:00.000Z"] })
  updatedAt  DateTime   @default(now()) @updatedAt

  /// @zod.meta({ examples: ["Implement authentication"], description: "Title of the task" })
  title      String
  /// @zod.meta({ examples: ["Implement user authentication using JWT"], description: "Description of the task" })
  description String
  /// @zod.meta({ examples: ["TODO"], description: "Status of the task" })
  status     TaskStatus @default(TODO)
  /// @zod.brand<'user'>().meta({ examples: ["a3bb189e-8bf9-3888-9912-ace4e6543002"], description: "ID of the user who owns the task" })
  userId     String

  user       User       @relation(fields: [userId], references: [id], onDelete: Cascade)
}

enum EntityType {
  user
  task
}
```

- Give `EntityType` one value per model: the entity name in the singular. Use camelCase (`user`, `task`, `blogPost`) unless the project needs another style, for example `blog_post` when another part of the system is in Python.
- Set the `entityType` default to the model's own value. Make its Zod type that literal with `/// @zod.custom.use(z.literal('task'))`.
- Brand `id` with the entity name: `/// @zod.brand<'task'>()`.
- Brand a foreign key with the name of the entity it points to: `userId` gets `/// @zod.brand<'user'>()`. Mixing ids of two entity types is then a compile error.
- Give every public field `/// @zod.meta({ examples, description })`.
- Leave relation fields without a comment.

## Generated Zod schemas

```prisma
generator client {
  provider = "prisma-client-js"
  output   = "./generated/client"
}

generator zod {
  provider      = "prisma-zod-generator"
  config   = "./zod-generator.config.json"
}
```

```json
// prisma/zod-generator.config.json
{
  "mode": "minimal",
  "pureModels": true,
  "jsonSchemaCompatible": true,
  "variants": {
    "pure": { "enabled": true },
    "input": { "enabled": false },
    "result": { "enabled": false }
  }
}
```

```json
// tsconfig.json, compilerOptions.paths
"@/*": ["./src/*"],
"@schemas/*": ["./prisma/generated/schemas/*"],
"@prisma/*": ["./prisma/generated/client/*"]
```

```json
// package.json scripts
"predev": "npm run generate && prisma migrate deploy",
"prebuild": "npm run generate && prisma migrate deploy",
"generate": "prisma generate"
```

If Vovk.ts is used, `generate` is `prisma generate && vovk generate`.

Import the schemas and types from `@schemas/index` (`TaskSchema`, `TaskType`) and `EntityType` from `@prisma/client`. Type ids as `TaskType['id']`, never as `string`.

These generated types replace the handwritten types of `entity-state`.

## Base fields

```ts
// src/types.ts
import type { EntityType } from '@prisma/client';

export interface BaseEntity {
  id: string;
  createdAt: string | Date;
  updatedAt: string | Date;
  entityType: EntityType;
}

// the answer of a delete
export type Tombstone<T extends BaseEntity> = Pick<T, 'id' | 'entityType'> & { __isDeleted: true };
```

```ts
// src/constants.ts
import type { BaseEntity } from './types';

export const BASE_FIELDS = {
  id: true,
  entityType: true,
  createdAt: true,
  updatedAt: true,
} as const satisfies { readonly [key in keyof BaseEntity]: true };

export const BASE_KEYS = Object.keys(BASE_FIELDS) as (keyof BaseEntity)[];
```

- Build input schemas with `BASE_FIELDS`. A create body is `TaskSchema.omit(BASE_FIELDS)`. An update body is `TaskSchema.omit(BASE_FIELDS).partial()`.
- Drop the base fields from an entity object with `BASE_KEYS` and lodash: `omit(entity, BASE_KEYS)`.

## The Prisma client

Services reach the database through one extended Prisma client. Two extensions make every row match the generated schemas.

```ts
// src/lib/prisma.ts
import { PrismaClient } from '@prisma/client';

export const prisma = new PrismaClient()
  .$extends({
    name: 'timestamps',
    result: {
      $allModels: {
        createdAt: { compute: (data: { createdAt: Date }) => data.createdAt.toISOString() },
        updatedAt: { compute: (data: { updatedAt: Date }) => data.updatedAt.toISOString() },
      },
    },
  })
  .$extends({
    name: 'deleted',
    query: {
      $allModels: {
        async $allOperations({ operation, args, query }) {
          const result = await query(args);
          // the answer of a delete carries the flag
          if (operation === 'delete' && result && 'entityType' in result) Object.assign(result, { __isDeleted: true });
          return result;
        },
      },
    },
  });
```

- `timestamps` turns `createdAt` and `updatedAt` into ISO strings.
- `deleted` adds `__isDeleted: true` to the answer of every `delete`.

If Vovk.ts is used, the example app keeps this client in `src/modules/database/database-service.ts` as `DatabaseService.prisma`.

## Deletes

Delete with `select: { id: true, entityType: true }`. The answer is then a tombstone: `{ id, entityType, __isDeleted: true }`.

```ts
// src/modules/task/task-service.ts
import type { TaskType } from '@schemas/index';
import { prisma } from '@/lib/prisma';
import type { Tombstone } from '@/types';

export const deleteTask = (id: TaskType['id']) =>
  prisma.task.delete({
    where: { id },
    select: { id: true, entityType: true },
  }) as unknown as Promise<Tombstone<TaskType>>;
```

Prisma's types don't know `__isDeleted`, so cast the result with `as unknown as`.

Delete related rows one by one, even when the database deletes them by cascade. Then the answer holds a tombstone for each of them. Deleting a user deletes its tasks first and returns all tombstones in one answer:

```ts
// src/modules/user/user-service.ts
import type { TaskType, UserType } from '@schemas/index';
import { prisma } from '@/lib/prisma';
import type { Tombstone } from '@/types';
import { deleteTask } from '../task/task-service';

export const deleteUser = async (id: UserType['id']) => {
  const tasksToDelete = await prisma.task.findMany({
    where: { userId: id },
    select: { id: true },
  });

  return Object.assign(
    {
      tasks: await Promise.all(
        tasksToDelete.map((t) => deleteTask(t.id as TaskType['id'])),
      ),
    },
    await prisma.user.delete({
      where: { id },
      select: { id: true, entityType: true },
    }),
  ) as unknown as Tombstone<UserType> & { tasks: Tombstone<TaskType>[] };
};
```

If Vovk.ts is used, the example app writes these as static methods of `TaskService` and `UserService`. It types the id and the result from the controller: `VovkParams<typeof TaskController.deleteTask>['id']` and `VovkOutput<typeof TaskController.deleteTask>` (see `entity-vovk`).

## Soft deletion

`__isDeleted` is never a database field. The row is deleted. The answer carries `__isDeleted: true`, added by the `deleted` extension above. The flag tells the front end that the entity is deleted. The registry of `entity-state` then makes it non-enumerable, so lists skip it. No code removes it from the client state by hand.

## A new entity

1. `prisma/schema.prisma`: the model with the four base fields, the `/// @zod` comments, and its value in `EntityType`.
2. Run `npm run generate`, then create a migration with `prisma migrate dev`.
3. Its type and schema now come from `@schemas/index`.

Related skills: `entity-state` (the client registry that reads these answers), `entity-vovk` (procedures and the client, if Vovk.ts is used).
