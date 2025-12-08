# Data types
I will use these data types below. Note that they don't suggest anything about their size (like `int` doesn't necessarily mean a 32-bit integer).
- `str`
- `float`
- `int`
- `bool`
  - Booleans are actually stored as numbers in MySQL, where 0 is false and 1 is true.
- `enum()`
  - An enum is a set of possible values that the column can have.
  - In the actual database, just use the data type that the enum stores, e.g. an enum of `int` should be stored as a column of type `int`.
- `date`
  - Specifically refers to an ISO 8601 date (see below). Should be stored internally as an ordinary string.
- `color`
  - Specifically refers to a hex code with all letters lowercase e.g. "#abcdef". Should be stored internally as an ordinary string.

## ISO 8601
ISO 8601 is a standard defined to write timestamps. Its main advantage is that you can sort a list of such dates alphabetically and, because of the way it is written, it will come out sorted chronologically (excluding time zone). In short, the standard is
```
YYYY-mm-ddTHH:MM:SSZ
```
where
- YYYY is the year
- mm is the month
- dd is the day
- HH is the hour (24-hour clock)
- MM is the minute
- SS is the second
- Z is the timezone (Singapore's is `+08:00`)
- T is just the letter T.

# Databases
- Note that collations only apply to `str`s. If it's blank, that means it's either not a `str` or the collation is supposed to be `utf8mb4_unicode_520_ci`. For more information look at the "MySQL" wiki page.
- If there is no default value, then the "default" column will be empty. If it's null, it will be `NULL`. If it's an empty string, it will be `''`.
- TBC means something is to be confirmed.
## `users`
| Name            | Type  | Collation                                       | Default    | Key properties |
|-----------------|-------|-------------------------------------------------|------------|----------------|
| `id`            | `int` |                                                 |            | PK, AI         |
| `email`         | `str` | `utf8mb4_bin`                                   |            | U              |
| `username`      | `str` | `utf8mb4_unicode_520_ci`                        |            |                |
| `tag`           | `str` | `utf8mb4_bin` or `utf8mb4_unicode_520_ci` (TBC) | `''`       |                |
| `points`        | `int` |                                                 | `0`        |                |
| `pfp_link`      | `str` | `utf8mb4_bin`                                   | `''` (TBC) |                |
| `notes_visited` | `int` |                                                 | `0`        |                |

## `notes`
| Name           | Type                                                                                                                             | Collation | Default | Key properties |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------|-----------|---------|----------------|
| `id`            | `int`                                                                                                                            |           |         | PK, AI         |
| `title`         | `str`                                                                                                                            |           |         |                |
| `description`   | `str`                                                                                                                            |           |         |                |
| `type`          | `enum('GoogleDocument', 'GoogleDriveFolder', 'GoogleSlides', 'JupyterNoteook', 'Image', 'Video', 'Quizlet', 'Notion', 'Others')` |           |         |                |
| `link`          | `str`                                                                                                                            |           |         |                |
| `topics`        | `str`                                                                                                                            |           | `''`    |                |
| `year`          | `enum(1, 2, 3, 4, 5, 6, 7)`                                                                                                      |           |         |                |
| `term`          | `enum(1, 2, 3, 4)`                                                                                                               |           | `1`     |                |
| `is_file`       | `bool`                                                                                                                           |           |         |                |
| `status`        | `enum(1, 2, 3)` (TBC)                                                                                                            |           | `1`     |                |
| `creation_date` | `date`                                                                                                                           |           |         |                |
| `visits`        | `int`                                                                                                                            |           | `0`     |                |

## `comments`
| Name       | Type   | Collation | Default | Key properties       |
|------------|--------|-----------|---------|----------------------|
| `id`       | `int`  |           |         | PK, AI               |
| `user_id`  | `int`  |           |         | REFERENCES(users.id) |
| `note_id`  | `int`  |           |         | REFERENCES(notes.id) |
| `comment`  | `str`  |           |         |                      |
| `time`     | `date` |           |         |                      |

## `notes_creators`
| Name      | Type  | Collation | Default | Key properties           |
|-----------|-------|-----------|---------|--------------------------|
| `user_id` | `int` |           |         | PK, REFERENCES(users.id) |
| `note_id` | `int` |           |         | PK, REFERENCES(notes.id) |

## `notes_ratings`
| Name     | Type    | Collation | Default | Key properties           |
|----------|---------|-----------|---------|--------------------------|
| `userId` | `int`   |           |         | PK, REFERENCES(users.id) |
| `noteId` | `int`   |           |         | PK, REFERENCES(notes.id) |
| `rating` | `float` |           | (TBC)   |                          |

## `notes_subjects`
| Name      | Type          | Collation | Default | Key properties           |
|-----------|---------------|-----------|---------|--------------------------|
| `note_id` | `int`         |           |         | PK, REFERENCES(notes.id) |
| `subject` | `SubjectEnum` |           |         |                          |

where `SubjectEnum` is of type
```
enum('SecMathematics', 'SecBiology', 'SecBiologyTalent', 'SecChemistry', 'SecChemistryTalent', 'SecPhysics', 'SecPhysicsTalent', 'SecComputing', 'SecEnglishLanguage', 'SecEnglishLiterature', 'SecHigherChineseLanguage', 'SecChineseLiterature', 'SecGeography', 'SecHistory', 'SecSingaporeStudies', 'SecBiculturalStudies', 'JCChinaStudiesInChineseH2', 'JCChineseLanguageAndLiteratureH2', 'JCEnglishLiteratureH1', 'JCEnglishLiteratureH2', 'JCEconomicsH1', 'JCEconomicsH2', 'JCGeographyH2', 'JCHistoryH2', 'JCTranslationH2', 'JCBiologyH2', 'JCComputingH2', 'JCChemistryH1', 'JCChemistryH2', 'JCChemistryH3', 'JCFurtherMathematicsH2', 'JCPhysicsH2', 'JCPhysicsH3', 'JCMathematicsH1', 'JCMathematicsH2', 'JCMathematicsH3', 'JCGeneralPaperH1', 'JCMotherTongueH1', 'JCProjectWorkH1', 'OtherSubject', 'NonAcademic')
```

`SubjectEnum` can be expanded to have these values in the future:
```
enum('SecCID', 'SecArt', 'SecAppreciationOfChineseCulture', 'SecMusic', 'SecDigitalLiteracy', 'SecConversationalMalay', 'SecFoodAndConsumerEducation', 'SecPhysicalEducation', 'SecMathematics', 'SecBiology', 'SecBiologyTalent', 'SecChemistry', 'SecChemistryTalent', 'SecPhysics', 'SecPhysicsTalent', 'SecComputing', 'SecEnglishLanguage', 'SecEnglishLiterature', 'SecHigherChineseLanguage', 'SecChineseLiterature', 'SecGeography', 'SecHistory', 'SecSingaporeStudies', 'SecBiculturalStudies', 'JCChinaStudiesInChineseH2', 'JCChineseLanguageAndLiteratureH2', 'JCEnglishLiteratureH1', 'JCEnglishLiteratureH2', 'JCEconomicsH1', 'JCEconomicsH2', 'JCGeographyH2', 'JCHistoryH2', 'JCTranslationH2', 'JCBiologyH2', 'JCComputingH2', 'JCChemistryH1', 'JCChemistryH2', 'JCChemistryH3', 'JCFurtherMathematicsH2', 'JCPhysicsH2', 'JCPhysicsH3', 'JCMathematicsH1', 'JCMathematicsH2', 'JCMathematicsH3', 'JCGeneralPaperH1', 'JCMotherTongueH1', 'JCProjectWorkH1', 'OtherSubject', 'NonAcademic')
```

If migrating the database using `db_migrator.ts`, some subjects may be `'Invalid'`. `'Invalid'` is not a valid value and it indicates that the subject conversion failed and the correct subject has to be manually assigned based on the contents of the note.

## `reading_lists`
| Name      | Type  | Collation | Default | Key properties       |
|-----------|-------|-----------|---------|----------------------|
| `id`      | `int` |           |         | PK, AI               |
| `user_id` | `int` |           |         | REFERENCES(users.id) |
| `name`    | `str` |           |         |                      |

## `notes_lists`
| Name      | Type  | Collation | Default | Key properties               |
|-----------|-------|-----------|---------|------------------------------|
| `id`      | `int` |           |         | PK, AI                       |
| `note_id` | `int` |           |         | REFERENCES(notes.id)         |
| `list_id` | `int` |           |         | REFERENCES(reading_lists.id) |

## `last_upload_times`
| Name      | Type   | Collation | Default | Key properties           |
|-----------|--------|-----------|---------|--------------------------|
| `user_id` | `int`  |           |         | PK, REFERENCES(users.id) |
| `time`    | `date` |           |         |                          |

## `canvas_pixels`
Despite what it looks like, the original table did not actually store the history of the canvas. Old pixels were overwritten when new ones were stored. Thus the `time` field will not be carried over to the new database.

| Name      | Type    | Collation     | Default | Key properties       |
|-----------|---------|---------------|---------|----------------------|
| `x`       | `int`   |               |         | PK                   |
| `y`       | `int`   |               |         | PK                   |
| `user_id` | `int`   |               |         | REFERENCES(users.id) |
| `color`   | `color` | `utf8mb4_bin` |         |                      |

## `reports`
| Name               | Type   | Collation | Default | Key properties       |
|--------------------|--------|-----------|---------|----------------------|
| `id`               | `int`  |           |         | PK, AI               |
| `reporter_id`      | `int`  |           |         | REFERENCES(users.id) |
| `note_id`          | `int`  |           |         | REFERENCES(notes.id) |
| `title`            | `str`  |           |         |                      |
| `description`      | `str`  |           |         |                      |
| `time`             | `date` |           |         |                      |

## `threads`
| Name          | Type                                      | Collation | Default | Key properties       |
|---------------|-------------------------------------------|-----------|---------|----------------------|
| `id`          | `int`                                     |           |         | PK, AI               |
| `note_id`     | `int`                                     |           |         | REFERENCES(notes.id) |
| `title`       | `str`                                     |           |         |                      |
| `description` | `enum('CollaborationRequest', 'Comment')` |           |         |                      |

## `messages`
| Name          | Type   | Collation | Default | Key properties         |
|---------------|--------|-----------|---------|------------------------|
| `id`          | `int`  |           |         | PK, AI                 |
| `thread_id`   | `int`  |           |         | REFERENCES(threads.id) |
| `sender_id`   | `int`  |           |         | REFERENCES(users.id)   |
| `receiver_id` | `int`  |           |         | REFERENCES(users.id)   |
| `message`     | `str`  |           |         |                        |
| `read`        | `bool` |           | 0       |                        |
| `date`        | `date` |           |         |                        |