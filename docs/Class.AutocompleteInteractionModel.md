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
   example: string, 
   category: string, 
   usage: string, 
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

• **example**: `string`

An example how to use the command

• **category**: `string`

The category of the command

• **usage**: `string`

The usage of the command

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

[model/CommandInteractionModel.ts:112](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L112)

## Properties

### Ready?

```ts
optional Ready: Promise<any>;
```

A Promise that should be resolved when the command is ready to be used

#### Memberof

CommandInteractionModel

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`Ready`](../wiki/Interface.IAutocompleteInteractionModel#ready)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`Ready`](../wiki/Class.CommandInteractionModel#ready)

#### Source

[model/CommandInteractionModel.ts:76](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L76)

***

### allowedRoles?

```ts
optional allowedRoles: RoleResolvable[];
```

The roles that are allowed to use the command

#### Memberof

CommandInteractionModel

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`allowedRoles`](../wiki/Interface.IAutocompleteInteractionModel#allowedroles)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`allowedRoles`](../wiki/Class.CommandInteractionModel#allowedroles)

#### Source

[model/CommandInteractionModel.ts:69](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L69)

***

### category

```ts
category: string;
```

The category of the command

#### Memberof

CommandInteractionModel

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`category`](../wiki/Interface.IAutocompleteInteractionModel#category)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`category`](../wiki/Class.CommandInteractionModel#category)

#### Source

[model/CommandInteractionModel.ts:55](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L55)

***

### command

```ts
command: string;
```

The command used in Discord

#### Memberof

CommandInteractionModel

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`command`](../wiki/Interface.IAutocompleteInteractionModel#command)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`command`](../wiki/Class.CommandInteractionModel#command)

#### Source

[model/CommandInteractionModel.ts:34](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L34)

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

[model/CommandInteractionModel.ts:91](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L91)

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

[model/CommandInteractionModel.ts:98](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L98)

***

### description

```ts
description: string;
```

The description of the command (not more then 120 characters)

#### Memberof

CommandInteractionModel

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`description`](../wiki/Interface.IAutocompleteInteractionModel#description)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`description`](../wiki/Class.CommandInteractionModel#description)

#### Source

[model/CommandInteractionModel.ts:41](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L41)

***

### example

```ts
example: string;
```

An example how to use the command

#### Memberof

CommandInteractionModel

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`example`](../wiki/Interface.IAutocompleteInteractionModel#example)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`example`](../wiki/Class.CommandInteractionModel#example)

#### Source

[model/CommandInteractionModel.ts:48](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L48)

***

### slashCommandBuilder

```ts
slashCommandBuilder: SlashCommandBuilder;
```

The builder used for this command

#### Memberof

CommandInteractionModel

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`slashCommandBuilder`](../wiki/Interface.IAutocompleteInteractionModel#slashcommandbuilder)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`slashCommandBuilder`](../wiki/Class.CommandInteractionModel#slashcommandbuilder)

#### Source

[model/CommandInteractionModel.ts:83](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L83)

***

### usage

```ts
usage: string;
```

The usage of the command

#### Memberof

CommandInteractionModel

#### Implementation of

[`IAutocompleteInteractionModel`](../wiki/Interface.IAutocompleteInteractionModel).[`usage`](../wiki/Interface.IAutocompleteInteractionModel#usage)

#### Inherited from

[`CommandInteractionModel`](../wiki/Class.CommandInteractionModel).[`usage`](../wiki/Class.CommandInteractionModel#usage)

#### Source

[model/CommandInteractionModel.ts:62](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L62)

## Methods

### activateDeferredReply()

```ts
activateDeferredReply(interaction: ChatInputCommandInteraction<CacheType>): void
```

Calls a deferred reply if the interaction was not replied to / deferred in the given [deferReply](../wiki/Class.CommandInteractionModel#deferreply) timeframe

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

[model/CommandInteractionModel.ts:171](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L171)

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

[model/CommandInteractionModel.ts:190](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L190)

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

[model/CommandInteractionModel.ts:165](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/CommandInteractionModel.ts#L165)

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

[model/AutocompleteInteractionModel.ts:16](https://github.com/scorixear/discord.ts-architecture/blob/c062ea57b6828cf3da3e168047d991143f4bd97d/src/model/AutocompleteInteractionModel.ts#L16)
