[discord.ts-architecture](../wiki/Home) / UserSelectMenuInteractionModel

# Class: `abstract` UserSelectMenuInteractionModel

Represents Implemenation for

## See

UserSelectMenuInteraction

## Extends

- `AnySelectMenuInteractionModel`

## Implements

- [`IUserSelectMenuInteractionModel`](../wiki/Interface.IUserSelectMenuInteractionModel)

## Constructors

### new UserSelectMenuInteractionModel()

```ts
new UserSelectMenuInteractionModel(
   id: string, 
   deferReply: number, 
   deferReplyEphemeral: boolean): UserSelectMenuInteractionModel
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

[`UserSelectMenuInteractionModel`](../wiki/Class.UserSelectMenuInteractionModel)

#### Overrides

`AnySelectMenuInteractionModel.constructor`

#### Source

[model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts#L22)

## Properties

### component

```ts
readonly component: UserSelectMenuBuilder;
```

The component that is used to create the select menu

#### Implementation of

[`IUserSelectMenuInteractionModel`](../wiki/Interface.IUserSelectMenuInteractionModel).[`component`](../wiki/Interface.IUserSelectMenuInteractionModel#component)

#### Source

[model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts:14](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts#L14)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`IUserSelectMenuInteractionModel`](../wiki/Interface.IUserSelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IUserSelectMenuInteractionModel#deferreply)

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

[`IUserSelectMenuInteractionModel`](../wiki/Interface.IUserSelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IUserSelectMenuInteractionModel#deferreplyephemeral)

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

[`IUserSelectMenuInteractionModel`](../wiki/Interface.IUserSelectMenuInteractionModel).[`id`](../wiki/Interface.IUserSelectMenuInteractionModel#id)

#### Inherited from

`AnySelectMenuInteractionModel.id`

#### Source

[model/BaseInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/BaseInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: UserSelectMenuInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `UserSelectMenuInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IUserSelectMenuInteractionModel`](../wiki/Interface.IUserSelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Interface.IUserSelectMenuInteractionModel#activatedeferredreply)

#### Overrides

`AnySelectMenuInteractionModel.activateDeferredReply`

#### Source

[model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts:47](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts#L47)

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

[`IUserSelectMenuInteractionModel`](../wiki/Interface.IUserSelectMenuInteractionModel).[`canHandle`](../wiki/Interface.IUserSelectMenuInteractionModel#canhandle)

#### Overrides

`AnySelectMenuInteractionModel.canHandle`

#### See

UserSelectMenuInteraction

#### Source

[model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts:33](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts#L33)

***

### handle()

```ts
abstract handle(interaction: UserSelectMenuInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `UserSelectMenuInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IUserSelectMenuInteractionModel`](../wiki/Interface.IUserSelectMenuInteractionModel).[`handle`](../wiki/Interface.IUserSelectMenuInteractionModel#handle)

#### Overrides

`AnySelectMenuInteractionModel.handle`

#### See

UserSelectMenuInteraction was received

#### Source

[model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts:41](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/UserSelectMenuInteractionModel.ts#L41)
