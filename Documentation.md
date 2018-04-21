# Disclaimer
This documentation is a WIP

# Table Of Contents
- Installation
- Usage
- Extended Data

- Anime
- Manga
- Character
- Person

- Search
- Advanced Search

- Seasonal Anime
- Scheduled Anime
- Top Anime
- Top Manga

***

## Installation
**Note:** You need composer to install Jikan. [Jikan is available on Packagist](https://packagist.org/packages/jikan-me/jikan)

`composer require jikan-me/jikan`

## Usage
Next, make an instance of the `Jikan` class which is in the `Jikan` namespace.
```
require_once "./vendor/autoload.php";
$jikan = new Jikan\Jikan;
```

Whichever method you use, the parsed data is stored in `$jikan->response`.

## Extended Requests
Some methods of Jikan such as `Anime`, `Manga`, `Character` and `Person` have additional requests which can fetch additional data of the respective item, which is usually stored on a different page on MyAnimeList. You'll see how once in the **Extended Requests** section of them.


***


## Anime
This method fetches any available data from `https://myanimelist.net/anime/` by it's ID on MyAnimeList.

[View Complete Response Schema]()

**Parameters**

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| ID  | Integer  | The Anime ID on MyAnimeList |
| Extended Request  | Array | `CHARACTERS_STAFF`, `EPISODES`, `NEWS`, `VIDEOS`, `STATS`, `PICTURES`, `FORUM`, `MORE_INFO` |

### Example
```
$jikan->Anime(1) // gets the data from https://myanimelist.net/anime/1

$jikan->Anime(1, [CHARACTERS_STAFF, EPISODES, STATS]) // gets the additional data as well from the other pages

var_dump($jikan->response)
```

**Note:** If an Anime has more than 100 episodes, then the `EPISODES` extended request will only return the first 100.
But alongside, it will also return the `episode_last_page` key which holds the number of pages there are for the episodes list.
You can access this key in `$jikan->response['episode_last_page']`

**Note 2:** You can get the second page of an episodes list by assigning an integer with the `EPISODES` constant.
`$jikan->Anime(21, [EPISODES => 2])` will get the second page of the episodes, starting from episode **101**


## Manga
This method fetches any available data from `https://myanimelist.net/manga/` by it's ID on MyAnimeList.

[View Complete Response Schema]()

**Parameters**

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| ID  | Integer  | The Anime ID on MyAnimeList |
| Extended Request  | Array | `CHARACTERS`, `NEWS`, `STATS`, `PICTURES`, `FORUM`, `MORE_INFO` |

### Example
```
$jikan->Manga(1) // gets the data from https://myanimelist.net/manga/1

$jikan->Manga(1, [CHARACTERS, FORUM, STATS]) // gets the additional data as well from the other pages

var_dump($jikan->response)
```


## Character
This method fetches any available data from `https://myanimelist.net/character/` by it's ID on MyAnimeList.

[View Complete Response Schema]()

**Parameters**

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| ID  | Integer  | The Anime ID on MyAnimeList |
| Extended Request  | Array | `PICTURES` |

### Example
```
$jikan->Character(1) // gets the data from https://myanimelist.net/character/1

$jikan->Character(1, [PICTURES]) // gets the additional data as well from the other pages

var_dump($jikan->response)
```


## Person
This method fetches any available data from `https://myanimelist.net/people/` by it's ID on MyAnimeList.

[View Complete Response Schema]()

**Parameters**

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| ID  | Integer  | The Anime ID on MyAnimeList |
| Extended Request  | Array | `PICTURES` |

### Example
```
$jikan->Person(1) // gets the data from https://myanimelist.net/people/1

$jikan->Person(1, [PICTURES]) // gets the additional data as well from the other pages

var_dump($jikan->response)
```

***


## Search
This method fetches any available data from the respective search pages on MyAnimeList by a string query.

[View Complete Response Schema]()

**Parameters**

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| Query  | String  | Query you're searching for |
| Type (default: `ANIME`) | Constant | `ANIME`, `MANGA`, `CHARACTER`, `PERSON`, `PEOPLE` (alias) |
| Page (optional | default: 1) | Integer | Search results are paginated, this is for the Nth search result page |
| SearchConfig (optional) | SearchConfig (object) | Advanced Search configuration |


### Basic Search
Search results stored in `$jikan->response['result']` and the last page for the results is stored in

`$jikan->response['result_last_page']` as an integer. 

**Example**
```
$jikan->Search('Code Geass'); // anime results

$jikan->Search('Tate no Yuusha', MANGA, 2); // 2nd page of the results for the query in Manga
```

### Advanced Search
Advanced search responses are stored in the same way as the basic results. The only difference is the type of items returned.

To get started, we need to call in a Helper Class which will store the configuration for the search.

`$config = new Jikan\Helper\SearchConfig(ANIME);`

The type argument needs to be passed to this. There are only 2 search responses that have advanced search available on MyAnimeList and they're `ANIME` and `MANGA`.

**Note:** These methods are all optional
**Note 2:** These methods can be chained

### Type

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| `ANIME` Types | Constant | `TYPE_TV`, `TYPE_OVA`, `TYPE_MOVIE`, `TYPE_SPECIAL`, `TYPE_ONA`, `TYPE_MUSIC` |
| `MANGA` Types | Constant | `TYPE_MANGA`, `TYPE_NOVEL`, `TYPE_ONE_SHOT`, `TYPE_DOUJINSHI`, `TYPE_MANHWA`, `TYPE_MANHUA`, `TYPE_OEL` |

### Example

```$config->setType(TYPE_MOVIE)```

### Score

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| Score (1-10) | Integer | Minimum score results |

### Example

```$config->setScore(5)```

### Rated

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| Rated | Constant | `G` (All ages), `PG` (Parental Guardian), `PG13` (PG +13), `R17` (Rated +17), `R` (Mature), `RX` (Adult) |

### Example

```$config->setRated(PG13)```

### Status

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| `ANIME` Status | Constant | `AIRING`, `FINISHED_AIRING`, `TO_BE_AIRED` |
| `MANGA` Status | Constant | `PUBLISHING`, `FINISHED_PUBLISHING`, `TO_BE_PUBLISHED` |

### Example

```$config->setStatus(FINISHED_AIRING)```

### Start Date

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| Day | Integer | Day it started |
| Month | Integer | Month it started |
| Year | Integer | Year it started |

### Example

```$config->setStartDate(5, 10, 2004)```

### End Date

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| Day | Integer | Day it ended |
| Month | Integer | Month it ended |
| Year | Integer | Year it ended |

### Example

```$config->setEndDate(5, 10, 2004)```


### Genre

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| Genre | Array/Constant | `ACTION`, `ADVENTURE`, `CARS`, `COMEDY`, `DEMENTIA`, `DEMONS`, `MYSTERY`, `DRAMA`, `ECCHI`, `FANTASY`, `GAME`, `HENTAI`, `HISTORICAL`, `HORROR`, `KIDS`, `MAGIC`, `MARTIAL_ARTS`, `MECHA`, `MUSIC`, `PARODY`, `SAMURAI`, `ROMANCE`, `SCHOOL`, `SCI_FI`, `SHOUJO`, `SHOUJO_AI`, `SHOUNEN`, `SHOUNEN_AI`, `SPACE`, `SPORTS`, `SUPER_POWER`, `VAMPIRE`, `YAOI`, `YURI`, `HAREM`, `SLICE_OF_LIFE`, `MILITARY`, `POLICE`, `PSYCHOLOGICAL`, `THRILLER`, `SEINEN`, `JOSEI` |

### Example

You can set them one by one
```$config->setGenre(Action)->setGenre(ADVENTURE)```

Or in bulk
```$config->setGenre([ACTION, ADVENTURE])```

### Genre Include
The genre set by `setGenre` can be excluded or included from the search by this method.

**Note:** This is by default set to `TRUE`

| Name  | Type | Description |
| ------------- | ------------- | ------------- |
| Genre Include | Boolean | Include or Exclude the Genres |


```
$config->setGenreInclude(true); // This will Include the results with these genre (default)

$config->setGenreInclude(false); // Exclude
```

**These are all the configurations!**
Now all you need to do is pass it as an argument.

`$jikan->Search('Bleach', ANIME, 1, $config)`