[discord.ts-architecture](../wiki/Home) / AnySelectMenuInteractionModel

# Class: `abstract` AnySelectMenuInteractionModel

Represents Implemenation for

## See

AnySelectMenuInteraction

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

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:39](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L39)

## Properties

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IAnySelectMenuInteractionModel#deferreply)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:23](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L23)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IAnySelectMenuInteractionModel#deferreplyephemeral)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:31](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L31)

***

### id

```ts
id: string;
```

The custom-id for this interaction (actual custom-id can be longer, only start is checked)

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`id`](../wiki/Interface.IAnySelectMenuInteractionModel#id)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: AnySelectMenuInteraction): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AnySelectMenuInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `AnySelectMenuInteraction`

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Interface.IAnySelectMenuInteractionModel#activatedeferredreply)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:55](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L55)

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

#### See

AnySelectMenuInteraction was received

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:49](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L49)
