[discord.ts-architecture](../wiki/Home) / AnySelectMenuInteractionModel

# Class: `abstract` AnySelectMenuInteractionModel

Represents Implemenation for

## See

AnySelectMenuInteraction

## Extends

- `BaseInteractionModel`

## Extended by

- [`ChannelSelectMenuInteractionModel`](../wiki/Class.ChannelSelectMenuInteractionModel)
- [`MentionableSelectMenuInteractionModel`](../wiki/Class.MentionableSelectMenuInteractionModel)
- [`RoleSelectMenuInteractionModel`](../wiki/Class.RoleSelectMenuInteractionModel)
- [`StringSelectMenuInteractionModel`](../wiki/Class.StringSelectMenuInteractionModel)
- [`UserSelectMenuInteractionModel`](../wiki/Class.UserSelectMenuInteractionModel)

## Implements

- [`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel)

## Constructors

### new AnySelectMenuInteractionModel()

```ts
new AnySelectMenuInteractionModel(
   id: string, 
   deferReply: number, 
   deferReplyEphemeral: boolean): AnySelectMenuInteractionModel
```

Default constructor

#### Parameters

• **id**: `string`

the custom-id for this interaction (actual custom-id can be longer, check is done wiht startsWith())

• **deferReply**: `number`= `2000`

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

• **deferReplyEphemeral**: `boolean`= `true`

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Returns

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel)

#### Overrides

`BaseInteractionModel.constructor`

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:19](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L19)

## Properties

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IAnySelectMenuInteractionModel#deferreply)

#### Inherited from

`BaseInteractionModel.deferReply`

#### Source

[model/BaseInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/BaseInteractionModel.ts#L22)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IAnySelectMenuInteractionModel#deferreplyephemeral)

#### Inherited from

`BaseInteractionModel.deferReplyEphemeral`

#### Source

[model/BaseInteractionModel.ts:29](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/BaseInteractionModel.ts#L29)

***

### id

```ts
readonly id: string;
```

The custom-id for this interaction

#### Memberof

BaseInteractionModel

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`id`](../wiki/Interface.IAnySelectMenuInteractionModel#id)

#### Inherited from

`BaseInteractionModel.id`

#### Source

[model/BaseInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/BaseInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: AnySelectMenuInteraction): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `AnySelectMenuInteraction`

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Interface.IAnySelectMenuInteractionModel#activatedeferredreply)

#### Overrides

`BaseInteractionModel.activateDeferredReply`

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:43](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L43)

***

### canHandle()

```ts
canHandle(requestedId: string, interaction: Interaction): boolean
```

Checks if the given interaction can be handled by this select menu model
meaning if the id is the same and the interaction is a

#### Parameters

• **requestedId**: `string`

the id of the interaction

• **interaction**: `Interaction`

the interaction to check

#### Returns

`boolean`

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`canHandle`](../wiki/Interface.IAnySelectMenuInteractionModel#canhandle)

#### Overrides

`BaseInteractionModel.canHandle`

#### See

AnySelectMenuInteraction

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:29](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L29)

***

### handle()

```ts
abstract handle(interaction: AnySelectMenuInteraction): Promise<void>
```

Called when

#### Parameters

• **interaction**: `AnySelectMenuInteraction`

the interaction received

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`handle`](../wiki/Interface.IAnySelectMenuInteractionModel#handle)

#### Overrides

`BaseInteractionModel.handle`

#### See

AnySelectMenuInteraction was received

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:37](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L37)
