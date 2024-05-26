[discord.ts-architecture](../wiki/Home) / RoleSelectMenuInteractionModel

# Class: `abstract` RoleSelectMenuInteractionModel

Represents Implemenation for

## See

RoleSelectMenuInteraction

## Extends

- `AnySelectMenuInteractionModel`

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

`AnySelectMenuInteractionModel.constructor`

#### Source

[model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts#L22)

## Properties

### component

```ts
readonly component: RoleSelectMenuBuilder;
```

The component that is used to create the select menu

#### Implementation of

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`component`](../wiki/Interface.IRoleSelectMenuInteractionModel#component)

#### Source

[model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts:14](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts#L14)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IRoleSelectMenuInteractionModel#deferreply)

#### Inherited from

`AnySelectMenuInteractionModel.deferReply`

#### Source

[model/BaseInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/BaseInteractionModel.ts#L22)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Implementation of

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IRoleSelectMenuInteractionModel#deferreplyephemeral)

#### Inherited from

`AnySelectMenuInteractionModel.deferReplyEphemeral`

#### Source

[model/BaseInteractionModel.ts:29](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/BaseInteractionModel.ts#L29)

***

### id

```ts
readonly id: string;
```

The custom-id for this interaction

#### Memberof

BaseInteractionModel

#### Implementation of

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`id`](../wiki/Interface.IRoleSelectMenuInteractionModel#id)

#### Inherited from

`AnySelectMenuInteractionModel.id`

#### Source

[model/BaseInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/BaseInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: RoleSelectMenuInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `RoleSelectMenuInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Interface.IRoleSelectMenuInteractionModel#activatedeferredreply)

#### Overrides

`AnySelectMenuInteractionModel.activateDeferredReply`

#### Source

[model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts:47](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts#L47)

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

[`IRoleSelectMenuInteractionModel`](../wiki/Interface.IRoleSelectMenuInteractionModel).[`canHandle`](../wiki/Interface.IRoleSelectMenuInteractionModel#canhandle)

#### Overrides

`AnySelectMenuInteractionModel.canHandle`

#### See

RoleSelectMenuInteraction

#### Source

[model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts:33](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts#L33)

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

`AnySelectMenuInteractionModel.handle`

#### See

RoleSelectMenuInteraction was received

#### Source

[model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts:41](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/RoleSelectMenuInteractionModel.ts#L41)
