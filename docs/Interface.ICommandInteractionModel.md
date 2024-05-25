[discord.ts-architecture](../wiki/Home) / ICommandInteractionModel

# Interface: ICommandInteractionModel

Represents one SlashCommand and should be implemented by custom implementation (overriding the handle method).
See

## See

CommandInteractionModel for a abstract base class

## Extends

- `IBaseInteractionModel`

## Extended by

- [`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel)

## Properties

### Ready?

```ts
optional readonly Ready: Promise<any>;
```

A Promise that should be resolved when the command is ready to be used

#### Memberof

ICommandInteractionModel

#### Source

[model/abstractions/ICommandInteractionModel.ts:40](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L40)

***

### allowedRoles?

```ts
optional readonly allowedRoles: RoleResolvable[];
```

The roles that are allowed to use the command

#### Memberof

ICommandInteractionModel

#### Source

[model/abstractions/ICommandInteractionModel.ts:32](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L32)

***

### command

```ts
readonly command: string;
```

The command used in Discord

#### Memberof

ICommandInteractionModel

#### Source

[model/abstractions/ICommandInteractionModel.ts:16](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L16)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Inherited from

`IBaseInteractionModel.deferReply`

#### Source

[model/abstractions/IBaseInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IBaseInteractionModel.ts#L17)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Inherited from

`IBaseInteractionModel.deferReplyEphemeral`

#### Source

[model/abstractions/IBaseInteractionModel.ts:24](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IBaseInteractionModel.ts#L24)

***

### description

```ts
readonly description: string;
```

The description of the command (not more then 120 characters)

#### Memberof

ICommandInteractionModel

#### Source

[model/abstractions/ICommandInteractionModel.ts:24](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L24)

***

### id

```ts
readonly id: string;
```

The custom-id for this interaction

#### Inherited from

`IBaseInteractionModel.id`

#### Source

[model/abstractions/IBaseInteractionModel.ts:10](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IBaseInteractionModel.ts#L10)

***

### slashCommandBuilder

```ts
readonly slashCommandBuilder: SlashCommandBuilder;
```

The builder used for this command

#### Memberof

ICommandInteractionModel

#### Source

[model/abstractions/ICommandInteractionModel.ts:48](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L48)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: ChatInputCommandInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Interface.IAutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `ChatInputCommandInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Overrides

`IBaseInteractionModel.activateDeferredReply`

#### Source

[model/abstractions/ICommandInteractionModel.ts:60](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L60)

***

### canHandle()

```ts
canHandle(requestedId: string, interaction: Interaction): boolean
```

Checks if the given interaction can be handled by this interactionModel
meaning if the id is the same and the interaction is assigned to this interactionModel

#### Parameters

• **requestedId**: `string`

the id of the interaction

• **interaction**: `Interaction`

the interaction to check

#### Returns

`boolean`

#### Inherited from

`IBaseInteractionModel.canHandle`

#### Source

[model/abstractions/IBaseInteractionModel.ts:32](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IBaseInteractionModel.ts#L32)

***

### checkPermissions()

```ts
checkPermissions(interaction: ChatInputCommandInteraction<CacheType>): Promise<boolean>
```

Checks if the given command is allowed to be executed by the user

#### Parameters

• **interaction**: `ChatInputCommandInteraction`\<`CacheType`\>

the Interaction received

#### Returns

`Promise`\<`boolean`\>

true if the user has Permission to execute the command

#### Source

[model/abstractions/ICommandInteractionModel.ts:67](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L67)

***

### handle()

```ts
handle(interaction: ChatInputCommandInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `ChatInputCommandInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Overrides

`IBaseInteractionModel.handle`

#### See

ChatInputCommandInteraction was received

#### Source

[model/abstractions/ICommandInteractionModel.ts:54](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L54)
