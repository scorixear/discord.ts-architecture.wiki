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

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L17)

## Properties

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IMentionableSelectMenuInteractionModel#deferreply)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`deferReply`](../wiki/Class.AnySelectMenuInteractionModel#deferreply)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:23](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L23)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IMentionableSelectMenuInteractionModel#deferreplyephemeral)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Class.AnySelectMenuInteractionModel#deferreplyephemeral)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:31](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L31)

***

### id

```ts
id: string;
```

The custom-id for this interaction (actual custom-id can be longer, only start is checked)

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`id`](../wiki/Interface.IMentionableSelectMenuInteractionModel#id)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`id`](../wiki/Class.AnySelectMenuInteractionModel#id)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: MentionableSelectMenuInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AnySelectMenuInteractionModel#deferreply) timeframe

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

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:31](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L31)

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

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:25](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L25)
