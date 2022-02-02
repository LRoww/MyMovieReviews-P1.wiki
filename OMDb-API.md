# OMDb API
***
omdbapi.com

***
## Search parameters
***
by ID/type - i (id), t (title), y (year of release), plot ('short' or 'full'), r (return data as 'json' or 'xml'), callback (jsonp callback name), and v (version)

general searches - s (search), type ('movie', 'series' or 'episode'), y (year of release), r (see above), page (1-100), callback and v (see above)

Searches by id or title return 1 result closest to what the user searches for. Results include the searched movie`s actors, awards, box office numbers, country, dvd release date, director, genre, language, metascore, plot(short or long synopsis depending on search input), a link to an image of the movie poster, production, parental rating, movie rating including the source of the rating, release date, response, title, type (movie, series, or episode), writers, year of release, IMDB ID number, IMDB rating, and number of IMDB votes.

General searches return the top 10 results closest to what was searched. General searches only return the title, year, IMDB ID, type of media and poster link. I believe that we are limited to only 10 results per page, I tried changing the search parameters using &per_page and it wasnt working, I wouldnt be surprised if I was formatting it incorrectly though.
***
## Code examples
***
     function searchApi(query, format) {
     var locQueryUrl = 'https://www.loc.gov/search/?fo=json';

     if (format) {
       locQueryUrl = 'https://www.loc.gov/' + format + '/?fo=json';
     }

     locQueryUrl = locQueryUrl + '&q=' + query;

     fetch(locQueryUrl)
       .then(function (response) {
         if (!response.ok) {
           throw response.json();
       }

      return response.json();
    })
    .then(function (locRes) {
      // write query to page so user knows what they are viewing
      resultTextEl.textContent = locRes.search.query;

      console.log(locRes);

      if (!locRes.results.length) {
        console.log('No results found!');
        resultContentEl.innerHTML = '<h3>No results found, search again!</h3>';
      } else {
        resultContentEl.textContent = '';
        for (var i = 0; i < locRes.results.length; i++) {
          printResults(locRes.results[i]);
        }
      }
    })
    .catch(function (error) {
      console.error(error);
    });
    }`

repurposed from the mini-project example. The format of the OMDB api being called is (not sure if I am using that language correctly)
'https://omdbapi.com/?apikey=*APIKEYHERE*&&' + search type + '=' search input from user (+ any other parameters being added)
