[discord.ts-architecture](../wiki/Home) / MentionableSelectMenuInteractionModel

# Class: `abstract` MentionableSelectMenuInteractionModel

Represents Implemenation for

## See

MentionableSelectMenuInteraction

## Extends

- [`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel)

## Implements

- [`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel)

## Constructors

### new MentionableSelectMenuInteractionModel()

```ts
new MentionableSelectMenuInteractionModel(
   id: string, 
   deferReply: number, 
   deferReplyEphemeral: boolean): MentionableSelectMenuInteractionModel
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

[`MentionableSelectMenuInteractionModel`](../wiki/Class.MentionableSelectMenuInteractionModel)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`constructor`](../wiki/Class.AnySelectMenuInteractionModel#constructors)

#### Source

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L17)

## Properties

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IMentionableSelectMenuInteractionModel#deferreply)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`deferReply`](../wiki/Class.AnySelectMenuInteractionModel#deferreply)

#### Source

[model/BaseInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/BaseInteractionModel.ts#L22)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Implementation of

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IMentionableSelectMenuInteractionModel#deferreplyephemeral)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Class.AnySelectMenuInteractionModel#deferreplyephemeral)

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

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`id`](../wiki/Interface.IMentionableSelectMenuInteractionModel#id)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`id`](../wiki/Class.AnySelectMenuInteractionModel#id)

#### Source

[model/BaseInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/BaseInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: MentionableSelectMenuInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `MentionableSelectMenuInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Interface.IMentionableSelectMenuInteractionModel#activatedeferredreply)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Class.AnySelectMenuInteractionModel#activatedeferredreply)

#### Source

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:41](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L41)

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

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`canHandle`](../wiki/Interface.IMentionableSelectMenuInteractionModel#canhandle)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`canHandle`](../wiki/Class.AnySelectMenuInteractionModel#canhandle)

#### See

MentionableSelectMenuInteraction

#### Source

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:27](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L27)

***

### handle()

```ts
abstract handle(interaction: MentionableSelectMenuInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `MentionableSelectMenuInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`handle`](../wiki/Interface.IMentionableSelectMenuInteractionModel#handle)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`handle`](../wiki/Class.AnySelectMenuInteractionModel#handle)

#### See

MentionableSelectMenuInteraction was received

#### Source

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:35](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L35)
