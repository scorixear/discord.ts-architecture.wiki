[discord.ts-architecture](../wiki/Home) / ChannelSelectMenuInteractionModel

# Class: `abstract` ChannelSelectMenuInteractionModel

Represents Implemenation for

## See

ChannelSelectMenuInteraction

## Extends

- [`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel)

## Implements

- [`IChannelSelectMenuInteractionModel`](../wiki/Interface.IChannelSelectMenuInteractionModel)

## Constructors

### new ChannelSelectMenuInteractionModel()

```ts
new ChannelSelectMenuInteractionModel(
   id: string, 
   deferReply: number, 
   deferReplyEphemeral: boolean): ChannelSelectMenuInteractionModel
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

[`ChannelSelectMenuInteractionModel`](../wiki/Class.ChannelSelectMenuInteractionModel)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`constructor`](../wiki/Class.AnySelectMenuInteractionModel#constructors)

#### Source

[model/SelectMenuInteractionModels/ChannelSelectMenuInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/5656ad6864964d332d389a2573386dabb16a800f/src/model/SelectMenuInteractionModels/ChannelSelectMenuInteractionModel.ts#L17)

## Properties

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IChannelSelectMenuInteractionModel`](../wiki/Interface.IChannelSelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IChannelSelectMenuInteractionModel#deferreply)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`deferReply`](../wiki/Class.AnySelectMenuInteractionModel#deferreply)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:23](https://github.com/scorixear/discord.ts-architecture/blob/5656ad6864964d332d389a2573386dabb16a800f/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L23)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IChannelSelectMenuInteractionModel`](../wiki/Interface.IChannelSelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IChannelSelectMenuInteractionModel#deferreplyephemeral)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Class.AnySelectMenuInteractionModel#deferreplyephemeral)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:31](https://github.com/scorixear/discord.ts-architecture/blob/5656ad6864964d332d389a2573386dabb16a800f/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L31)

***

### id

```ts
id: string;
```

The custom-id for this interaction (actual custom-id can be longer, only start is checked)

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IChannelSelectMenuInteractionModel`](../wiki/Interface.IChannelSelectMenuInteractionModel).[`id`](../wiki/Interface.IChannelSelectMenuInteractionModel#id)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`id`](../wiki/Class.AnySelectMenuInteractionModel#id)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/5656ad6864964d332d389a2573386dabb16a800f/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: ChannelSelectMenuInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AnySelectMenuInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `ChannelSelectMenuInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IChannelSelectMenuInteractionModel`](../wiki/Interface.IChannelSelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Interface.IChannelSelectMenuInteractionModel#activatedeferredreply)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Class.AnySelectMenuInteractionModel#activatedeferredreply)

#### Source

[model/SelectMenuInteractionModels/ChannelSelectMenuInteractionModel.ts:31](https://github.com/scorixear/discord.ts-architecture/blob/5656ad6864964d332d389a2573386dabb16a800f/src/model/SelectMenuInteractionModels/ChannelSelectMenuInteractionModel.ts#L31)

***

### handle()

```ts
abstract handle(interaction: ChannelSelectMenuInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `ChannelSelectMenuInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IChannelSelectMenuInteractionModel`](../wiki/Interface.IChannelSelectMenuInteractionModel).[`handle`](../wiki/Interface.IChannelSelectMenuInteractionModel#handle)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`handle`](../wiki/Class.AnySelectMenuInteractionModel#handle)

#### See

ChannelSelectMenuInteraction was received

#### Source

[model/SelectMenuInteractionModels/ChannelSelectMenuInteractionModel.ts:25](https://github.com/scorixear/discord.ts-architecture/blob/5656ad6864964d332d389a2573386dabb16a800f/src/model/SelectMenuInteractionModels/ChannelSelectMenuInteractionModel.ts#L25)
