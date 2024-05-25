[discord.ts-architecture](../wiki/Home) / CommandInteractionModel

# Class: `abstract` CommandInteractionModel

Represents one SlashCommand and should be extended by custom implementation (overriding the handle method).

## Extends

- `BaseInteractionModel`

## Extended by

- [`AutocompleteInteractionModel`](../wiki/Class.AutocompleteInteractionModel)

## Implements

- [`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel)

## Constructors

### new CommandInteractionModel()

```ts
new CommandInteractionModel(
   command: string, 
   description: string, 
   options: any[], 
   deferReply: undefined | number, 
   deferReplyEphemeral: boolean, 
   allowedRoles?: RoleResolvable[]): CommandInteractionModel
```

Constructs the command

#### Parameters

• **command**: `string`

The command used in Discord

• **description**: `string`

The description of the command (not more then 120 characters)

• **options**: `any`[]

The SlashComandOptions used in this command

• **deferReply**: `undefined` \| `number`= `2000`

The amount of milliseconds to defer th reply if no reply was already made. If undefined, does not defer reply

• **deferReplyEphemeral**: `boolean`= `false`

If true, will defer reply as ephemeral, maki9ng the reply ephemeral aswell

• **allowedRoles?**: `RoleResolvable`[]

the roles that are allowed to use the command

#### Returns

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel)

#### Overrides

`BaseInteractionModel.constructor`

#### Source

[model/CommandInteractionModel.ts:89](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L89)

## Properties

### Ready?

```ts
optional readonly Ready: Promise<any>;
```

A Promise that should be resolved when the command is ready to be used

#### Memberof

CommandInteractionModel

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`Ready`](../wiki/Interface.ICommandInteractionModel#ready)

#### Source

[model/CommandInteractionModel.ts:62](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L62)

***

### allowedRoles?

```ts
optional readonly allowedRoles: RoleResolvable[];
```

The roles that are allowed to use the command

#### Memberof

CommandInteractionModel

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`allowedRoles`](../wiki/Interface.ICommandInteractionModel#allowedroles)

#### Source

[model/CommandInteractionModel.ts:54](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L54)

***

### command

```ts
readonly command: string;
```

The command used in Discord

#### Memberof

CommandInteractionModel

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`command`](../wiki/Interface.ICommandInteractionModel#command)

#### Source

[model/CommandInteractionModel.ts:38](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L38)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`deferReply`](../wiki/Interface.ICommandInteractionModel#deferreply)

#### Inherited from

`BaseInteractionModel.deferReply`

#### Source

[model/BaseInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/BaseInteractionModel.ts#L22)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.ICommandInteractionModel#deferreplyephemeral)

#### Inherited from

`BaseInteractionModel.deferReplyEphemeral`

#### Source

[model/BaseInteractionModel.ts:29](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/BaseInteractionModel.ts#L29)

***

### description

```ts
readonly description: string;
```

The description of the command (not more then 120 characters)

#### Memberof

CommandInteractionModel

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`description`](../wiki/Interface.ICommandInteractionModel#description)

#### Source

[model/CommandInteractionModel.ts:46](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L46)

***

### id

```ts
readonly id: string;
```

The custom-id for this interaction

#### Memberof

BaseInteractionModel

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`id`](../wiki/Interface.ICommandInteractionModel#id)

#### Inherited from

`BaseInteractionModel.id`

#### Source

[model/BaseInteractionModel.ts:15](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/BaseInteractionModel.ts#L15)

***

### interactionHandler

```ts
protected interactionHandler: null | InteractionHandler = null;
```

The interaction handler that is used to handle the interaction

#### Memberof

CommandInteractionModel

#### Source

[model/CommandInteractionModel.ts:78](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L78)

***

### slashCommandBuilder

```ts
readonly slashCommandBuilder: SlashCommandBuilder;
```

The builder used for this command

#### Memberof

CommandInteractionModel

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`slashCommandBuilder`](../wiki/Interface.ICommandInteractionModel#slashcommandbuilder)

#### Source

[model/CommandInteractionModel.ts:70](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L70)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: ChatInputCommandInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.AutocompleteInteractionModel#deferreply) timeframe

#### Parameters

• **interaction**: `ChatInputCommandInteraction`\<`CacheType`\>

the interaction to activate deferred reply for

#### Returns

`void`

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`activateDeferredReply`](../wiki/Interface.ICommandInteractionModel#activatedeferredreply)

#### Overrides

`BaseInteractionModel.activateDeferredReply`

#### Source

[model/CommandInteractionModel.ts:151](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L151)

***

### canHandle()

```ts
canHandle(requestedId: string, interaction: Interaction): boolean
```

Checks if the given interaction can be handled by this command
meaning if the id is the same and the interaction is a

#### Parameters

• **requestedId**: `string`

the id of the interaction

• **interaction**: `Interaction`

the interaction to check

#### Returns

`boolean`

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`canHandle`](../wiki/Interface.ICommandInteractionModel#canhandle)

#### Overrides

`BaseInteractionModel.canHandle`

#### See

ChatInputCommandInteraction

#### Source

[model/CommandInteractionModel.ts:137](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L137)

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

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`checkPermissions`](../wiki/Interface.ICommandInteractionModel#checkpermissions)

#### Source

[model/CommandInteractionModel.ts:170](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L170)

***

### handle()

```ts
abstract handle(interaction: ChatInputCommandInteraction<CacheType>): Promise<void>
```

Called when

#### Parameters

• **interaction**: `ChatInputCommandInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel).[`handle`](../wiki/Interface.ICommandInteractionModel#handle)

#### Overrides

`BaseInteractionModel.handle`

#### See

ChatInputCommandInteraction was received

#### Source

[model/CommandInteractionModel.ts:145](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L145)
