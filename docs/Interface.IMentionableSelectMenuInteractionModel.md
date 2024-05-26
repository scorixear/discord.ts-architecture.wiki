[discord.ts-architecture](../wiki/Home) / IMentionableSelectMenuInteractionModel

# Interface: IMentionableSelectMenuInteractionModel

Represents one MentionableSelectInteraction and should be implemented by custom implementation (overriding the handle method).
See

## See

MentionableSelectMenuInteractionModel for a abstract base class

## Extends

- `IAnySelectMenuInteractionModel`

## Properties

### component

```ts
readonly component: MentionableSelectMenuBuilder;
```

The component that is used to create the select menu

#### Source

[model/abstractions/SelectMenuInterationModels/IMentionableSelectMenuInteractionModel.ts:12](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/SelectMenuInterationModels/IMentionableSelectMenuInteractionModel.ts#L12)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Inherited from

`IAnySelectMenuInteractionModel.deferReply`

#### Source

[model/abstractions/IBaseInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IBaseInteractionModel.ts#L17)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Inherited from

`IAnySelectMenuInteractionModel.deferReplyEphemeral`

#### Source

[model/abstractions/IBaseInteractionModel.ts:24](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IBaseInteractionModel.ts#L24)

***

### id

```ts
readonly id: string;
```

The custom-id for this interaction

#### Inherited from

`IAnySelectMenuInteractionModel.id`

#### Source

[model/abstractions/IBaseInteractionModel.ts:10](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IBaseInteractionModel.ts#L10)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: MentionableSelectMenuInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Interface.IAutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `MentionableSelectMenuInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Overrides

`IAnySelectMenuInteractionModel.activateDeferredReply`

#### Source

[model/abstractions/SelectMenuInterationModels/IMentionableSelectMenuInteractionModel.ts:24](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/SelectMenuInterationModels/IMentionableSelectMenuInteractionModel.ts#L24)

***

### canHandle()

```ts
canHandle(requestedId: string, interaction: Interaction): boolean
```

Checks if the given interaction can be handled by this interactionModel
meaning if the id is the same and the interaction is assigned to this interactionModel

#### Parameters

• **requestedId**: `string`

the id of the interaction

• **interaction**: `Interaction`

the interaction to check

#### Returns

`boolean`

#### Inherited from

`IAnySelectMenuInteractionModel.canHandle`

#### Source

[model/abstractions/IBaseInteractionModel.ts:32](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IBaseInteractionModel.ts#L32)

***

### handle()

```ts
handle(interaction: MentionableSelectMenuInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `MentionableSelectMenuInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Overrides

`IAnySelectMenuInteractionModel.handle`

#### See

MentionableSelectMenuInteraction was received

#### Source

[model/abstractions/SelectMenuInterationModels/IMentionableSelectMenuInteractionModel.ts:18](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/SelectMenuInterationModels/IMentionableSelectMenuInteractionModel.ts#L18)
