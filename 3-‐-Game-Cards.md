Game cards are used by players to build decks that can be used to duel other players. A card definition contains all the required information to create a functional card, including: indexes (UID, type, faction), display details (text, image, model), keywords/effects, and attributes.

Cards must be created using the data interface below.
```
/** data interface for defining a card */
export interface CardDataObject {
  //indexing
  type:CARD_TYPE; //card type
  faction:CARD_FACTION_TYPE;   //faction type
  id:CARD_DATA_ID; //unique id for this card
  //display text
  name:string; //in-game display name
  desc:string; //in-game display desc
  //display 2D
  sheetData:CardSheetDataObject; //card image draw details
  //display 3D
  objPath:string; //object location
  //cost for playing card
  cardCost:number;
  //all effects associated with this card
  cardKeywordEffects:CardKeywordEffectsDataObject[];
  //specific attributes per card type
  cardAttributes:CardSpellDataObject|
    CardCharacterDataObject|
    CardTerrainDataObject;
}
```

Here is a breakdown of what each parameter does:
- type [enum]:  This defines if a card is a spell(CARD_TYPE.SPELL), character(CARD_TYPE.CHARACTER) or terrain(CARD_TYPE.TERRAIN) card.
- faction [enum]: We define a card’s faction in the same way we define its type. For example a neutral card would be denoted as such: - CARD_FACTION_TYPE.NEUTRAL. Other factions include: FIRE, ELECTRIC, ICE and VOID.
- id [enum]: Here we want to link this to the card data id we created above so for Heal we would put: CARD_DATA_ID.SPELL_HEAL,.
- name [string]: This is what will appear at the top of the card inspection window in the deck manager and should be a string.
- desc [string]:  This is what will appear at the bottom of the card inspection window in the deck manager and should describe what the card does.
- sheetData [enum, vector, vector]: If you want your card to have an icon you will need to either add one to one of the pre-existing sheets using a photo editing software or create your own sheet and link it the same way “SHEET_SPELLS, SHEET_CHARACTER_DEMO, SHEET_CHARACTER_GOLEM,SHEET_TERRAIN,” have been created inside of the “tcg-card-texture-data.ts” file. More details regarding icon sheets can be found in its corresponding section.
- objPath [string]: Any card that has some sort of animation or model associated with it needs to have a path to the .glb file specified. 
- cardCost [number]: Here is where the amount of mana a card costs to play is set.
- cardKeywordEffects [enum, number, number]: This is where we set what effects your card are going to have(if any). When setting effects we can draw upon any of the effects listed in the “tcg-keyword-data.ts” file. Custom keywords can also be added in the “tcg-keyword-data.ts” in the same manner as creating a card. For each keyword/effect, the id of the effect needs to be given as well as the strength of the effect and for how many turns the effect will last.
- cardAttributes: Appended data describing additional detail for the card’s data, depending on the type of card. For object indexing purposes, the ‘type’ attribute will always be the same value as the card’s type.

For SPELL cards the following parameters are expected:
- targetOwner [enum]: This determines which side of the board the card can be played on and is displayed as such: CARD_TARGETING_OWNER.ENEMY. Importantly ”ENEMY” can be swapped out for ALL, ANY or ALLY.
- targetType [enum]: This determines the targeting type for a card (whether it can be played on an occupied slot or not).
- targetCount [number]: The number of spaces the card can can target is set here

For CHARACTER cards the following parameters are expected:
- unitHealth [number]: character’s starting health value
- unitAttack [number]: character’s starting attack value
- unitArmour [number]: character’s starting armour value
For TERRAIN cards no additional parameters are required.

## Example
As an example, we are going to walk through the creation of a Rock Toss Spell card. This spell will inflict damage and stun an enemy unit when cast.

The first step in creating a new card is to add a new unique ID that card will be referenced by. This is done inside of the “tcg-card-data.ts” by adding a new element to the CARD_DATA_ID enum. This UID will be used to reference your new card throughout the framework, so it is best to make it readable/explicit.
```
/** listing of all card IDs */
export enum CARD_DATA_ID {
  . . .
  SPELL_ROCK_TOSS, //our new spell
  . . .
}
```

‘SPELL_ROCK_TOSS’ is the unique ID that will be used for our new card, it can be placed anywhere in CARD_DATA_ID.

The next step in creating the Rock Toss Spell card is defining a new card data entry in the “export const CardData:CardDataObject[]“  module. Shown below is an example of how this card would be formatted.
```
/** listing of all cards included in the game */
export const CardData:CardDataObject[] = [
 . . .
 { //damages & stuns an enemy unit
   //indexing
   type:CARD_TYPE.SPELL,
   faction:CARD_FACTION_TYPE.NEUTRAL,
   id:CARD_DATA_ID.SPELL_ROCK_TOSS,
   //display text
   name:"Rock Toss",
   desc:"Hurls a boulder at a target damaging and stunning it.",
   //display 2D
   sheetData:{ id:TEXTURE_SHEET_CARDS.SHEET_SPELLS, posX: 0, posY: 0 },
   //display 3D
   objPath:"models/tcg-framework/card-spells/spell-rock-toss.glb",
   //cost of playing card
   cardCost:1,
   //effects
   cardKeywordEffects:[
      { id:CARD_KEYWORD_ID.DAMAGE_STRIKE, strength:3, duration:0 },
      { id:CARD_KEYWORD_ID.ACTIVITY_MOD_EXHAUST, strength:1, duration:0 },
    ],
    //type-specific cards
    cardAttributes:{
      //type
      type:CARD_TYPE.SPELL,
      //targeting
      targetOwner:CARD_TARGETING_OWNER.ENEMY,
      targetType:CARD_TARGETING_TYPE.SLOT_OCCUPIED,
      targetCount:1,
    }
  },
  . . .
];
```