Welcome to the TMDB-Movie-App wiki!
### Table of Contents

-   [saveGenresList][1]
-   [saveNowPlaying][2]
-   [saveCurrentPlaying][3]
-   [saveImageUrl][4]
-   [handleGenreChange][5]
-   [handleRatingChange][6]
-   [showError][7]
-   [fetchGenreList][8]
-   [fetchNowPlayingMovieList][9]
    -   [Parameters][10]
-   [fetchImageUrl][11]
-   [getNowPlayingMovieList][12]
-   [getGenreList][13]
-   [getImageUrl][14]
-   [componentDidMount][15]
-   [styles][16]
    -   [Parameters][17]
-   [styles][18]
-   [styles][19]
    -   [Parameters][20]
-   [styles][21]
-   [fetchGenresName][22]
    -   [Parameters][23]
-   [fetchGenresName][24]
    -   [Parameters][25]
-   [handleSubmit][26]
    -   [Parameters][27]
-   [imageSize][28]
-   [movieList][29]
-   [cards][30]
-   [SAVE_NOW_PLAYING][31]
-   [genreReducer][32]
    -   [Parameters][33]
-   [imageReducer][34]
    -   [Parameters][35]
-   [nowPlayingReducer][36]
    -   [Parameters][37]
-   [configure][38]
    -   [Parameters][39]
-   [reducer][40]
-   [store][41]

## saveGenresList

This action creator triggers an action object to store the list of genres fetched from Genre API into the state.

## saveNowPlaying

This action creator triggers an action object to store the list of npw playing movies fetched from Now Playing API into the state.

## saveCurrentPlaying

This action creator triggers an action object to store the filtered list of movies into the state. These movies are filtered based on the Genres and Rating selection in the filter section.

## saveImageUrl

This action creator triggers an action object to store the details of the Configuration API which is used to create the image url.

## handleGenreChange

This action creator triggers an action object to store the array of genres selected in the Genre selection form element.

## handleRatingChange

This action creator triggers an action object to store the rating value selected in the Rating selection form element.

## showError

This action creator triggers an action object to trigger SHOW_ERROR action object

## fetchGenreList

This function makes an API call to TMDB Movie Genre api and store the response in the states.
The response contains details of the list of genres for movies.

## fetchNowPlayingMovieList

This function makes an API call to TMDB Now Playing api and store the response in the states
The response contains details of the first page of the now playing movies

### Parameters

-   `pageNumber` **[number][42]** any number

## fetchImageUrl

This function makes an API call to TMDB configuration api and store the response in the states
The response contains details of the image URL to be called for fetching movie images.

## getNowPlayingMovieList

API: Get Now Playing Movies

## getGenreList

API: Get Genres List

## getImageUrl

API: Get Now Playing Movies List

## componentDidMount

This function is responsible for calling 3 different input APIs and to dispatch actions to store the api response in store.

##

Children of layout component is rendered inside the 'main' element present in the Layout component

## styles

JSS style css rules used in the component

### Parameters

-   `theme`

## styles

JSS style css rules used in the component

## styles

JSS style css rules used in the component

### Parameters

-   `theme`

## styles

JSS style css rules used in the component

## fetchGenresName

This function is responsible for calling 3 different input APIs and to dispatch actions to store the api response in store.

### Parameters

-   `genreArr` **[number][42]** an array containing the id numbers of the genres

Returns **[array][43]** an array cntaining the names of the genres that are present in the argument genreArr

## fetchGenresName

This function is responsible for calling 3 different input APIs and to dispatch actions to store the api response in store.

### Parameters

-   `genreArr` **[number][42]** an array containing the id numbers of the genres

Returns **[array][43]** an array cntaining the names of the genres that are present in the argument genreArr

## handleSubmit

This function is responsible for calling 3 different input APIs and to dispatch actions to store the api response in store.

### Parameters

-   `e`

##

drawer variable contains the JSX for displaying the left side panel.
This contains the logo, rating slider and the genres selection box.

##

AppBar component is the top right navigation bar.

##

main component contains the main display area of the application.
List of movies is shown here.

##

Below div contains the footer part of the application

## imageSize

imageSize and imageUrl variables are used to construct the URL for fetching the image of the movies.
Details of the image URL are fetched from the configuration api responsive
imageSize - fetches the size of the image from the poster_sizes array of the response
imageUrl - fetches the url of the image from the secure_base_url property of the response

## movieList

movieList contains the list of movies that needs to be shown in the main section of the appliation

## cards

For every movie that needs to be shown, a card component is created and is stored in the cards variable.

##

Genres for the movie is fetched and for every Genre of the movie, a Chip component is created and displayed

##

Here we are checking if there are any movies that needs to be shown on the main screen. If not, a note is shown.

##

Form element to display the Genre selection box.
Genres to be displayed are fetched from the genres property of the state.

##

SLider component for the filtering movies based on their rating.

## SAVE_NOW_PLAYING

This file contains all the constants that are used in the action objects as 'type' value.

Type: [string][44]

##

This reducer method is to handle state related to application error.

##

This reducer method is to handle state related to filter components i.e. Slider and Multiselect component.

## genreReducer

This reducer method is to store the list of genres fetched from the Genre API.

### Parameters

-   `state`   (optional, default `initialState`)
-   `action`

## imageReducer

This reducer method is to store details related to image URL.
The image URL is constructed from the result of the Configuration API of the TMDB API Service.

### Parameters

-   `state`   (optional, default `initialState`)
-   `action`

## nowPlayingReducer

This reducer method is to store details related to list of movies fetched from the Now Playing API.
The image URL is constructed from the result of the Configuration API of the TMDB API Service.

### Parameters

-   `state`   (optional, default `initialState`)
-   `action`

## configure

This function is responsible for creating and initialising the store of the application. This store is then returned from the function.

### Parameters

-   `initialState`   (optional, default `{}`)

## reducer

Here we create the root reducer by combining below given sub reducers.

## store

This is to create the redux store.

[1]: #savegenreslist

[2]: #savenowplaying

[3]: #savecurrentplaying

[4]: #saveimageurl

[5]: #handlegenrechange

[6]: #handleratingchange

[7]: #showerror

[8]: #fetchgenrelist

[9]: #fetchnowplayingmovielist

[10]: #parameters

[11]: #fetchimageurl

[12]: #getnowplayingmovielist

[13]: #getgenrelist

[14]: #getimageurl

[15]: #componentdidmount

[16]: #styles

[17]: #parameters-1

[18]: #styles-1

[19]: #styles-2

[20]: #parameters-2

[21]: #styles-3

[22]: #fetchgenresname

[23]: #parameters-3

[24]: #fetchgenresname-1

[25]: #parameters-4

[26]: #handlesubmit

[27]: #parameters-5

[28]: #imagesize

[29]: #movielist

[30]: #cards

[31]: #save_now_playing

[32]: #genrereducer

[33]: #parameters-6

[34]: #imagereducer

[35]: #parameters-7

[36]: #nowplayingreducer

[37]: #parameters-8

[38]: #configure

[39]: #parameters-9

[40]: #reducer

[41]: #store

[42]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number

[43]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array

[44]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String