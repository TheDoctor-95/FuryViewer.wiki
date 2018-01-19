This example follows the query made to find an entity by searching for a field that belongs initially to an ENUM, this is about how to handle the object and the data type and to handle control error control to deliver a proper message to the frontend.

 @Query("select artist from Artist artist where :artistType member of artist.artistTypes")
    List<Artist> findArtistByArtistType(@Param("artistType") ArtistType artistType);

This is the example of the query in the repository, the request is to get all artists that belong to certain type.

Artist entity

[Artist Entity](https://github.com/TheDoctor-95/FuryViewer/blob/master/src/main/java/com/furyviewer/domain/Artist.java)

ArtistType entity

[ArtistType entity](https://github.com/TheDoctor95/FuryViewer/blob/master/src/main/java/com/furyviewer/domain/ArtistType.java)

The next step when handelling a query is to work on the resource, in this case is the artist resource.

[Artist Resource](https://github.com/TheDoctor95/FuryViewer/blob/master/src/main/java/com/furyviewer/web/rest/ArtistResource.java)

Thats the whole class for anyone that wants to check it out.

But we are going to centers around the Mapping that controls our query.

### # @GetMapping("/artist-types-name/{artistTypeStr}")
### #     @Timed
### #     public ResponseEntity<List<Artist>> findArtistByArtistType(@PathVariable String artistTypeStr) {
### #         log.debug("REST request to get ArtistType : {}", artistTypeStr);
### #         try {
### #             ArtistTypeEnum ate = ArtistTypeEnum.valueOf(artistTypeStr.toUpperCase());
### #             ArtistType artistType = artistTypeRepository.findByName(ate);

### #             List<Artist> artists = artistRepository.findArtistByArtistType(artistType);
### #             return ResponseUtil.wrapOrNotFound(Optional.ofNullable(artists));
### #         } catch (IllegalArgumentException e) {

### #             throw new BadRequestAlertException(e.getMessage(), ENTITY_NAME, e.getLocalizedMessage());

### #         }
### #     }


Whats important in this example is the try and catch that will control the errors and deliver a proper message to the front end, not only is controlling that it doesn't matter if the user enters the text in lower or upper case but also the Exception that will control the error, the catch haves the whole description of it, this is the proper way to handle an error so the front end knows exactly what is going wrong without having to check within the backend. This will be a more proper way to work within the API to make it more error proof and easy to work with. 

