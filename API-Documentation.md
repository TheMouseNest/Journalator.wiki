This API is stable and no breaking changes are anticipated.

# Current API (2022 onwards, WIP)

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
```