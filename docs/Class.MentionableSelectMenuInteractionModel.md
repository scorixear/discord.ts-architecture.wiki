[discord.ts-architecture](../wiki/Home) / MentionableSelectMenuInteractionModel

# Class: `abstract` MentionableSelectMenuInteractionModel

Represents Implemenation for

## See

MentionableSelectMenuInteraction

## Extends

- `AnySelectMenuInteractionModel`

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

`AnySelectMenuInteractionModel.constructor`

#### Source

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L22)

## Properties

### component

```ts
readonly component: MentionableSelectMenuBuilder;
```

The component that is used to create the select menu

#### Implementation of

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`component`](../wiki/Interface.IMentionableSelectMenuInteractionModel#component)

#### Source

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:14](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L14)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`deferReply`](../wiki/Interface.IMentionableSelectMenuInteractionModel#deferreply)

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

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IMentionableSelectMenuInteractionModel#deferreplyephemeral)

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

[`IMentionableSelectMenuInteractionModel`](../wiki/Interface.IMentionableSelectMenuInteractionModel).[`id`](../wiki/Interface.IMentionableSelectMenuInteractionModel#id)

#### Inherited from

`AnySelectMenuInteractionModel.id`

#### Source

[model/BaseInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/BaseInteractionModel.ts#L15)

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

`AnySelectMenuInteractionModel.activateDeferredReply`

#### Source

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:47](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L47)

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

`AnySelectMenuInteractionModel.canHandle`

#### See

MentionableSelectMenuInteraction

#### Source

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:33](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L33)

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

`AnySelectMenuInteractionModel.handle`

#### See

MentionableSelectMenuInteraction was received

#### Source

[model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts:41](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/SelectMenuInteractionModels/MentionableSelectMenuInteractionModel.ts#L41)
