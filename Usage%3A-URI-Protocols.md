## Supported protocols
- `mytube:`
- `rykentube:`
- `youtube:`

## Argument table

|  Command  	| `ID` (playlist) 	| `ID` (video) 	| `ID` (channel) 	| `PlaylistID` 	| `Position`   	| `Link`       	|
|-----------	|-----------------	|--------------	|----------------	|--------------	|--------------	|--------------	|
| PlayVideo 	|                 	| ✅ (required) 	|                	| ✅ (optional) 	| ✅ (optional) 	|              	|
| Playlist  	| ✅ (required)    	|              	|                	|              	|              	|              	|
| Channel   	|                 	|              	| ✅ (required)   	|              	|              	|              	|
|           	|                 	|              	|                	|              	|              	| ✅ (optional) 	|

## Examples

- `mytube:PlayVideo?ID=dQw4w9WgXcQ&PlaylistID=PL-d3foUN-xzmgWeYgcwIjOy9Xjq8smc4J&Position=60`
   - Starts video "Rick Astley - Never Gonna Give You Up (Video)" in playlist "Get rickrolled" at 1:00 in myTube!
- `rykentube:Channel?ID=UCuAXFkgsw1L7xaCfnd5JJOw`
   - Shows channel "Official Rick Astley" in myTube!
- `youtube://?link=https://www.youtube.com/watch?v=dQw4w9WgXcQ`
  - Starts video "Rick Astley - Never Gonna Give You Up (Video)" in myTube!
- `mytube://`
   - Just opens/focuses myTube!