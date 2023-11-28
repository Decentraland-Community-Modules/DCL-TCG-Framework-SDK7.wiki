Deck managers are used by players to manage their decks (add/remove cards, save/load decks) and view card details (keywords/effects/stats). Unless you are controlling card allocation and deck management behind the scenes, it is important to provide players with access to a deck manager in your scene.

In the game scene, deck managers activate when a player approaches them. When active, the deck manager’s left panel displays details for the currently selected card, the middle panel provides a listing of all cards available in the scene (with a variety of view filters), and the right side provides an interface for saving/loading decks. 

Deck managers are completely local, allowing players to manage their decks/view cards independent of all other players in the scene.

NOTE: in order to have save/load player decks you must be using a server and the player must be logged into the scene with a web3 wallet (profiles are not managed for guests by default).

Deck managers must be created using the data interface below.
```
/** defines all parameters for creating a new deck manager */
export interface DeckManagerCreationData {
  //indexing
  key:string;
  //position
  parent?: Entity; //new parent for object
  position?: { x:number; y:number; z:number; }; //new position
  scale?: { x:number; y:number; z:number; }; //new scale
  rotation?: { x:number; y:number; z:number; }; //new rotation (eular degrees)
}
```

Here is a breakdown of what each parameter does:
- key [unique string]: this is used to index/as an access key for creating/interacting with deck managers in your scene. 
- (optional) parent [Entity]: new parental object for object.
- (optional) position [Vector3]: new position for object.
- (optional) scale [Vector3]: new scale for object.
- (optional) rotation [Vector3]: new rotation for object.

To create deck managers in your scene you need to use the ‘create’ function from the ‘DeckManager’ module, providing the function with a data object conforming to the structure of the ‘DeckManagerCreationData’ interface as a parameter.

What follows in an example of how to create a new deck manager in your scene:
```
//creates a deck manager
DeckManager.Create({
  //indexing
  key:"dm-0",
  //position
  position: { x:2, y:0, z:6 },
  rotation: { x:0, y:270, z:0 }
});
```

In this example we created a new deck manager in the scene. The given key of ‘dm-0’ defines how the deck manager will be indexed in the DeckManager module and how this specific deck manager can be accessed later. No parent was provided, so the position will use the entire scene as the root for determining the object’s transform (position, scale, rotation). No scale was provided, so the default scale of {x:1,y:1,z:1} will be used instead.