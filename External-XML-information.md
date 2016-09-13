The XMLs are downloaded (cached for 2 weeks) and a copy is saved In Data folder and used in case of internet issue.
If empty it will load XMLs from the Resources folder, and i could not link the ScudLee's files in GITHUB anywhere else...

anime-titles.xml - AniDB HTTP API, contain all anime titles, downloaded from 
- http://anidb.net/api/anime-titles.xml.gz

anime-list-master.xml - ScudLee's AniDB to TVDB xml mapping file, give studio and episode mapping list for the episode overview
- http://raw.github.com/ScudLee/anime-lists/master/anime-list-master.xml


anime-movieset-list.xml - ScudLee's movie collection (Because XBMC only support movie collection and the files were develloped for AniDB mod XBMC plugin)
- https://raw.github.com/ScudLee/anime-lists/master/anime-movieset-list.xml |  

### ScudLee anime-list-full.xml

 Tags             |  attributes       | Description
----------------- | ----------------- | -------------------------------------------------------------------
anime-list        |                   |
   anime          | anidbid           |   AniDB serie unique id
                  | tvdbid            |  TheTVDB.com serie unique id
                  | defaulttvdbseason |  which TVDB season the anidb eps maps to by default, overwritten by mapping list 
                  | imdbid            | [optional] IMDB serie unique ID
                  | tmdbid            | [optional] The Movie Database serie unique ID
name              | [text]            | Main Anime title                                      
supplemental-info |                   | [optional] contain only studio tag so far
studio            | [text]            | Animation studio, when absent from AniDB
mapping-list      |                   | Contain mapping list when AniDB and TheTVDB.com episode numbers differs
mapping           | anidbseason       | AniDB season
                  | tvdbseason        | TheTVDB.com season
                  | [text]            | Episode mapping anidb_ep-tvdb_ep separated by ';', also present at the beginning & end of the string
    # --------------------------------   -----------------   --------------------------------------------------------------------------------------------------------


### AniDB Serie XML related anime tag
```
<relatedanime>
  <relatedanime>
    <anime id="4"    type="Sequel" >Seikai no Senki               </anime>
    <anime id="6"    type="Prequel">Seikai no Danshou             </anime>
    <anime id="1623" type="Summary">Seikai no Monshou Tokubetsuhen</anime>
    #</relatedanime>
```

ScudLee anime-movieset-list Tags | Attributes | Description
-------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------
anime-set-list                   |            |
  set                            |            |
    anime                        | anidbid    | AniDB unique anime id
                                 | [text]     | Main title
    titles                       |            |
      title                      | type       | main, official, syn, short
                                 | xml:lang   | AniDB language
                                 | [text]     |