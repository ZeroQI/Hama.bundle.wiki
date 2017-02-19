TSEMAGT | Metadata Model Classes | Description - Source: http://dev.plexapp.com/docs/agents/models.html 
------- | ---------------------- | ---------------------------------------------------------------------------------------
T______ | class TV_Show          | Represents a TV show, or the top -level of other episodic content.
_S_____ | class Season           | Represents a season of a TV show.
__E____ | class Episode          | Represents an episode of a TV show or other episodic content. 
___M___ | class Movie            | Represents a movie (e.g. a theatrical release, independent film, home movie, etc.)
____A__ | class Album            | Represents a music album.
_____G_ | class Artist           | Represents an artist or group.
______T | Track                  | Represents an audio track (e.g. music, audiobook, podcast, etc.)   
------- | ---------------------- | ---------------------------------------------------------------------------------------
T_EMAG_ | title                  | A string specifying the title.
TSEMAG_ | summary                | A string specifying the summary.
T_EMA__ | originally_available_at| A date object specifying the movie/episode’s original release date.
T_EMAG_ | rating                 | A float between 0 and 10 specifying the movie/episode’s rating.
T__MA__ | studio                 | A string specifying the studio.
T__MA__ | countries              | A set of strings specifying the countries involved in the production of the movie.
T__M___ | duration               | An integer specifying the duration of the movie, in milliseconds.
T__MAG_ | genres                 | A set of strings specifying the movie’s genre.
T__MAG_ | tags                   | A set of strings specifying the movie’s tags.
T__MAG_ | collections            | A set of strings specifying the movie’s collections.
T__M___ | content_rating         | A string specifying the movie’s content rating.
__E____ | absolute_index         | An integer specifying the absolute index of the episode within the entire series.
______T | name                   | A string specifying the track’s name.
_S_____ | episodes               | A map of Episode objects.
____A__ | tracks                 | A map of Track objects.
------- | ---------------------- | ---------------------------------------------------------------------------------------
__EM___ | writers                | A set of strings specifying the writers.
__EM___ | directors              | A set of strings specifying the directors.
__EMA__ | producers              | A set of strings specifying the producers. 
------- | ---------------------- | ---------------------------------------------------------------------------------------
___M___ | year                   | An integer specifying the movie’s release year.
___M___ | content_rating_age     | A string specifying the minumum age for viewers of the movie.
___M___ | trivia                 | A string containing trivia about the movie.
___M___ | quotes                 | A string containing memorable quotes from the movie.
___MA__ | original_title         | A string specifying the original title.
___M___ | tagline                | A string specifying the tagline.
------- | ---------------------- | ---------------------------------------------------------------------------------------------------
T__M_G_ | art                    | A container of proxy objects representing the movie’s background art.
TS_MAG_ | posters                | A container of proxy objects representing the movie’s posters.
TS_____ | banners                | A container of proxy objects representing the season’s banner images.
T__M_G_ | themes                 | A container of proxy objects representing the movie’s theme music.
__E____ | thumbs                 | A container of proxy objects representing the episode’s thumbnail images.
------- | ---------------------- | ---------------------------------------------------------------------------------------

Metadata source    | AniDB.net | TheTVDB.com | TheMovieDB.net | OBDbAPI.com  | Plex TVDB Themes  | Scudlee's mapping file
------------------ | --------- | ----------- | -------------- | ------------ | ----------------- | ----------------------
Metadata Hama tags | anidb | tvdb, tvdb2, tvdb3, tvdb4 | tmdb, tsdb | imdb | N/A | N/A 
TV_Show - Serie   - title                   | Yes                      | Yes                       |                 | | | 
TV_Show - Serie   - summary                 | Yes                      | Yes                       |                 | | | 
TV_Show - Serie   - originally_available_at | Yes                      | Yes                       |                 | | | 
TV_Show - Serie   - rating                  | Yes                      | Yes                       |                 | | |
TV_Show - Serie   - studio                  | Yes                      | Yes                       |                 | | | Yes (If not in AniDB)
TV_Show - Serie   - countries               | ?                        | ?                         |                          |                                |                                | 
TV_Show - Serie   - duration                | No                       | No                        |                          |                                |                                | 
TV_Show - Serie   - genres                  | Yes                      | Yes                       |                          |                                |                                | 
TV_Show - Serie   - tags                    | ?                        | ?                         |                          |                                |                                | 
TV_Show - Serie   - collections             | Yes (related_anime)      | ?                         |                          |                                |                                | Yes (Movie only)
TV_Show - Serie   - content_rating          | Yes                      | Yes                       |                          |                                |                                | 
TV_Show - Serie   - art                     | No                       | Yes                       | Yes                      |                                |                                | 
TV_Show - Serie   - posters                 | Yes (variable low res)   | Yes                       | Yes                      | Yes                            |                                | 
TV_Show - Serie   - banners                 | No                       | Yes                       | No                       |                                |                                | 
TV_Show - Serie   - themes                  | No                       | No                        |                          |                                | Yes                            | 
--- | --- | --- | --- | --- | --- | ---
TV_Show - Season  - summary                 | No                       | No                        |                          |                                |                                | 
TV_Show - Season  - posters                 | No                       | Yes                       |                          |                                |                                |  
TV_Show - Season  - banners                 | No                       | Yes                       |                          |                                |                                |  
--- | --- | --- | --- | --- | --- | ---
TV_Show - Episode - title                   | Yes                      | Yes                       |                          |                                |                                | 
TV_Show - Episode - summary                 | No                       | Yes                       |                          |                                |                                | 
TV_Show - Episode - originally_available_at | Yes                      | Yes                       |                          |                                |                                | 
TV_Show - Episode - rating                  | No                       | Yes                       |                          |                                |                                | 
TV_Show - Episode - absolute_index          | Yes                      | Yes (on some series)      |                          |                                |                                |  
TV_Show - Episode - writers                 | Yes                      | Yes                       |                          |                                |                                |  
TV_Show - Episode - directors               | Yes                      | Yes                       |                          |                                |                                |  
TV_Show - Episode - producers               | Yes                      | Yes                       |                          |                                |                                |  
TV_Show - Episode - thumbs                  | No                       | Yes                       |                          |                                |                                |  
--- | --- | --- | --- | --- | --- | ---
