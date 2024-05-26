[discord.ts-architecture](../wiki/Home) / ButtonInteractionModel

# Class: `abstract` ButtonInteractionModel

Represents a Button Interaction and should be extended by custom implementation (overriding the handle method).

## Extends

- `BaseInteractionModel`

## Implements

- [`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel)

## Constructors

### new ButtonInteractionModel()

```ts
new ButtonInteractionModel(
   id: string, 
   deferReply: undefined | number, 
   deferReplyEphemeral: boolean): ButtonInteractionModel
```

Default constructor

#### Parameters

• **id**: `string`

the custom-id for this interaction (actual custom-id can be longer, check is done wiht startsWith())

• **deferReply**: `undefined` \| `number`= `2000`

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

• **deferReplyEphemeral**: `boolean`= `true`

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Returns

[`ButtonInteractionModel`](../wiki/Class.ButtonInteractionModel)

#### Overrides

`BaseInteractionModel.constructor`

#### Source

[model/ButtonInteractionModel.ts:25](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/ButtonInteractionModel.ts#L25)

## Properties

### component

```ts
readonly component: ButtonBuilder;
```

The button builder used to create buttons for this interaction

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`component`](../wiki/Interface.IButtonInteractionModel#component)

#### Source

[model/ButtonInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/ButtonInteractionModel.ts#L17)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`deferReply`](../wiki/Interface.IButtonInteractionModel#deferreply)

#### Inherited from

`BaseInteractionModel.deferReply`

#### Source

[model/BaseInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/BaseInteractionModel.ts#L22)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IButtonInteractionModel#deferreplyephemeral)

#### Inherited from

`BaseInteractionModel.deferReplyEphemeral`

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

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`id`](../wiki/Interface.IButtonInteractionModel#id)

#### Inherited from

`BaseInteractionModel.id`

#### Source

[model/BaseInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/BaseInteractionModel.ts#L15)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: ButtonInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `ButtonInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`activateDeferredReply`](../wiki/Interface.IButtonInteractionModel#activatedeferredreply)

#### Overrides

`BaseInteractionModel.activateDeferredReply`

#### Source

[model/ButtonInteractionModel.ts:50](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/ButtonInteractionModel.ts#L50)

***

### canHandle()

```ts
canHandle(requestedId: string, interaction: Interaction): boolean
```

Checks if the given interaction can be handled by this button
meaning if the id is the same and the interaction is a

#### Parameters

• **requestedId**: `string`

the id of the interaction

• **interaction**: `Interaction`

the interaction to check

#### Returns

`boolean`

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`canHandle`](../wiki/Interface.IButtonInteractionModel#canhandle)

#### Overrides

`BaseInteractionModel.canHandle`

#### See

ButtonInteraction

#### Source

[model/ButtonInteractionModel.ts:36](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/ButtonInteractionModel.ts#L36)

***

### handle()

```ts
abstract handle(interaction: ButtonInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `ButtonInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`handle`](../wiki/Interface.IButtonInteractionModel#handle)

#### Overrides

`BaseInteractionModel.handle`

#### See

ButtonInteraction was received

#### Source

[model/ButtonInteractionModel.ts:44](https://github.com/scorixear/discord.ts-architecture/blob/7cd9cebe449a522cfa429f43930c16ebd22a3b41/src/model/ButtonInteractionModel.ts#L44)
