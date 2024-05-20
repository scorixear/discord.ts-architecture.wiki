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
optional Ready: Promise<any>;
```

A Promise that should be resolved when the command is ready to be used

#### Memberof

ICommandInteractionModel

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`Ready`](../wiki/Interface.ICommandInteractionModel#ready)

#### Source

[model/abstractions/ICommandInteractionModel.ts:56](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L56)

***

### allowedRoles?

```ts
optional allowedRoles: RoleResolvable[];
```

The roles that are allowed to use the command

#### Memberof

ICommandInteractionModel

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`allowedRoles`](../wiki/Interface.ICommandInteractionModel#allowedroles)

#### Source

[model/abstractions/ICommandInteractionModel.ts:49](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L49)

***

### category

```ts
category: string;
```

The category of the command

#### Memberof

ICommandInteractionModel

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`category`](../wiki/Interface.ICommandInteractionModel#category)

#### Source

[model/abstractions/ICommandInteractionModel.ts:35](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L35)

***

### command

```ts
command: string;
```

The command used in Discord

#### Memberof

ICommandInteractionModel

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`command`](../wiki/Interface.ICommandInteractionModel#command)

#### Source

[model/abstractions/ICommandInteractionModel.ts:14](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L14)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`deferReply`](../wiki/Interface.ICommandInteractionModel#deferreply)

#### Source

[model/abstractions/ICommandInteractionModel.ts:71](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L71)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.ICommandInteractionModel#deferreplyephemeral)

#### Source

[model/abstractions/ICommandInteractionModel.ts:78](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L78)

***

### description

```ts
description: string;
```

The description of the command (not more then 120 characters)

#### Memberof

ICommandInteractionModel

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`description`](../wiki/Interface.ICommandInteractionModel#description)

#### Source

[model/abstractions/ICommandInteractionModel.ts:21](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L21)

***

### example

```ts
example: string;
```

An example how to use the command

#### Memberof

ICommandInteractionModel

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`example`](../wiki/Interface.ICommandInteractionModel#example)

#### Source

[model/abstractions/ICommandInteractionModel.ts:28](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L28)

***

### slashCommandBuilder

```ts
slashCommandBuilder: SlashCommandBuilder;
```

The builder used for this command

#### Memberof

ICommandInteractionModel

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`slashCommandBuilder`](../wiki/Interface.ICommandInteractionModel#slashcommandbuilder)

#### Source

[model/abstractions/ICommandInteractionModel.ts:63](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L63)

***

### usage

```ts
usage: string;
```

The usage of the command

#### Memberof

ICommandInteractionModel

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`usage`](../wiki/Interface.ICommandInteractionModel#usage)

#### Source

[model/abstractions/ICommandInteractionModel.ts:42](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L42)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: ChatInputCommandInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Interface.ICommandInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `ChatInputCommandInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Inherited from

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`activateDeferredReply`](../wiki/Interface.ICommandInteractionModel#activatedeferredreply)

#### Source

[model/abstractions/ICommandInteractionModel.ts:90](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L90)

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

[model/abstractions/ICommandInteractionModel.ts:97](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L97)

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

[model/abstractions/ICommandInteractionModel.ts:84](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/ICommandInteractionModel.ts#L84)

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

[model/abstractions/IAutocompleteInteractionModel.ts:13](https://github.com/scorixear/discord.ts-architecture/blob/e5fbdf7238e77ce7ff52f5cb9c8070d496bca9d8/src/model/abstractions/IAutocompleteInteractionModel.ts#L13)
