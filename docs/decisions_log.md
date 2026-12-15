list out every judgment call I make along the way, and rationale (why I made it)

# Data

Choices I made in auditing/cleaning/formatting the raw data to prepare for analysis.

## Price History 

* This is the basis of the study that dictates how the rest of the data is cleaned. Only proceeding with apps that have price history. 1512 out of 2000 apps.

* Converted the raw csvs into parquets for more efficient access. Storing parquets in `data/interim/PriceHistory`.

* Saved list of appids with price history as a parquet.

* 15 apps flagged for inconsistent prices/discount. Manually checked and corrected obvious logging errors. Some inconsistencies arose from final price rounding; left most of these alone. Manually verified 100% discount and corrected accordingly. Edited the parquets in-place.

    - 242700: Injustice: Gods Among Us Ultimate Edition. 100% discount is true. Changing finalprice to 0. 
    - 34330: Total War: SHOGUN 2. 100% discount is true. Changing finalprice to 0. 
    - 374320: DARK SOULS III. 83% discount on 59.99 comes to 10.20. It’s listed at 9.99. Leaving alone.
    - 282800: 100% Orange Juice. 100% discount is true. Changing finalprice to 0.
    - 418650: Space Pirate Trainer. 33% discount on 14.99 comes to 10.04. It’s listed at 9.99. Leaving alone.
    - 588210: HELLION. 100% discount is true. Changing finalprice to 0. History ends at 2020-03-29. 
    - 442070: Drawful 2. 100% discount is true. Changing finalprice to 0.
    - 230290: Universe Sandbox. Initialprice increases. Leaving alone.
    - 414340: Hellblade: Senua's Sacrifice. 67% on 29.99 is 9.89. Listed at 9.99. Just leaving alone.
    - 582660: Black Desert Online. 100% discount is true. Changing finalprice to 0.
    - 413150: Stardew Valley. 33% discount on 14.99 comes to 10.04. It’s listed at 9.99. Leaving alone.
    - 378860: Project CARS 2. 83% discount on 59.99 comes to 10.20. It’s listed at 9.99. Leaving alone.
    - 203160: Tomb Raider. 100% discount is true. Changing finalprice to 0
    - 640590: The LEGO NINJAGO Movie Video Game. 100% discount is true. Changing finalprice to 0.
    - 231430: Company of Heroes 2. 100% discount is true. Changing finalprice to 0 and initialprice to 19.99.


* Some dates (rows) missing. For gaps that lie within the file's data range, forward filled price/discount date from previous rows. For history that ends before the official end (2020-08-12) or has missing rows before it's start (until 2019-04-07), filled these rows with nan. Edited the parquets in-place.



## Application Developers

This is a tertiary dataset that may not be utilized in the final analysis.

* Used encoding='cp1252' to read. 'utf-9' threw an error.

* Inconsistent number of attributes (different number of devs). Normalized the column number, filling empty devs with None and naming columns [appid, developer_1,... developer_7].

* Cleaned developer names. Normalized to lowercase, trimmed whitespace, removed legal abbrevs. Normalized Feral Interactive and Aspyr (They have (Mac), (Linux) etc. add-ons), and collapsed any matching dev names per row, moving any new None gaps by moving names over. 

* Converted appid from str to int. 

* Unique devs dropped from 1330 to 1305 after cleaning. 

* 140 apps with no devs. Might drop these rows if I use in the study.

* Saved df to parquet as `data/interim/appdevs.parquet`



## Application Genres

Pre-processing similar to developer data.

* Used encoding='cp1252' to read.

* Inconsistent number of attributes (different number of genres). Normalized the column number, filling empty devs with None and naming columns [appid, genre_1,... genre_8].

* 26 Unique genres:

    - ['Action' 'RPG' 'Strategy' 'Adventure' 'Indie' 'Simulation' 'Casual'
 'Early Access' 'Free to Play' 'Massively Multiplayer' 'Racing'
 'Animation & Modeling' 'Video Production' 'Sports' 'Violent' 'Gore'
 'Design & Illustration' 'Web Publishing' 'Utilities' 'Audio Production'
 'Software Training' 'Education' 'Sexual Content' 'Nudity' 'Photo Editing'
 '60']

 * Some of these 'genres' are utility/design related: 
 
    - ['Animation & Modeling', 'Video Production', 'Design & Illustration', 
                'Web Publishing', 'Utilities', 'Audio Production',
 'Software Training', 'Education', 'Photo Editing', '60']

    - 31 apps have at least one these genres list. Removing these rows, leaving 1969 apps

* A few other 'genres' I don't classify as proper genres:

    - ['Violent', 'Gore', 'Sexual Content', 'Nudity']

    - 22 apps have at least one these genres listed. Removing these cells 

* Creating boolean columns for apps with labels 'Free to Play' and 'Early Access'. Then removed those descriptors from their rows and moved remaining genre strings left. Removed any resulting 'None' columns

* Current shape: (1969, 10) [appid, genre_1,..., genre_7, freetoplay, earlyaccess]

* Ten genres remain: ['Action' 'RPG' 'Strategy' 'Adventure' 'Indie' 'Simulation' 'Casual' 'Massively Multiplayer' 'Racing' 'Sports']

Genre orderings are alphabetical. Instead of genre_1,...genre_7 columns, one-hot encoding each of the genres.

* Final shape (1969, 13) (appid, Action,..., Strategy, freetoplay, earlyaccess). Exported df as parquet `data/interim/appgenres.parquet`



## Application Publishers

* Used encoding='cp1252' to read.

* Cleaned developer names. Normalized to lowercase, trimmed whitespace, removed legal abbrevs. Normalized Feral Interactive and Aspyr (They have (Mac), (Linux) etc. add-ons), and collapsed any matching dev names per row, moving any new None gaps by moving names over. 

* [appid, publisher_1,..., publisher_4]

* 141 apps have no publishers.

* 240 publishers have two or more titles. This covers 1239 unique games, or about 62% of the 2000 apps.

## Application Information

* Started by reducing to apps with price histories (ph_appids.parquet). 1512 apps remaining.

* Used encoding='cp1252' to read.

* 19 apps had no release date. Manually added them.

* Dropped games with type 'dlc' and 'mod'. Reduced 1512 to 1508.

* 53 games listed as releasing after 2017-12-11 (denoted with new column). These are likely all early access, and release is their official full release.

* Then reduced to apps that are included in the genre data. 1508 to 1478.

* Dropped type and freetoplay columns

* Final shape: (1478, 4). Exported df as parquet `data/interim/appinfo.parquet`


## Application Support Languages

Wil not be using this data. 

## Applcation Tags

Haven't delved into this one yet. But just inspecting the csv, this seems have more descriptive genres than the genre data? What to do here?

## Application Packages

I don't think this dataset will be useful. Manually checked a few appids for inclusion in the appinfo data, and none were included.

## Player Counts

* Converted all playercount csvs into parquet. 5 minute and hourly logs stored separately in `data/interim/playercounts_5min` and `data/interim/playercounts_1hour`.

* Each parquet's history reduced to start from 2019-04-07.





## Estimand

Regarding the estimand, I'll define lasting engagement as an increase in mean weekly(?) concurrent players after one month. 