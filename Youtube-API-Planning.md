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

# Google APIs JS client (gapi)

https://github.com/google/google-api-javascript-client/blob/master/docs/start.md

might have to use this but we don't need the Client Id portion

## Option: Use `gapi.client.request`

A more general way to make requests is to use `gapi.client.request`. Your application does not have to load the Discovery Document as in the first option, but it must still set the API key (and auth for some APIs). While you need to manually fill in REST parameters with this option, it saves one network request and reduces application size.

    <script src="https://apis.google.com/js/api.js"></script>
    <script>
    function start() {
      // 2. Initialize the JavaScript client library.
      gapi.client.init({
        'apiKey': 'YOUR_API_KEY',
        // clientId and scope are optional if auth is not required.
        'clientId': 'YOUR_WEB_CLIENT_ID.apps.googleusercontent.com',
        'scope': 'profile',
      }).then(function() {
        // 3. Initialize and make the API request.
        return gapi.client.request({
          'path': 'https://people.googleapis.com/v1/people/me?requestMask.includeField=person.names',
        })
      }).then(function(response) {
        console.log(response.result);
      }, function(reason) {
        console.log('Error: ' + reason.result.error.message);
      });
    };
    // 1. Load the JavaScript client library.
    gapi.load('client', start);
    </script>

## gapi reference 
https://github.com/google/google-api-javascript-client/blob/master/docs/reference.md

# Embedded video
https://materializecss.com/media-css.html#videos

      <div class="video-container">
        <!-- <iframe width="560" height="315" src="https://www.youtube.com/embed/ZYzbalQ6Lg8" frameborder="0" allowfullscreen></iframe> -->
        <iframe width="853" height="480" src="//www.youtube.com/embed/{videoID}?rel=0" frameborder="0" allowfullscreen></iframe>
      </div>