![Annotation 2021-02-19 152953](https://user-images.githubusercontent.com/69365787/108563638-5ed4e100-72c7-11eb-8667-5320533ea385.png)

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | varchar | not null, unique
`email` | varchar | not null, unique
`hashedPassword` | varbinary | not null
`profileImageUrl` | varchar | nullable
`city` | varchar | not null
`state` | varchar | not null

* One-to-Many association with `Projects`
* Many-to-Many association with `Projects` through `Donations`

## `Projects`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | varchar | not null
`userId` | integer | not null, foreign key
`thumbnailImgUrl` | varchar | nullable
`description` | varchar | not null
`goalAmount` | integer | not null
`minPledge` | integer | not null

* `userId` references `Users` table
* One-to-Many association with `Users`
* Many-to-Many association with `Users` through `Donations`
* One-to-Many association with `Images`

## `Donations`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`projectId` | integer | not null, foreign key
`donationAmount` | integer | not null
`comment` | varchar | nullable
`anonymous` | boolean | not nullable

* `userId` references `Users` table
* `projectId` references `Projects` table
* One-to-Many association with `Users`
* One-to-Many association with `Projects`

## `Images`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`projectId` | integer | not null, foreign key
`imageUrl` | varchar | not null

* `projectId` references `Projects` table
* One-to-Many association with `Projects`
