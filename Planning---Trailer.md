# YouTube API
API key: AIzaSyCbYCTbDgRPONgRI0notwc4GE0IlzZctEs

https://developers.google.com/youtube/v3/docs/search/list

    <script>
      /**
       * Sample JavaScript code for youtube.search.list
       * See instructions for running APIs Explorer code samples locally:
       * https://developers.google.com/explorer-help/code-samples#javascript
       */

      function loadClient() {
        gapi.client.setApiKey("YOUR_API_KEY");
        return gapi.client.load("https://www.googleapis.com/discovery/v1/apis/youtube/v3/rest")
            .then(function() { console.log("GAPI client loaded for API"); },
                  function(err) { console.error("Error loading GAPI client for API", err); });
      }
      // Make sure the client is loaded before calling this method.
      function execute() {
        return gapi.client.youtube.search.list({
          "part": [
            "snippet"
          ],
          "maxResults": 1,
          "q": "movie trailer"
        })
            .then(function(response) {
                    // Handle the results here (response.result has the parsed body).
                    console.log("Response", response);
                  },
                  function(err) { console.error("Execute error", err); });
      }
      gapi.load("client");
    </script>


This returns a TON of info but we only need the videoID to embed it. The search parameters are really flexible so I say we bake in 'movie trailer' and then pass the movie name from either the user input or the OMBd title.

# Embedded video
https://materializecss.com/media-css.html#videos

      <div class="video-container">
        <iframe width="853" height="480" src="//www.youtube.com/embed/{videoID}?rel=0" frameborder="0" allowfullscreen></iframe>
      </div>