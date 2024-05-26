[discord.ts-architecture](../wiki/Home) / IButtonInteractionModel

# Interface: IButtonInteractionModel

Represents a Button Interaction and should be implemented by custom implementation (overriding the handle method).
See

## See

ButtonInteractionModel for a abstract base class

## Extends

- `IBaseInteractionModel`

## Properties

### component

```ts
readonly component: ButtonBuilder;
```

The component that is used to create the button

#### Memberof

IButtonInteractionModel

#### Source

[model/abstractions/IButtonInteractionModel.ts:16](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IButtonInteractionModel.ts#L16)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Inherited from

`IBaseInteractionModel.deferReply`

#### Source

[model/abstractions/IBaseInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IBaseInteractionModel.ts#L17)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Inherited from

`IBaseInteractionModel.deferReplyEphemeral`

#### Source

[model/abstractions/IBaseInteractionModel.ts:24](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IBaseInteractionModel.ts#L24)

***

### id

```ts
readonly id: string;
```

The custom-id for this interaction

#### Inherited from

`IBaseInteractionModel.id`

#### Source

[model/abstractions/IBaseInteractionModel.ts:10](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IBaseInteractionModel.ts#L10)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: ButtonInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Interface.IAutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `ButtonInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Overrides

`IBaseInteractionModel.activateDeferredReply`

#### Source

[model/abstractions/IButtonInteractionModel.ts:27](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IButtonInteractionModel.ts#L27)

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

`IBaseInteractionModel.canHandle`

#### Source

[model/abstractions/IBaseInteractionModel.ts:32](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IBaseInteractionModel.ts#L32)

***

### handle()

```ts
handle(interaction: ButtonInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `ButtonInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Overrides

`IBaseInteractionModel.handle`

#### See

ButtonInteraction was received

#### Source

[model/abstractions/IButtonInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/abstractions/IButtonInteractionModel.ts#L22)
