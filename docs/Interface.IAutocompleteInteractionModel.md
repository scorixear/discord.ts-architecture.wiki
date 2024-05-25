[discord.ts-architecture](../wiki/Home) / IAutocompleteInteractionModel

# Interface: IAutocompleteInteractionModel

Represents one AutocompleteInteraction and should be implemented by custom implementation (overriding the handleAutocomplete method).
See

## See

AutocompleteInteractionModel for a abstract base class

## Extends

- [`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel)

## Properties

### Ready?

```ts
optional readonly Ready: Promise<any>;
```

A Promise that should be resolved when the command is ready to be used

#### Memberof

ICommandInteractionModel

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`Ready`](../wiki/Interface.ICommandInteractionModel#ready)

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

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`allowedRoles`](../wiki/Interface.ICommandInteractionModel#allowedroles)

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

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`command`](../wiki/Interface.ICommandInteractionModel#command)

#### Source

[model/abstractions/ICommandInteractionModel.ts:16](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L16)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`deferReply`](../wiki/Interface.ICommandInteractionModel#deferreply)

#### Source

[model/abstractions/IBaseInteractionModel.ts:17](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IBaseInteractionModel.ts#L17)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.ICommandInteractionModel#deferreplyephemeral)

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

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`description`](../wiki/Interface.ICommandInteractionModel#description)

#### Source

[model/abstractions/ICommandInteractionModel.ts:24](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L24)

***

### id

```ts
readonly id: string;
```

The custom-id for this interaction

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`id`](../wiki/Interface.ICommandInteractionModel#id)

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

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`slashCommandBuilder`](../wiki/Interface.ICommandInteractionModel#slashcommandbuilder)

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

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`activateDeferredReply`](../wiki/Interface.ICommandInteractionModel#activatedeferredreply)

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

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`canHandle`](../wiki/Interface.ICommandInteractionModel#canhandle)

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

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`checkPermissions`](../wiki/Interface.ICommandInteractionModel#checkpermissions)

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

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`handle`](../wiki/Interface.ICommandInteractionModel#handle)

#### See

ChatInputCommandInteraction was received

#### Source

[model/abstractions/ICommandInteractionModel.ts:54](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/ICommandInteractionModel.ts#L54)

***

### handleAutocomplete()

```ts
handleAutocomplete(interaction: AutocompleteInteraction<CacheType>): Promise<void>
```

Called when AutocompleteInteraction was received

#### Parameters

• **interaction**: `AutocompleteInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Source

[model/abstractions/IAutocompleteInteractionModel.ts:13](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/abstractions/IAutocompleteInteractionModel.ts#L13)
