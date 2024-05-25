[discord.ts-architecture](../wiki/Home) / InteractionHandler

# Class: InteractionHandler

Initializes InteractionModels, pushs them to specified guilds
and handles the 'interactionCreate' event [link to event callback needed]

## Constructors

### new InteractionHandler()

```ts
new InteractionHandler(
   commandInteractions: ICommandInteractionModel[], 
   buttonInteractions: IButtonInteractionModel[], 
   selectMenuInteraction: IAnySelectMenuInteractionModel[], 
   afterConstruct: (models: ICommandInteractionModel[]) => void): InteractionHandler
```

#### Parameters

• **commandInteractions**: [`ICommandInteractionModel`](../wiki/Interface.ICommandInteractionModel)[]

The CommandInteractionModels the Interactionhandler will listen for

• **buttonInteractions**: [`IButtonInteractionModel`](../wiki/Interface.IButtonInteractionModel)[]= `[]`

The ButtoninteractionModels the InteractionHandler will listen for [default empty]

• **selectMenuInteraction**: [`IAnySelectMenuInteractionModel`](../wiki/Interface.IAnySelectMenuInteractionModel)[]= `[]`

The SelectMenuInteractionModels the InteractionHandler will listen for [default empty]

• **afterConstruct**= `undefined`

A callback that is called after the InteractionHandler has constructed all CommandInteractions

#### Returns

[`InteractionHandler`](../wiki/Class.InteractionHandler)

#### Source

[handlers/interactionHandler.ts:52](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/handlers/interactionHandler.ts#L52)

## Properties

### buttonInteractions

```ts
buttonInteractions: IButtonInteractionModel[];
```

A map of

#### Memberof

InteractionHandler

#### Source

[handlers/interactionHandler.ts:31](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/handlers/interactionHandler.ts#L31)

***

### commandInteractions

```ts
commandInteractions: ICommandInteractionModel[];
```

A list of

#### Memberof

InteractionHandler

#### Source

[handlers/interactionHandler.ts:43](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/handlers/interactionHandler.ts#L43)

***

### selectMenuInteractions

```ts
selectMenuInteractions: IAnySelectMenuInteractionModel[];
```

A map of

#### Memberof

InteractionHandler

#### Source

[handlers/interactionHandler.ts:37](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/handlers/interactionHandler.ts#L37)

## Methods

### activateInteractionCreate()

```ts
activateInteractionCreate(discordHandler: DiscordHandler): void
```

Activates the interactionCreate event for the given discordHandler

#### Parameters

• **discordHandler**: [`DiscordHandler`](../wiki/Class.DiscordHandler)

the discordHandler to activate the event for

#### Returns

`void`

#### Source

[handlers/interactionHandler.ts:133](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/handlers/interactionHandler.ts#L133)

***

### handle()

```ts
handle(interaction: Interaction): Promise<void>
```

Handles all InteractionTypes.
This method needs to be called from a custom Eventhandler
for the 'interactionCreate' event.

Has an Exception try catch around the actual Interaction Handle.

#### Parameters

• **interaction**: `Interaction`

the Interaction received

#### Returns

`Promise`\<`void`\>

#### Source

[handlers/interactionHandler.ts:147](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/handlers/interactionHandler.ts#L147)

***

### init()

```ts
init(
   discordToken: string, 
   clientId: string, 
   discordHandler: DiscordHandler, 
   commandGuildIds?: string[], 
notCommandGuildIds?: string[]): Promise<void>
```

Waits for all CommandInteraction Read and the pushes all Commands to the specified
guilds or all if undefined, excluding all guilds defined in notCommandGuildIds.

#### Parameters

• **discordToken**: `string`

The token to communicate with the REST api

• **clientId**: `string`

the client id to communicate with the REST api

• **discordHandler**: [`DiscordHandler`](../wiki/Class.DiscordHandler)

the discordHandler used to login and create the client

• **commandGuildIds?**: `string`[]

the guilds that are getting all commands pushed to [default undefined => all guilds]

• **notCommandGuildIds?**: `string`[]

the guilds that are excluded from all commands [default undefined => no exclude]

#### Returns

`Promise`\<`void`\>

#### Source

[handlers/interactionHandler.ts:74](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/handlers/interactionHandler.ts#L74)

***

### instanceOf()

```ts
private instanceOf<T>(object: any): object is T
```

#### Type parameters

• **T**

#### Parameters

• **object**: `any`

#### Returns

`object is T`

#### Source

[handlers/interactionHandler.ts:185](https://github.com/scorixear/discord.ts-architecture/blob/b8193d8e0edc4ee072be5b13a389553f147d2d12/src/handlers/interactionHandler.ts#L185)
