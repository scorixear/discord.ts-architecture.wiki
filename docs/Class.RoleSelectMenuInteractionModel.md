[discord.ts-architecture](../wiki/Home) / RoleSelectMenuInteractionModel

# Class: `abstract` RoleSelectMenuInteractionModel

Represents Implemenation for

## See

RoleSelectMenuInteraction

## Extends

- [`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel)

## Implements

- [`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel)

## Constructors

### new RoleSelectMenuInteractionModel()

```ts
new RoleSelectMenuInteractionModel(
   id: string, 
   deferReply: number, 
   deferReplyEphemeral: boolean): RoleSelectMenuInteractionModel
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

[`RoleSelectMenuInteractionModel`](../wiki/Class.RoleSelectMenuInteractionModel)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`constructor`](../wiki/Class.AnySelectMenuInteractionModel#constructors)

#### Source

[model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts#L17)

## Properties

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Memberof

AnySelectMenuInteractionModel

#### Implementation of

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IRoleSelectMenuInteractionModel#deferreply)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`deferReply`](../wiki/Class.AnySelectMenuInteractionModel#deferreply)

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

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IRoleSelectMenuInteractionModel#deferreplyephemeral)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Class.AnySelectMenuInteractionModel#deferreplyephemeral)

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

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`id`](../wiki/Interface.IRoleSelectMenuInteractionModel#id)

#### Inherited from

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`id`](../wiki/Class.AnySelectMenuInteractionModel#id)

#### Source

[model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/AnySelectMenuInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: RoleSelectMenuInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AnySelectMenuInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `RoleSelectMenuInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Interface.IRoleSelectMenuInteractionModel#activatedeferredreply)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Class.AnySelectMenuInteractionModel#activatedeferredreply)

#### Source

[model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts:31](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts#L31)

***

### handle()

```ts
abstract handle(interaction: RoleSelectMenuInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `RoleSelectMenuInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`handle`](../wiki/Interface.IRoleSelectMenuInteractionModel#handle)

#### Overrides

[`AnySelectMenuInteractionModel`](../wiki/Class.AnySelectMenuInteractionModel).[`handle`](../wiki/Class.AnySelectMenuInteractionModel#handle)

#### See

RoleSelectMenuInteraction was received

#### Source

[model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts:25](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts#L25)
