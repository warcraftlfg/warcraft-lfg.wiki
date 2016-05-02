# API Documentation 
- [[Characters|REST-API-Documentation#characters]]
    - [[/api/v1/characters|REST-API-Documentation#apiv1characters]]
    - [[/api/v1/characters/count|REST-API-Documentation#apiv1characterscount]]

To be continued

##Characters
###api/v1/characters
Return an array of characters  
####Query filters  
| Name | Parameters Structure | Description | Values  |   
| ---| --- | ---  | --- |
| lfg | [value] | filter characters looking or not for a guild | true: character who are looking for a guild<br/>false: characters who are not looking for a guild |
| faction | [value] | filter by faction | 0:Alliance<br/>1:Horde
| language | [value] | filter by language | language ISO_639-1 code
| raids_per_week | [min].[max] | filter by raids per week | [role]: minimum number raids per week <br/>[class_id]: maximum number raids per week
| day* | [day].[startHour].[endHour].[timezone] | filter by day and hour with timezone| [day]: monday, tuesday, wednesday, thursday, friday, saturday, sunday<br/> [startHour]: 0-23<br/>[endHour]: 0-23<br/>[timezone]: any timezone supported by moment.js (ex: 'America/Los_Angeles')
| progress | [difficulty].[minKill].[maxKill] | filter by max progress  | [difficulty]: normal, heroic, mythic<br/>[minKill]: minimum kill number<br/>[maxKill]: maximum kill number
| role* | [value] | filter by role | tank, heal, melee_dps, ranged_dps
| class* | [value] | filter by class | [Blizzard class Id](http://wowwiki.wikia.com/wiki/API_UnitClass)
| ilevel | [min].[max] | filter by ilevel | [min]: Minimum ilevel<br/>[max]: Maximum ilevel
| transfert | [value] | filter only character OK with transfert | true: only show characters who accept transfert<br/> false: only show characters who don't accept transfert
| level_max | [value] | show only level max characters | true: only show level max characters<br/> false: show all characters
| last | [id].[value] | return characters after this one | [id]: id of the last previous item <br/>[value]: value of the last preview item (progress,ranking,updated) 
| realm*      | [region].[name] | filter by realm |  [region]: The realm region (eu, us, kr, tw)<br/>[name]: The realm name in locale en_GB |
| realm_zone* | [region].[locale].[timezone] | filter by realm zone  |  us.en_US.America/Chicago<br>us.en_US.America/Los_Angeles<br>us.en_US.America/New_York<br>us.en_US.America/Denver<br>us.en_US.Australia/Melbourne<br>us.es_MX.America/Chicago<br>us.pt_BR.America/Sao_Paulo<br>eu.en_GB.Europe/Paris<br>eu.de_DE.Europe/Paris<br>eu.fr_FR.Europe/Paris<br>eu.es_ES.Europe/Paris<br>eu.ru_RU.Europe/Paris<br>eu.pt_BR.Europe/Paris<br>tw.zh_TW.Asia/Taipei<br>kr.ko_KR.Asia/Seoul|
*Can be send multiple time to make an array. 

####Query view
| Name | Value |   
| --- | --- | 
| view | minimal: return only minimal informations<br/>detailed: return more informations    |

####Query limit
| Name | Value |   
| ---   | --- | 
| number | The number of items to retrieve (min 0 & max 10) |

####Query sort
| Name | Value |   
| --- | --- | 
| sort | progress: sort by progress<br/>ilevel: sort by ilevel<br/>date: sort by date|

###api/v1/characters/count 
Return the number of characters
####Query filters  
| Name | Parameters Structure | Description | Values  |   
| ---| --- | ---  | --- |
| lfg | [value] | filter characters looking or not for a guild | true: character who are looking for a guild<br/>false: characters who are not looking for a guild |
| faction | [value] | filter by faction | 0:Alliance<br/>1:Horde
| language | [value] | filter by language | language ISO_639-1 code
| raids_per_week | [min].[max] | filter by raids per week | [role]: minimum number raids per week <br/>[class_id]: maximum number raids per week
| day* | [day].[startHour].[endHour].[timezone] | filter by day and hour with timezone| [day]: monday, tuesday, wednesday, thursday, friday, saturday, sunday<br/> [startHour]: 0-23<br/>[endHour]: 0-23<br/>[timezone]: any timezone supported by moment.js (ex: 'America/Los_Angeles')
| progress | [difficulty].[minKill].[maxKill] | filter by max progress  | [difficulty]: normal, heroic, mythic<br/>[minKill]: minimum kill number<br/>[maxKill]: maximum kill number
| role* | [value] | filter by role | tank, heal, melee_dps, ranged_dps
| class* | [value] | filter by class | [Blizzard class Id](http://wowwiki.wikia.com/wiki/API_UnitClass)
| ilevel | [min].[max] | filter by ilevel | [min]: Minimum ilevel<br/>[max]: Maximum ilevel
| transfert | [value] | filter only character OK with transfert | true: only show characters who accept transfert<br/> false: only show characters who don't accept transfert
| level_max | [value] | show only level max characters | true: only show level max characters<br/> false: show all characters
| last | [id].[value] | return characters after this one | [id]: id of the last previous item <br/>[value]: value of the last preview item (progress,ranking,updated) 
| realm*      | [region].[name] | filter by realm |  [region]: The realm region (eu, us, kr, tw)<br/>[name]: The realm name in locale en_GB |
| realm_zone* | [region].[locale].[timezone] | filter by realm zone  |  us.en_US.America/Chicago<br>us.en_US.America/Los_Angeles<br>us.en_US.America/New_York<br>us.en_US.America/Denver<br>us.en_US.Australia/Melbourne<br>us.es_MX.America/Chicago<br>us.pt_BR.America/Sao_Paulo<br>eu.en_GB.Europe/Paris<br>eu.de_DE.Europe/Paris<br>eu.fr_FR.Europe/Paris<br>eu.es_ES.Europe/Paris<br>eu.ru_RU.Europe/Paris<br>eu.pt_BR.Europe/Paris<br>tw.zh_TW.Asia/Taipei<br>kr.ko_KR.Asia/Seoul|
*Can be send multiple time to make an array. 