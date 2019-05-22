Looking for an easy way to get started and contribute to Archive.org? Help us document the existing UI components on Archive.org!


## Goal
Archive.org has _tons_ of discrete UI elements which are not yet components in this repo. This `Design Pattern Library` audits all the different types of visual UI components that exist on the live Archive.org website so that they may eventually be converted into isolated React components within this `iaux` repo.

## Inspiration
Inspired by [Wikimedia's style guide]( https://design.wikimedia.org/style-guide/visual-style.html ) and [Open Library's Design Pattern Library](https://github.com/internetarchive/openlibrary/wiki/Design-Pattern-Library).

## Notes

1. This list is unstable and likely to change at any given time, while we refactor the frontend UI.
If you want to help us document components, please jump in with your image uploads and documenting where these components are in use!
2. We are not looking for design changes at the current moment of time and rather would like to focus on making components easier to create. For consistency, try not to design components on a per page basis!

## How to Contribute
Want to help us document one of Archive.org's UI components for our `Design Pattern Library`?

### Example
This is an example of a UI component on openlibrary.org (one of our other projects). 
![Screen Shot 2019-03-25 at 10 27 28AMPDT](https://user-images.githubusercontent.com/978325/54941943-4e553980-4eeb-11e9-8d04-6d1c5ad9a64f.png)

### Adding a Component
The documentation for a UI component includes:
- a `name` — in this case it’s called `Decorated-Carousel` (required)
- a `location` (required) which is an example URL or page where the component may be found on the website
- a `short description` (optional) of what the component is
- a `screenshot` of the UI component (required)

## Frequently Asked Questions

### _How do I choose a name?_

If you look through the website’s css/html, you may see a class name which describes the component. This is probably the right name to include in the docs for the component, even if it’s not the best name — if you have a suggestion for a better name, *please include both*! It’s important to include the CSS name(s) (even if it’s not the best name) because this is what will help us find the component in our code.

### _How do I know what’s a component?_

Generally, a component will be a visual element which occurs repeatedly on the website (like a special button, a dropdown menu, a box containing download options, etc)

### _How do I add a screenshot!?_

This is actually kind of a hack, sorry! You can't drag screenshots directly into this document. Here's what I do:
1. Open a new window to http://github.com/internetarchive/iaux/issues/new
2. The Issues UI **does** allow you to drag a image into the comment section of the issue!
3. When you drag and drop your screenshot into the issue, it should appear as something like `![Screen Shot 2019-03-25 at 10 50 00AMPDT](https://user-images.githubusercontent.com/978325/54942862-3aaad280-4eed-11e9-8f53-04e734db45ce.png)`
4. Copy this snippet and paste it into this Design Pattern Library in the appropriate section for the component you are documenting.

## UI Components of Archive.org

### `searchResultCard--collection`

**classes:** It's current css classes are `item-ia` and `collection-ia`

**location:** It can be found on https://archive.org homepage

![Screen Shot 2019-03-25 at 10 50 00AMPDT](https://user-images.githubusercontent.com/978325/54942862-3aaad280-4eed-11e9-8f53-04e734db45ce.png)


### `sort-bar`

**classes:** Its current css class is `sortbar`

**Used for:** Sorting search results based on the selected parameter and changing search results display (either 'show as thumbnails' or 'show as lists')

**location:** https://archive.org/search.php?query=hello%20world

Screens greater than 991px
![Screen Shot 2019-03-25 at 11 26 08 PM](https://user-images.githubusercontent.com/30471843/54945602-41bcf980-4f5c-11e9-9257-2f1f1aa813b6.png)

Screens less than equal to 991px <br>
![Screen Shot 2019-03-25 at 11 24 27 PM](https://user-images.githubusercontent.com/30471843/54945940-05d66400-4f5d-11e9-9e55-ea50468a7257.png)


### `searchResultCard--media`

**classes:** Its current css classes are `item-ia` and `hov`

**Used for:** Displaying media results in search results. Includes the [statbar](#statbar), [hidden-list--SIN](#hidden-list--SIN)(search by text contents or tv news captions) and [author-text](#author-text)(search by metadata) components.

**location:** https://archive.org/search.php?query=hello%20world

![Screen Shot 2019-03-25 at 11 37 10 PM](https://user-images.githubusercontent.com/30471843/54946146-754c5380-4f5d-11e9-9853-8af6d04c57b5.png)

![Screen Shot 2019-03-26 at 3 07 10 AM](https://user-images.githubusercontent.com/30471843/54955773-47bed480-4f74-11e9-85af-61529c82c3aa.png)

### `statbar`

**classes:** Its current css class is `statbar` 

**Used for:** Displaying media, viewing, favourite and comment stats. Used in the [searchResultCard--media](#searchResultCard--media) component.

**location:** https://archive.org/search.php?query=hello%20world

![Screen Shot 2019-03-26 at 2 48 03 AM](https://user-images.githubusercontent.com/30471843/54954839-a6cf1a00-4f71-11e9-8ff9-d13eed6cbdc2.png)


### `hidden-list--sin`

**classes:** Its current css classes are `hidden-lists` and `SIN` 

**Used for:** Displaying text (search by text contents)/words from transcript (search by TV news captions) with search keywords. Used in the [searchResultCard--media](#searchResultCard--media) component when searched by text contents or TV news captions.

**location:** https://archive.org/search.php?query=hello%20world&sin=TXT, https://archive.org/details/tv?q=hello%20world

Search by text contents<br>
![Screen Shot 2019-03-26 at 2 58 44 AM](https://user-images.githubusercontent.com/30471843/54955382-227d9680-4f73-11e9-9149-54630f0cdc36.png)<br>

Search by TV news captions<br>
![Screen Shot 2019-03-26 at 2 58 53 AM](https://user-images.githubusercontent.com/30471843/54955378-1eea0f80-4f73-11e9-933b-6522c6084873.png)<br>


### `author-text`

**classes:** Its current css classes are `by`, `C`, `C4`. 

**Used for:** Displaying author names. Used in the [searchResultCard--media](#searchResultCard--media) component (search by metadata).

**location:** https://archive.org/search.php?query=hello%20world

![Screen Shot 2019-03-26 at 3 08 11 AM](https://user-images.githubusercontent.com/30471843/54955838-7177fb80-4f74-11e9-95a5-b82104bb309a.png)


### `hover-image`

**classes:** Its current css classes are `item-parent` and `hoverin`. 

**Used for:** Displaying the collection the card is part of when a user hovers over it. Used in the [searchResultCard--media](#searchResultCard--media) component.

**location:** https://archive.org/search.php?query=hello%20world

![Screen Shot 2019-05-22 at 11 57 30 PM](https://user-images.githubusercontent.com/30471843/58199165-857a7800-7ced-11e9-8d4d-a2353ee51d0e.png)


### `searchResultCard--account`

**classes:** Its current css classes are `item-ia` and `account-ia`

**Used for:** Displaying account results in search results

**location:** https://archive.org/details/@hello_world_hello

![Screen Shot 2019-03-25 at 11 53 31 PM](https://user-images.githubusercontent.com/30471843/54946259-b3e20e00-4f5d-11e9-8b27-9e0402bb2e38.png)


### `result-counter`

**classes:** Its current css class is `co-top-row`

**Used for:** Displaying count of search results. Used in the [column-facet](#column-facet) component.

**location:** https://archive.org/search.php?query=hello%20world

![Screen Shot 2019-03-26 at 12 02 12 AM](https://user-images.githubusercontent.com/30471843/54946331-de33cb80-4f5d-11e9-81c2-57ee3846277b.png)


### `time-graph`

**classes:** Its current css class is `time-graf`

**Used for:** Graphing the number of results for each year. Used in the [column-facet](#column-facet) component when searched by TV news captions.

**location:** https://archive.org/search.php?query=hello%20world

![Screen Shot 2019-03-26 at 1 35 20 AM](https://user-images.githubusercontent.com/30471843/54950507-6ec2d980-4f67-11e9-986f-98aa7b263252.png)

### `column-facet`

**classes:** Its current css class is `columns-facets`

**Used for:** Displaying count of search results, a time graph (if searched by TV news captions) and filtering search results. Includes the [result-counter](#result-counter) and [time-graph](#time-graph) component (if searched by TV captions).

**locations:** https://archive.org/search.php?query=hello%20world, https://archive.org/search.php?query=hello%20world&sin=TXT, https://archive.org/details/tv?q=hello%20world

Search by metadata<br>
![Screen Shot 2019-03-26 at 12 02 00 AM](https://user-images.githubusercontent.com/30471843/54947046-69fa2780-4f5f-11e9-9704-8bf5244dfbcd.png)<br>

Search by text<br>
![Screen Shot 2019-03-26 at 1 20 56 AM](https://user-images.githubusercontent.com/30471843/54949596-741f2480-4f65-11e9-8316-7e49ff1e0f02.png)<br>

Search by TV news captions<br>
![Screen Shot 2019-03-26 at 1 29 17 AM](https://user-images.githubusercontent.com/30471843/54950136-982f3580-4f66-11e9-8f1a-b455652f0cda.png)<br>

### `search-bar`

**classes:** Its current css class is `searchbar`

**Used for:** Containing the search bar, go button and search options radio buttons(when searched by metadata or text-contents). Used in the [search-container](#search-container) component.

**locations:** https://archive.org/search.php?query=hello%20world, https://archive.org/details/tv?q=hello%20world

**Desktop**

![Screen Shot 2019-03-26 at 1 00 43 AM](https://user-images.githubusercontent.com/30471843/54948421-9bc0bd80-4f62-11e9-96a6-6f92b8c18efc.png)

![Screen Shot 2019-03-26 at 1 08 58 AM](https://user-images.githubusercontent.com/30471843/54948889-c2cbbf00-4f63-11e9-95e5-6bf2dbd90c26.png)

**Mobile**

![Screenshot from 2019-03-28 01-35-38](https://user-images.githubusercontent.com/32803230/55110329-d3b03800-50fd-11e9-95e6-c5e4a1e117c1.png)


### `search-actions`

**classes:** Its current css class is `search-actions`

**Used for:** Giving a user the option to share, favourite or play all the results. Used in the [search-container](#search-container) component.

**location:** https://archive.org/search.php?query=hello%20world

![Screen Shot 2019-03-26 at 1 03 23 AM](https://user-images.githubusercontent.com/30471843/54948572-f823dd00-4f62-11e9-9089-98263b246d2c.png)


### `search-container`

**classes:** Its current css classes are `container`, `container-ia`, `width-max` and `search-bar-section`

**Used for:** Containing all search related items. Includes the [search-bar](#search-bar) and [search-actions](search-actions) components.

**location:** https://archive.org/search.php?query=hello%20world

![Screen Shot 2019-03-26 at 1 10 09 AM](https://user-images.githubusercontent.com/30471843/54950631-b2b5de80-4f67-11e9-9600-095ddfa1ddc1.png)


### `boxy--stats-summary`

**classes:** Its current css classes are `boxy` and `item-stats-summary`

**Used for:** Displaying the number of borrows and favourites till date

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 20 10 AM](https://user-images.githubusercontent.com/30471843/54956506-1c3ce980-4f76-11e9-8bae-4736d31f9f48.png)


### `boxy--download-item-options`

**classes:** Its current css classes are `boxy` and `item-download-options`.

**Used for:** Displaying the different versions a media can be downloaded in.

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 22 55 AM](https://user-images.githubusercontent.com/30471843/54956644-79d13600-4f76-11e9-873c-cc822d0ce787.png)


### `boxy--collection-list`

**classes:** Its current css classes are `boxy` and `collection-list`.

**Used for:** Displaying the different collections in which the following media can be found in.

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 24 52 AM](https://user-images.githubusercontent.com/30471843/54956733-bf8dfe80-4f76-11e9-9472-a7ee4be48246.png)


### `boxy--item-upload-info`

**classes:** Its current css classes are `boxy` and `item-upload-info`.

**Used for:** Displaying username of uploader and date on which the media was uploaded.

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 27 01 AM](https://user-images.githubusercontent.com/30471843/54956837-0a0f7b00-4f77-11e9-9c5b-a5e8afc0d86f.png)


### `reviews`

**classes:** Its current css class is `reviews`.

**Used for:** Displaying the reviews of the media.

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 35 15 AM](https://user-images.githubusercontent.com/30471843/54957271-4394b600-4f78-11e9-9e97-25bea84b5ec2.png)


### `also-found`

**classes:** Its current css classes are `container` and `container-ia width-max`.

**Used for:** Suggesting similar media to a user, based on metadata.

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 41 00 AM](https://user-images.githubusercontent.com/30471843/54957515-03820300-4f79-11e9-86de-79d166c7f1fb.png)


### `favourite-button`

**classes:** Its current css classes are `favorite-button` and `button`.

**Used for:** Favouriting a media

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 47 44 AM](https://user-images.githubusercontent.com/30471843/54957992-58724900-4f7a-11e9-94f5-a8a7a3429f6a.png)


### `share-button`

**classes:** Its current css class is `button` and id is `share-button`.

**Used for:** Getting social links to share the media

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 47 52 AM](https://user-images.githubusercontent.com/30471843/54958093-a6874c80-4f7a-11e9-8fd5-1b119bc3e67b.png)


### `flag-button`

**classes:** Its current css class is `button` and id is `flag-button`.

**Used for:** Revealing a list of options for flagging a media

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 48 00 AM](https://user-images.githubusercontent.com/30471843/54958176-e64e3400-4f7a-11e9-8494-0480a489c490.png)


### `flag-menu`

**classes:** Its current css class is `dropdown-menu` and id is `flag-popover`.

**Used for:** Listing options for flagging a media.

**location:** https://archive.org/details/libraryunquiethi00batt

![Screen Shot 2019-03-26 at 3 56 57 AM](https://user-images.githubusercontent.com/30471843/54958284-388f5500-4f7b-11e9-92f8-578d0f367857.png)


### `forum-table`

**classes:** Its current css classes are `table`, `table-striped`, `table-condensed` and `table-hover`

**Used for:** Displaying list of community forum posts

**location:** https://archive.org/details/opensource_movies&tab=forum

**Desktop**

![Screenshot from 2019-03-26 01-35-28](https://user-images.githubusercontent.com/32803230/54950572-90bc5c00-4f67-11e9-82fa-c2603cab221c.png)

**Mobile**

![Screenshot from 2019-03-28 01-38-43](https://user-images.githubusercontent.com/32803230/55108991-c5145180-50fa-11e9-8726-9d18131724a4.png)

### `range-Maker`

**classes:** Its current css class is `range-maker`

**Used for:** Sorting collection based on title name or creatorName with letters

**location:** https://archive.org/details/uoftpreservation?sort=titleSorter

**location:** https://archive.org/details/uoftpreservation?sort=creatorSorter


![Ranger](https://user-images.githubusercontent.com/24868289/54952638-bbe28380-4f46-11e9-9bb3-6908effceac7.png)

### `shareModal`

**classes:** It encompasses different elements each with their classes
**Description:** It is container for different elements like <`button`> etc

**Used for:** sharing the various components types(collection and Items) with help of thirdparties

![shareComponent](https://user-images.githubusercontent.com/24868289/54954069-0d404200-4f4a-11e9-8a06-fb841a8482d2.png)



### `nav-bar`

**classes:** Its current css classes are `navbar`, `navbar-inverse` and `navbar-static-top`

**Used for:** The top navigation bar of the website

**location:** https://archive.org/

**Desktop**

![Screenshot from 2019-03-26 01-44-51](https://user-images.githubusercontent.com/32803230/54951106-d7f71c80-4f68-11e9-942c-bc73a64b4f43.png)





### `nav-about`

**classes:** Its current css classes are `nav-abouts`

**Used for:** The about section of the navigation bar

**location:** https://archive.org/

![Screenshot from 2019-03-26 01-52-52](https://user-images.githubusercontent.com/32803230/54951563-f7427980-4f69-11e9-8954-40342777c851.png)


### `nav-main`

**classes:** Its current css classes are `nav`, `navbar-nav` and `navbar-main`

**Used for:** The main section of the top nav-bar

**location:** https://archive.org/

**Desktop**

![Screenshot from 2019-03-26 01-58-21](https://user-images.githubusercontent.com/32803230/54951888-b26b1280-4f6a-11e9-9f80-670b94abc74d.png)

**Mobile**

![Screenshot from 2019-03-28 01-36-24](https://user-images.githubusercontent.com/32803230/55109509-05c09a80-50fc-11e9-99a9-44e3623c200e.png)


### `nav-tophat`

**classes:** Its current css classe is `in` and id `nav-tophat`

**Used for:** The top section of navbar. This is visible on clicking any icon on navbar-main

**location:** https://archive.org/
**Desktop**

![Screenshot from 2019-03-26 01-59-52](https://user-images.githubusercontent.com/32803230/54951982-e80ffb80-4f6a-11e9-8f8a-cc3a20b3d9fc.png)

**Mobile**

![Screenshot from 2019-03-28 01-54-47](https://user-images.githubusercontent.com/32803230/55109750-8b444a80-50fc-11e9-967f-df244f0f4d5d.png)

### `welcome-container`

**classes:** It comprises of the following CSS classes `welcome`, `container`, `container-ia width-max` and `account-uniform`

**Description:** Welcome container in details page

**Location:**  https://archive.org/details/@mekarpeles

**Desktop**

![Screenshot from 2019-03-26 03-15-17](https://user-images.githubusercontent.com/32803230/54956252-886b1d80-4f75-11e9-8334-5cc52b842889.png)

**Mobile**

![Screenshot from 2019-03-28 02-01-36](https://user-images.githubusercontent.com/32803230/55110179-7caa6300-50fd-11e9-98f1-2f5a055b105d.png)


### `details-table`

**classes:** It comprises of the following CSS classes `ikind in` and id `ikind--publicdate`

**Description:** Table on the details page

**Location:**  https://archive.org/details/@mekarpeles

**Desktop**

![Screenshot from 2019-03-26 03-35-46](https://user-images.githubusercontent.com/32803230/54957295-57401c80-4f78-11e9-8ef5-34dda0c30b44.png)

**Mobile**

![Screenshot from 2019-03-28 02-07-12](https://user-images.githubusercontent.com/32803230/55110557-46b9ae80-50fe-11e9-92d2-63639a9cee5b.png)

### `tile-action & hidden-lists --join waitlist`

**classes:** Its current class `tile-action` & `hidden-lists`

**Used for** It is used for showing the title of the book and author name

**Location:**  https://archive.org/details/inlibrary

![Screenshot 2019-03-26 at 11 41 25 AM](https://user-images.githubusercontent.com/32220742/54975643-c12ee500-4fbd-11e9-8a08-86eb8fcdc50f.png)


### `item-details-metadata --book and author name`

**classes:**  Its current classes `thats-left` , `item-details-metadata`, `col-sm-8 col-sm-pull-4`

**Used for**  It is used for showing the title of the book and author name

**Location:** https://archive.org/details/libraryunquiethi00batt#maincontent


![Screenshot 2019-03-26 at 11 55 55 AM](https://user-images.githubusercontent.com/32220742/54976178-8a59ce80-4fbf-11e9-9d61-1d63e5db7194.png)

### `item-details-metadata --detals of the book`

**classes:**  Its current classes  `thats-left` and  `item-details-metadata`

**Used for** It is used for showing the details about the book. That include publication data, publisher, language, ISBN and so on

**Location:** https://archive.org/details/libraryunquiethi00batt#maincontent

![Screenshot_2019-03-26 Library Matthew Battles Free Download, Borrow, and Streaming Internet Archive](https://user-images.githubusercontent.com/32220742/54977445-5ed8e300-4fc3-11e9-9708-a8ef985b66f0.png)

### `welcome-left -- welcome part of the collection`

**classes:**   Its current classes `welcome-left`


**Used for**  It is used for showing the heading part of any collection. It includes the title of the collection, the logo of the collection and short description

**Location:** https://archive.org/details/librivoxaudio

![Screenshot 2019-03-26 at 1 04 51 PM](https://user-images.githubusercontent.com/32220742/54979041-153ec700-4fc8-11e9-9e3e-25d82db0371a.png)


### `activity-box`

**classes:**   Its current classes `activity-box`

**Used for**  It is used to show the activity of any collection

**Location:** https://archive.org/details/etree&tab=about


![Screenshot 2019-03-26 at 1 16 07 PM](https://user-images.githubusercontent.com/32220742/54979755-03f6ba00-4fca-11e9-8cac-a5e50da80d4b.png)


### `about-box --collecton description`

**classes:**   Its current classes `about-box`

**Used for**  It is used to give the full description of the collection

**Location:** https://archive.org/details/etree&tab=about


![Screenshot 2019-03-26 at 1 26 14 PM](https://user-images.githubusercontent.com/32220742/54980065-c5153400-4fca-11e9-9f89-870c47082695.png)


### `about-box --collecton created on & Archivist`

**classes:**   Its current classes `about-box` and inline CSS 

**Used for**  It is used for showing the created date, Archivist name, and profile picture 

**Location:** https://archive.org/details/etree&tab=about

![Screenshot 2019-03-26 at 1 22 25 PM](https://user-images.githubusercontent.com/32220742/54980411-a82d3080-4fcb-11e9-9467-ef4cd4afe124.png)

### `about-box --ADDITIONAL CONTRIBUTORS`

**classes:**   Its current classes `about-box` and `items_list person`

**Used for**  It is used for showing the ADDITIONAL CONTRIBUTORS 

**Location:** https://archive.org/details/etree&tab=about

![Screenshot 2019-03-26 at 1 34 22 PM](https://user-images.githubusercontent.com/32220742/54980619-402b1a00-4fcc-11e9-838f-ac296fa4f56c.png)

### `grafs about-box`

**classes:**   Its current classes `grafs` and `about-box`

**Used for**  It is used for showing the total views and statistics 

**Location:** https://archive.org/details/etree&tab=about

![Screenshot 2019-03-26 at 1 38 13 PM](https://user-images.githubusercontent.com/32220742/54980744-8c765a00-4fcc-11e9-983a-4903f0f06fcd.png)


### `grafs about-box --ITEMS `

**classes:**   Its current classes `grafs` and `about-box`

**Used for**  It is used for showing the total items and statistics 

**Location:** https://archive.org/details/etree&tab=about

![Screenshot 2019-03-26 at 1 43 02 PM](https://user-images.githubusercontent.com/32220742/54980974-3655e680-4fcd-11e9-8e47-8fa9b5ff0b56.png)

### `grafs about-box --DISCONTINUED VIEWS`

**classes:**   Its current classes `grafs` and `about-box`

**Used for**  It is used for showing the total DISCONTINUED VIEWS and statistics 

**Location:** https://archive.org/details/etree&tab=about

![Screenshot 2019-03-26 at 1 44 20 PM](https://user-images.githubusercontent.com/32220742/54981020-4f5e9780-4fcd-11e9-8323-2b51b8ef695b.png)





### `js-top-regions-table`

**classes:**   Its current classes `graf`s `about-box` `js-top-regions-table`

**Used for**  It is used for showing top regions of last 30 lats 

**Location:** https://archive.org/details/etree&tab=about

![Screenshot 2019-03-26 at 1 40 05 PM](https://user-images.githubusercontent.com/32220742/54980860-e4ad5c00-4fcc-11e9-8b42-77e6833ba6b3.png)




### `fav-share-flag card`

**classes:**  Its current class is thats-right col-sm-4 col-sm-push-8

**Description:** It is used to mark favorite, share and flag a particular post

**Location:**  https://archive.org/details/electricsheep-flock-244-32500-2

![Screenshot (81)](https://user-images.githubusercontent.com/40741643/55015941-cd459180-5013-11e9-8498-daab8b34ae30.png)





### `footer`

**classes:** It has CSS class `ToS`

**Description:** The absolute footer of the home page

**Location:**  https://archive.org/

**Desktop**

![Screenshot from 2019-03-26 03-39-04](https://user-images.githubusercontent.com/32803230/54957434-c453b200-4f78-11e9-81b0-d868130c0205.png)

**Mobile**
Not displayed on mobile due to infinite scroll