# YouTube API
API key: AIzaSyCbYCTbDgRPONgRI0notwc4GE0IlzZctEs

https://developers.google.com/youtube/v3/docs/search/list

https://github.com/youtube/api-samples/blob/master/javascript/search.js

    // Search for a specified string.
    function search() {
      var q = $('#query').val();
      var request = gapi.client.youtube.search.list({
        q: q,
        maxResults: 1,
        part: 'snippet'
      });

      request.execute(function(response) {
        console.log("Response", response);
      });
      }
    }


This returns a TON of info but we only need the videoID to embed it. The search parameters are really flexible so I say we bake in 'movie trailer' and then pass the movie name from either the user input or the OMBd title.

# Google APIs JS client

might have to use this currently confused about it 

# Embedded video
https://materializecss.com/media-css.html#videos

      <div class="video-container">
        <iframe width="853" height="480" src="//www.youtube.com/embed/{videoID}?rel=0" frameborder="0" allowfullscreen></iframe>
      </div>