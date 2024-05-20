[discord.ts-architecture](../wiki/Home) / ButtonInteractionModel

# Class: `abstract` ButtonInteractionModel

Represents a Button Interaction and should be extended by custom implementation (overriding the handle method).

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

#### Source

[model/ButtonInteractionModel.ts:37](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/ButtonInteractionModel.ts#L37)

## Properties

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`deferReply`](../wiki/Interface.IButtonInteractionModel#deferreply)

#### Source

[model/ButtonInteractionModel.ts:23](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/ButtonInteractionModel.ts#L23)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IButtonInteractionModel#deferreplyephemeral)

#### Source

[model/ButtonInteractionModel.ts:30](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/ButtonInteractionModel.ts#L30)

***

### id

```ts
id: string;
```

The custom-id for this interaction (actual custom-id can be longer, only start is checked)

#### Memberof

ButtonInteractionModel

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`id`](../wiki/Interface.IButtonInteractionModel#id)

#### Source

[model/ButtonInteractionModel.ts:16](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/ButtonInteractionModel.ts#L16)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: ButtonInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.ButtonInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `ButtonInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel).[`activateDeferredReply`](../wiki/Interface.IButtonInteractionModel#activatedeferredreply)

#### Source

[model/ButtonInteractionModel.ts:53](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/ButtonInteractionModel.ts#L53)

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

#### See

ButtonInteraction was received

#### Source

[model/ButtonInteractionModel.ts:47](https://github.com/scorixear/discord.ts-architecture/blob/7ff74d7cd54fbb9e0e66afe496fa4448fa0c7e7e/src/model/ButtonInteractionModel.ts#L47)
