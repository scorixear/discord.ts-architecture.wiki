[discord.ts-architecture](../wiki/Home) / AutocompleteInteractionModel

# Class: `abstract` AutocompleteInteractionModel

Extends the CommandInteractionMOdel with an AutocompleteInteraction handler

## Extends

- [`CommandInteractionModel`](../wiki/Class.CommandInteractionModel)

## Implements

- [`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel)

## Constructors

### new AutocompleteInteractionModel()

```ts
new AutocompleteInteractionModel(
   command: string, 
   description: string, 
   options: any[], 
   deferReply: undefined | number, 
   deferReplyEphemeral: boolean, 
   allowedRoles?: RoleResolvable[]): AutocompleteInteractionModel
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

[`AutocompleteInteractionModel`](../wiki/Class.AutocompleteInteractionModel)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`constructor`](../wiki/Class.CommandInteractionModel#constructors)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`Ready`](../wiki/Interface.IAutocompleteInteractionModel#ready)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`Ready`](../wiki/Class.CommandInteractionModel#ready)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`allowedRoles`](../wiki/Interface.IAutocompleteInteractionModel#allowedroles)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`allowedRoles`](../wiki/Class.CommandInteractionModel#allowedroles)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`command`](../wiki/Interface.IAutocompleteInteractionModel#command)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`command`](../wiki/Class.CommandInteractionModel#command)

#### Source

[model/CommandInteractionModel.ts:38](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L38)

***

### deferReply?

```ts
optional readonly deferReply: number;
```

The amount of milliseconds to defer the reply if no reply was already made. If undefined, does not defer reply

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`deferReply`](../wiki/Interface.IAutocompleteInteractionModel#deferreply)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`deferReply`](../wiki/Class.CommandInteractionModel#deferreply)

#### Source

[model/BaseInteractionModel.ts:22](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/BaseInteractionModel.ts#L22)

***

### deferReplyEphemeral?

```ts
optional readonly deferReplyEphemeral: boolean;
```

If true, will defer reply as ephemeral, making the reply ephemeral aswell

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`deferReplyEphemeral`](../wiki/Interface.IAutocompleteInteractionModel#deferreplyephemeral)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`deferReplyEphemeral`](../wiki/Class.CommandInteractionModel#deferreplyephemeral)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`description`](../wiki/Interface.IAutocompleteInteractionModel#description)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`description`](../wiki/Class.CommandInteractionModel#description)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`id`](../wiki/Interface.IAutocompleteInteractionModel#id)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`id`](../wiki/Class.CommandInteractionModel#id)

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

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`interactionHandler`](../wiki/Class.CommandInteractionModel#interactionhandler)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`slashCommandBuilder`](../wiki/Interface.IAutocompleteInteractionModel#slashcommandbuilder)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`slashCommandBuilder`](../wiki/Class.CommandInteractionModel#slashcommandbuilder)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`activateDeferredReply`](../wiki/Interface.IAutocompleteInteractionModel#activatedeferredreply)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`activateDeferredReply`](../wiki/Class.CommandInteractionModel#activatedeferredreply)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`canHandle`](../wiki/Interface.IAutocompleteInteractionModel#canhandle)

#### Overrides

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`canHandle`](../wiki/Class.CommandInteractionModel#canhandle)

#### See

AutocompleteInteraction

#### Source

[model/AutocompleteInteractionModel.ts:18](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/AutocompleteInteractionModel.ts#L18)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`checkPermissions`](../wiki/Interface.IAutocompleteInteractionModel#checkpermissions)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`checkPermissions`](../wiki/Class.CommandInteractionModel#checkpermissions)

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

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`handle`](../wiki/Interface.IAutocompleteInteractionModel#handle)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`handle`](../wiki/Class.CommandInteractionModel#handle)

#### See

ChatInputCommandInteraction was received

#### Source

[model/CommandInteractionModel.ts:145](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/CommandInteractionModel.ts#L145)

***

### handleAutocomplete()

```ts
abstract handleAutocomplete(interaction: AutocompleteInteraction<CacheType>): Promise<void>
```

Called when AutocompleteInteraction was received

#### Parameters

• **interaction**: `AutocompleteInteraction`\<`CacheType`\>

the interaction received

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`handleAutocomplete`](../wiki/Interface.IAutocompleteInteractionModel#handleautocomplete)

#### Source

[model/AutocompleteInteractionModel.ts:26](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/model/AutocompleteInteractionModel.ts#L26)
