This API is stable and no breaking changes are anticipated.

# Current API (2022 onwards, Alpha only)

Set `callerID` to a string of the name of your add-on.

```lua
-- Returns how many postings on the auction house of a given
-- item identified by item name have failed
--   callerID: string
--   itemName: string
Journalator.API.v1.GetRealmFailureCountByItemName(callerID, itemName)

-- Returns how many postings on the auction house of a given
-- item identified by item name have succeeded
--   callerID: string
--   itemName: string
Journalator.API.v1.GetRealmSuccessCountByItemName(callerID, itemName)

-- Returns the last price you sold an item given by itemName
-- Returns the price in coppers, or nil if one wasn't found
--   callerID: string
--   itemID  : number
Journalator.API.v1.GetRealmLastSoldByItemName(callerID, itemName)

-- Returns the last price you purchased an item given by itemName
-- Returns the price in coppers, or nil if one wasn't found
--   callerID: string
--   itemID  : number
Journalator.API.v1.GetRealmLastPurchasedByItemName(callerID, itemName)
```