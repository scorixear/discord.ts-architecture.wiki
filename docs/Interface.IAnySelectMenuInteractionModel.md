[discord.ts-architecture](../wiki/Home) / IAnySelectMenuInteractionModel

# Interface: IAnySelectMenuInteractionModel

Represents one SelectMenuInteraction and should be implemented by custom implementation (overriding the handle method).
See

## See

AnySelectMenuInteractionModel for a abstract base class

## Extends

- `IBaseInteractionModel`

## Extended by

- [`IChannelSelectMenuInteractionModel`](../wiki/Interface.IChannelSelectMenuInteractionModel)
- [`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel)
- [`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel)
- [`IStringSelectMenuInteractionModel`](../wiki/Interface.IStringSelectMenuInteractionModel)
- [`IUserSelectMenuInteractionModel`](../wiki/Interface.IUserSelectMenuInteractionModel)

## Properties

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Inherited from

`IBaseInteractionModel.deferReply`

#### Source

[model/abstractions/IBaseInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IBaseInteractionModel.ts#L17)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Inherited from

`IBaseInteractionModel.deferReplyEphemeral`

#### Source

[model/abstractions/IBaseInteractionModel.ts:24](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IBaseInteractionModel.ts#L24)

***

### id

```ts
readonly id: string;
```

The custom-id for this interaction

#### Inherited from

`IBaseInteractionModel.id`

#### Source

[model/abstractions/IBaseInteractionModel.ts:10](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IBaseInteractionModel.ts#L10)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: AnySelectMenuInteraction): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Interface.IAutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `AnySelectMenuInteraction`

the interaction to activate deferred reply for

#### Returns

`void`

#### Overrides

`IBaseInteractionModel.activateDeferredReply`

#### Source

[model/abstractions/SelectMenuInterationModels/IAnySelectMenuInteractionModel.ts:18](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/SelectMenuInterationModels/IAnySelectMenuInteractionModel.ts#L18)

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

[model/abstractions/IBaseInteractionModel.ts:32](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IBaseInteractionModel.ts#L32)

***

### handle()

```ts
handle(interaction: AnySelectMenuInteraction): Promise<void>
```

Called when

#### Parameters

• **interaction**: `AnySelectMenuInteraction`

the interaction received

#### Returns

`Promise`\<`void`\>

#### Overrides

`IBaseInteractionModel.handle`

#### See

AnySelectMenuInteraction was received

#### Source

[model/abstractions/SelectMenuInterationModels/IAnySelectMenuInteractionModel.ts:13](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/SelectMenuInterationModels/IAnySelectMenuInteractionModel.ts#L13)
