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
| Extended Request  | Constant | `CHARACTERS_STAFF`, `EPISODES`, `NEWS`, `VIDEOS`, `STATS`, `PICTURES`, `FORUM`, `MORE_INFO` |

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
| Extended Request  | Constant | `CHARACTERS`, `NEWS`, `STATS`, `PICTURES`, `FORUM`, `MORE_INFO` |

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
| Extended Request  | Constant | `PICTURES` |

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
| Extended Request  | Constant | `PICTURES` |

### Example
```
$jikan->Person(1) // gets the data from https://myanimelist.net/people/1

$jikan->Person(1, [PICTURES]) // gets the additional data as well from the other pages

var_dump($jikan->response)
```
