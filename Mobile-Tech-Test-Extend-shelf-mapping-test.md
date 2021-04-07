### Mobile Tech Test

As a user 
When I open the order details
I see the list of line items sorted 
According to the business sort order rule


Shelf Mapping value explained: 
PACK-A-01-S04
StorageType-Aisle-Rack-ShelvingUnit
StorageType PACK
Aisle A
Rack 01
ShelvingUnit S04


Sort logic
- StorageType (PACK, CHILL, FROZ)
- Aisle (alphabetically)
- Rack (numeric)
- ShelvingUnit (numeric)


Ie 
Line items (Unsorted)
- 1 x Jacobs Cream Crackers 300g `PACK-A-01-S04`
- 2 x Grom Cioccolato Tub (460ml) `FROZ-A-01-S01`
- 3 x Innocent Apple Juice (330ml) `CHIL-A-01-S02`
- 3 x Sun Pat Smooth Peanut Spread 300g `PACK-C-09-S02`
- 4 x Pepsi Max (330ml) `PACK-A-01-S02`
- 4 x Cadbury Twirl Bites (95g)" `PACK-B-01-S02`
- 2 x Häagen Dazs Vanilla Ice Cream 460ml `FROZ-D-10-S08`


Picking list (Sorted)
- 4 x Pepsi Max (330ml) `PACK-A-01-S02`
- 1 x Jacobs Cream Crackers 300g `PACK-A-01-S04`
- 4 x Cadbury Twirl Bites (95g) `PACK-B-01-S02`
- 3 x Sun Pat Smooth Peanut Spread 300g `PACK-C-09-S02`
- 3 x Innocent Apple Juice (330ml) `CHIL-A-01-S02`
- 2 x Grom Cioccolato Tub (460ml) `FROZ-A-01-S01`
- 2 x Häagen Dazs Vanilla Ice Cream 460ml `FROZ-D-10-S08`

