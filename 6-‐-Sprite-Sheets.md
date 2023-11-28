Sprite sheets are used in the tcg to graphically display a card's icons effects and faction in a dynamic and efficient manner.  

Like customs cards, icon sheets also follow a formula:
```
/** data interface for defining a card's texture sheet */
export interface CardTextureDataObject {
    id: TEXTURE_SHEET_CARDS, //sheet name
    path:string, //sheet path
    sheetDetails: {
        totalSizeX: number, //total width of sheet
        totalSizeY: number, //total height of sheet
        elementSizeX: number, //width of each element
        elementSizeY: number, //height of each element
        displayScaleX: number, //display scale for x
        displayScaleY: number, //display scale for y
    }
}
```

Following is a brief explanation on how to create/edit/setup an icon sheet and integrate it with the tcg. For the purposes of this explanation we will be examining the TEXTURE_SHEET_CARDS.SHEET_SPELLS icon sheet and how it is laid out and referenced.

This texture sheet is 512(totalSizeX) x 512(totalSizeY) with each individual icon being 128(elementSizeX)x128(elementSizeY). A display scale can be used to enlarge or shrink an element/icon after it has been pulled from its cell. 

Implemented in the “export const CardTextureData: CardTextureDataObject[]” code block it should appear as follows: 
```
    {
        id: TEXTURE_SHEET_CARDS.SHEET_SPELLS,
        path:"images/tcg-framework/card-spells/spells-sheet-example.png",
        sheetDetails: { totalSizeX: 512, totalSizeY: 512, elementSizeX: 128, elementSizeY: 128, displayScaleX: 1.8, displayScaleY: 1.8, }

    },
```

In order for splice sheets to be referenced their enum needs to be designated as shown in the block below.
```
/** defines splice sheets in an easily changeable manner */
export enum TEXTURE_SHEET_CARDS {
    SHEET_SPELLS,    
    SHEET_CHARACTER_DEMO,
    SHEET_CHARACTER_GOLEM,
    SHEET_TERRAIN,
}
```

When implementing a cell from a splice sheet coordinates are taken with reference from the bottom left corner and are 0 indexed. So if we wanted to use the fire icon from the aforementioned splice sheet cell “posX: 1, posY: 0“ would be referenced. 