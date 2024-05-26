[discord.ts-architecture](../wiki/Home) / StringSelectMenuInteractionModel

# Class: `abstract` StringSelectMenuInteractionModel

Represents Implemenation for

## See

StringSelectMenuInteraction

## Extends

- `AnySelectMenuInteractionModel`

## Implements

- [`IStringSelectMenuInteractionModel`](../wiki/Interface.IStringSelectMenuInteractionModel)

## Constructors

### new StringSelectMenuInteractionModel()

```ts
new StringSelectMenuInteractionModel(
   id: string, 
   deferReply: number, 
   deferReplyEphemeral: boolean): StringSelectMenuInteractionModel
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

[`StringSelectMenuInteractionModel`](../wiki/Class.StringSelectMenuInteractionModel)

#### Overrides

`AnySelectMenuInteractionModel.constructor`

#### Source

[model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts#L22)

## Properties

### component

```ts
readonly component: StringSelectMenuBuilder;
```

The component that is used to create the select menu

#### Implementation of

[`IStringSelectMenuInteractionModel`](../wiki/Interface.IStringSelectMenuInteractionModel).[`component`](../wiki/Interface.IStringSelectMenuInteractionModel#component)

#### Source

[model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts:14](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts#L14)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`IStringSelectMenuInteractionModel`](../wiki/Interface.IStringSelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IStringSelectMenuInteractionModel#deferreply)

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

[`IStringSelectMenuInteractionModel`](../wiki/Interface.IStringSelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IStringSelectMenuInteractionModel#deferreplyephemeral)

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

[`IStringSelectMenuInteractionModel`](../wiki/Interface.IStringSelectMenuInteractionModel).[`id`](../wiki/Interface.IStringSelectMenuInteractionModel#id)

#### Inherited from

`AnySelectMenuInteractionModel.id`

#### Source

[model/BaseInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/BaseInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: StringSelectMenuInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `StringSelectMenuInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IStringSelectMenuInteractionModel`](../wiki/Interface.IStringSelectMenuInteractionModel).[`activateDeferredReply`](../wiki/Interface.IStringSelectMenuInteractionModel#activatedeferredreply)

#### Overrides

`AnySelectMenuInteractionModel.activateDeferredReply`

#### Source

[model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts:47](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts#L47)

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

[`IStringSelectMenuInteractionModel`](../wiki/Interface.IStringSelectMenuInteractionModel).[`canHandle`](../wiki/Interface.IStringSelectMenuInteractionModel#canhandle)

#### Overrides

`AnySelectMenuInteractionModel.canHandle`

#### See

StringSelectMenuInteraction

#### Source

[model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts:33](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts#L33)

***

### handle()

```ts
abstract handle(interaction: StringSelectMenuInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `StringSelectMenuInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IStringSelectMenuInteractionModel`](../wiki/Interface.IStringSelectMenuInteractionModel).[`handle`](../wiki/Interface.IStringSelectMenuInteractionModel#handle)

#### Overrides

`AnySelectMenuInteractionModel.handle`

#### See

StringSelectMenuInteraction was received

#### Source

[model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts:41](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/StringSelectMenuInteractionModel.ts#L41)
