Card tables are used to allow players to battle human or AI opponents. Each table supports up to 2 players and they can be created with the following networking types: local, peer-to-peer, and server.. 

Card tables must be created using the data interface below.
```
/** defines all parameters for creating a new table */
export interface TableCreationData {
  //indexing
  tableID:number;
  //connection type
  networkingType:Networking.TABLE_CONNECTIVITY_TYPE;
  //player types
  teamTypes:[TABLE_TEAM_TYPE, TABLE_TEAM_TYPE];
  //position
  parent?:Entity, //new parent for object
  position?: { x:number; y:number; z:number; }; //new position
  scale?: { x:number; y:number; z:number; }; //new scale
  rotation?: { x:number; y:number; z:number; }; //new rotation (eular degrees)
}
```

Here is a breakdown of what each parameter does:
- tableID  [unique number]:  this is used to index/as an access the table for creating/interacting with tables in your scene. 
- networkingType [enum]: configures what networking type a table will attempt to use (local, peer-to-peer, server).
- teamTypes [enum]: defines what type of player each team will be (human, AI).
- (optional) parent [Entity]: new parental object for object.
- (optional) position [Vector3]: new position for object.
- (optional) scale [Vector3]: new scale for object.
- (optional) rotation [Vector3]: new rotation for object.

To create card tables in your scene you need to use the ‘create’ function from the ‘Table’ module, providing the function with a data object conforming to the structure of the ‘TableCreationData’ interface as a parameter.

What follows in an example of how to create a new card table in your scene:
```
//creates a card table
Table.Create({
  //indexing
  tableID: 0,
  //config
  networkingType: Networking.TABLE_CONNECTIVITY_TYPE.LOCAL,
  teamTypes: [TABLE_TEAM_TYPE.HUMAN,TABLE_TEAM_TYPE.AI],
  //position
  parent: demoEntity,
  position: { x:8, y:0, z:8 },
  position: { x:1, y:1, z:1 },
  rotation: { x:0, y:0, z:0 }
});
```

In this example we created a new card table in the scene that will allow a human player to fight against an AI opponent without any networking. The given tableID of ‘0’ defines how the table will be indexed in the Table module and how this specific table can be accessed later.
